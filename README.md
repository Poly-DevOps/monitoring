# Monitoring + Service Mesh Observability sur Kubernetes
## Prometheus + Grafana (kube-prometheus-stack) + Istio + Kiali

Objectifs de ce TP :
1. Installer une stack de monitoring **prête à l'emploi** avec le chart Helm
   **kube-prometheus-stack** (Prometheus, Grafana, Alertmanager, kube-state-metrics, node-exporter, etc.).
2. Ajouter une couche d'observabilité **Service Mesh** avec **Istio + Kiali**.
3. Déployer un **exemple microservices** pour tester :
   - métriques cluster
   - métriques des workloads
   - métriques de trafic inter-services (mesh)
   - visualisation dans **Grafana** et **Kiali**

> Ce TP sert aussi de support d'observation pour les stratégies de déploiement (Recreate, RollingUpdate, Canary, Blue/Green, Shadow), en s'appuyant sur les métriques et la topologie réseau.

---

## Prérequis

- Un cluster Kubernetes opérationnel (1.33 à 1.37 pour Istio 1.32) :
  - **Minikube**
  - **Kubernetes sur Docker Desktop**
  - **Amazon EKS** (`aws` CLI configuré + `eksctl`)
- `kubectl`
- **Helm déjà installé** (requis)

**Note :** Les commandes fonctionnent en **Bash**, **PowerShell** et **CMD**. Quand la syntaxe diffère, les trois variantes sont données.

---

## 0) Préparer le cluster

### Minikube

```bash
minikube start --cpus 4 --memory 8192
```

### Docker Desktop

Activer Kubernetes (Settings → Kubernetes) et allouer au moins 8 Go de RAM à Docker.

### EKS

```bash
eksctl create cluster --name tp-monitoring --region us-east-1 --enable-auto-mode
kubectl get nodes
```

`eksctl` configure automatiquement `kubectl` (création : environ 15-20 min).

Si besoin (autre poste, contexte perdu), mettre à jour le contexte `kubectl` :

```bash
aws eks update-kubeconfig --region us-east-1 --name tp-monitoring
kubectl config current-context
```

---

## 1) Installer Prometheus + Grafana avec kube-prometheus-stack

### 1.1 Ajouter le repo Helm

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

### 1.2 Installer le chart

Minikube / Docker Desktop :

```bash
helm install kube-prom-stack prometheus-community/kube-prometheus-stack -n monitoring --create-namespace --set grafana.adminPassword=admin123 --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false --set prometheus.prometheusSpec.podMonitorSelectorNilUsesHelmValues=false
```

EKS (plan de contrôle géré par AWS, non accessible) :

```bash
helm install kube-prom-stack prometheus-community/kube-prometheus-stack -n monitoring --create-namespace --set grafana.adminPassword=admin123 --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false --set prometheus.prometheusSpec.podMonitorSelectorNilUsesHelmValues=false --set kubeControllerManager.enabled=false --set kubeScheduler.enabled=false --set kubeEtcd.enabled=false --set kubeProxy.enabled=false
```

- `grafana.adminPassword` fixe le mot de passe admin de Grafana (TP uniquement).
- Les options `...NilUsesHelmValues=false` permettent à Prometheus de collecter les métriques Istio (section 4.3).

Ce chart installe notamment :

* Prometheus Operator
* Prometheus
* Grafana
* Alertmanager
* node-exporter
* kube-state-metrics
* règles d'alerting et dashboards Kubernetes

---

## 2) Accéder à Grafana et Prometheus

### 2.1 Grafana

```bash
kubectl port-forward -n monitoring svc/kube-prom-stack-grafana 3000:80
```

Accès : `http://localhost:3000`

Identifiant :

* user : `admin`
* password : `admin123`

---

### 2.2 Prometheus

```bash
kubectl port-forward -n monitoring svc/kube-prom-stack-kube-prome-prometheus 9090:9090
```

Accès : `http://localhost:9090`

---

## 3) Vérifier le monitoring du cluster

Dans Prometheus :

