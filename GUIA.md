# Guía paso a paso: Argo CD + Kubernetes (GitOps)

Ejecuta los comandos en orden. Donde veas **📸 CAPTURA N**, toma una captura de pantalla y
guárdala en `capturas/` con el nombre indicado; cada una corresponde a un espacio en `INFORME_plantilla.md`.

> Los comandos están escritos para **PowerShell (Windows)**. Cada comando va en una sola línea:
> en PowerShell la `\` de bash **no** sirve para continuar una línea, `grep` no existe
> (se usa `Select-String`) y `cat <<EOF` tampoco (se usa `@' ... '@`).

---

## 0. Requisitos

Instala **Docker Desktop**, **kubectl**, **minikube** y **git**. **Abre Docker Desktop** antes de
empezar: si no está corriendo, `minikube start` falla con `dockerDesktopLinuxEngine: The system cannot find the file specified`.

```powershell
docker --version
kubectl version --client
minikube version
git --version
```

📸 **CAPTURA 1**: versiones de las herramientas instaladas (`capturas/01-versiones.png`).

![Captura 1 – Versiones](capturas/01-versiones.png)

---

## 1. Crear el repositorio público en GitHub

```powershell
cd argocd-k8s-gitops
git init
git add .
git commit -m "Manifiestos Deployment, Service, HPA y Application de Argo CD"
git branch -M main
git remote add origin https://github.com/Ptrickill/argocd-k8s-gitops.git
git push -u origin main
```

📸 **CAPTURA 2**: el repositorio en GitHub, marcado como **Public**, con la carpeta `k8s/` (`capturas/02-repo-github.png`).

![Captura 2 – Repositorio en GitHub](capturas/02-repo-github.png)

---

## 2. Crear el clúster y activar Metrics Server

```powershell
minikube start --cpus=2 --memory=4096
minikube addons enable metrics-server
kubectl get nodes
kubectl get pods -n kube-system | Select-String metrics-server
```

Espera ~1 minuto y verifica que las métricas funcionan:

```powershell
kubectl top nodes
```

📸 **CAPTURA 3**: `kubectl get nodes` (Ready) y `kubectl top nodes` con CPU y memoria (`capturas/03-cluster-metrics.png`).

![Captura 3 – Clúster y métricas](capturas/03-cluster-metrics.png)

<details><summary>Alternativa con kind (solo si no usas minikube)</summary>

Requiere instalar kind (`winget install Kubernetes.kind`). Con kind la app queda en `http://localhost:30080`.

```powershell
@'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30080
        hostPort: 30080
'@ | Out-File -Encoding utf8 kind.yml
kind create cluster --config kind.yml
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl patch deployment metrics-server -n kube-system --type=json -p '[{\"op\":\"add\",\"path\":\"/spec/template/spec/containers/0/args/-\",\"value\":\"--kubelet-insecure-tls\"}]'
```
</details>

---

## 3. Instalar Argo CD

```powershell
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl wait --for=condition=available deployment --all -n argocd --timeout=300s
kubectl get pods -n argocd
```

> Si sale `namespaces "argocd" already exists`, no pasa nada: el namespace ya estaba creado.

📸 **CAPTURA 4**: pods de Argo CD en estado `Running` (`capturas/04-argocd-pods.png`).

![Captura 4 – Pods de Argo CD](capturas/04-argocd-pods.png)

---

## 4. Entrar a la interfaz web de Argo CD

En una terminal aparte (déjala abierta):

```powershell
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Obtén la contraseña del usuario `admin`:

```powershell
$p = kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}"
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($p))
```

Abre **https://localhost:8080** (acepta el aviso del certificado) y entra con el usuario `admin` y esa contraseña.

> ⚠️ El repositorio es público: no subas capturas donde se vea la contraseña.

📸 **CAPTURA 5**: pantalla inicial de Argo CD después de iniciar sesión, sin aplicaciones (`capturas/05-argocd-ui.png`).

![Captura 5 – Interfaz de Argo CD](capturas/05-argocd-ui.png)

---

## 5. Crear la aplicación en Argo CD

Opción A (recomendada, declarativa):

```powershell
kubectl apply -f argocd/application.yml
```

Opción B (desde la UI): **+ NEW APP** → Application Name `webapp`, Project `default`,
Sync Policy **Automatic** con **Prune Resources** y **Self Heal** marcados, *Auto-Create Namespace* →
Repository URL `https://github.com/Ptrickill/argocd-k8s-gitops`, Revision `main`, Path `k8s` →
Cluster `https://kubernetes.default.svc`, Namespace `webapp` → **CREATE**.

