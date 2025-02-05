# my-dc

Ansible orchestration for on-premise Docker services, managing full container lifecycles behind an SSL-enabled NGINX reverse proxy.

## Highlights

- Orchestrate on-premise Docker services through a single Ansible playbook (`services.yml`)
- Route web applications behind a central NGINX reverse proxy with SSL/TLS termination
- Manage full service lifecycles (deploy, stop, restart) with concise `make` targets
- Target individual services or host groups (`d051`, `V001`, `novosga`) across multiple servers
- Keep secrets and host-specific paths isolated in git-ignored `group_vars/`, `host_vars/`, and `ansible-vault` files
- Deploy descriptor-driven first-party apps (`service.yml`) via the reusable `roles/project` role
- Bootstrap new environments from tracked templates under `examples/`

## Overview

In `services.yml`, `nginx` always runs first as the infrastructure base and every other service depends on it. Web services communicate over the external Docker network `{{ ansible_hostname }}-net`, created and managed by Ansible.

### Web Services (d051)

Web applications exposed behind the NGINX reverse proxy under `*.ccbv.local`.

| Service | Container | Domain | Description |
| :--- | :--- | :--- | :--- |
| **NGINX** | `nginx-proxy` | `*.ccbv.local` | Central gateway and SSL/TLS termination |
| **BookStack** | `bookstack-app` | `wiki.ccbv.local` | Wiki and knowledge base |
| **Grafana** | `grafana-server` | `grafana.ccbv.local` | Dashboards and metric visualization |
| **Site1** | `site1-app` | `www.ccbv.local`, `ccbv.local` | Main web page |
| **Site2** | `site2-app` | `painel.ccbv.local` | Administrative dashboard |
| **Novo SGA** | `novosga-novosga` | `novosga.ccbv.local`, `novosgap.ccbv.local` | Queue and service management system (triage + panel) |
| **Tatuscan** | `tatuscan-api`, `tatuscan-web` | `tatuscan.ccbv.local` | Network monitoring |
| **Zabbix** | `zabbix` | `zabbix.ccbv.local` | Infrastructure monitoring |

### Management and Integration

Operational tools and third-party integration services.

| Service | Container | Access | Description |
| :--- | :--- | :--- | :--- |
| **Portainer** | `portainer` | Ports 9000, 9443, 8000 | Web UI for Docker container management |
| **Dockhand** | `dockhand` | Port 3000 | Modern Docker management UI with Git integration |
| **WAHA** | `waha-app` | `waha.ccbv.local` | HTTP gateway for WhatsApp |
| **Mosquitto** | `mosquitto-server` | Ports 1883, 8083 (WebSocket) | MQTT broker |
| **MiniDLNA** | `minidlna-server` | Port 8200 | DLNA media streaming server |

### Mining Infrastructure (V001)

Background processing services.

| Service | Container | Port | Description |
| :--- | :--- | :--- | :--- |
| **XMRig Proxy** | `xmrig-proxy` | 3333 | Proxy for mining aggregation |
| **XMRig** | `xmrig` | — | Mining worker |
| **Minefarm** | `minefarm` | 3544 | Farm management |

### Descriptor-Driven Projects

First-party projects that maintain their own `docker-compose.yml` and `nginx/<name>.conf` expose a `service.yml` descriptor (for example, `~/Sources/tatuscan/deploy/prod/service.yml`). The generic `roles/project` role syncs the bundle to `/opt/<host>/<project>`, generates the host-specific `.env` (`HOST_NET`, `DATA_DIR`, secrets/variables), installs the NGINX vhost, and manages the lifecycle via Compose.

## Prerequisites

- **Ansible 2.16+** — control node with the `community.docker` collection (`ansible-galaxy collection install community.docker`)
- **Docker Engine & Docker Compose V2** — installed on each target host
- **SSH access with sudo privileges** — required for remote target hosts (not needed for `localhost`)

