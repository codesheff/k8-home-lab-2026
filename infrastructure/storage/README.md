# Storage

This directory contains storage configurations for the cluster.

## Components

- **StorageClasses**: Define storage types and provisioners
- **PersistentVolumes**: Static volume definitions
- **CSI Drivers**: Container Storage Interface drivers

## Storage Options

### Local Storage
- HostPath (development only)
- Local PV

### Network Storage
- NFS
- iSCSI
- Ceph/Rook

### Cloud Storage
- AWS EBS
- GCP Persistent Disk
- Azure Disk

## Usage

```bash
kubectl apply -f storage-class.yaml
```

## Best Practices

- Use dynamic provisioning where possible
- Set appropriate storage classes as default
- Configure backup and snapshot policies
- Monitor storage usage
