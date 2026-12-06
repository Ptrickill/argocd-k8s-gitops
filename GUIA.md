# Guía paso a paso: Argo CD + Kubernetes (GitOps)

Ejecuta los comandos en orden. Donde veas **📸 CAPTURA N**, toma una captura de pantalla y
guárdala como `capturas/NN-nombre.png`; cada una corresponde a un espacio en `INFORME_plantilla.md`.

> Los comandos están para bash (Linux/macOS/Git Bash). Cuando PowerShell (Windows) cambia, se indica.

---

## 0. Requisitos

Instala: **Docker Desktop**, **kubectl**, **minikube** y **git**.

```bash
docker --version
kubectl version --client
minikube version
git --version
```

📸 **CAPTURA 1** – Versiones de las herramientas instaladas.
![alt text](image.png)

---

## 1. Crear el repositorio público en GitHub

```bash
cd argocd-k8s-gitops
# Edita argocd/application.yml y README.md: reemplaza <TU_USUARIO> y <Tu nombre>
git init
git add .
git commit -m "Manifiestos Deployment, Service, HPA y Application de Argo CD"
git branch -M main
git remote add origin https://github.com/Ptrickill/argocd-k8s-gitops.git
git push -u origin main
```

📸 **CAPTURA 2** – El repositorio en GitHub mostrando que es **Public** y la carpeta `k8s/` con los 3 YAML.

---

## 2. Crear el clúster y activar Metrics Server

```bash
minikube start --cpus=2 --memory=4096
minikube addons enable metrics-server
kubectl get nodes
kubectl get pods -n kube-system | grep metrics-server
```

Espera ~1 minuto y verifica que las métricas funcionan:

```bash
kubectl top nodes
```

📸 **CAPTURA 3** – `kubectl get nodes` (Ready) y `kubectl top nodes` mostrando CPU/memoria.

<details><summary>Alternativa con kind</summary>

```bash
cat > kind.yml <<'K'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30080
        hostPort: 30080
K
kind create cluster --config kind.yml
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl patch deployment metrics-server -n kube-system --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```
Con kind la app queda en `http://localhost:30080`.
</details>

---

## 3. Instalar Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl wait --for=condition=available deployment --all -n argocd --timeout=300s
kubectl get pods -n argocd
```

📸 **CAPTURA 4** – Pods de Argo CD en estado `Running`.

---

## 4. Entrar a la interfaz web de Argo CD

En una terminal aparte (déjala abierta):

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Obtén la contraseña del usuario `admin`:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

PowerShell:

```powershell
$p = kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}"
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($p))
```

Abre **https://localhost:8080** (acepta el aviso del certificado), usuario `admin` y esa contraseña.

📸 **CAPTURA 5** – Pantalla inicial de Argo CD tras iniciar sesión (sin aplicaciones).

---

## 5. Crear la aplicación en Argo CD

Opción A (recomendada, declarativa):

```bash
kubectl apply -f argocd/application.yml
```

Opción B (desde la UI): **+ NEW APP** → Application Name `webapp`, Project `default`,
Sync Policy **Automatic** con **Prune Resources** y **Self Heal** marcados, *Auto-Create Namespace* →
Repository URL la de tu repo, Revision `main`, Path `k8s` → Cluster `https://kubernetes.default.svc`,
Namespace `webapp` → **CREATE**.

📸 **CAPTURA 6** – (Si usas la UI) el formulario con Repository URL, Path `k8s` y Sync Policy Automatic.
Si usas la opción A, captura en su lugar la pestaña **APP DETAILS** de la aplicación, donde se ven repo, path y *Sync Policy: Automated (Prune, Self Heal)*.

Espera a que la aplicación quede **Healthy** y **Synced**.

📸 **CAPTURA 7** – Vista de árbol de la app `webapp`: Synced + Healthy con Deployment, ReplicaSet, 2 Pods, Service y HPA.

---

## 6. Verificar los recursos desde kubectl

```bash
kubectl get deployment,rs,pods,svc,hpa -n webapp -o wide
kubectl describe deployment webapp -n webapp | grep -A6 -E "Replicas|Limits|Requests|Port"
kubectl get pods -n webapp --show-labels
kubectl get endpoints webapp-service -n webapp
```

📸 **CAPTURA 8** – Salida de `kubectl get deployment,rs,pods,svc,hpa`: 2/2 réplicas, Service `NodePort 80:30080`, HPA `2/5`.
📸 **CAPTURA 9** – `describe` con requests/limits y puerto, y los endpoints del Service (las IPs de los 2 Pods).

