# Kubernetes Home Lab - Ansible Automation

This Ansible project automates the configuration of VMs on a home network to set up a Kubernetes cluster.

## Overview

This project provides a complete automation solution for:
- Configuring base system settings on VMs
- Installing and configuring container runtime (containerd)
- Setting up Kubernetes master and worker nodes
- Deploying a CNI plugin (Calico)

## Prerequisites

### Control Machine (where you run Ansible)
- Ansible 2.10 or higher
- Python 3.x
- SSH access to target VMs

```bash
# Install Ansible on Ubuntu/Debian
sudo apt update
sudo apt install ansible

# Install Ansible on macOS
brew install ansible

# Install Ansible using pip
pip3 install ansible
```

### Target VMs
- Ubuntu 20.04 (Focal) or 22.04 (Jammy)
- Minimum 2 CPU cores, 2GB RAM per node
- SSH access with sudo privileges
- Python 3 installed

## Project Structure

```
ansible/
├── ansible.cfg              # Ansible configuration
├── inventory/
│   └── hosts.yml           # Inventory file with VM definitions
├── group_vars/
│   ├── all.yml             # Variables for all hosts
│   ├── master_nodes.yml    # Master node specific variables
│   └── worker_nodes.yml    # Worker node specific variables
├── playbooks/
│   ├── setup-k8s-cluster.yml    # Main playbook for full cluster setup
│   ├── configure-base.yml       # Base system configuration only
│   ├── install-containerd.yml   # Container runtime installation only
│   ├── verify-cluster.yml       # Verify cluster health
│   └── test-connectivity.yml    # Test connectivity to VMs
└── roles/
    ├── common/             # Base system configuration role
    ├── containerd/         # Container runtime role
    └── kubernetes/         # Kubernetes installation role
```

## Configuration

### 1. Update Inventory

Edit `inventory/hosts.yml` to match your VM IP addresses and hostnames:

```yaml
all:
  vars:
    ansible_user: ubuntu  # Change to your SSH user
    ansible_python_interpreter: /usr/bin/python3
    
k8s_cluster:
  children:
    master_nodes:
      hosts:
        k8s-master-01:
          ansible_host: 192.168.1.10  # Update IP
    worker_nodes:
      hosts:
        k8s-worker-01:
          ansible_host: 192.168.1.11  # Update IP
        k8s-worker-02:
          ansible_host: 192.168.1.12  # Update IP
```

### 2. Configure Variables

Edit `group_vars/all.yml` to customize your cluster:

```yaml
# Kubernetes version
k8s_version: "1.28"

# Network settings
pod_network_cidr: "10.244.0.0/16"
service_cidr: "10.96.0.0/12"

# CNI plugin (calico, flannel, etc.)
k8s_cni: "calico"

# System settings
timezone: "America/New_York"
disable_swap: true
```

### 3. SSH Setup

Ensure you can SSH to all VMs without password:

```bash
# Generate SSH key if you don't have one
ssh-keygen -t rsa -b 4096

# Copy SSH key to all VMs
ssh-copy-id ubuntu@192.168.1.10
ssh-copy-id ubuntu@192.168.1.11
ssh-copy-id ubuntu@192.168.1.12
```

## Usage

### Test Connectivity

Before running the main playbooks, test connectivity:

```bash
cd ansible
ansible-playbook playbooks/test-connectivity.yml
```

### Complete Cluster Setup

Run the main playbook to set up the entire cluster:

```bash
cd ansible
ansible-playbook playbooks/setup-k8s-cluster.yml
```

This will:
1. Configure base system on all nodes
2. Install containerd on all nodes
3. Initialize Kubernetes master node
4. Join worker nodes to the cluster
5. Install Calico CNI plugin

### Step-by-Step Setup

You can also run individual playbooks:

```bash
# 1. Configure base system
ansible-playbook playbooks/configure-base.yml

# 2. Install container runtime
ansible-playbook playbooks/install-containerd.yml

# 3. Set up Kubernetes (runs on both master and workers)
ansible-playbook playbooks/setup-k8s-cluster.yml
```

### Verify Cluster

After setup, verify the cluster is working:

```bash
ansible-playbook playbooks/verify-cluster.yml
```

## Manual Verification

SSH to the master node and check cluster status:

```bash
ssh ubuntu@192.168.1.10
kubectl get nodes
kubectl get pods --all-namespaces
kubectl cluster-info
```

## Common Tasks

### Add a New Worker Node

1. Add the new node to `inventory/hosts.yml` under `worker_nodes`
2. Run the setup playbook:
   ```bash
   ansible-playbook playbooks/setup-k8s-cluster.yml --limit=new-worker-hostname
   ```

### Check Specific Nodes

Run playbooks against specific nodes using `--limit`:

```bash
ansible-playbook playbooks/configure-base.yml --limit=k8s-worker-01
```

### Run in Check Mode

Test what would change without making changes:

```bash
ansible-playbook playbooks/setup-k8s-cluster.yml --check
```

### Verbose Output

Use `-v`, `-vv`, or `-vvv` for more verbose output:

```bash
ansible-playbook playbooks/setup-k8s-cluster.yml -vv
```

## Troubleshooting

### Connection Issues

```bash
# Test raw connectivity
ansible all -m ping

# Check if Python is installed
ansible all -m raw -a "python3 --version"
```

### Playbook Failures

- Check the error message carefully
- Verify variables in `group_vars/`
- Ensure VMs have internet connectivity
- Check VM resources (CPU, RAM, disk)

### Kubernetes Issues

```bash
# Check kubelet logs on a node
ssh ubuntu@192.168.1.10
sudo journalctl -u kubelet -f

# Check pod logs
kubectl logs <pod-name> -n <namespace>
```

## Customization

### Change Kubernetes Version

Edit `group_vars/all.yml`:
```yaml
k8s_version: "1.29"  # Change to desired version
```

### Change CNI Plugin

To use Flannel instead of Calico, edit `group_vars/all.yml`:
```yaml
k8s_cni: "flannel"
```

Then modify `roles/kubernetes/tasks/master.yml` to apply the appropriate manifest.

### Add Custom Packages

Edit `roles/common/tasks/main.yml` to add packages to the list.

## Security Notes

- The playbooks assume sudo without password (NOPASSWD in sudoers)
- SSH keys should be used instead of passwords
- Consider using Ansible Vault for sensitive data
- Review firewall rules for your network

## Next Steps

After the cluster is set up:
1. Deploy your applications using kubectl or Helm
2. Set up persistent storage (NFS, local-path-provisioner)
3. Configure ingress controller (nginx, traefik)
4. Set up monitoring (Prometheus, Grafana)
5. Configure backups (Velero)

## Contributing

Feel free to modify and extend this project for your home lab needs!

## License

MIT License - Use freely for your home lab projects.
