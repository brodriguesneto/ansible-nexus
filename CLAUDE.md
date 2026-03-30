# CLAUDE.md — ansible-nexus

## Project Overview

This is an **Ansible Galaxy role** (`everproven.nexus`) that installs and configures Sonatype Nexus Repository OSS as a systemd service on Ubuntu Linux. It is a pure Ansible role — no Python scripts, no Makefile, no compiled code.

- **Galaxy namespace:** `everproven.nexus`
- **License:** Apache 2.0
- **Minimum Ansible version:** 2.5
- **Supported platforms:** Ubuntu 16.04 (xenial), Ubuntu 18.04 (bionic)
- **Role dependency:** `everproven.jdk` (Oracle JDK 1.8)

---

## Repository Structure

```
ansible-nexus/
├── defaults/main.yml          # All role variables with defaults
├── handlers/main.yml          # Service/systemd event handlers
├── meta/main.yml              # Ansible Galaxy metadata and dependencies
├── tasks/main.yml             # Main task list (single flat file, no includes)
├── templates/
│   ├── nexus.properties.j2    # Nexus application port/host config
│   ├── nexus.vmoptions.j2     # JVM heap and memory settings
│   └── systemd.j2             # systemd unit file for nexus.service
├── tests/
│   ├── ansible.cfg            # Test-only Ansible config (Docker connection)
│   ├── hosts                  # Static inventory (localhost)
│   ├── requirements.yml       # Galaxy dependency: everproven.jdk
│   ├── test.yml               # Full integration test playbook
│   └── containers/
│       ├── bionic/Dockerfile  # Ubuntu 18.04 systemd container
│       └── xenial/Dockerfile  # Ubuntu 16.04 systemd container
├── .travis.yml                # CI pipeline (Travis CI + Docker)
├── .gitignore
├── LICENSE
└── README.md
```

---

## Role Variables

All defaults live in `defaults/main.yml`. Override any of these in your playbook's `vars:` or inventory.

| Variable | Default | Description |
|---|---|---|
| `nexus_major_version` | `3` | Nexus major version (used in download URL) |
| `nexus_archive_version` | `nexus-3.12.1-01` | Full archive name (sets install path and download filename) |
| `nexus_application_port` | `8081` | Port Nexus listens on |
| `nexus_application_host` | `0.0.0.0` | Bind address |
| `nexus_sizing_profile` | `small` | JVM memory profile; must be one of the five valid values below |
| `nexus_instance_profiles` | dict | Map of profile name → JVM settings |

### Valid `nexus_sizing_profile` values

| Profile | Xms | Xmx | MaxDirectMemorySize |
|---|---|---|---|
| `small` | 1200M | 1200M | 2G |
| `medium` | 2703M | 2703M | 2703M |
| `large16` | 4G | 4G | 6717M |
| `large32` | 4G | 4G | 17530M |
| `large64` | 4G | 4G | 39158M |

The task `Test Nexus Instance sizing Profile` will hard-fail with a descriptive message if `nexus_sizing_profile` is not one of these five values. Do not add new profiles without adding validation logic there.

---

## Task Execution Order (`tasks/main.yml`)

1. Install system utilities: `unzip`, `gzip`, `bzip2`, `maven`
2. Create `nexus` system user (shell `/bin/false`, home `/opt/<nexus_archive_version>`, no home dir created)
3. Download and extract Nexus tarball from `https://download.sonatype.com/nexus/<major>/<archive>-unix.tar.gz` into `/opt/` — idempotent via `creates:` guard
4. Fix ownership of `/opt/<nexus_archive_version>` and `/opt/sonatype-work` (owner/group: `nexus`, recursive)
5. Template systemd unit to `/lib/systemd/system/nexus.service` → notifies `Reload systemd`
6. Validate `nexus_sizing_profile` (fail fast if invalid)
7. Template JVM options to `/opt/<nexus_archive_version>/bin/nexus.vmoptions` → notifies `Restart Nexus`
8. Template Nexus properties to `/opt/<nexus_archive_version>/etc/nexus.properties` → notifies `Restart Nexus`
9. Enable and start `nexus` systemd service → notifies `Wait for Nexus to come up`

---

## Handlers (`handlers/main.yml`)

Handlers run once at the end of a play when notified. Order of notification matters:

- **`Reload systemd`** — runs `systemd daemon_reload: yes`
- **`Restart Nexus`** — restarts the `nexus` systemd service; also notifies `Wait for Nexus to come up`
- **`Wait for Nexus to come up`** — polls `http://localhost:{{ nexus_application_port }}` with up to 120 retries (1s delay) until HTTP 200. In `--check` mode, errors are ignored.

