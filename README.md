# Kubernetes Home Lab 2026

Ansible-based configuration management for provisioning and managing Kubernetes VMs in a home lab environment.

## Features

- **Modular Architecture**: Reusable roles for common configurations
- **Environment Management**: Separate inventory and variables for different environments
- **Kubernetes Ready**: Pre-configured for control plane and worker node setup
- **Scalable**: Easily add new VMs and roles
- **Best Practices**: Follows Ansible and Kubernetes best practices

## Quick Start

### Prerequisites

- Python 3.8+
- SSH access to target VMs
- Ubuntu 20.04+ on target VMs

### Installation

1. Clone the repository:
   ```bash
   cd /home/stedo/k8-home-lab-2026
   ```

2. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Download Ansible collections:
   ```bash
   ansible-galaxy install -r requirements.yml
   ```

4. Update inventory with your VM IPs:
   ```bash
   vim inventory/hosts.yml
   ```

5. Test connectivity:
   ```bash
   ansible all -m ping
   ```

### Running Playbooks

Deploy all configurations:
```bash
ansible-playbook playbooks/site.yml
```

## Project Structure

```
k8-home-lab-2026/
├── ansible.cfg              # Ansible configuration
├── inventory/
│   └── hosts.yml            # VM host definitions
├── roles/                   # Reusable role directory
├── playbooks/
│   └── site.yml             # Main playbook
├── group_vars/              # Variables for host groups
├── host_vars/               # Variables for individual hosts
├── files/                   # Static configuration files
├── templates/               # Jinja2 templates
├── library/                 # Custom Ansible modules
├── docs/                    # Documentation
├── requirements.yml         # Ansible collection dependencies
└── requirements.txt         # Python dependencies
```

## Inventory Structure

Hosts are organized by role:
- **control_plane**: Kubernetes master nodes
- **workers**: Kubernetes worker nodes

Update `inventory/hosts.yml` with your VM details.

## Creating Roles

To create a new role:
```bash
ansible-galaxy role init roles/role_name
```

Example roles:
- `common`: System updates, timezone, SSH keys
- `container_runtime`: Docker/containerd installation
- `kubernetes`: kubelet, kubeadm, kubectl setup

## Variables

- **group_vars/**: Applied to all hosts in a group
- **host_vars/**: Applied to specific hosts

Example:
```yaml
# group_vars/kubernetes.yml
kubernetes_version: "1.27.0"
container_runtime: containerd
```

## Documentation

See [docs/SETUP.md](docs/SETUP.md) for detailed setup instructions.

## Contributing

- Follow Ansible best practices
- Test playbooks before committing
- Document role purposes in `README.md` within each role

## License

MIT