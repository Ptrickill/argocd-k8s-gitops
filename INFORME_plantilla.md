# Informe: Despliegue de una aplicación con Argo CD y Kubernetes (GitOps)

**Asignatura:** Procesos de Software
**Estudiante:** Daniel Diaz
**Fecha:** 06/12/2026
**Repositorio público:** https://github.com/Ptrickill/argocd-k8s-gitops

---

## 1. Objetivo

Implementar el despliegue automatizado de una aplicación web en Kubernetes mediante Argo CD,
usando un repositorio Git como fuente de verdad, con los recursos Deployment, Service y
Horizontal Pod Autoscaler, y sincronización automática de los cambios.

## 2. Entorno utilizado

| Herramienta | Versión |
|---|---|
| Sistema operativo | Windows 11 Home 26H2 (PowerShell) |
| Docker | 29.9.2 (Docker Desktop) |
| kubectl | v1.36.1 |
| minikube | v1.39.0 (driver Docker, Kubernetes v1.37.0) |
| Metrics Server | v0.9.0 (addon de minikube) |
| Argo CD | v3.6.4 |
| git | 2.56.0 |

![Captura 1 – Versiones de las herramientas](capturas/01-versiones.png)

## 3. Repositorio Git (fuente de verdad)

Se creó el repositorio público `argocd-k8s-gitops`. La carpeta `k8s/` contiene los tres
manifiestos y la carpeta `argocd/` la definición de la aplicación de Argo CD.

![Captura 2 – Repositorio público en GitHub](capturas/02-repo-github.png)

## 4. Manifiestos

### 4.1 Deployment (`k8s/deployment.yml`)

- 2 réplicas iniciales (`replicas: 2`).
- Labels `app: webapp` y `tier: frontend`. El `selector.matchLabels` usa `app: webapp`, igual que el template de los Pods.
- Requests: 200m de CPU y 64Mi de memoria. Limits: 500m de CPU y 128Mi de memoria.
- Puerto expuesto: `containerPort: 80`, con `readinessProbe` HTTP sobre `/`.
- Imagen `registry.k8s.io/hpa-example`: la aplicación PHP/Apache de ejemplo de Kubernetes, que consume CPU en cada petición.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  labels:
    app: webapp
    tier: frontend
spec:
  replicas: 2                     # réplicas iniciales (luego las gestiona el HPA)
  selector:
    matchLabels:
      app: webapp                 # debe coincidir con las labels del template
  template:
    metadata:
      labels:
        app: webapp
        tier: frontend
        version: v2               # añadida en la prueba de GitOps (sección 9)
    spec:
      containers:
        - name: webapp
          image: registry.k8s.io/hpa-example
          ports:
            - name: http
              containerPort: 80   # puerto expuesto por la aplicación
          resources:
            requests:
              cpu: 200m           # el HPA calcula el % de uso sobre este valor
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 128Mi
          readinessProbe:
            httpGet:
              path: /
              port: http
            initialDelaySeconds: 3
            periodSeconds: 5
```

### 4.2 Service (`k8s/service.yml`)

- Tipo `NodePort` (`nodePort: 30080`).
- `port: 80` (puerto del Service) → `targetPort: 80` (puerto del contenedor).
- `selector: app: webapp` para asociarlo a los Pods.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp-service
  labels:
    app: webapp
spec:
  type: NodePort
  selector:
    app: webapp          # asocia el Service con los Pods que tienen esta label
  ports:
    - name: http
      protocol: TCP
      port: 80           # puerto del Service dentro del clúster
      targetPort: 80     # containerPort de los Pods
      nodePort: 30080    # puerto abierto en cada nodo (rango 30000-32767)
```

### 4.3 Horizontal Pod Autoscaler (`k8s/hpa.yml`)

