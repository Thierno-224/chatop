# Chatop — API REST de gestion de locations

Chatop est une API REST développée avec Java et Spring Boot.

Elle permet aux utilisateurs de s'inscrire, de s'authentifier, de consulter et de gérer des annonces de location, ainsi que d'envoyer des messages aux propriétaires.

## Technologies utilisées

- Java 17 (version déclarée dans le projet)
- Spring Boot 4.1.1
- Spring Web
- Spring Data JPA / Hibernate
- Spring Security
- MySQL
- JWT pour l'authentification
- Jakarta Bean Validation
- Maven (wrapper inclus)
- Springdoc OpenAPI / Swagger UI

## Prérequis

Avant de démarrer l'application, assurez-vous de disposer des outils suivants :

- Un JDK compatible avec la version déclarée dans `pom.xml`
- MySQL installé et démarré
- Git pour cloner le dépôt
- Une connexion Internet pour télécharger les dépendances Maven

Le projet contient le Maven Wrapper (`mvnw`). Il n'est donc pas nécessaire d'installer Maven globalement.

## Installation du projet

### 1. Cloner le dépôt GitHub

Avec HTTPS :

```bash
git clone https://github.com/Thierno-224/chatop.git
```

Ou avec SSH :

```bash
git clone git@github.com:Thierno-224/chatop.git
```

Le clonage via SSH nécessite une clé SSH configurée sur GitHub.

Accédez ensuite au dossier du projet :

```bash
cd chatop
```

## Installation et configuration de la base de données

L'application utilise MySQL pour stocker les utilisateurs, les annonces de location et les messages.

### 1. Installer MySQL

