# seaweed infra

Kubernetes manifests for the seaweed API.

```bash
kubectl apply --dry-run=client --validate=false -f k8s
```

Deployment runs from `.github/workflows/deploy.yml` and builds the backend image from `seaweed-fe`.
