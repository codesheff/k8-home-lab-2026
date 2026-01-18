# k8-home-lab-2026

Automated Kubernetes home lab setup using Ansible.

## Overview

This repository contains Ansible automation for configuring VMs on a home network to set up a Kubernetes cluster. The automation handles everything from base system configuration to a fully functional Kubernetes cluster with CNI networking.

## Features

- **Base System Configuration**: Automated setup of system packages, timezone, NTP, and kernel parameters
- **Container Runtime**: Automated installation and configuration of containerd
- **Kubernetes Cluster**: Automated setup of master and worker nodes
- **CNI Plugin**: Automated deployment of Calico network plugin
- **Modular Design**: Reusable Ansible roles and playbooks
- **Easy Customization**: Simple configuration through group variables

## Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/codesheff/k8-home-lab-2026.git
   cd k8-home-lab-2026/ansible
   ```

2. **Install dependencies**
   ```bash
   make install
   # or manually:
   pip3 install -r requirements.txt
   ansible-galaxy collection install -r requirements.yml
   ```

3. **Configure your inventory**
   
   Edit `inventory/hosts.yml` with your VM IP addresses and hostnames.

4. **Set up SSH access**
   ```bash
   ssh-copy-id ubuntu@your-vm-ip
   ```

5. **Test connectivity**
   ```bash
   make test-connectivity
   ```

6. **Run the full setup**
   ```bash
   make setup
   ```

7. **Verify the cluster**
   ```bash
   make verify
   ```

## Documentation

For detailed documentation, see [ansible/README.md](ansible/README.md)

## Project Structure

```
ansible/
├── ansible.cfg              # Ansible configuration
├── inventory/               # VM inventory
├── group_vars/              # Group variables
├── playbooks/               # Ansible playbooks
├── roles/                   # Ansible roles
│   ├── common/             # Base system configuration
│   ├── containerd/         # Container runtime
│   └── kubernetes/         # Kubernetes setup
├── Makefile                # Common commands
└── README.md               # Detailed documentation
```

## Requirements

- **Control Machine**: Ansible 2.10+, Python 3.x
- **Target VMs**: Ubuntu 20.04/22.04, 2+ CPU cores, 2GB+ RAM

## License

MIT License