---

## 7. Verificar que la aplicación es accesible (NodePort)

```bash
minikube service webapp-service -n webapp --url
```

Abre la URL que imprime (p. ej. `http://192.168.49.2:30080`) en el navegador o:

```bash
curl $(minikube service webapp-service -n webapp --url)
```

Debe responder `OK!`.
> En Windows/macOS con driver Docker, `minikube service ...` deja un túnel abierto: no cierres esa terminal mientras pruebas.

📸 **CAPTURA 10** – Navegador o `curl` mostrando la respuesta `OK!` vía el NodePort.

---

## 8. Probar el HPA (escalar con carga)

Terminal 1, observar el HPA:

```bash
kubectl get hpa webapp-hpa -n webapp --watch
```

Terminal 2, generar carga:

```bash
kubectl run load-generator -n webapp --rm -it --image=busybox:1.36 --restart=Never -- \
  /bin/sh -c "while sleep 0.01; do wget -q -O- http://webapp-service; done"
```

En 1–3 minutos el uso de CPU sube por encima del 50 % y las réplicas aumentan (hasta 5).

```bash
kubectl get pods -n webapp
kubectl top pods -n webapp
```

📸 **CAPTURA 11** – `kubectl get hpa --watch` con CPU > 50 % (p. ej. `250%/50%`) y REPLICAS subiendo a 4–5.
📸 **CAPTURA 12** – `kubectl get pods` con más de 2 Pods `Running` (y/o la vista de árbol en Argo CD con los Pods nuevos).

Detén la carga con **Ctrl+C** en la terminal 2. El HPA espera ~5 minutos (ventana de estabilización) y luego baja a 2.

📸 **CAPTURA 13** – `kubectl get hpa` con CPU baja y REPLICAS de vuelta en 2.

```bash
kubectl describe hpa webapp-hpa -n webapp   # sección Events: "New size: 5 ... New size: 2"
```

📸 **CAPTURA 14** – Events del HPA con los escalados hacia arriba y hacia abajo.

---

## 9. Demostrar la sincronización automática (GitOps)

### 9.1 Cambio en Git → Argo CD lo aplica solo

Edita `k8s/deployment.yml` y añade una label al template de los Pods (también en `metadata.labels`):

```yaml
  template:
    metadata:
      labels:
        app: webapp
        tier: frontend
        version: v2        # <- nueva
```

Y, por ejemplo, sube los límites de memoria a `256Mi`. Luego:

```bash
git add k8s/deployment.yml
git commit -m "Version v2: nueva label y límite de memoria"
git push
```

Argo CD consulta el repo cada ~3 minutos (para no esperar, pulsa **REFRESH** en la UI).
No pulses SYNC: debe sincronizar solo.

```bash
kubectl get pods -n webapp --show-labels
```

📸 **CAPTURA 15** – El commit en GitHub.
📸 **CAPTURA 16** – Argo CD con el nuevo commit en *Last Sync* (mismo hash que GitHub) y los Pods recreados con `version=v2`.

### 9.2 Self Heal: Argo CD revierte cambios manuales

```bash
kubectl delete service webapp-service -n webapp
kubectl get svc -n webapp -w      # en segundos vuelve a aparecer
```

📸 **CAPTURA 17** – El Service recreado automáticamente (y/o el historial en Argo CD).

### 9.3 Prune (opcional)

Si eliminas un archivo del repo y haces push, Argo CD borra ese recurso del clúster. Puedes probarlo
y luego restaurarlo con `git revert`.

---

## 10. Limpieza (opcional, al final)

```bash
kubectl delete -f argocd/application.yml
minikube stop        # o: minikube delete
```

---

## Problemas frecuentes

| Síntoma | Solución |
|---|---|
| HPA muestra `<unknown>/50%` | Metrics Server aún no tiene datos: espera 1–2 min. Revisa `kubectl top pods -n webapp`. |
| App en `OutOfSync` con `repository not found` | La URL del repo está mal o el repo no es público. |
| `ComparisonError` en el path | El `path` debe ser `k8s` (sin `/` inicial) y la rama `main`. |
| No escala | Comprueba que el generador de carga esté corriendo y que el Deployment tenga `requests.cpu`. |
| No abre la URL del NodePort | Usa `minikube service webapp-service -n webapp --url` y deja la terminal abierta. |
