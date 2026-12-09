# Monitoring + Service Mesh Observability sur Kubernetes
## Prometheus + Grafana (kube-prometheus-stack) + Istio + Kiali
### Minikube · Docker Desktop · Amazon EKS

Objectifs de ce TP :

1. Installer une stack de monitoring **prête à l’emploi** avec le chart Helm **kube-prometheus-stack** (Prometheus Operator, Prometheus, Grafana, Alertmanager, kube-state-metrics, node-exporter, règles et dashboards).
2. Ajouter une couche d’observabilité **Service Mesh** avec **Istio + Kiali** (installés eux aussi via Helm).
3. Déployer un **exemple microservices** (Bookinfo) pour observer :
   - les métriques du cluster ;
   - les métriques des workloads ;
   - les métriques de trafic inter-services (mesh) ;
   - la visualisation dans **Grafana** et **Kiali**.
4. Réaliser le même TP en local (**Minikube** / **Docker Desktop**) **ou** sur un cluster managé **Amazon EKS**.

> Ce TP sert aussi de support d’observation pour les stratégies de déploiement (Recreate, RollingUpdate, Canary, Blue/Green, Shadow), en s’appuyant sur les métriques et la topologie réseau (voir la section 13, bonus Canary).

**Principe du TP :** tous les composants sont installés avec **Helm** (`helm upgrade --install`). Aucun fichier YAML n’est à écrire. Seuls deux éléments sont appliqués avec `kubectl apply`, directement depuis le dépôt officiel Istio, parce qu’il n’existe pas de chart Helm officiel pour eux :
- l’application de démonstration **Bookinfo** (et ses règles de routage) ;
- le `PodMonitor`/`ServiceMonitor` officiel Istio qui permet à Prometheus de collecter les métriques du mesh.

---

## 0) Versions et variables

| Composant | Version utilisée | Remarque |
|---|---|---|
| Istio (charts `base`, `istiod`, `gateway`) | **1.32.1** | Supporte Kubernetes 1.33 à 1.37 |
| Kiali (chart `kiali-server`) | dernière version (≥ **2.34**) | Kiali ≥ 2.34 requis pour Istio 1.32 |
| kube-prometheus-stack | dernière version | |
| Helm | 3.14+ ou 4.x | |

> ⚠️ **Changement important depuis Istio 1.31** : les charts Helm ne sont plus publiés sur `istio-release.storage.googleapis.com`. Le nouveau dépôt est `https://blob.istio.io/istio-release/charts` (utilisé ci-dessous).

Définir les variables une fois pour toute la session (dans **chaque** nouveau terminal) :

```bash
export ISTIO_VERSION=1.32.1
export ISTIO_BRANCH=release-1.32
```

**Note :** exécutez les commandes via **Git Bash** (Windows) ou un terminal Bash classique (Linux / macOS / AWS CloudShell).

---

## 1) Prérequis et préparation du cluster

Outils communs :
- `kubectl`
- `helm` (requis)
- `curl`

Choisir **une** des trois plateformes.

### 1.A Minikube

Istio + la stack de monitoring demandent des ressources : prévoir au moins **4 CPU / 8 Go de RAM**.

```bash
minikube start --cpus=4 --memory=8192
kubectl get nodes
```

### 1.B Docker Desktop

- Settings → **Kubernetes** → *Enable Kubernetes*
- Settings → **Resources** : au moins **4 CPU / 8 Go de RAM**

```bash
kubectl config use-context docker-desktop
kubectl get nodes
```

### 1.C Amazon EKS

Outils supplémentaires :
- **AWS CLI v2** configurée (`aws configure` ou `aws sso login`)
- **eksctl**

Vérifier l’identité AWS :

```bash
aws sts get-caller-identity
```

Variables du cluster (adapter la région si besoin) :

```bash
export CLUSTER_NAME=tp-observability
export AWS_REGION=eu-west-3
```

Créer le cluster (≈ 15–20 min) : 3 nœuds `t3.large` dans un node group managé.

```bash
eksctl create cluster \
  --name $CLUSTER_NAME \
  --region $AWS_REGION \
  --nodegroup-name workers \
  --node-type t3.large \
  --nodes 3
```

`eksctl` configure automatiquement le kubeconfig. Sinon :

