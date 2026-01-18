# Kubernetes Home Lab Setup Guide

## Project Structure

```
.
├── ansible.cfg           # Ansible configuration
├── inventory/            # Host inventory files
├── roles/                # Reusable Ansible roles
├── playbooks/            # Main playbooks
├── group_vars/           # Variables for host groups
├── host_vars/            # Variables for individual hosts
├── files/                # Static files for deployment
├── templates/            # Jinja2 templates
├── library/              # Custom Ansible modules
├── docs/                 # Documentation
├── requirements.yml      # Ansible dependencies
└── requirements.txt      # Python dependencies
```

## Initial Setup

1. Install Ansible and dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Download required Ansible collections and roles:
   ```bash
   ansible-galaxy install -r requirements.yml
   ```

3. Update inventory with your VM details:
   ```bash
   vim inventory/hosts.yml
   ```

4. Verify connectivity:
   ```bash
   ansible all -m ping
   ```

## Running Playbooks

Run the main site playbook:
```bash
ansible-playbook playbooks/site.yml
```

Run specific roles:
```bash
ansible-playbook playbooks/site.yml --tags common
```

## SSH Configuration

Ensure your SSH keys are in place and configure `~/.ssh/config`:
```
Host k8s-*
  User ubuntu
  StrictHostKeyChecking no
  UserKnownHostsFile=/dev/null
```
