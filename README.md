# Atelier 7 – API Spring Boot (Employees + Auth JWT)

Une API REST Spring Boot pour la gestion des employés avec authentification JWT. Elle expose des endpoints pour l'inscription/connexion d'utilisateurs et des opérations CRUD sur les employés, protégées par un filtre JWT.

---

## Table des matières
- [Aperçu](#aperçu)
- [Architecture et composants](#architecture-et-composants)
- [Prérequis](#prérequis)
- [Installation](#installation)
- [Configuration](#configuration)
- [Exécution](#exécution)
- [Endpoints](#endpoints)
  - [Authentification](#authentification)
  - [Employés (protégés)](#employés-protégés)
- [Sécurité et JWT](#sécurité-et-jwt)
- [Captures d’écran](#captures-décran)
- [Tests](#tests)
- [Dépannage](#dépannage)
- [Licence](#licence)

---

## Aperçu
Cette API permet :
- de créer un compte utilisateur et se connecter pour obtenir un jeton JWT,
- d’effectuer des opérations CRUD sur la ressource `Employee` via des endpoints sécurisés,
- de configurer le CORS pour un client (par défaut Angular sur `http://localhost:4200`).

## Architecture et composants
Principaux packages et rôles (voir `src/main/java/com/fstt/spring/atelier7/`):
- `controller/`
  - `AuthController`: endpoints `/api/auth/register` et `/api/auth/login`.
  - `EmployeeController`: CRUD `/api/employees` protégé par JWT.
- `config/`
  - `SecurityConfig`: configuration des règles de sécurité (CORS, stateless, filtres, providers).
  - `ApplicationConfig`: beans `UserDetailsService`, `AuthenticationProvider`, `AuthenticationManager`, `PasswordEncoder`.
- `security/`
  - `JwtAuthFilter`: filtre qui extrait et valide le JWT des requêtes.
  - `JwtUtils`: utilitaires de génération/validation du JWT (io.jsonwebtoken 0.12.x).
- `entity/`
  - `User`: entité implémentant `UserDetails` (username, password, role).
  - `Employee`: entité avec validation (`firstName`, `lastName`, `email`, `salary`).
- `repository/`
  - `UserRepository`, `EmployeeRepository`: accès aux données via Spring Data JPA.

## Prérequis
- Java 17+
- Maven 3.8+
- MySQL (base par défaut `employee_db`)

## Installation
1. Cloner le dépôt.
2. Vérifier votre JDK et Maven.
3. Créer la base MySQL si absent.

```bash
# Exemple de création MySQL
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS employee_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```

## Configuration
Fichier `src/main/resources/application.properties` (déjà présent):
- Datasource MySQL
- Hibernate
- JWT
- Port serveur

Extrait actuel:
```
spring.datasource.url=jdbc:mysql://localhost:3306/employee_db?useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=***
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect

app.jwtSecret=TBkFrFoj3w0+7dOwPpYOj8AmbKaFcNNLQlZqtY/gpGA=
app.jwtExpirationMs=86400000
server.port=8080
```

Notes:
- Remplacez le mot de passe MySQL par le vôtre.
- `app.jwtSecret` doit être une clé Base64 suffisamment longue (HS256). Changez-la en production.
- CORS autorise `http://localhost:4200` par défaut dans `SecurityConfig`.

## Exécution
Construire et lancer via Maven wrapper:

```bash
./mvnw clean spring-boot:run
```

Ou avec Maven installé:

```bash
mvn clean spring-boot:run
```

L’API sera disponible sur `http://localhost:8080`.

## Endpoints

### Authentification
Base path: `/api/auth`

- POST `/api/auth/register`
  - Body JSON: `{ "username": "john", "password": "secret" }`
  - Effet: crée un utilisateur, role par défaut `USER`.
  - Réponse: l’utilisateur créé.

- POST `/api/auth/login`
  - Body JSON: `{ "username": "john", "password": "secret" }`
  - Effet: authentifie et renvoie un JWT.
  - Réponse: `{ "token": "<JWT>" }`

Exemple curl:
```bash
curl -s -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"john","password":"secret"}'

TOKEN=$(curl -s -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"john","password":"secret"}' | jq -r .token)
```

### Employés (protégés)
Base path: `/api/employees` (auth requis – `Authorization: Bearer <token>`)

- GET `/api/employees`
- GET `/api/employees/{id}`
- POST `/api/employees`
  - Body: `{ "firstName": "Alice", "lastName": "Doe", "email": "alice@ex.com", "salary": 3000 }`
- PUT `/api/employees/{id}`
- DELETE `/api/employees/{id}`

Exemples curl:
```bash
# Liste
curl -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/employees

# Création
curl -X POST http://localhost:8080/api/employees \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Alice","lastName":"Doe","email":"alice@example.com","salary":3000}'

# Mise à jour
curl -X PUT http://localhost:8080/api/employees/1 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Alice","lastName":"Doe","email":"alice@example.com","salary":3500}'

# Suppression
curl -X DELETE http://localhost:8080/api/employees/1 \
  -H "Authorization: Bearer $TOKEN"
```

## Sécurité et JWT
- Les routes `/api/auth/**` sont publiques.
- Toutes les autres routes requièrent un JWT valide.
- `JwtAuthFilter` extrait le header `Authorization: Bearer <token>`, valide le token via `JwtUtils`, puis peuple le `SecurityContext`.
- Session stateless (`SessionCreationPolicy.STATELESS`).

## Captures d’écran
Les captures d’écran (pages Login et Employees) sont hébergées dans le dépôt frontend et ne sont pas incluses dans ce dépôt backend.

## Tests
Exécuter les tests Maven:
```bash
./mvnw test
```
Fichier de test présent: `src/test/java/com/fstt/spring/atelier7/Atelier7ApplicationTests.java`.

## Dépannage
- Erreur de connexion MySQL: vérifiez `spring.datasource.*` et la base `employee_db`.
- 401 Unauthorized: assurez-vous d’ajouter le header `Authorization: Bearer <token>`.
- Erreurs de validation (400): champs requis et formats (`email`, `salary >= 0`).
- CORS: adapter les origines autorisées dans `SecurityConfig` si votre frontend n’est pas `localhost:4200`.

## Licence
Projet académique. Utilisation libre à des fins d’apprentissage.
