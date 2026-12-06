# Informe: Despliegue de una aplicación con Argo CD y Kubernetes (GitOps)

**Asignatura:** Procesos de Software
**Estudiante:** <Tu nombre completo>
**Fecha:** <dd/mm/aaaa>
**Repositorio público:** https://github.com/<TU_USUARIO>/argocd-k8s-gitops

---

## 1. Objetivo

Implementar el despliegue automatizado de una aplicación web en Kubernetes mediante Argo CD,
usando un repositorio Git como fuente de verdad, con los recursos Deployment, Service y
Horizontal Pod Autoscaler, y sincronización automática de los cambios.

## 2. Entorno utilizado

| Herramienta | Versión |
|---|---|
| Sistema operativo | <...> |
| Docker | <...> |
| kubectl | <...> |
| minikube / kind | <...> |
| Argo CD | <...> |

![Captura 1 – Versiones de las herramientas](capturas/01-versiones.png)

## 3. Repositorio Git (fuente de verdad)

Se creó el repositorio público `argocd-k8s-gitops` con la carpeta `k8s/` que contiene los tres
manifiestos y la carpeta `argocd/` con la definición de la aplicación.

![Captura 2 – Repositorio público en GitHub](capturas/02-repo-github.png)

## 4. Manifiestos

### 4.1 Deployment (`k8s/deployment.yml`)

- 2 réplicas iniciales (`replicas: 2`).
- Labels `app: webapp`, `tier: frontend`; el `selector.matchLabels` usa `app: webapp`, igual que el template de los Pods.
- Requests: 200m CPU y 64Mi de memoria. Limits: 500m CPU y 128Mi de memoria.
- Puerto expuesto: `containerPort: 80`.

```yaml
<pega aquí el contenido de deployment.yml>
```

### 4.2 Service (`k8s/service.yml`)

- Tipo `NodePort` (`nodePort: 30080`).
- `port: 80` (puerto del Service) → `targetPort: 80` (puerto del contenedor).
- `selector: app: webapp` para asociarlo a los Pods.

```yaml
<pega aquí el contenido de service.yml>
```

### 4.3 Horizontal Pod Autoscaler (`k8s/hpa.yml`)

- API `autoscaling/v2`, `scaleTargetRef` al Deployment `webapp`.
- `minReplicas: 2`, `maxReplicas: 5`, objetivo de CPU 50 %.

```yaml
<pega aquí el contenido de hpa.yml>
```

### 4.4 Application de Argo CD (`argocd/application.yml`)

- `repoURL`: el repositorio público; `path: k8s`; `targetRevision: main`.
- `syncPolicy.automated` con `prune: true` y `selfHeal: true`.
- `ignoreDifferences` en `/spec/replicas` para que Argo CD no revierta el escalado del HPA.

## 5. Preparación del clúster

### 5.1 Clúster y Metrics Server

![Captura 3 – Nodo Ready y kubectl top nodes](capturas/03-cluster-metrics.png)

### 5.2 Instalación de Argo CD

![Captura 4 – Pods de Argo CD en Running](capturas/04-argocd-pods.png)

![Captura 5 – Interfaz web de Argo CD](capturas/05-argocd-ui.png)

## 6. Integración con Argo CD

![Captura 6 – Configuración de la aplicación (repo, path, Automated Sync)](capturas/06-app-config.png)

![Captura 7 – Aplicación Synced y Healthy](capturas/07-app-synced.png)

<Describe brevemente qué recursos creó Argo CD.>

## 7. Verificación de los recursos

![Captura 8 – Deployment, ReplicaSet, Pods, Service y HPA](capturas/08-kubectl-get.png)

![Captura 9 – Requests/limits, puerto y endpoints del Service](capturas/09-describe-endpoints.png)

### 7.1 Acceso a la aplicación

![Captura 10 – Aplicación accesible por NodePort](capturas/10-app-nodeport.png)

## 8. Escalamiento automático (HPA)

Se generó carga con un Pod `busybox` que hacía peticiones continuas al Service.

![Captura 11 – HPA con CPU sobre 50 % y réplicas aumentando](capturas/11-hpa-scale-up.png)

![Captura 12 – Pods adicionales creados](capturas/12-pods-scaled.png)

Al detener la carga, el HPA redujo las réplicas al mínimo:

![Captura 13 – HPA de vuelta en 2 réplicas](capturas/13-hpa-scale-down.png)

![Captura 14 – Eventos del HPA](capturas/14-hpa-events.png)

| Momento | % CPU | Réplicas |
|---|---|---|
| Sin carga | <...> | 2 |
| Con carga (pico) | <...> | <...> |
| Tras detener carga | <...> | 2 |

## 9. Sincronización automática (GitOps)

### 9.1 Cambio en el repositorio

<Describe el cambio realizado (label `version: v2`, límite de memoria) y que no se pulsó SYNC.>

![Captura 15 – Commit en GitHub](capturas/15-commit.png)

![Captura 16 – Argo CD sincronizó el nuevo commit automáticamente](capturas/16-auto-sync.png)

### 9.2 Self Heal

![Captura 17 – Service recreado tras borrarlo manualmente](capturas/17-self-heal.png)

## 10. Conclusiones

<Tus conclusiones: ventajas de GitOps (Git como fuente de verdad, trazabilidad, reversión con
git revert), papel de los requests de CPU en el HPA, dificultades encontradas y cómo se resolvieron.>

## 11. Referencias

- Argo CD – Getting Started: https://argo-cd.readthedocs.io/en/stable/getting_started/
- Kubernetes – Horizontal Pod Autoscaling: https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/
- Kubernetes – Service: https://kubernetes.io/docs/concepts/services-networking/service/