```bash
aws eks update-kubeconfig --name $CLUSTER_NAME --region $AWS_REGION
```

Vérifier :

```bash
kubectl get nodes
kubectl version
```

> ✅ Vérifiez que la version Kubernetes du serveur est comprise entre **1.33 et 1.37** (plage supportée par Istio 1.32). Sinon, ajoutez `--version <x.yy>` à `eksctl create cluster`.

> 💰 **EKS est payant** (plan de contrôle + instances EC2 + Load Balancer). Pensez à la section **15) Nettoyage** à la fin du TP.

---

## 2) Installer Prometheus + Grafana avec kube-prometheus-stack

### 2.1 Ajouter le repo Helm

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts --force-update
helm repo update
```

### 2.2 Installer le chart

Les deux options `...SelectorNilUsesHelmValues=false` sont activées **dès l’installation** : elles permettent à Prometheus de prendre en compte **tous** les `ServiceMonitor` / `PodMonitor` du cluster, y compris ceux d’Istio (sinon il ne lit que ceux portant le label de la release Helm).

**Minikube / Docker Desktop :**

```bash
helm upgrade --install kube-prom-stack prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace \
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false \
  --set prometheus.prometheusSpec.podMonitorSelectorNilUsesHelmValues=false \
  --wait
```

**EKS :** sur EKS, le plan de contrôle (etcd, scheduler, controller-manager) est géré par AWS et n’est pas accessible au scraping, et kube-proxy n’expose ses métriques que sur `127.0.0.1`. On désactive donc ces cibles pour éviter des targets `DOWN` inutiles :

```bash
helm upgrade --install kube-prom-stack prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace \
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false \
  --set prometheus.prometheusSpec.podMonitorSelectorNilUsesHelmValues=false \
  --set kubeEtcd.enabled=false \
  --set kubeScheduler.enabled=false \
  --set kubeControllerManager.enabled=false \
  --set kubeProxy.enabled=false \
  --wait
```

Vérifier :

```bash
kubectl get pods -n monitoring
```

Ce chart installe notamment :

* Prometheus Operator
* Prometheus
* Grafana
* Alertmanager
* node-exporter (DaemonSet, un pod par nœud)
* kube-state-metrics
* règles d’alerting et dashboards Kubernetes

---

## 3) Accéder à Grafana et Prometheus

Les accès se font par **port-forward**, ce qui fonctionne de la même manière sur les trois plateformes (y compris EKS). Gardez chaque terminal de port-forward **ouvert**.

### 3.1 Grafana

Récupérer le mot de passe admin (et le garder dans une variable, il servira pour Kiali) :

```bash
export GRAFANA_PASSWORD=$(kubectl get secret -n monitoring kube-prom-stack-grafana -o jsonpath="{.data.admin-password}" | base64 -d)
echo $GRAFANA_PASSWORD
```

Port-forward (dans un terminal dédié) :

```bash
kubectl port-forward -n monitoring svc/kube-prom-stack-grafana 3000:80
```

Accès : http://localhost:3000

* user : `admin`
* password : valeur de `$GRAFANA_PASSWORD`

### 3.2 Prometheus

```bash
kubectl port-forward -n monitoring svc/kube-prom-stack-kube-prome-prometheus 9090:9090
```

Accès : http://localhost:9090

---

## 4) Vérifier le monitoring du cluster

Dans Prometheus :

* **Status → Target health** (ou *Targets*)
* Vérifier que les cibles suivantes sont **UP** :
  * node-exporter
  * kube-state-metrics
  * apiserver
  * kubelet / cAdvisor
  * coredns

| Plateforme | Cibles pouvant être `DOWN` (normal) |
|---|---|
| Minikube / Docker Desktop | etcd, kube-scheduler, kube-controller-manager, kube-proxy (ils n’écoutent que sur `127.0.0.1`) |
| EKS | aucune : ces cibles ont été désactivées à l’installation |

Dans Grafana :

* **Dashboards** → dossier *Kubernetes / Compute Resources* : explorer les dashboards Cluster, Namespace, Node, Pod.

---

## 5) Installer Istio avec Helm

### 5.1 Ajouter le repo Istio (nouvelle URL)

```bash
helm repo add istio https://blob.istio.io/istio-release/charts --force-update
helm repo update
```

> `--force-update` remplace l’ancienne URL si le repo `istio` était déjà déclaré.

### 5.2 Installer la base (CRDs) et le control plane (istiod)

```bash
helm upgrade --install istio-base istio/base \
  -n istio-system --create-namespace \
  --version $ISTIO_VERSION \
  --set defaultRevision=default \
  --wait
