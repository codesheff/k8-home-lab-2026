# Prechecks Role

Validates cluster prerequisites before Kubernetes setup.

## Tasks

- Verify unique product UUID per node
- Verify unique MAC addresses per node
- Check system requirements

## Tags

- `prechecks` - All prechecks
- `prechecks_uuid` - UUID checks
- `prechecks_mac` - MAC address checks

## Requirements

These are Kubernetes requirements:
- Each node must have a unique product_uuid
- Each node must have a unique MAC address

## Usage

Run prechecks before main site playbook:
```bash
ansible-playbook playbooks/prechecks.yml
```

Or as part of site playbook:
```bash
ansible-playbook playbooks/site.yml --tags prechecks
```