- API `autoscaling/v2`, con `scaleTargetRef` apuntando al Deployment `webapp`.
- `minReplicas: 2`, `maxReplicas: 5`, objetivo de CPU del 50 % de lo solicitado en `requests`.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: webapp-hpa
  labels:
    app: webapp
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: webapp          # Deployment que escala
  minReplicas: 2
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50   # objetivo: 50 % de la CPU solicitada (requests)
```

### 4.4 Application de Argo CD (`argocd/application.yml`)

- `repoURL`: el repositorio público; `path: k8s`; `targetRevision: main`.
- `syncPolicy.automated` con `prune: true` y `selfHeal: true`, y `CreateNamespace=true` para crear el namespace `webapp`.
- `ignoreDifferences` en `/spec/replicas`, para que Argo CD no revierta el escalado que hace el HPA.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: webapp
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/Ptrickill/argocd-k8s-gitops
    targetRevision: main
    path: k8s
  destination:
    server: https://kubernetes.default.svc
    namespace: webapp
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
      - RespectIgnoreDifferences=true
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas
```

## 5. Preparación del clúster

### 5.1 Clúster y Metrics Server

Se creó un clúster de un nodo con minikube (2 CPU, 4 GB) y se activó el addon `metrics-server`.
El nodo quedó en `Ready` y `kubectl top nodes` devolvió métricas (217m de CPU y 1258Mi de memoria).

![Captura 3 – Nodo Ready y kubectl top nodes](capturas/03-cluster-metrics.png)

### 5.2 Instalación de Argo CD

Argo CD se instaló en el namespace `argocd` con el manifiesto oficial `stable`. Los 7 Pods
(application-controller, applicationset-controller, dex-server, notifications-controller,
redis, repo-server y server) quedaron en `Running`.

![Captura 4 – Pods de Argo CD en Running](capturas/04-argocd-pods.png)

Se accedió a la interfaz con `kubectl port-forward svc/argocd-server -n argocd 8080:443`, con el
usuario `admin` y la contraseña del secret `argocd-initial-admin-secret` (oculta en la captura).

![Captura 5 – Interfaz web de Argo CD](capturas/05-argocd-ui.png)

## 6. Integración con Argo CD

La aplicación se creó de forma declarativa con `kubectl apply -f argocd/application.yml`.
Argo CD la mostró enseguida apuntando al repositorio, a la revisión `main` y al path `k8s`. En los
primeros segundos su estado fue *Degraded*, porque los Pods aún no superaban la `readinessProbe`.

![Captura 6 – Aplicación creada (repo, revisión main, path k8s)](capturas/06-app-creada.png)

Una vez arrancados los Pods, la aplicación pasó a **Healthy** y **Synced** con el commit `327061d`
("Auto sync is enabled").

![Captura 7 – Aplicación Synced y Healthy](capturas/07-app-synced.png)

A partir de los manifiestos de `k8s/`, Argo CD creó en el namespace `webapp`:

- el Deployment `webapp`, que generó el ReplicaSet `webapp-675668f665` con 2 Pods;
- el Service `webapp-service`, de tipo NodePort;
- el HPA `webapp-hpa`.

## 7. Verificación de los recursos

![Captura 8 – Deployment, ReplicaSet, Pods, Service y HPA](capturas/08-kubectl-get.png)

> ⏳ Captura pendiente: `kubectl get deployment,rs,pods,svc,hpa -n webapp -o wide`.

El Deployment muestra `MinimumReplicasAvailable` con 2/2 réplicas, los Pods llevan las labels
`app=webapp,tier=frontend` y el Service tiene como endpoints las IPs de los dos Pods
(`10.244.0.24:80` y `10.244.0.25:80`).

![Captura 9 – Pods con labels y endpoints del Service](capturas/09-describe-endpoints.png)

![Captura 9b – Service conectado a los 2 Pods (vista de red de Argo CD)](capturas/09b-service-pods-red.png)

### 7.1 Acceso a la aplicación

Con `minikube service webapp-service -n webapp --url` se abrió un túnel hacia el NodePort, y la
aplicación respondió `OK!`.

![Captura 10 – Aplicación accesible por NodePort](capturas/10-app-nodeport.png)

## 8. Escalamiento automático (HPA)

Se generó carga con un Pod `busybox` (`load-generator`) que hacía peticiones continuas al Service.
La CPU pasó del 9 % al 125 % del valor solicitado, y el HPA escaló de 2 a 3 réplicas y luego a 5 (el máximo).

![Captura 11 – HPA con CPU sobre 50 % y réplicas aumentando](capturas/11-hpa-scale-up.png)

![Captura 11b – HPA, generador de carga y Pods durante la prueba](capturas/11b-hpa-con-carga.png)