```

```bash
helm upgrade --install istiod istio/istiod \
  -n istio-system \
  --version $ISTIO_VERSION \
  --wait
```

### 5.3 Installer l’Ingress Gateway

La release est volontairement nommée **`istio-ingressgateway`** : le chart en déduit le label `istio=ingressgateway`, qui est le sélecteur attendu par la Gateway officielle de Bookinfo (section 9). Avec un autre nom (ex. `istio-ingress`), la Gateway Bookinfo ne trouverait aucun pod et renverrait des erreurs 404.

**Minikube / Docker Desktop :**

```bash
helm upgrade --install istio-ingressgateway istio/gateway \
  -n istio-ingress --create-namespace \
  --version $ISTIO_VERSION
```

**EKS :** on demande à AWS un **Network Load Balancer** (NLB) au lieu d’un Classic Load Balancer :

```bash
helm upgrade --install istio-ingressgateway istio/gateway \
  -n istio-ingress --create-namespace \
  --version $ISTIO_VERSION \
  --set 'service.annotations.service\.beta\.kubernetes\.io/aws-load-balancer-type=nlb'
```

> On n’utilise pas `--wait` ici : sur Minikube, le Service `LoadBalancer` reste en `<pending>` (pas de load balancer), ce qui bloquerait Helm.

Vérification :

```bash
kubectl rollout status deployment/istio-ingressgateway -n istio-ingress
kubectl get pods -n istio-system
kubectl get pods,svc -n istio-ingress
kubectl get pods -n istio-ingress --show-labels   # doit contenir istio=ingressgateway
```

---

## 6) Activer la collecte des métriques Istio par Prometheus

Le dépôt Istio fournit un `PodMonitor` (métriques des sidecars Envoy) et un `ServiceMonitor` (métriques d’istiod), prévus pour le Prometheus Operator :

```bash
kubectl apply -f https://raw.githubusercontent.com/istio/istio/${ISTIO_BRANCH}/samples/addons/extras/prometheus-operator.yaml
```

Vérifier :

```bash
kubectl get podmonitor,servicemonitor -n istio-system
```

Dans Prometheus → **Target health**, de nouvelles cibles doivent apparaître :
* `podMonitor/istio-system/envoy-stats-monitor` (sidecars et gateway)
* `serviceMonitor/istio-system/istio-component-monitor` (istiod)

> Si elles n’apparaissent pas, vérifiez que les deux options `...SelectorNilUsesHelmValues=false` de la section 2.2 ont bien été appliquées : `helm get values kube-prom-stack -n monitoring`.

---

## 7) Installer Kiali avec Helm

### 7.1 Ajouter le repo Kiali

```bash
helm repo add kiali https://kiali.org/helm-charts --force-update
helm repo update
helm search repo kiali/kiali-server   # APP VERSION doit être >= 2.34 pour Istio 1.32
```

### 7.2 Installer Kiali (Prometheus + lien Grafana)

Configuration orientée TP :
- authentification **anonyme** (accès sans login, uniquement via port-forward) ;
- Prometheus du namespace `monitoring` ;
- Grafana de kube-prometheus-stack (liens depuis Kiali vers les dashboards Istio) ;
- tracing désactivé (pas de Jaeger/Tempo dans ce TP).

> Kiali 2.x utilise `internal_url` / `external_url` (les anciens paramètres `in_cluster_url` / `url` ne sont plus valides).

```bash
helm upgrade --install kiali-server kiali/kiali-server \
  -n istio-system \
  --set auth.strategy=anonymous \
  --set external_services.prometheus.url=http://kube-prom-stack-kube-prome-prometheus.monitoring:9090 \
  --set external_services.tracing.enabled=false \
  --set external_services.grafana.enabled=true \
  --set external_services.grafana.internal_url=http://kube-prom-stack-grafana.monitoring \
  --set external_services.grafana.external_url=http://localhost:3000 \
  --set external_services.grafana.auth.type=basic \
  --set external_services.grafana.auth.username=admin \
  --set external_services.grafana.auth.password="$GRAFANA_PASSWORD" \
  --wait
