# DevOps CI/CD and Kubernetes Project

A small Flask and Redis hit counter used to practise containerization, CI, Kubernetes and Terraform. Built as part of my Progree DevOps internship tasks.

## What is inside

| Area | Details |
|---|---|
| App | Flask with Redis. `/` counts visits, `/health` checks Redis |
| Docker | Multi-stage build, non-root user, health check, Gunicorn |
| Docker Compose | Web and Redis services, health-based startup order, persistent volume |
| CI (GitHub Actions) | flake8 lint, pytest, Docker build, pipeline summary |
| Kubernetes | 2 web replicas, readiness and liveness probes, resource limits, Redis with PVC, Ingress and HPA manifests |
| Terraform | AWS VPC, public and private subnets, Internet Gateway, route tables, web security group |

## Run with Docker Compose

```bash
cp .env.example .env   # set your own values
docker compose up -d --build
curl http://localhost:8000/health
```

The default port is 8000. Change it with `APP_PORT`.

## Run on Kubernetes (Minikube example)

```bash
docker build -t progree-web:1.0 .
minikube image load progree-web:1.0
kubectl create namespace progree
kubectl -n progree create secret generic redis-secret --from-literal=REDIS_PASSWORD=<your-password>
kubectl apply -f k8s/
kubectl -n progree port-forward svc/web 8000:80
```

Ingress needs an ingress controller, and the HPA needs metrics-server.

## Terraform

```bash
cd terraform
terraform init
terraform plan
```

## Possible improvements

- Push the image to a registry and add a deploy step (the pipeline currently does CI only)

## Author

Muhammad Suleman