---

## Templates

### `templates/systemd.j2`
Generates `/lib/systemd/system/nexus.service`. Key settings:
- `Type=forking`, `Restart=on-abort`
- `User=nexus`, `Group=nexus`
- `LimitNOFILE=65536`, `LimitNPROC=65536`
- Start/stop via `/opt/{{ nexus_archive_version }}/bin/nexus start|stop`

### `templates/nexus.vmoptions.j2`
Uses `nexus_instance_profiles[nexus_sizing_profile]` to set `-Xms`, `-Xmx`, `-XX:MaxDirectMemorySize`. All other JVM flags are static.

### `templates/nexus.properties.j2`
Sets `application-port` and `application-host` from role variables.

---

## Testing

Tests live in `tests/` and use Docker containers with systemd to simulate real Ubuntu hosts.

### Prerequisites
- Docker running locally
- Python 3.6+
- Ansible 2.5.4: `pip install ansible==2.5.4 docker-py`

### Run tests

```bash
cd tests
ansible-galaxy install -r requirements.yml -p ../../
ansible-playbook test.yml --syntax-check   # syntax only
ansible-playbook test.yml --check          # dry run
ansible-playbook test.yml                  # full run
# Idempotence check:
ansible-playbook test.yml | grep -q 'changed=0.*failed=0'
```

### How the test playbook works (`tests/test.yml`)

Two sequential plays:
1. **`Create containers inventory group`** (runs on `localhost`):
   - Builds Docker images from `containers/xenial/` and `containers/bionic/`
   - Starts containers with `privileged: true` and `/sbin/init` (required for systemd)
   - Adds containers to in-memory `containers` inventory group with `ansible_connection: docker`
2. **`Apply ansible-nexus role`** (runs on `containers` group):
   - Applies the role with `become: True`

### Docker images (`tests/containers/*/Dockerfile`)
Both xenial and bionic images:
- Install `systemd`, `dbus`, Python 3, network tools
- Set `python3` as the default `python`
- Use `multi-user.target` as default systemd target
- Entrypoint: `/sbin/init`

---

## CI/CD (`.travis.yml`)

Travis CI runs on `trusty` with Docker service enabled. Pipeline:
1. `pip install ansible==2.5.4 docker-py`
2. `cd tests`
3. Install Galaxy dependencies
4. Syntax check → dry run → full run → idempotence check
5. On success, notifies Ansible Galaxy via webhook

---

## Conventions and Constraints

- **Single task file:** All tasks are in `tasks/main.yml`. Do not split into included files unless complexity warrants it.
- **Variable naming:** Snake case, prefixed with `nexus_` for all role variables.
- **Idempotency is required:** Every task must be safe to re-run. The CI pipeline explicitly tests for `changed=0` on the second run.
- **No privilege escalation in tasks:** The playbook sets `become: True` at the play level; individual tasks do not set `become`.
- **Nexus runs as its own user:** All Nexus files must be owned by the `nexus` system user. Never run the service as root.
- **Sizing profile validation is strict:** The fail task checks all five valid values explicitly. If you add a new profile to `nexus_instance_profiles`, you must also add it to the `when:` conditions in the validation task.
- **Handler chaining:** `Restart Nexus` notifies `Wait for Nexus to come up`. If you add handlers, preserve this chain.
- **Template variable scope:** Templates only use variables defined in `defaults/main.yml`. Do not reference host facts or external variables in templates without adding a default.
- **Download URL pattern:** `https://download.sonatype.com/nexus/{{ nexus_major_version }}/{{ nexus_archive_version }}-unix.tar.gz` — changing the version requires updating `nexus_archive_version` in `defaults/main.yml`.

---

## Common Operations

### Update Nexus version
Edit `defaults/main.yml`:
```yaml
nexus_archive_version: nexus-3.XX.Y-ZZ
```
The download URL, install path, service start/stop commands, and JVM options path all derive from this variable.

### Change memory profile
Override in the playbook:
```yaml
vars:
  nexus_sizing_profile: large16
```

### Change port
Override in the playbook:
```yaml
vars:
  nexus_application_port: 8443
```

### Minimal playbook usage
```yaml
- hosts: nexus_servers
  become: true
  roles:
    - role: everproven.nexus
      nexus_sizing_profile: medium
```

---

## Development Branch

Active development happens on `claude/add-claude-documentation-lRTR8`. The `master` branch tracks the published Galaxy role.