📸 **CAPTURA 6**: la aplicación creada, con repositorio, revisión `main` y path `k8s` (`capturas/06-app-creada.png`).
Recién creada puede salir unos segundos como *Degraded* mientras arrancan los Pods.

![Captura 6 – Aplicación creada](capturas/06-app-creada.png)

Espera a que la aplicación quede **Healthy** y **Synced**.

📸 **CAPTURA 7**: vista de árbol de `webapp` en estado Synced y Healthy, con Deployment, ReplicaSet, 2 Pods, Service y HPA (`capturas/07-app-synced.png`).

![Captura 7 – Aplicación Synced y Healthy](capturas/07-app-synced.png)

---

## 6. Verificar los recursos desde kubectl

```powershell
kubectl get deployment,rs,pods,svc,hpa -n webapp -o wide
kubectl describe deployment webapp -n webapp | Select-String -Pattern "Replicas|Limits|Requests|Port|cpu|memory"
kubectl get pods -n webapp --show-labels
kubectl get endpoints webapp-service -n webapp
```

📸 **CAPTURA 8**: salida de `kubectl get deployment,rs,pods,svc,hpa` con 2/2 réplicas, el Service `NodePort 80:30080` y el HPA `2/5` (`capturas/08-kubectl-get.png`).

> ⏳ **Pendiente.** Ejecuta solo el primer comando y captura la salida.

📸 **CAPTURA 9**: requests, limits y puerto del Deployment, y los endpoints del Service con las IPs de los 2 Pods (`capturas/09-describe-endpoints.png`).

![Captura 9 – Pods, labels y endpoints](capturas/09-describe-endpoints.png)

![Captura 9b – Service conectado a los 2 Pods (vista de red de Argo CD)](capturas/09b-service-pods-red.png)

---

## 7. Verificar que la aplicación es accesible (NodePort)

```powershell
minikube service webapp-service -n webapp --url
```

Abre en el navegador la URL que imprime (en Windows con el driver Docker es algo como `http://127.0.0.1:53037`).
Debe responder `OK!`.

> En Windows con el driver Docker, `minikube service ...` deja un túnel abierto: no cierres esa terminal mientras pruebas.

📸 **CAPTURA 10**: el navegador mostrando la respuesta `OK!` a través del NodePort (`capturas/10-app-nodeport.png`).

![Captura 10 – Aplicación accesible](capturas/10-app-nodeport.png)

---

## 8. Probar el HPA (escalar con carga)

Terminal 1, para observar el HPA:

```powershell
kubectl get hpa webapp-hpa -n webapp --watch
```

Terminal 2, para generar carga (todo en una sola línea):

```powershell
kubectl run load-generator -n webapp --rm -it --image=busybox:1.36 --restart=Never -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://webapp-service; done"
```

En 1–3 minutos el uso de CPU sube por encima del 50 % y las réplicas aumentan (hasta 5). Terminal 3:

```powershell
kubectl get pods -n webapp
kubectl top pods -n webapp
```

📸 **CAPTURA 11**: `kubectl get hpa --watch` con la CPU por encima del 50 % y REPLICAS subiendo (`capturas/11-hpa-scale-up.png`).

![Captura 11 – HPA escalando hacia arriba](capturas/11-hpa-scale-up.png)

![Captura 11b – HPA, generador de carga y pods a la vez](capturas/11b-hpa-con-carga.png)

📸 **CAPTURA 12**: más de 2 Pods en `Running`, en Argo CD y en kubectl (`capturas/12-pods-escalados-argocd.png`).

![Captura 12 – 5 Pods en Argo CD](capturas/12-pods-escalados-argocd.png)

