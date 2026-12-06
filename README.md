# Despliegue GitOps con Argo CD y Kubernetes

Despliegue automatizado de una aplicación web en Kubernetes usando **Argo CD**, con este
repositorio Git como fuente de verdad. Argo CD detecta los cambios en la carpeta `k8s/` y los
sincroniza automáticamente con el clúster (Automated Sync con `prune` y `selfHeal`).

## Estructura

```
.
├── k8s/
│   ├── deployment.yml   # Deployment: 2 réplicas, labels/selector, requests/limits, puerto 80
│   ├── service.yml      # Service NodePort 30080 -> targetPort 80
│   └── hpa.yml          # HPA autoscaling/v2: min 2, max 5, CPU 50 %
├── argocd/
│   └── application.yml  # Application de Argo CD (path: k8s, sync automático)
└── README.md
```

## Recursos

| Recurso | Detalle |
|---|---|
| Deployment `webapp` | Imagen `registry.k8s.io/hpa-example` (PHP/Apache), 2 réplicas, label `app: webapp`, requests 200m CPU / 64Mi, limits 500m CPU / 128Mi, `containerPort: 80` |
| Service `webapp-service` | Tipo `NodePort`, `port: 80`, `targetPort: 80`, `nodePort: 30080`, selector `app: webapp` |
| HPA `webapp-hpa` | `scaleTargetRef` → Deployment `webapp`, `minReplicas: 2`, `maxReplicas: 5`, CPU `averageUtilization: 50` |
| Application `webapp` | `repoURL` este repo, `path: k8s`, namespace destino `webapp`, `automated: {prune: true, selfHeal: true}` |

**Nota sobre HPA + Argo CD:** el HPA modifica `spec.replicas` del Deployment. La Application
ignora ese campo (`ignoreDifferences`) para que `selfHeal` no lo devuelva a 2 mientras el HPA escala.

## Requisitos

- Docker, `kubectl`, `minikube` (o `kind`)
- Metrics Server en el clúster (necesario para el HPA)
- Argo CD instalado en el namespace `argocd`

## Uso rápido

```bash
minikube start --cpus=2 --memory=4096
minikube addons enable metrics-server

kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Editar argocd/application.yml con la URL de este repo y luego:
kubectl apply -f argocd/application.yml

kubectl get all,hpa -n webapp
minikube service webapp-service -n webapp --url
```

La guía completa paso a paso está en `GUIA.md`.

## Autor

<Tu nombre> · Procesos de Software