```

> Si `$GRAFANA_PASSWORD` est vide (nouveau terminal), relancez d’abord la commande `export GRAFANA_PASSWORD=...` de la section 3.1.

### 7.3 Accéder à Kiali

```bash
kubectl port-forward -n istio-system svc/kiali 20001:20001
```

Accès : http://localhost:20001

---

## 8) Déployer un exemple microservices : Bookinfo

On utilise **Bookinfo** (exemple officiel Istio), idéal pour :

* visualiser un **graph de trafic** (productpage → details, reviews → ratings) ;
* observer **latences et erreurs** par dépendance ;
* comparer plusieurs **versions** d’un même service (`reviews` v1, v2, v3) ;
* alimenter **Prometheus / Grafana** via les sidecars Envoy.

> Bookinfo n’a pas de chart Helm officiel : on applique directement le manifeste officiel Istio (aucun YAML à écrire).

### 8.1 Créer le namespace applicatif et activer l’injection du sidecar

```bash
kubectl create namespace microservices
kubectl label namespace microservices istio-injection=enabled
```

### 8.2 Déployer Bookinfo

```bash
kubectl apply -n microservices -f https://raw.githubusercontent.com/istio/istio/${ISTIO_BRANCH}/samples/bookinfo/platform/kube/bookinfo.yaml
```

Attendre que tout soit prêt :

```bash
kubectl wait --for=condition=Ready pod --all -n microservices --timeout=300s
kubectl get pods -n microservices
kubectl get svc -n microservices
```

> Chaque pod doit afficher **`2/2`** dans la colonne READY (conteneur applicatif + sidecar `istio-proxy`). Si vous voyez `1/1`, voir la section 14.

---

## 9) Exposer Bookinfo via la Gateway Istio

### 9.1 Créer la Gateway et la VirtualService (manifeste officiel)

```bash
kubectl apply -n microservices -f https://raw.githubusercontent.com/istio/istio/${ISTIO_BRANCH}/samples/bookinfo/networking/bookinfo-gateway.yaml
kubectl get gateway,virtualservice -n microservices
```

### 9.2 Définir l’URL d’accès (`GATEWAY_URL`) selon la plateforme

**Méthode universelle (Minikube, Docker Desktop, EKS) : port-forward**, dans un terminal dédié :

```bash
kubectl port-forward -n istio-ingress svc/istio-ingressgateway 8080:80
```

```bash
export GATEWAY_URL=http://localhost:8080
```

**Alternative Docker Desktop :** les Services `LoadBalancer` sont publiés directement sur `localhost` :

```bash
export GATEWAY_URL=http://localhost
```

**Alternative Minikube :** lancer `minikube tunnel` dans un terminal dédié (peut demander le mot de passe administrateur), puis :

```bash
export GATEWAY_URL=http://$(kubectl get svc istio-ingressgateway -n istio-ingress -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
```

**EKS : via le Network Load Balancer AWS** (accès public, sans port-forward) :

```bash
export GATEWAY_URL=http://$(kubectl get svc istio-ingressgateway -n istio-ingress -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo $GATEWAY_URL
```

> Sur EKS, le provisionnement du NLB et la propagation DNS prennent 2 à 5 minutes. Si l’URL est vide ou ne répond pas, patientez puis relancez la commande.

### 9.3 Tester

```bash
curl -s -o /dev/null -w "%{http_code}\n" $GATEWAY_URL/productpage   # doit afficher 200
```

Puis ouvrir dans un navigateur : `$GATEWAY_URL/productpage`

---

## 10) Générer du trafic

Rafale de 200 requêtes :

```bash
for i in {1..200}; do
  curl -s -o /dev/null $GATEWAY_URL/productpage
done
```

Trafic **continu** (recommandé pour Kiali, dont le graph affiche par défaut la dernière minute) — dans un terminal dédié, arrêt avec `Ctrl+C` :

```bash
while true; do
  curl -s -o /dev/null $GATEWAY_URL/productpage
  sleep 0.5
