# StationSki — Gestion de station de ski

Application full-stack de gestion d'une station de ski. Elle centralise les skieurs, pistes, cours, moniteurs, inscriptions, créneaux de planning, abonnements, paiements et remboursements.

![Angular](https://img.shields.io/badge/Angular-21-DD0031?logo=angular&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7.5-6DB33F?logo=springboot&logoColor=white)
![Java](https://img.shields.io/badge/Java-8%20%2F%2021-ED8B00?logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Container-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-EKS-326CE5?logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-IaC-844FBA?logo=terraform&logoColor=white)

## Aperçu

Le projet est organisé en trois parties :

- **Frontend Angular** : interface responsive en français pour les opérations quotidiennes de la station.
- **Backend Spring Boot** : API REST, règles métier, persistance JPA et API OpenAPI.
- **Infrastructure DevOps** : Jenkins, Docker, Terraform, Kubernetes/EKS, Argo CD, Prometheus et Grafana.

```text
frontend/                  Application Angular 21
backend/                   API Spring Boot 2.7.5
infrastructure/terraform/  Provisionnement AWS : VPC, EKS et RDS
k8s/                       Manifests Kubernetes et application Argo CD
ansible/                   Préparation des hôtes EKS
Jenkinsfile                Pipeline CI/CD
DEPLOYMENT.md              Guide détaillé de déploiement AWS/EKS
```

## Fonctionnalités

- Gestion des skieurs, pistes, cours et moniteurs
- Gestion des inscriptions et du planning
- Disponibilités des moniteurs et créneaux réservables
- Abonnements avec calcul des échéances
- Paiements, confirmations, échecs et remboursements
- Reçus JSON téléchargeables
- Validation des règles métier et erreurs HTTP structurées
- Documentation Swagger/OpenAPI
- Intégration Prometheus et tableaux Grafana
- Déploiement reproductible sur AWS EKS

## Architecture

```text
Navigateur
   │
   ▼
Angular / Nginx
   │  /stationSki/*
   ▼
Spring Boot :8087
   │
   ▼
MySQL / Amazon RDS
```

Le frontend et le backend sont distribués dans des images Docker distinctes. Kubernetes expose le frontend publiquement et conserve le backend derrière un Service interne.

## Prérequis

### Développement local

- JDK 8 ou 11
- Maven 3.6+ ou Maven Wrapper inclus
- Node.js 24 et npm 11
- MySQL 8
- Git

### Déploiement

- AWS CLI configuré avec les droits nécessaires
- Terraform 1.5+
- kubectl
- Docker
- Jenkins avec accès Docker
- Compte Docker Hub
- Instances SonarQube et Nexus si les étapes associées sont activées

## Démarrage local

### 1. Base de données

Créer une base MySQL nommée `skidb`, puis créer ou utiliser un compte ayant les droits sur cette base.

### 2. Backend

Depuis PowerShell :

```powershell
cd backend

$env:DB_URL = "jdbc:mysql://localhost:3306/skidb?serverTimezone=UTC&useUnicode=true&characterEncoding=UTF-8"
$env:DB_USERNAME = "ski_app"
$env:DB_PASSWORD = "<mot-de-passe>"

.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=local"
```

Le backend écoute sur `http://localhost:8087/stationSki`.

- API : `http://localhost:8087/stationSki`
- Swagger : `http://localhost:8087/stationSki/swagger-ui/index.html`
- OpenAPI : `http://localhost:8087/stationSki/v3/api-docs`

Le profil `local` active `ddl-auto=update`. Les profils hors développement utilisent `validate` et doivent être associés à des migrations de schéma maîtrisées.

### 3. Frontend

Dans un autre terminal :

```powershell
cd frontend
npm ci
npm start
```

Ouvrir `http://localhost:4200`. Le proxy de développement transmet les appels `/stationSki/*` vers le backend sur le port `8087`.

## Tests backend

La suite utilise H2 pour les tests d'intégration et Mockito pour les tests isolés.

```powershell
cd backend
.\mvnw.cmd test
.\mvnw.cmd clean verify
```

La phase `verify` génère les rapports JUnit et JaCoCo. Elle applique également les seuils de couverture configurés pour `RegistrationServicesImpl`.

## Construction avec Docker

```powershell
docker build -t stationski-backend ./backend
docker build -t stationski-frontend ./frontend
```

Les images sont conçues pour être exécutées avec des utilisateurs non-root :

- Backend : Java 8 JRE, port `8087`
- Frontend : Nginx non privilégié, port `8080`

## Pipeline Jenkins

Le `Jenkinsfile` fournit un pipeline déclaratif avec les étapes suivantes :

1. Vérification des outils
2. Tests Maven et couverture JaCoCo
3. Analyse SonarQube
4. Publication du JAR vers Nexus
5. Construction des images Docker
6. Publication sur Docker Hub
7. Validation ou application Terraform
8. Déploiement sur AWS EKS
9. Déploiement optionnel de Prometheus et Grafana
10. Notifications email HTML

Les opérations AWS, les publications d'images et les déploiements sont pilotées par des paramètres Jenkins. Les credentials doivent être configurés dans Jenkins et ne doivent jamais être enregistrés dans le dépôt.

Avant un déploiement, consulter [DEPLOYMENT.md](DEPLOYMENT.md) pour :

- les credentials Jenkins attendus
- les paramètres du pipeline
- les conditions de planification Terraform
- la configuration AWS/EKS/RDS
- les règles de sécurité et de surveillance
- les contraintes de coût

## Déploiement Kubernetes

Les ressources principales se trouvent dans `k8s/` :

```text
k8s/namespace.yaml
k8s/app/backend-deployment.yaml
k8s/app/backend-service.yaml
k8s/app/frontend-deployment.yaml
k8s/app/frontend-service.yaml
k8s/argocd/application.yaml
k8s/monitoring/values.yaml
```

Le déploiement Jenkins crée les Secrets et ConfigMaps nécessaires, puis applique les manifests avec le tag d'image du build.

Argo CD peut assurer la synchronisation continue de `k8s/app/` depuis la branche configurée dans le pipeline.

## Infrastructure AWS

Terraform provisionne :

- un VPC avec sous-réseaux publics et privés
- un cluster Amazon EKS
- un groupe de nœuds EC2
- une base RDS MySQL privée
- un secret AWS Secrets Manager pour le mot de passe RDS
- les sorties nécessaires au déploiement Kubernetes

Les ressources AWS peuvent générer des coûts. Détruire explicitement l'infrastructure à la fin du laboratoire :

```powershell
cd infrastructure/terraform
terraform destroy
```

Cette opération supprimera également la base RDS et ses données si aucun stockage externe ou export préalable n'a été effectué.

## Sécurité

- Ne jamais versionner les clés AWS, mots de passe, tokens ou credentials Jenkins.
- Utiliser des credentials Jenkins ou des variables d'environnement temporaires.
- Accorder uniquement les permissions nécessaires aux comptes AWS et Jenkins.
- Le backend et le frontend utilisent des conteneurs non-root.
- Restreindre l'accès à l'API EKS à une adresse publique autorisée.
- Ne pas exposer publiquement les endpoints Actuator sensibles.
- Utiliser HTTPS, DNS et TLS pour un environnement de production.

## Documentation complémentaire

- [Guide de déploiement](DEPLOYMENT.md)
- [Documentation backend](backend/README.md)
- [Référence backend](backend/docs/backend.md)
- [Documentation frontend](frontend/README.md)
- [Intégration des API frontend](frontend/docs/api-integration.md)
