# Microservices de calcul — Architecture et démarche DevOps

Projet du module DevOps : une application de calcul répartie en microservices Spring Boot et Spring Cloud, avec découverte de services, passerelle, conteneurisation, automatisation et supervision.

## 1. Présentation

L'objectif est de séparer les opérations de calcul et les statistiques, puis de faciliter leur déploiement et leur suivi. Le projet utilise Maven, Docker Compose, GitHub Actions, Docker Hub, MySQL, Prometheus et Grafana.

## 2. Organisation des services

| Composant | Fonction | Port local |
|---|---|---|
| Eureka-Service | Découverte et enregistrement des services | 8761 |
| Caculatrice-Service | Opérations de calcul et stockage des résultats | 8084 |
| CalculStatistique-Service | Calcul statistique et appel de la calculatrice via OpenFeign | 8083 |
| Gateway-Service | Point d'entrée pour les requêtes | 8181 |
| MySQL | Base de données `calculdb1` | 3306 |
| Prometheus | Collecte des métriques | 9090 |
| Grafana | Visualisation des métriques | 3000 |

La Gateway utilise Eureka pour découvrir les services. Le service statistique communique avec la calculatrice via OpenFeign, et la calculatrice persiste les résultats dans MySQL.

## Schéma d’architecture

```mermaid
flowchart LR
    C[Client] --> G[Gateway : 8181]
    G --> CAL[Calculatrice : 8084]
    G --> STA[Statistiques : 8083]
    STA -->|OpenFeign : somme| CAL
    CAL --> DB[(MySQL : 3306)]
    G -. découverte .-> E[Eureka : 8761]
    CAL -. enregistrement .-> E
    STA -. enregistrement .-> E
    P[Prometheus : 9090] -->|collecte des métriques| E
    P -->|collecte des métriques| CAL
    P -->|collecte des métriques| STA
    P -->|collecte des métriques| G
    F[Grafana : 3000] -->|source de données| P
```

Les flèches en pointillés représentent la découverte et l’enregistrement.
Grafana interroge Prometheus ; Prometheus récupère les métriques exposées sur `/actuator/prometheus` par les quatre services Spring Boot.

## 3. Prérequis

- Java 17 et Maven
- Git
- Docker Desktop avec Docker Compose
- Un environnement de développement comme VS Code ou IntelliJ IDEA

## 4. Démarrage avec Docker Compose

Depuis la racine du projet (là où se trouve `docker-compose.yml`) :

```bash
docker compose build
docker compose up -d
docker compose ps
```

Pour consulter les journaux et arrêter les conteneurs :

```bash
docker compose logs -f
docker compose down
```

Les services partagent le réseau bridge `micro-net`. Dans Docker, les connexions utilisent les noms des services (`mysql`, `eureka-server`, `prometheus`, etc.) plutôt que `localhost`. Les microservices attendent que leurs dépendances soient prêtes grâce aux `healthcheck` définis sur `mysql` et `eureka-server`. Les données sont persistées via les volumes `mysql-data`, `prometheus-data` et `grafana-data`. Les identifiants présents dans `docker-compose.yml` sont destinés uniquement à la démonstration locale.

### Vérification

- Eureka : http://localhost:8761
- Calculatrice : http://localhost:8084/api/calcul/somme?a=10&b=20
- Résultats enregistrés : http://localhost:8084/api/calcul/resultats
- Statistiques : http://localhost:8083/api/stats/moyenne?a=10&b=20
- Gateway -> Calculatrice : http://localhost:8181/calculatrice-service/api/calcul/somme?a=10&b=20
- Gateway -> Statistiques : http://localhost:8181/calculstatistique-service/api/stats/moyenne?a=10&b=20
- Routes de la Gateway : http://localhost:8181/actuator/gateway/routes
- Prometheus (cibles) : http://localhost:9090/targets
- Grafana : http://localhost:3000 (identifiants de démo : `admin` / `admin`)

## 5. Exécution locale

Pour lancer un service sans Docker, se placer dans son dossier et construire le projet :

```bash
mvn clean package
```

