# RabbitMQ on Azure China AKS with Helm

This chart deploys RabbitMQ as a Kubernetes StatefulSet with persistent disks, Kubernetes peer discovery, a headless service for stable DNS, RBAC, probes, and an optional Azure internal LoadBalancer service.

## Install

```powershell
helm upgrade --install rabbitmq .\rabbitmq-aks-cn `
  --namespace messaging `
  --create-namespace `
  --set auth.password="REPLACE_WITH_A_STRONG_PASSWORD" `
  --set auth.erlangCookie="REPLACE_WITH_A_LONG_RANDOM_COOKIE"
```

## Azure China AKS override

If the cluster can pull from Docker Hub, the default image settings are enough. If outbound access is restricted, mirror the image to an Azure China ACR endpoint such as `myregistry.azurecr.cn`, then deploy with:

```powershell
helm upgrade --install rabbitmq .\rabbitmq-aks-cn `
  --namespace messaging `
  --create-namespace `
  -f .\rabbitmq-aks-cn\values-azure-china.yaml
```

`values-azure-china.yaml` defaults the Service to an internal Azure LoadBalancer:

```yaml
service:
  type: LoadBalancer

azure:
  internalLoadBalancer: true
```

## Access

Management UI:

```powershell
kubectl -n messaging port-forward svc/rabbitmq 15672:15672
```

AMQP in-cluster endpoint:

```text
rabbitmq.messaging.svc.cluster.local:5672
```

With the install command above, the generated service name is `rabbitmq`.

## Production notes

- Change `auth.password` and `auth.erlangCookie` before deploying.
- Keep `service.type: ClusterIP` unless clients need network-level access from outside the cluster or VNet.
- Prefer an internal LoadBalancer for Azure China AKS by setting `service.type: LoadBalancer` and `azure.internalLoadBalancer: true`.
- Use `persistence.storageClass: managed-csi` or your AKS storage class.
- Use an existing Kubernetes Secret by setting `auth.existingSecret` and matching `auth.usernameKey`, `auth.passwordKey`, and `auth.erlangCookieKey`.
