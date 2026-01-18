# Example Configurations

Example Kubernetes manifests and configuration files.

## Examples

### Basic Deployment Example

```yaml
# example-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: example-app
  namespace: default
spec:
  replicas: 3
  selector:
    matchLabels:
      app: example-app
  template:
    metadata:
      labels:
        app: example-app
    spec:
      containers:
      - name: app
        image: nginx:latest
        ports:
        - containerPort: 80
```

### Basic Service Example

```yaml
# example-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: example-app-service
  namespace: default
spec:
  selector:
    app: example-app
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
  type: ClusterIP
```

## More Examples

Additional examples will be added for:
- ConfigMaps and Secrets
- Ingress resources
- StatefulSets
- DaemonSets
- Jobs and CronJobs
- PersistentVolumeClaims
- Network Policies
- RBAC configurations

## Using Examples

Copy and modify these examples for your own use:

```bash
cp configs/examples/example-deployment.yaml apps/development/my-app.yaml
# Edit my-app.yaml with your specific values
kubectl apply -f apps/development/my-app.yaml
```
