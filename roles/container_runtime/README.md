# Container Runtime Role

Installs and configures containerd as the container runtime for Kubernetes.

## Tasks

- Install containerd from Docker repository
- Generate and configure containerd config
- Enable systemd cgroup driver (required for Kubernetes)
- Start and enable containerd service
- Verify installation

## Configuration

- Uses systemd cgroup driver (required for Kubernetes with systemd)
- Config file: `/etc/containerd/config.toml`

## Tags

- `container_runtime` - All container runtime tasks
- `apt` - Repository and package installation
- `packages` - Package installation
- `config` - Configuration tasks
- `service` - Service management
- `verify` - Installation verification

## Usage

```bash
ansible-playbook playbooks/site.yml --tags container_runtime
```

## Verification

```bash
ansible all -m command -a "containerd --version"
```
