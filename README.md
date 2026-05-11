# seaweed infra

Kubernetes manifests for the seaweed API.

```bash
kubectl apply --dry-run=client --validate=false -f deploy/k8s
```

Deployment runs from `.github/workflows/deploy.yml`.