* **Status → Targets**
* Vérifier que les cibles liées à :

  * node-exporter
  * kube-state-metrics
  * apiserver, kubelet, etc.
    sont bien **UP**.

> Sur Minikube / Docker Desktop, les cibles kube-scheduler, kube-controller-manager, etcd ou kube-proxy peuvent être **DOWN** (métriques exposées uniquement en local sur le nœud) : c'est attendu.

Dans Grafana :

* Explorer les dashboards Kubernetes déjà disponibles via la stack.

---

## 4) Installer Istio avec Helm

### 4.1 Ajouter le repo Istio

```bash
helm repo add istio https://blob.istio.io/istio-release/charts
helm repo update
```

### 4.2 Installer Istio (base + control plane + ingress gateway)

```bash
helm install istio-base istio/base -n istio-system --create-namespace --set defaultRevision=default
```

```bash
helm install istiod istio/istiod -n istio-system --wait
```

Ingress gateway, Minikube / Docker Desktop :

```bash
helm install istio-ingressgateway istio/gateway -n istio-system --wait
```

Ingress gateway, EKS Auto Mode (load balancer public) :

```bash
helm install istio-ingressgateway istio/gateway -n istio-system --wait --set "service.annotations.service\.beta\.kubernetes\.io/aws-load-balancer-scheme=internet-facing"
```

> Le nom `istio-ingressgateway` donne le label `istio=ingressgateway`, attendu par la Gateway Bookinfo (section 7).

Vérification :

```bash
kubectl get pods -n istio-system
kubectl get svc -n istio-system
```

### 4.3 Activer la collecte des métriques Istio par Prometheus

Pas de chart Helm pour ces ressources (PodMonitor Envoy + ServiceMonitor istiod) :

```bash
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.32/samples/addons/extras/prometheus-operator.yaml
```

---

## 5) Installer Kiali avec Helm

### 5.1 Ajouter le repo Kiali

```bash
helm repo add kiali https://kiali.org/helm-charts
helm repo update
```

### 5.2 Installer Kiali

Configuration orientation TP (auth anonyme + Prometheus du namespace monitoring) :

```bash
helm install kiali-server kiali/kiali-server -n istio-system --set auth.strategy=anonymous --set external_services.prometheus.url=http://kube-prom-stack-kube-prome-prometheus.monitoring:9090
```

### 5.3 (Option) Activer le lien Grafana dans Kiali

```bash
helm upgrade kiali-server kiali/kiali-server -n istio-system --reuse-values --set external_services.grafana.enabled=true --set external_services.grafana.internal_url=http://kube-prom-stack-grafana.monitoring --set external_services.grafana.external_url=http://localhost:3000 --set external_services.grafana.auth.type=basic --set external_services.grafana.auth.username=admin --set external_services.grafana.auth.password=admin123
```

Les liens apparaissent une fois les dashboards Istio importés dans Grafana (section 9.2).

### 5.4 Accéder à Kiali

```bash
kubectl port-forward -n istio-system svc/kiali 20001:20001
```

Accès : `http://localhost:20001`

---

## 6) Déployer un exemple microservices pour tester l'observabilité

On utilise **Bookinfo** (exemple officiel Istio, sans chart Helm), parfait pour :

* visualiser un **graph de trafic**
* observer **latences et erreurs** par dépendance
* alimenter **Prometheus/Grafana** via Envoy

### 6.1 Créer le namespace applicatif et activer l'injection

```bash
kubectl create namespace microservices
kubectl label namespace microservices istio-injection=enabled
```

### 6.2 Déployer Bookinfo

> Si besoin, remplacez `release-1.32` par la version d'Istio installée.

```bash
kubectl apply -n microservices -f https://raw.githubusercontent.com/istio/istio/release-1.32/samples/bookinfo/platform/kube/bookinfo.yaml
```

Vérifier (chaque pod doit être `2/2`, avec le sidecar Envoy) :

```bash
kubectl get pods -n microservices
kubectl get svc -n microservices
```

