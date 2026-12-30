# Rapport technique — Examen Kubernetes

## Architecture déployée

Le projet déploie une application de gestion d’items composée d’un frontend React servi par NGINX, d’une API FastAPI et d’une base PostgreSQL.

```text
Navigateur -- HTTPS --> Ingress NGINX --> frontend (NGINX/React)
                                      --> backend (FastAPI:8000)
backend --> postgres.db.svc.cluster.local:5432 --> PVC 1 Gi
Prometheus --> /metrics du backend
Fluent Bit --> OpenSearch --> OpenSearch Dashboards
Vault --> PostgreSQL : création de comptes temporaires en lecture seule
```

Le cluster de travail est `kind` avec un nœud Kubernetes v1.35.0. Les namespaces `todolist`, `db`, `monitoring`, `vault`, `cert-manager`, `ingress-nginx` et `logging` isolent les composants.

## Décisions techniques

- **PostgreSQL** a été retenu plutôt que CockroachDB pour la simplicité et parce que l’application et le TP ciblent PostgreSQL.
- Le frontend et le backend sont des Deployments à une réplique exposés par des Services ClusterIP. Le routage externe est assuré par Ingress.
- Les réglages non sensibles du frontend et du backend sont injectés depuis des ConfigMaps. Les credentials PostgreSQL sont stockés dans des Secrets Kubernetes créés localement, pas dans les manifests versionnés.
- PostgreSQL utilise un PVC `ReadWriteOnce` de 1 Gi afin de conserver les données au redémarrage du pod.
- Le backend utilise `/health` en liveness et `/ready` en readiness. Les ressources CPU/mémoire sont bornées dans les Deployments.
- Le ServiceAccount dédié `todolist-app` reçoit seulement `create` sur les pods du namespace `todolist`, nécessaire à l’endpoint de test.
- Prometheus et Grafana sont installés avec `kube-prometheus-stack`. Le ServiceMonitor sélectionne le Service backend et scrute `/metrics` toutes les 15 secondes. La PrometheusRule contient cinq alertes du TP.
- Vault est installé en mode dev pour l’exercice. Son Database Secrets Engine crée des credentials temporaires PostgreSQL limités à `SELECT`; l’INSERT a été vérifié comme refusé.
- cert-manager crée un certificat auto-signé pour `app.localhost`. L’Ingress NGINX route `/api` vers le backend et `/` vers le frontend.
- Fluent Bit collecte les journaux des pods du namespace `todolist`, les envoie vers OpenSearch, et OpenSearch Dashboards les affiche avec l’index pattern `todolist*` et le champ `@timestamp`.

## CRD Kubernetes utilisées

- **ServiceMonitor** (Prometheus Operator) : déclare le Service backend, le port `http`, le chemin `/metrics` et les labels de pod/namespace.
- **PrometheusRule** (Prometheus Operator) : déclare les alertes backend.
- **Issuer** et **Certificate** (cert-manager) : déclarent l’autorité auto-signée et le certificat TLS. cert-manager génère le Secret `app-localhost-tls`.

L’Ingress est une ressource Kubernetes standard, traitée par le contrôleur NGINX.

## Validation réalisée

- Backend, frontend et PostgreSQL en état prêt ; PVC PostgreSQL `Bound`.
- Table `items` initialisée avec `resources/init_db.py`.
- Permission RBAC `create pods` vérifiée ; le bouton de test a créé un pod.
- Prometheus montre la cible `serviceMonitor/todolist/backend` `UP` avec les labels `pod_name` et `namespace`.
- Le dashboard Grafana fourni affiche des métriques ; les cinq règles d’alerte apparaissent dans Prometheus.
- Vault a généré des credentials dynamiques ; `SELECT * FROM items` réussit et l’`INSERT` est refusé.
- Le certificat cert-manager est `Ready` et l’application est accessible en HTTPS via `https://app.localhost:8443`.
- Fluent Bit, OpenSearch et Dashboards sont prêts ; Discover montre des logs backend et frontend.

## Limites de l’environnement

- `kind` est un cluster local à un nœud, sans haute disponibilité ni LoadBalancer externe.
- L’Ingress est accessible depuis le poste via un port-forward vers 8443. Le certificat auto-signé déclenche un avertissement navigateur.
- Vault est volontairement en mode dev, non persistant et non destiné à la production. Les données de Vault disparaissent lors de sa recréation.
- OpenSearch utilise un nœud unique et une persistance locale au cluster kind ; cette configuration convient au TP, pas à une exploitation de production.
- Les port-forwards doivent rester ouverts pendant l’accès aux interfaces.

## Fichiers et preuves

- Manifests : `manifests/phase1-core.yaml`, `manifests/phase1-database.yaml`, `manifests/phase2-monitoring.yaml`, `manifests/phase4-ingress.yaml`, `manifests/phase5-fluentbit-parsers.yaml`.
- Valeurs Helm : `resources/values-opensearch.yaml`, `resources/values-opensearch-dashboards.yaml`, `resources/values-fluentbit.yaml`.
- Dashboard : `resources/dashboard.json`.
- Captures : `screenshots/`.

## Reproduction générale

Les images backend/frontend doivent être construites puis chargées dans kind. Ensuite, créer les Secrets localement, appliquer les manifests de phase 1, puis installer les charts Helm Prometheus, Vault, cert-manager, ingress-nginx, OpenSearch, OpenSearch Dashboards et Fluent Bit avec les fichiers de valeurs correspondants. Les commandes de validation et d’accès par port-forward sont conservées dans l’historique de travail ; elles seront résumées dans le README final du dépôt personnel.

