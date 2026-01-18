## Typical Workflow

setup VMs
setup ssh
setup passwordless sudo

`
# On each target VM (as root or existing sudo user)
echo "steadmin ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/steadmin
`

ansible-playbook playbooks/site.yml --tags prechecks    # Validate first
ansible-playbook playbooks/site.yml --tags common        # System setup
ansible-playbook playbooks/site.yml                      # Full deployment


================

# Check all prechecks including ports
ansible-playbook playbooks/prechecks.yml

# Check only ports
ansible-playbook playbooks/prechecks.yml --tags prechecks_ports

# Check specific node
ansible-playbook playbooks/prechecks.yml --limit k8s-control-01

==========

ansible-playbook playbooks/prechecks.yml --limit k8s-control-01 --tags prechecks_ports --list-tasks

==========

ansible-playbook playbooks/site.yml --tags kubernetes

ansible all -m command -a "kubectl version --client"
ansible all -m command -a "kubeadm version"