![Captura 12 – Pods adicionales creados (vista de Argo CD)](capturas/12-pods-escalados-argocd.png)

Al detener la carga, la CPU bajó al 10 % pero se mantuvieron 5 réplicas durante la ventana de
estabilización (~5 minutos):

![Captura 12b – 5 Pods en Running tras detener la carga](capturas/12b-pods-escalados-kubectl.png)

Pasada esa ventana, el HPA redujo las réplicas al mínimo:

![Captura 13 – HPA de vuelta en 2 réplicas](capturas/13-hpa-scale-down.png)

> ⏳ Captura pendiente: `kubectl get hpa webapp-hpa -n webapp`.

![Captura 14 – Eventos del HPA](capturas/14-hpa-events.png)

> ⏳ Captura pendiente: `kubectl describe hpa webapp-hpa -n webapp` (eventos `New size: 3`, `New size: 5` y `New size: 2`).

| Momento | % CPU | Réplicas |
|---|---|---|
| Sin carga | 9 % | 2 |
| Con carga (pico) | 125 % | 5 |
| Tras detener la carga | 10 % | 5 → 2 (tras ~5 min) |

## 9. Sincronización automática (GitOps)

### 9.1 Cambio en el repositorio

Se añadió la label `version: v2` al template de los Pods en `k8s/deployment.yml` y se subió el
cambio (commit `652683b`). No se pulsó SYNC. Argo CD detectó el nuevo commit y lo aplicó solo:
la aplicación quedó *Synced to main (652683b)*, se creó un ReplicaSet nuevo (`webapp-6bdb495cfc`,
rev:2) y los Pods se recrearon con la nueva label.

El historial de Argo CD muestra los dos despliegues (`327061d` y `652683b`) con
*Initiated by: automated sync policy*, es decir, ninguno se lanzó a mano.

En ese momento el HPA tenía 5 réplicas y Argo CD las mantuvo, sin volver a las 2 del manifiesto.
Esto demuestra que `ignoreDifferences` sobre `/spec/replicas` funciona.

![Captura 15 – Commit y push a GitHub](capturas/15-commit-push.png)

![Captura 16 – Argo CD sincronizó el nuevo commit automáticamente](capturas/16-auto-sync.png)

![Captura 16b – Historial de sincronizaciones automáticas](capturas/16b-historial-sync.png)

### 9.2 Self Heal

Se borró a mano el Service con `kubectl delete service webapp-service -n webapp`. Argo CD detectó
la diferencia con Git y lo volvió a crear automáticamente en segundos.

![Captura 17 – Service recreado tras borrarlo manualmente](capturas/17-self-heal.png)

> ⏳ Captura pendiente.

## 10. Conclusiones

- **Git como fuente de verdad.** Todo el estado deseado de la aplicación está en el repositorio.
  Para cambiar el clúster basta un commit: Argo CD detectó y aplicó el commit `652683b` sin
  intervención manual, y cada despliegue queda asociado a un hash, lo que da trazabilidad y permite
  revertir con `git revert`.
- **Self Heal** garantiza que el clúster no se desvíe de lo declarado en Git: un cambio manual,
  como borrar el Service, se corrige solo.
- **El HPA depende de los `requests` de CPU.** El porcentaje de uso se calcula sobre los 200m
  solicitados; sin `requests` el HPA no puede escalar. Con carga, la aplicación pasó de 2 a 5
  réplicas y volvió a 2 al terminar.
- **HPA y GitOps conviven** gracias a `ignoreDifferences` sobre `spec.replicas`. Sin esa opción,
  `selfHeal` devolvería el Deployment a 2 réplicas en cada sincronización.
- **Dificultades encontradas:**
  - minikube no arrancaba porque Docker Desktop estaba cerrado.
  - Los comandos de bash (continuación de línea con `\`, `grep`) fallaban en PowerShell. Se resolvió
    escribiendo cada comando en una sola línea y usando `Select-String`.
  - Justo después de crearse, la aplicación aparecía como *Degraded* hasta que los Pods superaron la
    `readinessProbe`.

## 11. Referencias

- Argo CD – Getting Started: https://argo-cd.readthedocs.io/en/stable/getting_started/
- Kubernetes – Horizontal Pod Autoscaling: https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/
- Kubernetes – Service: https://kubernetes.io/docs/concepts/services-networking/service/