done
```

---

## 11) Observer dans Kiali et Grafana

### 11.1 Kiali

* Ouvrir Kiali (http://localhost:20001)
* **Traffic Graph** → sélectionner le namespace **microservices**
* Type de graph : **Versioned app graph** (pour voir `reviews` v1/v2/v3)
* *Display* : activer **Traffic Animation**, **Response Time**, **Security**
* Observer :
  * le **graph** des dépendances ;
  * le trafic par lien (req/s) ;
  * le taux d’erreur ;
  * les latences ;
  * le cadenas mTLS entre services.
* Onglets **Applications / Workloads / Services** → onglets *Inbound / Outbound Metrics*.

### 11.2 Grafana : dashboards Kubernetes

* **Dashboards** → *Kubernetes / Compute Resources / Namespace (Pods)* → namespace `microservices`.

### 11.3 Grafana : importer les dashboards Istio

kube-prometheus-stack ne contient pas les dashboards Istio. On les importe depuis grafana.com (sans YAML) :

* **Dashboards → New → Import**
* Saisir l’ID, cliquer **Load**, choisir la datasource **Prometheus**, puis **Import**

| Dashboard | ID grafana.com |
|---|---|
| Istio Mesh Dashboard | `7639` |
| Istio Service Dashboard | `7636` |
| Istio Workload Dashboard | `7630` |
| Istio Control Plane Dashboard | `7645` |
| Istio Performance Dashboard | `11829` |

> Une fois ces dashboards importés, les liens **« View in Grafana »** apparaissent dans les pages métriques de Kiali.
>
> ⚠️ Grafana n’a pas de stockage persistant dans cette configuration : si le pod Grafana redémarre, il faut réimporter les dashboards.

---

## 12) Requêtes PromQL utiles (mesh)

Dans Prometheus (http://localhost:9090) → **Query**.
On filtre sur `reporter="destination"` pour ne pas compter deux fois chaque requête (vue côté client **et** côté serveur).

Trafic (req/s) par service destination :

```promql
sum(rate(istio_requests_total{reporter="destination", destination_service_namespace="microservices"}[5m]))
by (destination_service_name)
```

Erreurs 5xx (req/s) :

```promql
sum(rate(istio_requests_total{reporter="destination", destination_service_namespace="microservices", response_code=~"5.."}[5m]))
by (destination_service_name)
```

Taux d’erreur (%) :

```promql
100 *
sum(rate(istio_requests_total{reporter="destination", destination_service_namespace="microservices", response_code=~"5.."}[5m])) by (destination_service_name)
/
sum(rate(istio_requests_total{reporter="destination", destination_service_namespace="microservices"}[5m])) by (destination_service_name)
```

Latence P95 (ms) par service :

```promql
histogram_quantile(0.95,
  sum(rate(istio_request_duration_milliseconds_bucket{reporter="destination", destination_service_namespace="microservices"}[5m]))
  by (le, destination_service_name)
)
```

Répartition du trafic **par version** de `reviews` (utile pour Canary / Blue-Green) :

```promql
sum(rate(istio_requests_total{reporter="destination", destination_service_namespace="microservices", destination_service_name="reviews"}[1m]))
by (destination_version)
```

---

## 13) Bonus : observer un déploiement Canary

Bookinfo déploie trois versions de `reviews` (v1 : pas d’étoiles, v2 : étoiles noires, v3 : étoiles rouges). Par défaut, le trafic est réparti entre les trois. On utilise les règles de routage **officielles** d’Istio pour simuler un Canary. Laissez tourner le trafic continu (section 10) et observez à chaque étape :
- Kiali → *Versioned app graph* (pourcentages sur les liens vers `reviews`) ;
- Prometheus → requête « par version » de la section 12.

Déclarer les sous-ensembles (v1, v2, v3) :

```bash
kubectl apply -n microservices -f https://raw.githubusercontent.com/istio/istio/${ISTIO_BRANCH}/samples/bookinfo/networking/destination-rule-all.yaml
```

Étape 1 : 100 % du trafic vers v1 (version « stable ») :

```bash
kubectl apply -n microservices -f https://raw.githubusercontent.com/istio/istio/${ISTIO_BRANCH}/samples/bookinfo/networking/virtual-service-all-v1.yaml
```

Étape 2 : Canary 50 % v1 / 50 % v3 :

```bash
kubectl apply -n microservices -f https://raw.githubusercontent.com/istio/istio/${ISTIO_BRANCH}/samples/bookinfo/networking/virtual-service-reviews-50-v3.yaml
```

Étape 3 : bascule complète vers v3 :

```bash
kubectl apply -n microservices -f https://raw.githubusercontent.com/istio/istio/${ISTIO_BRANCH}/samples/bookinfo/networking/virtual-service-reviews-v3.yaml
```

Revenir au routage par défaut :

```bash
kubectl delete -n microservices -f https://raw.githubusercontent.com/istio/istio/${ISTIO_BRANCH}/samples/bookinfo/networking/virtual-service-all-v1.yaml
kubectl delete -n microservices -f https://raw.githubusercontent.com/istio/istio/${ISTIO_BRANCH}/samples/bookinfo/networking/destination-rule-all.yaml
```

> Questions d’observation : combien de temps faut-il pour que la répartition change dans Prometheus ? Dans Kiali ? Les latences P95 de v1 et v3 sont-elles différentes ? Pourquoi `ratings` ne reçoit-il pas de trafic de `reviews` v1 ?

---

## 14) Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| `helm repo add istio` / `helm install` échoue (404, timeout) | Ancienne URL `storage.googleapis.com` | `helm repo add istio https://blob.istio.io/istio-release/charts --force-update` |
| Pods Bookinfo en `1/1` au lieu de `2/2` | Label d’injection posé après le déploiement | `kubectl rollout restart deployment -n microservices` |
| `curl $GATEWAY_URL/productpage` renvoie 404 | La gateway n’a pas le label `istio=ingressgateway` | Vérifier `kubectl get pods -n istio-ingress --show-labels` ; la release doit s’appeler `istio-ingressgateway` |
| Aucune métrique `istio_requests_total` | PodMonitor non appliqué ou ignoré par Prometheus | Refaire la section 6 et vérifier `helm get values kube-prom-stack -n monitoring` |
| Kiali : graph vide | Pas de trafic récent | Lancer le trafic continu, élargir la fenêtre de temps (ex. *Last 5m*) |
| Kiali : erreur Prometheus | Mauvaise URL Prometheus | `kubectl get svc -n monitoring` et corriger `external_services.prometheus.url` |
| Kiali : pas de lien Grafana | Dashboards Istio non importés ou mot de passe vide | Section 11.3, puis relancer la commande 7.2 avec `$GRAFANA_PASSWORD` renseigné |
| Minikube : `EXTERNAL-IP` en `<pending>` | Pas de load balancer sous Minikube | Utiliser le port-forward ou `minikube tunnel` |
| EKS : `EXTERNAL-IP` en `<pending>` | NLB en cours de création, ou sous-réseaux non tagués | `kubectl describe svc istio-ingressgateway -n istio-ingress` (les clusters créés avec eksctl sont correctement tagués) |
| EKS : timeout du webhook d’injection (`istiod ... 15017`) | Security group des nœuds trop restrictif (cluster non créé avec eksctl) | Autoriser le port **15017** du plan de contrôle vers les nœuds |
| Pods en `Pending` (local) | Pas assez de CPU / RAM | Augmenter les ressources Minikube / Docker Desktop (4 CPU / 8 Go minimum) |

---

## 15) Nettoyage

### 15.1 Minikube

```bash
minikube delete
```

### 15.2 Docker Desktop

```bash
kubectl delete namespace microservices
helm uninstall kiali-server -n istio-system
helm uninstall istio-ingressgateway -n istio-ingress
helm uninstall istiod -n istio-system
helm uninstall istio-base -n istio-system
helm uninstall kube-prom-stack -n monitoring
kubectl delete namespace istio-ingress istio-system monitoring
```

> Les CRDs du Prometheus Operator restent installées après `helm uninstall` (comportement normal de Helm). Pour repartir de zéro : *Settings → Kubernetes → Reset Kubernetes Cluster*.

### 15.3 EKS (important : arrêter la facturation)

Supprimer d’abord la gateway pour que le **Network Load Balancer AWS** soit supprimé proprement, puis le cluster :

```bash
helm uninstall istio-ingressgateway -n istio-ingress
kubectl get svc -A | grep LoadBalancer   # ne doit plus rien afficher
eksctl delete cluster --name $CLUSTER_NAME --region $AWS_REGION
```

> Vérifier ensuite dans la console AWS (EC2 → **Load Balancers** et **Instances**) qu’il ne reste aucune ressource du TP.