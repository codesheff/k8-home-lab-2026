# Troubleshooting

Common issues and their solutions.

## General Issues

### Cluster Issues

#### Nodes Not Ready
**Symptoms**: `kubectl get nodes` shows nodes in NotReady state

**Solutions**:
- Check kubelet status: `systemctl status kubelet`
- Check logs: `journalctl -u kubelet -f`
- Verify networking plugin is running
- Check disk space and memory

#### Pods Pending
**Symptoms**: Pods stuck in Pending state

**Solutions**:
- Check resource availability: `kubectl describe node`
- Verify persistent volume availability
- Check for node taints/tolerations
- Review pod scheduling constraints

### Networking Issues

#### Pods Can't Communicate
**Symptoms**: Network connectivity issues between pods

**Solutions**:
- Verify CNI plugin is running
- Check network policies
- Test DNS resolution: `nslookup kubernetes.default`
- Check service endpoints

#### Ingress Not Working
**Symptoms**: External access to services fails

**Solutions**:
- Verify ingress controller is running
- Check ingress resource configuration
- Verify DNS/hosts file entries
- Check service and endpoint configuration

### Storage Issues

#### PVC Pending
**Symptoms**: PersistentVolumeClaim stuck in Pending

**Solutions**:
- Check available PVs: `kubectl get pv`
- Verify storage class exists
- Check provisioner logs
- Verify access modes match

## Application Issues

### Container Crashes
**Symptoms**: Pods in CrashLoopBackOff

**Solutions**:
- Check logs: `kubectl logs <pod> --previous`
- Check resource limits
- Verify image exists and is accessible
- Check liveness/readiness probes

### High Resource Usage
**Symptoms**: Pods consuming too much CPU/memory

**Solutions**:
- Review resource requests/limits
- Check for memory leaks
- Review application metrics
- Optimize application code

## Debugging Tools

- `kubectl describe` - Detailed resource information
- `kubectl logs` - Container logs
- `kubectl exec` - Execute commands in containers
- `kubectl port-forward` - Port forwarding for testing
- `kubectl top` - Resource usage
- `k9s` - Terminal UI for Kubernetes

## Getting Help

If you can't resolve an issue:
1. Check Kubernetes documentation
2. Search GitHub issues
3. Ask in community forums
4. Review this project's issues
