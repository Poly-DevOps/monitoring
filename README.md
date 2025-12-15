# Monitoring + Service Mesh Observability sur Kubernetes
## Prometheus + Grafana (kube-prometheus-stack) + Istio + Kiali

Objectifs de ce TP :
1. Installer une stack de monitoring **prête à l’emploi** avec le chart Helm  
   **kube-prometheus-stack** (Prometheus, Grafana, Alertmanager, kube-state-metrics, node-exporter, etc.).
2. Ajouter une couche d’observabilité **Service Mesh** avec **Istio + Kiali**.
3. Déployer un **exemple microservices** pour tester :
   - métriques cluster
   - métriques des workloads
   - métriques de trafic inter-services (mesh)
   - visualisation dans **Grafana** et **Kiali**

> Ce TP sert aussi de support d’observation pour les stratégies de déploiement (Recreate, RollingUpdate, Canary, Blue/Green, Shadow), en s’appuyant sur les métriques et la topologie réseau.

---

## Prérequis

- Un cluster Kubernetes opérationnel :
  - **Minikube** ou
  - **Kubernetes sur Docker Desktop**
- `kubectl`
- **Helm déjà installé** (requis)

**Note :** Exécutez les commandes Bash via `Git Bash` (Windows) ou un terminal Bash classique.

---

## 1) Installer Prometheus + Grafana avec kube-prometheus-stack

### 1.1 Créer le namespace

```bash
kubectl create namespace monitoring
````

### 1.2 Ajouter le repo Helm

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

### 1.3 Installer le chart

```bash
helm install kube-prom-stack prometheus-community/kube-prometheus-stack -n monitoring
```

Ce chart installe notamment :

* Prometheus Operator
* Prometheus
* Grafana
* Alertmanager
* node-exporter
* kube-state-metrics
* règles d’alerting et dashboards Kubernetes

---

## 2) Accéder à Grafana et Prometheus

### 2.1 Grafana

Port-forward :

```bash
kubectl port-forward -n monitoring svc/kube-prom-stack-grafana 3000:80
```

Récupérer le mot de passe admin :

```bash
kubectl get secret -n monitoring kube-prom-stack-grafana -o jsonpath="{.data.admin-password}" | base64 -d; echo
```

Accès :

```bash
http://localhost:3000
```

Identifiant :

* user : `admin`
* password : récupéré via la commande ci-dessus

---

### 2.2 Prometheus

```bash
kubectl port-forward -n monitoring svc/kube-prom-stack-kube-prome-prometheus 9090:9090
```

Accès :

```bash
http://localhost:9090
```

---

## 3) Vérifier le monitoring du cluster

Dans Prometheus :

* **Status → Targets**
* Vérifier que les cibles liées à :

  * node-exporter
  * kube-state-metrics
  * apiserver, scheduler, etc.
    sont bien **UP**.

Dans Grafana :

* Explorer les dashboards Kubernetes déjà disponibles via la stack.

---

## 4) Installer Istio avec Helm

### 4.1 Ajouter le repo Istio

```bash
helm repo add istio https://istio-release.storage.googleapis.com/charts
helm repo update
```

### 4.2 Créer le namespace Istio

```bash
kubectl create namespace istio-system
```

### 4.3 Installer Istio (base + control plane + ingress gateway)

```bash
helm install istio-base istio/base -n istio-system
```

```bash
helm install istiod istio/istiod -n istio-system --wait
```

```bash
helm install istio-ingress istio/gateway -n istio-system --wait
```

Vérification :

```bash
kubectl get pods -n istio-system
kubectl get svc -n istio-system
```

### 4.4 Activer la collecte des métriques Istio par Prometheus

```bash
helm upgrade kube-prom-stack prometheus-community/kube-prometheus-stack -n monitoring --reuse-values --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false --set prometheus.prometheusSpec.podMonitorSelectorNilUsesHelmValues=false
```

```bash
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.22/samples/addons/extras/prometheus-operator.yaml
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
helm upgrade kiali-server kiali/kiali-server -n istio-system --set auth.strategy=anonymous --set external_services.prometheus.url=http://kube-prom-stack-kube-prome-prometheus.monitoring:9090 --set external_services.grafana.enabled=true --set external_services.grafana.in_cluster_url=http://kube-prom-stack-grafana.monitoring --set external_services.grafana.url=http://localhost:3000
```

### 5.4 Accéder à Kiali

```bash
kubectl port-forward -n istio-system svc/kiali 20001:20001
```

Accès :

```bash
http://localhost:20001
```

---

## 6) Déployer un exemple microservices pour tester l’observabilité

On utilise **Bookinfo** (exemple officiel Istio), parfait pour :

* visualiser un **graph de trafic**
* observer **latences et erreurs** par dépendance
* alimenter **Prometheus/Grafana** via Envoy

### 6.1 Créer le namespace applicatif et activer l’injection

```bash
kubectl create namespace microservices
kubectl label namespace microservices istio-injection=enabled
```

### 6.2 Déployer Bookinfo

> Si besoin, remplacez `release-1.22` par une version compatible avec votre environnement.

```bash
kubectl apply -n microservices -f https://raw.githubusercontent.com/istio/istio/release-1.22/samples/bookinfo/platform/kube/bookinfo.yaml
```

Vérifier :

```bash
kubectl get pods -n microservices
kubectl get svc -n microservices
```

---

## 7) Exposer Bookinfo via Gateway Istio

```bash
kubectl apply -n microservices -f https://raw.githubusercontent.com/istio/istio/release-1.22/samples/bookinfo/networking/bookinfo-gateway.yaml
```

### 7.1 Accès via Minikube

```bash
minikube service -n istio-system istio-ingressgateway --url
```

Puis ouvrir :

```bash
<URL>/productpage
```

### 7.2 Accès générique via port-forward

D’abord repérer le service :

```bash
kubectl get svc -n istio-system
```

Puis (si le service s’appelle bien `istio-ingress`) :

```bash
kubectl port-forward -n istio-system svc/istio-ingress 8080:80
```

Ouvrir :

```bash
http://localhost:8080/productpage
```

---

## 8) Générer du trafic

```bash
for i in {1..200}; do
  curl -s http://localhost:8080/productpage > /dev/null
done
```

(Si vous utilisez l’URL Minikube, remplacez `http://localhost:8080` par votre `<URL>`.)

---

## 9) Observer dans Kiali et Grafana

### 9.1 Kiali

* Ouvrir Kiali
* Sélectionner le namespace **microservices**
* Observer :

  * **Graph** des dépendances
  * trafic par lien
  * taux d’erreur
  * latences

### 9.2 Grafana

* Ouvrir Grafana
* Chercher des dashboards liés à :

  * Kubernetes / Nodes / Pods
  * Istio (si présents dans votre bundle)

---

## 10) Requêtes PromQL utiles (mesh)

Dans Prometheus :

Trafic par service destination :

```promql
sum(rate(istio_requests_total{destination_service_namespace="microservices"}[5m]))
by (destination_service_name)
```

Erreurs :

```promql
sum(rate(istio_requests_total{destination_service_namespace="microservices", response_code=~"5.."}[5m]))
by (destination_service_name)
```

