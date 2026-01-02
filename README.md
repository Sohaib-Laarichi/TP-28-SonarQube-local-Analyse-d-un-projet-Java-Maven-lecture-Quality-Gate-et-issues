# TP 28 : SonarQube (local) — Analyse d'un projet Java Maven, lecture Quality Gate et issues

## 📋 Description

Ce TP démontre l'analyse de code Java avec SonarQube en local sur un projet microservices Maven. Le projet comprend deux services Spring Boot qui communiquent entre eux avec des patterns de résilience (Circuit Breaker, Retry).

## 🏗️ Architecture

Le projet est composé de **deux microservices Maven** :

### 1. **Book Service** (Port 8081)
Service de gestion de livres avec persistance en base de données.

**Technologies :**
- Spring Boot 3.2.1
- Spring Data JPA
- MySQL 8.4
- Resilience4j (Circuit Breaker + Retry)
- Spring Boot Actuator

**Fonctionnalités :**
- Gestion des livres (CRUD)
- Emprunt de livres avec décrément de stock
- Appel au service de tarification avec résilience
- Base de données H2 (mode dev) ou MySQL (mode docker)

**Endpoints REST :**
- `GET /api/books` - Liste tous les livres
- `POST /api/books` - Créer un livre
- `POST /api/books/{id}/borrow` - Emprunter un livre
- `GET /actuator/health` - Health check
- `GET /actuator/info` - Informations du service

### 2. **Pricing Service** (Port 8082)
Service de tarification simulant une API instable pour tester la résilience.

**Technologies :**
- Spring Boot 4.0.1
- Spring Boot Actuator

**Fonctionnalités :**
- Calcul de prix par livre (prix fixe basé sur l'ID)
- Simulation de pannes aléatoires (30% d'échec)
- Mode de panne forcée pour tests (`?fail=true`)

**Endpoints REST :**
- `GET /api/prices/{bookId}` - Obtenir le prix d'un livre
- `GET /api/prices/{bookId}?fail=true` - Forcer une panne
- `GET /actuator/health` - Health check

## 🐳 Déploiement Docker

Le projet utilise Docker Compose pour orchestrer :
- **MySQL 8.4** - Base de données pour book-service
- **Pricing Service** - 1 instance (port 8082)
- **Book Service** - 3 instances pour simulation load balancing
  - Instance 1 : port 8081
  - Instance 2 : port 8083
  - Instance 3 : port 8084

### Configuration

**Base de données MySQL :**
- Database: `bookdb`
- User: `bookuser`
- Password: `bookpass`
- Root password: `rootpass`

## 🚀 Installation et Exécution

### Prérequis
- Java 17+
- Maven 3.6+
- Docker & Docker Compose

### Option 1 : Execution avec Docker Compose

```bash
# Démarrer tous les services
docker-compose up -d

# Vérifier le statut
docker-compose ps

# Voir les logs
docker-compose logs -f

# Arrêter les services
docker-compose down
```

### Option 2 : Execution locale (développement)

**Pricing Service :**
```bash
cd pricing-service
mvn clean install
mvn spring-boot:run
```

**Book Service (avec H2) :**
```bash
cd book-service
mvn clean install
mvn spring-boot:run
```

## 🧪 Tests

### Test des endpoints

**Créer un livre :**
```bash
curl -X POST http://localhost:8081/api/books \
  -H "Content-Type: application/json" \
  -d '{"title":"Java Concurrency in Practice","author":"Brian Goetz","stock":10}'
```

**Lister les livres :**
```bash
curl http://localhost:8081/api/books
```

**Emprunter un livre :**
```bash
curl -X POST http://localhost:8081/api/books/1/borrow
```

**Obtenir un prix :**
```bash
curl http://localhost:8082/api/prices/1
```

**Tester la panne forcée :**
```bash
curl "http://localhost:8082/api/prices/1?fail=true"
```

### Test de la résilience

Le Book Service utilise **Resilience4j** pour gérer les pannes du Pricing Service :

**Circuit Breaker :**
- Fenêtre glissante : 10 appels
- Seuil d'échec : 50%
- Durée en état ouvert : 10 secondes
- Appels en demi-ouverture : 2

**Retry :**
- Tentatives max : 3
- Délai d'attente : 300ms

## 📊 Analyse SonarQube

### Configuration SonarQube local

1. **Démarrer SonarQube :**
```bash
docker run -d --name sonarqube -p 9000:9000 sonarqube:latest
```

2. **Accéder à l'interface :**
- URL: http://localhost:9000
- Login par défaut: admin / admin

### Analyser le projet

**Book Service :**
```bash
cd book-service
mvn clean verify sonar:sonar \
  -Dsonar.projectKey=book-service \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=<votre-token>
```

**Pricing Service :**
```bash
cd pricing-service
mvn clean verify sonar:sonar \
  -Dsonar.projectKey=pricing-service \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=<votre-token>
```

### Lecture des résultats

Dans SonarQube, vous pourrez analyser :
- **Quality Gate** : Statut global (Passed/Failed)
- **Issues** : Bugs, Vulnerabilities, Code Smells
- **Coverage** : Couverture de code par les tests
- **Duplications** : Code dupliqué
- **Maintainability** : Dette technique

## 📁 Structure du projet

```
TP-28/
├── book-service/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/bookservice/
│   │   │   │   ├── BookServiceApplication.java
│   │   │   │   ├── config/
│   │   │   │   │   └── HttpConfig.java
│   │   │   │   ├── domain/
│   │   │   │   │   └── Book.java
│   │   │   │   ├── repo/
│   │   │   │   │   └── BookRepository.java
│   │   │   │   ├── service/
│   │   │   │   │   ├── BookService.java
│   │   │   │   │   └── PricingClient.java
│   │   │   │   └── web/
│   │   │   │       ├── ApiErrors.java
│   │   │   │       ├── BookController.java
│   │   │   │       └── InstanceController.java
│   │   │   └── resources/
│   │   │       ├── application.yml
│   │   │       ├── application-dev.yml
│   │   │       └── application-docker.yml
│   │   └── test/
│   ├── Dockerfile
│   └── pom.xml
├── pricing-service/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/pricingservice/
│   │   │   │   ├── PricingServiceApplication.java
│   │   │   │   └── web/
│   │   │   │       └── PricingController.java
│   │   │   └── resources/
│   │   │       └── application.yml
│   │   └── test/
│   ├── Dockerfile
│   └── pom.xml
├── docker-compose.yml
└── README.md
```

## 🔍 Points d'analyse SonarQube

Ce projet est conçu pour étudier :

1. **Qualité du code Java**
   - Patterns Spring Boot
   - Gestion des exceptions
   - Utilisation de JPA
   - Clean code practices

2. **Patterns de résilience**
   - Circuit Breaker
   - Retry logic
   - Fallback strategies

3. **Configuration et externalisation**
   - Profils Spring (dev, docker)
   - Configuration YAML
   - Injection de dépendances

4. **API REST et architecture**
   - Controllers REST
   - Services et repositories
   - Séparation des concerns

## 🎯 Objectifs du TP

1. Installer et configurer SonarQube en local
2. Analyser les deux services Maven avec SonarQube Scanner
3. Interpréter les Quality Gates
4. Identifier et corriger les issues détectées
5. Comprendre les métriques de qualité (bugs, vulnerabilities, code smells)
6. Améliorer la couverture de code

## 📝 Licence

Projet éducatif - TP 28