---

## 7) Exposer Bookinfo via Gateway Istio

```bash
kubectl apply -n microservices -f https://raw.githubusercontent.com/istio/istio/release-1.32/samples/bookinfo/networking/bookinfo-gateway.yaml
```

La Gateway Bookinfo écoute sur le port 8080, mais le chart `istio/gateway` envoie le trafic vers le port 80 du pod. Passer la Gateway sur le port 80 :

Bash / PowerShell :

```bash
kubectl patch gateway.networking.istio.io bookinfo-gateway -n microservices --type=json -p='[{"op":"replace","path":"/spec/servers/0/port/number","value":80}]'
```

CMD :

```bat
kubectl patch gateway.networking.istio.io bookinfo-gateway -n microservices --type=json -p "[{\"op\":\"replace\",\"path\":\"/spec/servers/0/port/number\",\"value\":80}]"
```

### 7.1 Minikube / Docker Desktop (port-forward)

```bash
kubectl port-forward -n istio-system svc/istio-ingressgateway 8080:80
```

Puis, dans un autre terminal, définir `GATEWAY_URL` :

Bash :

```bash
export GATEWAY_URL=http://localhost:8080
```

PowerShell :

```powershell
$GATEWAY_URL = "http://localhost:8080"
```

CMD :

```bat
set GATEWAY_URL=http://localhost:8080
```

(Sur Docker Desktop, le service LoadBalancer est aussi exposé directement sur `http://localhost`.)

### 7.2 EKS (load balancer AWS)

Récupérer le nom DNS du load balancer :

```bash
kubectl get svc -n istio-system istio-ingressgateway -o jsonpath="{.status.loadBalancer.ingress[0].hostname}"
```

Puis définir `GATEWAY_URL` (remplacer `<HOSTNAME>`) :

Bash :

```bash
export GATEWAY_URL=http://<HOSTNAME>
```

PowerShell :

```powershell
$GATEWAY_URL = "http://<HOSTNAME>"
```

CMD :

```bat
set GATEWAY_URL=http://<HOSTNAME>
```

Le DNS du load balancer peut mettre 2 à 3 minutes à répondre.

Ouvrir dans le navigateur : `<GATEWAY_URL>/productpage`

---

## 8) Générer du trafic

Bash :

```bash
for i in {1..200}; do curl -s $GATEWAY_URL/productpage > /dev/null; done
```

PowerShell :

```powershell
1..200 | ForEach-Object { curl.exe -s "$GATEWAY_URL/productpage" > $null }
```

CMD :

```bat
for /L %i in (1,1,200) do @curl -s %GATEWAY_URL%/productpage > NUL
```

---

## 9) Observer dans Kiali et Grafana

### 9.1 Kiali

* Ouvrir Kiali
* Sélectionner le namespace **microservices**
* Observer :

  * **Graph** des dépendances
  * trafic par lien
  * taux d'erreur
  * latences

### 9.2 Grafana

* Ouvrir Grafana
* Dashboards Kubernetes / Nodes / Pods : déjà présents
* Dashboards Istio : **Dashboards → New → Import**, puis importer par ID (datasource Prometheus) :

  * `7639` Istio Mesh
  * `7636` Istio Service
  * `7630` Istio Workload
  * `7645` Istio Control Plane

---

## 10) Requêtes PromQL utiles (mesh)

Dans Prometheus :

Trafic par service destination :

```promql
sum(rate(istio_requests_total{reporter="destination", destination_service_namespace="microservices"}[5m]))
by (destination_service_name)
```

Erreurs :

```promql
sum(rate(istio_requests_total{reporter="destination", destination_service_namespace="microservices", response_code=~"5.."}[5m]))
by (destination_service_name)
```

---

## 11) Nettoyage

EKS (supprimer d'abord le gateway pour libérer le load balancer AWS) :

```bash
helm uninstall istio-ingressgateway -n istio-system
eksctl delete cluster --name tp-monitoring --region us-east-1
```

Minikube :

```bash
minikube delete
```