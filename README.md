# Architecture Microservices avec WebClient

Ce projet implémente une architecture microservices utilisant Spring Boot, Spring Cloud Eureka, et OpenFeign/WebClient. Il permet de gérer des clients et leurs voitures respectives.

## 🚀 Services

Le projet est composé de 3 modules :

1.  **Eureka Server** (`eureka-server`) : Serveur d'enregistrement des services (Port **8761**).
2.  **Service Client** (`service-client`) : Gestion des clients (Port **8081**).
3.  **Service Car** (`service-car`) : Gestion des voitures (Port **8082**).

## 🛠️ Technologies

-   **Java 17**
-   **Spring Boot 3.2.0**
-   **Spring Cloud 2023.0.0**
-   **H2 Database** (Base de données en mémoire)
-   **Maven**

## ▶️ Comment Lancer le Projet

Puisque la base de données est configurée en **H2 (In-Memory)**, vous n'avez pas besoin d'installer MySQL. Lancez simplement les services dans cet ordre :

1.  **Démarrer Eureka Server** :
    ```bash
    cd eureka-server
    mvn spring-boot:run
    ```
    *Attendre que le serveur démarre (~10s).*

2.  **Démarrer Service Client** :
    ```bash
    cd service-client
    mvn spring-boot:run
    ```

3.  **Démarrer Service Car** :
    ```bash
    cd service-car
    mvn spring-boot:run
    ```

---

## 📡 Endpoints API

### Service Client (8081)

| Méthode | URL | Description |
| :--- | :--- | :--- |
| `GET` | `/api/clients` | Liste tous les clients |
| `GET` | `/api/clients/{id}` | Client par ID |
| `POST` | `/api/clients` | Créer un client |

### Service Car (8082)

| Méthode | URL | Description |
| :--- | :--- | :--- |
| `GET` | `/api/cars` | Liste toutes les voitures |
| `GET` | `/api/cars/byClient/{id}` | Voitures d'un client spécifique |
| `POST` | `/api/cars` | Créer une voiture |

---

## 📸 Démonstration (Screenshots)

Voici les résultats des tests effectués sur l'API :

### 1. Gestion des Clients
**Liste de tous les clients :**
![List Clients](Scann/List_all_clients.png)

**Création d'un nouveau client :**
![Create Client](Scann/Create_new_client.png)

**Récupération d'un client par ID :**
![Get Client](Scann/Get_client_ID_1.png)

### 2. Gestion des Voitures
**Liste de toutes les voitures :**
![List Cars](Scann/List_all_cars.png)

**Création d'une nouvelle voiture :**
![Create Car](Scann/Create_new_car.png)

### 3. Communication Inter-Services
**Voitures filtrées par Client (Via Feign/WebClient) :**
![Cars by Client](Scann/List_cars_for_Client_ID_1.png)

**Test direct du Client via le Service Voiture :**
![Test Link](Scann/Test_Client%20ID_Car_Service.png)
