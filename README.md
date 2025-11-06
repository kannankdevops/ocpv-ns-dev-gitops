# OCPV ArgoCD GitOps Repository

ArgoCD applications and configurations for OCPV.

## Structure
```
.
├── applications/        # ArgoCD Application manifests
├── projects/           # ArgoCD Project definitions
├── base/               # Base configurations
└── overlays/           # Environment-specific overlays
```

## Deploy Applications

```bash
kubectl apply -f applications/vm-application.yaml
```
