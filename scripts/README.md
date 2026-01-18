# Scripts

Automation scripts for managing the K8s home lab.

## Structure

- `setup/` - Scripts for initial setup and configuration
- `maintenance/` - Scripts for ongoing maintenance tasks

## Setup Scripts

Scripts to help with initial cluster setup:
- Cluster installation
- Component deployment
- Configuration generation

## Maintenance Scripts

Scripts for routine tasks:
- Backup and restore
- Cluster upgrades
- Certificate rotation
- Resource cleanup

## Usage

Make scripts executable:
```bash
chmod +x scripts/setup/*.sh
chmod +x scripts/maintenance/*.sh
```

Run a script:
```bash
./scripts/setup/install-cluster.sh
```

## Best Practices

- Add error handling
- Use meaningful variable names
- Include usage instructions
- Log important actions
- Make scripts idempotent where possible
