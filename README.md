# Application de Gestion de Factures - Architecture Micro-services et Agent AI

Ce projet consiste en la conception et le développement d'une application distribuée basée sur une architecture micro-services avec Spring Boot et Spring Cloud. Elle permet de gérer des clients, des produits et des factures, tout en intégrant une couche d'intelligence artificielle agentique via le protocole MCP (Model Context Protocol), ainsi que des interfaces clients (Angular, Discord et Telegram).

## Objectif du Projet

Créer une application basée sur une architecture micro-service permettant de gérer les factures contenant des produits et appartenant à un client, enrichie par un agent conversationnel connecté aux différents services métier.

---

## Architecture et Composants

Le système est découpé en plusieurs modules indépendants :

1. **customer-service** : Micro-service responsable de la gestion des clients (CRUD).
2. **inventory-service** : Micro-service responsable de la gestion du catalogue de produits (CRUD).
3. **billing-service** : Micro-service de facturation permettant d'associer des clients et des produits à une facture. La communication inter-services est assurée de manière déclarative via **OpenFeign**.
4. **discovery-service** : Annuaire de services basé sur **Netflix Eureka** permettant l'enregistrement et la découverte dynamique des instances de micro-services.
5. **gateway-service** : Passerelle API construite avec **Spring Cloud Gateway**, assurant le routage (statique puis dynamique via Eureka) des requêtes externes vers les micro-services appropriés.
6. **config-service** : Serveur de configuration centralisée (**Spring Cloud Config**) permettant de gérer les propriétés de chaque micro-service depuis un dépôt distant.
7. **mcp-ai-agent** : Agent AI conversationnel connecté aux micro-services via le protocole **MCP** (Model Context Protocol) pour interagir avec les données métier en langage naturel.
8. **Clients Front-end et Messagerie** :
   - **Client Web** : Application front-end développée avec **Angular**.
   - **Bots Conversationnels** : Intégrations clients sur **Discord** et **Telegram** pour communiquer avec l'agent AI.

---

## Feuille de Route (Travail à faire)

- [x] **Étape 1** : Créer le micro-service `customer-service` pour la gestion des clients.
- [x] **Étape 2** : Créer le micro-service `inventory-service` pour la gestion des produits.
- [x] **Étape 3** : Mettre en place la passerelle API avec `Spring Cloud Gateway`.
- [x] **Étape 4** : Configurer le système de routage statique au niveau de la Gateway.
- [x] **Étape 5** : Déployer l'annuaire de services `Eureka Discovery Service`.
- [x] **Étape 6** : Basculer vers une configuration dynamique des routes de la Gateway via Eureka.
- [x] **Étape 7** : Développer le service de facturation `billing-service` en utilisant `OpenFeign`.
- [x] **Étape 8** : Mettre en place le serveur de configuration centralisée (`config-service`).
- [ ] **Étape 9** : Rendre l'architecture agentique en développant un agent AI conversationnel connecté aux micro-services via MCP.
- [ ] **Étape 10** : Développer les clients Discord et Telegram pour interagir avec l'agent AI conversationnel.
- [ ] **Étape 11** : Développer le client web front-end avec Angular.

---

## Ressources et Références

### Vidéos de référence
- **Partie 1 - Création des micro-services de base et Gateway** : [Consulter sur YouTube](https://www.youtube.com/watch?v=kOVHzN8I8e8)
- **Partie 2 - Eureka, Routage dynamique et OpenFeign** : [Consulter sur YouTube](https://www.youtube.com/watch?v=-iM3J_mgqIM)
- **Mise en place du Config Service** : [Consulter sur YouTube](https://www.youtube.com/watch?v=-G2rcLMO1gQ)
- **Architecture Agentique et MCP** : [Consulter sur YouTube](https://www.youtube.com/watch?v=YAS0wduB8bM)

### Dépôt de référence
- **Code source de base (GitHub)** : [mohamedYoussfi/micro-services-app](https://github.com/mohamedYoussfi/micro-services-app)

---

## Prérequis Techniques

- **Java** : JDK 17 ou supérieur
- **Framework Back-end** : Spring Boot 3.x, Spring Cloud
- **Outil de build** : Maven
- **Front-end** : Node.js, npm, Angular CLI
- **IA et Intégration** : Spring AI, Serveur/Client MCP, API Discord, API Telegram

---

## Démarrage du Projet

Pour lancer l'architecture complète, il est recommandé de démarrer les services dans l'ordre suivant :

1. **Démarrer le serveur de configuration** (`config-service`) et vérifier sa disponibilité.
2. **Démarrer l'annuaire de services** (`discovery-service`) et accéder au tableau de bord Eureka (`http://localhost:8761`).
3. **Démarrer les micro-services métier** (`customer-service`, `inventory-service`, `billing-service`).
4. **Démarrer la passerelle API** (`gateway-service`).
5. **Lancer l'agent AI (MCP)** ainsi que les connecteurs Discord/Telegram.
6. **Lancer le client Angular** via la commande `ng serve` (`http://localhost:4200`).