![Captura 12b – 5 Pods en kubectl tras detener la carga](capturas/12b-pods-escalados-kubectl.png)

Detén la carga con **Ctrl+C** en la terminal 2. El HPA espera ~5 minutos (ventana de estabilización) y luego baja a 2.

```powershell
kubectl get hpa webapp-hpa -n webapp
```

📸 **CAPTURA 13**: `kubectl get hpa` con CPU baja y REPLICAS de vuelta en 2 (`capturas/13-hpa-scale-down.png`).

> ⏳ **Pendiente.**

```powershell
kubectl describe hpa webapp-hpa -n webapp
```

En la sección *Events* aparecen `New size: 3`, `New size: 5` y `New size: 2`.

📸 **CAPTURA 14**: Events del HPA con los escalados hacia arriba y hacia abajo (`capturas/14-hpa-events.png`).

> ⏳ **Pendiente.** Kubernetes borra los eventos después de ~1 hora: captúralo cuanto antes.

---

## 9. Demostrar la sincronización automática (GitOps)

### 9.1 Cambio en Git → Argo CD lo aplica solo

Edita `k8s/deployment.yml` y añade una label al template de los Pods:

```yaml
  template:
    metadata:
      labels:
        app: webapp
        tier: frontend
        version: v2        # <- nueva
```

Luego:

```powershell
git add k8s/deployment.yml
git commit -m "Version v2: nueva label en los Pods"
git push
```

Argo CD consulta el repositorio cada ~3 minutos. Para no esperar, pulsa **REFRESH** en la UI.
No pulses SYNC: debe sincronizar solo.

```powershell
kubectl get pods -n webapp --show-labels
```

📸 **CAPTURA 15**: el commit subido a GitHub (`capturas/15-commit-push.png`).

![Captura 15 – Commit y push](capturas/15-commit-push.png)

📸 **CAPTURA 16**: Argo CD sincronizado con el nuevo commit (el mismo hash que en GitHub) y un ReplicaSet nuevo con Pods recreados (`capturas/16-auto-sync.png`).

![Captura 16 – Sincronización automática](capturas/16-auto-sync.png)

![Captura 16b – Historial: ambos despliegues "Initiated by: automated sync policy"](capturas/16b-historial-sync.png)

### 9.2 Self Heal: Argo CD revierte cambios manuales

Terminal 1:

```powershell
kubectl get svc -n webapp --watch
```

Terminal 2:

```powershell
kubectl delete service webapp-service -n webapp
```

En pocos segundos el Service vuelve a aparecer en la terminal 1, con `AGE` reiniciado.

📸 **CAPTURA 17**: el Service recreado automáticamente (`capturas/17-self-heal.png`).

> ⏳ **Pendiente.**

### 9.3 Prune (opcional)

Si eliminas un archivo del repositorio y haces push, Argo CD borra ese recurso del clúster.
Puedes probarlo y luego restaurarlo con `git revert`.

---

## 10. Limpieza (opcional, al final)

```powershell
kubectl delete -f argocd/application.yml
minikube stop        # o: minikube delete
```

---

## Problemas frecuentes

| Síntoma | Solución |
|---|---|
| `minikube start` falla con `dockerDesktopLinuxEngine` | Docker Desktop no está abierto. Ábrelo, espera a que diga *Engine running* y repite. |
| `grep` no se reconoce | En PowerShell usa `Select-String`. |
| `Unexpected args: [\]` o `-f no se reconoce` | Copiaste un comando de bash partido con `\`. Escríbelo en una sola línea. |
| HPA muestra `<unknown>/50%` | Metrics Server aún no tiene datos: espera 1–2 min. Revisa `kubectl top pods -n webapp`. |
| App en `OutOfSync` con `repository not found` | La URL del repositorio está mal o el repositorio no es público. |
| `ComparisonError` en el path | El `path` debe ser `k8s` (sin `/` inicial) y la rama `main`. |
| No escala | Comprueba que el generador de carga esté corriendo y que el Deployment tenga `requests.cpu`. |
| No abre la URL del NodePort | Usa `minikube service webapp-service -n webapp --url` y deja la terminal abierta. |
