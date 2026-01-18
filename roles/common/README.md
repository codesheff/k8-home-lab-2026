# Common Role

Basic system configuration for all Kubernetes nodes.

## Tasks

- Update and upgrade system packages
- Set system timezone
- Configure NTP (chrony) for time synchronization
- Install essential packages (curl, wget, vim, git, etc.)

## Variables

- `timezone` - System timezone (default: UTC)
- `ntp_servers` - List of NTP servers (from group_vars/kubernetes.yml)

## Tags

- `common` - All tasks
- `apt` - Package update/upgrade tasks
- `system` - System configuration
- `ntp` - NTP configuration
- `packages` - Essential packages installation