## Installation

Clone the repository and bootstrap the local inventory, variable files, and host overrides from `examples/`:

```bash
git clone git@github.com:carlosrabelo/ans-docker.git
cd ans-docker

mkdir -p inventory group_vars/all host_vars
cp examples/inventory/hosts.example inventory/hosts
for f in examples/group_vars/all/*.example.yml; do
  cp "$f" "group_vars/all/$(basename "$f" .example.yml).yml"
done
cp examples/host_vars/d051.example.yml host_vars/d051.yml
```

Fill in sensitive values in `group_vars/all/vault.yml` and optionally encrypt the file with Ansible Vault:

```bash
ansible-vault encrypt group_vars/all/vault.yml
```

## Usage

### Start, Stop, and Restart Services

```bash
# Start all services
make start

# Start a specific service
make start tags=nginx
make start tags=novosga

# Stop a specific service
make stop tags=zabbix

# Restart a service (stop then start)
make restart tags=novosga
```

### Service Groups and Remote Hosts

```bash
# Start predefined service groups
make start tags=d051
make start tags=V001

# Target a remote host defined in inventory/hosts
make start host=v031 tags=grafana
```

### Available Tags

| Tag | Included Roles |
| :--- | :--- |
| `d051` | `nginx`, `grafana`, `portainer`, `dockhand`, `zabbix`, `tatuscan`, `bookstack`, `site1`, `site2`, `mosquitto` |
| `novosga` | `novosga` (on-demand; excluded from `d051`) |
| `V001` | `minefarm`, `xmrig`, `xmrig-proxy`, `waha`, `minidlna` |

## Configuration

Real configuration files are excluded from Git by `.gitignore`, while documented templates remain versioned under `examples/`:

- **`inventory/hosts`** — defines target hosts (`localhost`, `taranis`, `d051`, `v031`, `v032`)
- **`group_vars/all/00-global.yml`** — global defaults such as timezone, SSL certificate paths, `host_data_root`, and log retention
- **`group_vars/all/vault.yml`** — sensitive credentials (encrypt with `ansible-vault encrypt group_vars/all/vault.yml`)
- **`group_vars/all/<service>.yml`** — per-service configuration variables following the `<service>_<property>` naming pattern
- **`host_vars/<hostname>.yml`** — per-host overrides

In `group_vars/all/00-global.yml`, the default `host_data_root` is `/opt/data`. On `d051`, production data lives under `/opt/d051/<service>` and must be overridden in `host_vars/d051.yml` — deploying with `/opt/data` on `d051` mounts empty volumes.

## Project Layout

```text
.
├── services.yml          # Main Ansible playbook
├── Makefile              # Lifecycle command interface
├── ansible.cfg           # Ansible configuration (points to inventory/hosts)
├── inventory/
│   └── hosts             # Target hosts (git-ignored)
├── group_vars/
│   └── all/              # Global, vault, and per-service vars (git-ignored)
├── host_vars/
│   └── <hostname>.yml    # Per-host overrides such as d051 data paths (git-ignored)
├── examples/             # Tracked templates for inventory, group_vars, and host_vars
└── roles/                # Service and shared roles
    ├── base/             # Shared directory, network, and Compose lifecycle tasks
    ├── project/          # Generic descriptor-driven role (service.yml)
    ├── nginx/            # Central reverse proxy and SSL termination
    └── <service>/        # Per-service roles (grafana, zabbix, tatuscan, ...)
```

## Development

```bash
make help                                     # List available targets
make start tags=<service>                     # Deploy or start a single service to test changes
make stop tags=<service>                      # Stop and remove a single service
make restart tags=<service>                   # Stop and start a single service
ansible-playbook services.yml --syntax-check  # Validate playbook syntax
```

Always test an individual service with `make start tags=<service>` before running a full deploy. Edit Jinja2 templates (`.j2`) instead of modifying generated `docker-compose.yml` files directly.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
