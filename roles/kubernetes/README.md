# Kubernetes Role

Installs and configures Kubernetes components (kubeadm, kubelet, kubectl).

## Tasks

- Add Kubernetes GPG key and repository (Google Cloud)
- Install kubeadm, kubelet, and kubectl
- Hold packages to prevent automatic updates
- Configure kubelet to use systemd cgroup driver
- Enable and start kubelet service
- Verify installations

## Configuration

- Uses systemd cgroup driver (required for proper Kubernetes operation)
- Packages are held to prevent accidental updates
- Kubelet configured via `/etc/default/kubelet`

## Tags

- `kubernetes` - All kubernetes tasks
- `apt` - Repository and package installation
- `packages` - Package installation and holding
- `config` - Configuration tasks
- `service` - Service management
- `verify` - Installation verification

## Variables

- `kubernetes_version` - Version to install (default: "1.35.0")

## Usage

```bash
ansible-playbook playbooks/site.yml --tags kubernetes
```

## Verification

```bash
ansible all -m command -a "kubectl version --client --output=yaml"
ansible all -m command -a "kubeadm version"
```

## Next Steps

After installing Kubernetes components:
1. Initialize control plane: `kubeadm init`
2. Join worker nodes: `kubeadm join ...`
3. Install CNI plugin (Cilium, Flannel, etc.)
