# k8s-first-app

Kubernetes deployment manifests for the Flask/Gunicorn API (`m7moud3bdelkawy/docker-3tier-api:v1`) and PostgreSQL, tested on Docker Desktop Kubernetes.

## What's Included

- `00-namespace.yaml` — Isolated `demo-app` namespace
- `01-configmap.yaml` — Non-sensitive DB connection config
- `02-secret.yaml` — Example Secret (in production, use External Secrets or Sealed Secrets)
- `03-postgres.yaml` — PostgreSQL Deployment, PersistentVolumeClaim (`1Gi`), ReadinessProbe, and ClusterIP Service
- `04-api.yaml` — API Deployment (`replicas: 2`, resource requests/limits, readiness & liveness probes) and NodePort Service (`30080`)

## Deploy

```bash
kubectl apply -f k8s/
kubectl get all -n demo-app
```

Test the API (forward the service port locally, then curl):
```bash
kubectl port-forward svc/api-service 30080:80 -n demo-app
```
In another terminal:
```bash
curl http://localhost:30080
curl http://localhost:30080/health
```

## Practice Commands

Check rolling update status:
```bash
kubectl rollout status deployment/api -n demo-app
```

Scale replicas:
```bash
kubectl scale deployment/api --replicas=3 -n demo-app
```

Clean up:
```bash
kubectl delete -f k8s/
```