Téléchargez MySQL depuis le [site officiel](https://dev.mysql.com/downloads/mysql/).

Sur macOS, vous pouvez également utiliser Homebrew :

```bash
brew install mysql
brew services start mysql
```

Vérifiez l'installation :

```bash
mysql --version
```

### 2. Créer la base de données

Connectez-vous à MySQL :

```bash
mysql -u root -p
```

Créez la base de données :

```sql
CREATE DATABASE chatop
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

Cette instruction crée une base nommée `chatop`, compatible avec les caractères Unicode.

Vérifiez sa création :

```sql
SHOW DATABASES;
```

Quittez MySQL :

```sql
EXIT;
```

### 3. Importer le script SQL

Le fichier `src/main/resources/sql/script.sql` contient les instructions de création des tables et de leurs relations.

Il définit trois tables :

- `USERS` : informations des utilisateurs
- `RENTALS` : annonces de location
- `MESSAGES` : messages envoyés par les utilisateurs

Les relations sont les suivantes :

| Table | Clé étrangère | Référence |
|---|---|---|
| RENTALS | `owner_id` | `USERS.id` |
| MESSAGES | `user_id` | `USERS.id` |
| MESSAGES | `rental_id` | `RENTALS.id` |

Depuis la racine du projet, exécutez :

```bash
mysql -u root -p chatop < src/main/resources/sql/script.sql
```

Cette commande importe le schéma SQL dans la base `chatop`.

**Important :** le script doit être exécuté sur une base vide. Il n'est pas conçu pour recréer des tables déjà existantes.

### 4. Vérifier les tables

Connectez-vous à MySQL :

```bash
mysql -u root -p
```

Sélectionnez la base :

```sql
USE chatop;
```

Affichez les tables :

```sql
SHOW TABLES;
```

Résultat attendu :

```text
+------------------+
| Tables_in_chatop |
+------------------+
| MESSAGES         |
| RENTALS          |
| USERS            |
+------------------+
```

La base de données est maintenant initialisée.

## Configuration de Spring Boot

### 1. Connexion MySQL

Configurez la connexion dans `src/main/resources/application.properties`.

Exemple :

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/chatop
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
```

Définissez les variables d'environnement correspondantes :

```bash
export DB_USERNAME="votre_utilisateur_mysql"
export DB_PASSWORD="votre_mot_de_passe_mysql"
```

Les paramètres doivent correspondre à votre installation locale.

### 2. Configuration JWT

L'application utilise des jetons JWT pour sécuriser les endpoints.

La clé secrète JWT doit être configurée conformément aux propriétés utilisées dans le code source de l'application.

Il est recommandé de stocker cette clé dans une variable d'environnement.

**Ne publiez jamais vos mots de passe, clés JWT ou autres informations sensibles dans GitHub.**

### 3. Configuration JPA

Le schéma de la base de données est fourni dans `src/main/resources/sql/script.sql`.

La stratégie Hibernate définie dans `application.properties` doit être cohérente avec ce schéma.

Si les tables sont créées par le script et correspondent exactement aux entités JPA, une stratégie de validation peut être utilisée :

```properties
spring.jpa.hibernate.ddl-auto=validate
```

Cette configuration est indicative : vérifiez la compatibilité du schéma SQL avec vos entités avant de l'utiliser.

## Démarrage de l'application

Depuis la racine du projet :

```bash
./mvnw spring-boot:run
```

L'API est accessible par défaut à l'adresse :

http://localhost:8080

## Authentification

L'API utilise Spring Security et JWT.

Après inscription ou connexion, le serveur retourne un jeton JWT.

Ce jeton doit être transmis dans l'en-tête HTTP des requêtes protégées :

```http
Authorization: Bearer <JWT>
```

Les endpoints `/api/auth/register` et `/api/auth/login` sont publics.

## Endpoints de l'API

| Méthode | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Inscrire un utilisateur |
| POST | `/api/auth/login` | Authentifier un utilisateur |
| GET | `/api/auth/me` | Consulter le profil connecté |
| GET | `/api/rentals` | Lister les locations |
| GET | `/api/rentals/{id}` | Consulter une location |
| POST | `/api/rentals` | Créer une location avec image |
| PUT | `/api/rentals/{id}` | Modifier une location |
| GET | `/api/user/{id}` | Consulter un utilisateur |
| POST | `/api/messages` | Envoyer un message |

Les endpoints d'authentification `register` et `login` sont publics. Les autres endpoints listés nécessitent un JWT valide dans la configuration de sécurité actuelle.

## Gestion des images

La création d'une location utilise le format `multipart/form-data`.

Les champs attendus sont :

| Champ | Type | Obligatoire |
|---|---|---|
| `name` | Texte | Oui |
| `surface` | Nombre décimal | Oui |
| `price` | Nombre décimal | Oui |
| `description` | Texte | Oui |
| `picture` | Fichier image | Oui |

Les images sont enregistrées localement dans le dossier :

```text
uploads/rentals/
```

L'application accepte les formats JPEG et PNG, avec une taille maximale de 5 Mo.

Les fichiers sont renommés avec un identifiant UUID afin d'éviter les collisions de noms.

Le chemin de l'image est enregistré dans la base de données.

L'accès HTTP aux images est configuré via Spring MVC.

Exemple d'URL :

```text
http://localhost:8080/uploads/rentals/nom-image.png
```

Le dossier de stockage doit être accessible en écriture par l'application.

## Documentation Swagger / OpenAPI

La documentation de l'API est générée automatiquement avec Springdoc OpenAPI.

Après le démarrage de Spring Boot :

- **Swagger UI :** http://localhost:8080/swagger-ui/index.html
- **Documentation OpenAPI JSON :** http://localhost:8080/v3/api-docs

Swagger permet de consulter les endpoints, les paramètres attendus, les réponses HTTP et de tester les requêtes.

Pour tester les endpoints protégés :

1. Connectez-vous via `/api/auth/login`.
2. Copiez le JWT retourné.
3. Cliquez sur **Authorize** dans Swagger UI.
4. Saisissez le token.
5. Exécutez les requêtes protégées.

## Tests automatisés

Le dépôt contient un test de démarrage du contexte Spring Boot. Pour lancer les tests depuis la racine (avec la configuration de développement requise) :

```bash
./mvnw test
```

Les tests métier et les résultats de couverture ne sont pas documentés comme acquis ; ils restent à renforcer.

## Vérifications manuelles

Les endpoints peuvent être testés avec Postman ou Swagger UI.

Procédure de vérification :

1. Créer un utilisateur via `POST /api/auth/register`.
2. Se connecter via `POST /api/auth/login`.
3. Récupérer le token JWT.
4. Consulter les locations avec `GET /api/rentals`.
5. Créer une location avec une image via `POST /api/rentals`.
6. Vérifier l'enregistrement de la location en base de données.
7. Vérifier que l'image est accessible par HTTP.
8. Modifier une location avec `PUT /api/rentals/{id}`.
9. Envoyer un message avec `POST /api/messages`.

## Sécurité et bonnes pratiques

- Les mots de passe utilisateurs sont stockés sous forme hachée.
- Les endpoints protégés nécessitent une authentification JWT.
- Les données reçues sont validées avec Jakarta Bean Validation.
- Les images sont contrôlées avant leur enregistrement.
- Les formats JPEG et PNG sont autorisés.
- La taille des images est limitée à 5 Mo.
- Les secrets et mots de passe ne doivent pas être versionnés.
- Le dossier `uploads/` ne doit pas être ajouté au dépôt Git.
- Les configurations de développement et de production doivent être séparées.

## Dépôt GitHub

Code source du projet :

https://github.com/Thierno-224/chatop