Le fichier JAR se trouve dans `target/`. Le lancer avec `java -jar` suivi du chemin du JAR généré. Démarrer Eureka avant les autres services et prévoir une instance MySQL accessible sur le port `3306` pour la calculatrice.

## 6. Intégration et livraison continues

Les workflows sont disponibles dans `.github/workflows/`.

### Intégration continue — `ci.yml`

Sur les `push` et `pull_request` vers `main`, le workflow construit les images avec Docker Compose, démarre les conteneurs, attend 60 secondes, affiche leur état et leurs journaux, puis les arrête. Cette vérification permet d'observer le démarrage de l'ensemble.

### Publication — `docker-publish.yml`

Une matrice construit les images des quatre microservices. Sur un `push` vers `main` ou un tag `v*`, les images sont publiées sur Docker Hub ; pour une `pull_request`, elles sont construites sans publication.

Configurer dans les paramètres GitHub, sous **Settings > Secrets and variables > Actions** :

- Variable `DOCKERHUB_USERNAME` : identifiant Docker Hub.
- Secret `DOCKERHUB_TOKEN` : jeton d'accès Docker Hub.

Les tags sont générés automatiquement via `docker/metadata-action` selon la branche, le SHA, `latest` (sur la branche par défaut) ou la version. Une version peut être déclenchée avec :

```bash
git tag v1.0.0
git push origin v1.0.0
```

## 7. Supervision

Actuator et Micrometer (`micrometer-registry-prometheus`) exposent les endpoints `/actuator/health`, `/actuator/info` et `/actuator/prometheus` sur les quatre services (ainsi que `/actuator/gateway/routes` en lecture seule sur la Gateway). Prometheus collecte les métriques selon `monitoring/prometheus/prometheus.yml`. Grafana provisionne automatiquement Prometheus comme source de données via `monitoring/grafana/provisioning/datasources/datasource.yml`.

Exemples de requêtes PromQL :

- `up` : disponibilité des cibles.
- `jvm_memory_used_bytes` : mémoire JVM utilisée.
- `jvm_threads_live_threads` : nombre de threads JVM actifs.

## 8. Points de vigilance

- Vérifier que les ports utilisés (`3000`, `3306`, `8083`, `8084`, `8181`, `8761`, `9090`) sont libres avant le démarrage.
- Vérifier l'enregistrement des services dans Eureka et les 5 cibles `UP` dans Prometheus.
- En cas d'erreur de démarrage, consulter les logs avec `docker compose logs`.
- Ne pas publier de véritables mots de passe ou jetons dans le dépôt.

## 9. Exemple de parcours d’une requête

1. Le client appelle la Gateway.
2. La Gateway utilise le registre Eureka pour trouver le service demandé.
3. Pour une moyenne, le service statistique appelle la somme de la calculatrice via OpenFeign.
4. La calculatrice enregistre le résultat de l’addition dans MySQL.
5. Le service statistique divise la somme par deux et renvoie la moyenne.

Exemple : pour `a = 10` et `b = 20`, la somme vaut `30.0` et la moyenne vaut `15.0`.

## 10. Structure du dépôt

```text
.
├── .github/workflows/                      # Pipelines GitHub Actions (ci.yml, docker-publish.yml)
├── Caculatrice-Service/                    # Calcul et persistance MySQL
├── CalculStatistique-Service/              # Calcul de moyenne (OpenFeign)
├── Eureka-Service/                         # Registre de services Eureka
├── Gateway-Service/                        # Passerelle Spring Cloud Gateway
├── monitoring/
│   ├── grafana/provisioning/datasources/   # Source de données Grafana (Prometheus)
│   └── prometheus/prometheus.yml           # Configuration de collecte des métriques
├── docker-compose.yml                      # Orchestration des 7 conteneurs
├── pom.xml                                 # Configuration Maven racine
└── README.md                               # Documentation
```

## 11. Bilan

Cette architecture associe des microservices indépendants à une passerelle commune. Docker Compose simplifie leur lancement, GitHub Actions automatise la construction et la publication des images, et Prometheus avec Grafana permet de suivre leur fonctionnement.
