# Projet d’examen Kubernetes — Items Manager

Déploiement d’une application fullstack de gestion d’items sur Kubernetes : frontend React servi par NGINX, API FastAPI et base PostgreSQL. Le projet couvre les ressources Kubernetes de base, le stockage persistant, RBAC, le monitoring, Vault, HTTPS et la centralisation des logs.

## Architecture

```text
Navigateur ── HTTPS ──> Ingress NGINX ── /       ──> frontend (React/NGINX)
                                      └─ /api    ──> backend (FastAPI)
backend ──> postgres.db.svc.cluster.local:5432 ──> PostgreSQL + PVC
Prometheus ──> backend /metrics       Grafana ──> dashboard applicatif
Fluent Bit ──> OpenSearch ──> OpenSearch Dashboards
Vault ──> PostgreSQL : credentials temporaires en lecture seule
```

Le cluster utilisé est `kind` avec Kubernetes v1.35.0. Les namespaces applicatifs sont `todolist`, `db`, `monitoring`, `vault`, `cert-manager`, `ingress-nginx` et `logging`.

## Prérequis

- Docker, `kubectl`, `kind` et Helm installés
- Un cluster kind fonctionnel
- Environ 4 Gio de mémoire disponible recommandés pour les composants d’observabilité et de logging

Créer le cluster local utilisé pendant le TP :

```bash
cat >/tmp/kind-config.yaml <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
EOF
kind create cluster --name tp-kubernetes --image kindest/node:v1.35.0 --config /tmp/kind-config.yaml --wait 5m
```

## Déploiement

Depuis la racine du dépôt, construire et charger les images :

```bash
docker build -t exam-kubernetes-backend:latest ./backend
docker build -t exam-kubernetes-frontend:latest --build-arg VITE_API_BASE_URL="" ./frontend
kind load docker-image exam-kubernetes-backend:latest --name tp-kubernetes
kind load docker-image exam-kubernetes-frontend:latest --name tp-kubernetes
```

Créer le Secret backend avec un mot de passe choisi localement. Ne pas mettre le mot de passe en clair dans un fichier versionné :

```bash
kubectl create namespace todolist
read -s -p "Mot de passe PostgreSQL : " DB_PASSWORD
echo
kubectl create secret generic backend-secret -n todolist \
  --from-literal=DB_USER=postgres \
  --from-literal=DB_PASSWORD="$DB_PASSWORD"
unset DB_PASSWORD
kubectl apply -f manifests/phase1-core.yaml
```

Déployer PostgreSQL avec son PVC. Le Secret doit reprendre le même mot de passe que `backend-secret` :

```bash
kubectl create namespace db
DB_PASSWORD="$(kubectl get secret backend-secret -n todolist -o jsonpath='{.data.DB_PASSWORD}' | base64 -d)"
kubectl create secret generic postgres-secret -n db \
  --from-literal=DB_NAME=tpkubernetes \
  --from-literal=DB_USER=postgres \
  --from-literal=DB_PASSWORD="$DB_PASSWORD"
unset DB_PASSWORD
kubectl apply -f manifests/phase1-database.yaml
kubectl get pods,pvc,services -n db
```

Initialiser la table `items` et vérifier l’application :

```bash
BACKEND_POD="$(kubectl get pod -n todolist -l app=backend -o jsonpath='{.items[0].metadata.name}')"
kubectl cp resources/init_db.py "todolist/$BACKEND_POD:/tmp/init_db.py"
kubectl exec -n todolist "$BACKEND_POD" -- python3 /tmp/init_db.py
kubectl auth can-i create pods --as=system:serviceaccount:todolist:todolist-app -n todolist
```

Installer Prometheus/Grafana puis appliquer les ressources de monitoring :

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm upgrade --install prometheus prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
kubectl apply -f manifests/phase2-monitoring.yaml
```

Installer Vault (mode dev pour le TP), cert-manager et NGINX Ingress :

```bash
helm repo add hashicorp https://helm.releases.hashicorp.com
helm upgrade --install vault hashicorp/vault -n vault --create-namespace --set server.dev.enabled=true

helm repo add jetstack https://charts.jetstack.io
helm upgrade --install cert-manager jetstack/cert-manager -n cert-manager --create-namespace --set crds.enabled=true
kubectl apply -f manifests/phase4-ingress.yaml

helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx -n ingress-nginx --create-namespace --set controller.admissionWebhooks.enabled=false --wait --timeout 5m
```

Installer OpenSearch, Dashboards et Fluent Bit :

```bash
helm repo add opensearch https://opensearch-project.github.io/helm-charts/
helm upgrade --install opensearch opensearch/opensearch -n logging --create-namespace -f resources/values-opensearch.yaml
helm upgrade --install opensearch-dashboards opensearch/opensearch-dashboards -n logging -f resources/values-opensearch-dashboards.yaml
helm repo add fluent https://fluent.github.io/helm-charts
helm upgrade --install fluent-bit fluent/fluent-bit -n logging -f resources/values-fluentbit.yaml
kubectl apply -f manifests/phase5-fluentbit-parsers.yaml
```

Les détails de configuration du Database Secrets Engine de Vault et de son rôle PostgreSQL sont décrits dans [le rapport technique](reports/rapport-technique.md). Le mode dev Vault est éphémère et doit rester réservé au TP.

## Accès aux interfaces

Lancer chaque port-forward dans un terminal séparé et le laisser ouvert pendant l’utilisation :

```bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8443:443
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-prometheus 9090:9090
kubectl port-forward -n logging svc/opensearch-dashboards 5601:5601
```

- Application HTTPS : <https://app.localhost:8443> (certificat auto-signé, avertissement navigateur attendu)
- Grafana : <http://localhost:3000> (`admin`, mot de passe dans le Secret `prometheus-grafana`)
- Prometheus : <http://localhost:9090>
- OpenSearch Dashboards : <http://localhost:5601> (index pattern `todolist*`, temps `@timestamp`)
- Vault UI : <http://localhost:8200> (port-forward du service Vault, token `root` en mode dev)

## Structure du dépôt

- `backend/`, `frontend/` : code applicatif et Dockerfiles
- `manifests/` : manifests de déploiement et ressources personnalisées
- `resources/` : dashboard Grafana, script DB et valeurs Helm
- `reports/rapport-technique.md` : décisions, architecture, CRD et limites
- `screenshots/` : preuves de validation
- `docs/consignes-prof.md` : consignes originales du TP

## Preuves

Les captures fournies dans `screenshots/` couvrent l’application/RBAC, Grafana, Prometheus, Vault, HTTPS et les logs OpenSearch. Les identifiants/mots de passe temporaires ne doivent pas apparaître dans les captures ou être ajoutés au dépôt.

## Limites

Le cluster kind est mono-nœud et local. Les port-forwards doivent rester actifs pour accéder aux interfaces. Le certificat est auto-signé. Vault tourne en mode dev, sans persistance, et OpenSearch est en configuration mono-nœud adaptée au TP plutôt qu’à la production.
