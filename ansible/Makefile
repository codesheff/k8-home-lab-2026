.PHONY: help install test-connectivity setup verify clean

help: ## Show this help message
	@echo 'Usage: make [target]'
	@echo ''
	@echo 'Available targets:'
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | sort | awk 'BEGIN {FS = ":.*?## "}; {printf "  %-20s %s\n", $$1, $$2}'

install: ## Install Ansible dependencies
	@echo "Installing Python requirements..."
	pip3 install -r requirements.txt
	@echo "Installing Ansible collections..."
	ansible-galaxy collection install -r requirements.yml

test-connectivity: ## Test SSH connectivity to all VMs
	ansible-playbook playbooks/test-connectivity.yml

configure-base: ## Configure base system on all VMs
	ansible-playbook playbooks/configure-base.yml

install-containerd: ## Install container runtime on all VMs
	ansible-playbook playbooks/install-containerd.yml

setup: ## Full cluster setup (base + containerd + kubernetes)
	ansible-playbook playbooks/setup-k8s-cluster.yml

verify: ## Verify cluster health
	ansible-playbook playbooks/verify-cluster.yml

check: ## Run setup in check mode (dry-run)
	ansible-playbook playbooks/setup-k8s-cluster.yml --check

syntax-check: ## Check playbook syntax
	@echo "Checking playbook syntax..."
	@for playbook in playbooks/*.yml; do \
		echo "Checking $$playbook..."; \
		ansible-playbook $$playbook --syntax-check; \
	done

clean: ## Clean temporary files
	find . -type f -name '*.retry' -delete
	find . -type d -name '__pycache__' -exec rm -rf {} +
	rm -rf /tmp/ansible_facts/
