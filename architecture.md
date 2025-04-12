### [⬅️ Back to Home](Home)
---
# 🧱 Architecture

This project is designed as a modular social network using **microservice architecture**. Each core feature is implemented as a separate service that communicates with others via REST and asynchronous messaging (Kafka).

---

## 🗂️ Main Components

### 🧠 Service Discovery
- **eureka-server-application**: Central registry that keeps track of all running services.

### 🌐 API Gateway
- **gateway**: Entry point for all external traffic. Handles routing, request forwarding, and JWT authentication filter.

---

## 🔐 Authentication

- **authentication-client**: Responsible for login, registration, and token generation.
- Shares JWT with other services for access control via Gateway.

---

## 🧾 Business Logic Services

- **post-service**: Handles posts, comments, and likes.
- **news-feed-service**: Collects posts from followed users and sorts them by rating and date.
- **messenger-service** (`eureka-client-messenger`): Enables direct messaging between users.
- **rating-service**: Calculates user popularity and stores follower stats.
- **search-history**: Stores recent user search history.
- **file-store-service** (`eureka-file-store`): Uploads and stores images on AWS S3.
- **friends-followers-service**: Manages follow/unfollow logic.

---

## 🔗 Communication

| Type               | Used For                              |
|--------------------|----------------------------------------|
| **REST (WebClient)** | Synchronous data requests (e.g. auth validation) |
| **Kafka**          | Event-driven messaging (e.g. feed updates, rating updates) |
| **Eureka**         | Dynamic service registration & discovery |
| **Redis**          | Caching frequently accessed data       |
| **AWS S3**         | Media file storage (images, etc.)      |

---

## 🗺️ Flow Example

**User logs in** → Gateway → Auth Service → Generates JWT →  
Subsequent requests → Gateway checks JWT → Routes to target microservice

**User creates post** → Gateway → Post Service → Stores image in AWS S3 via File Store → Sends Kafka event to Feed Service

---

## ⚠️ Notes

- All services are containerized with **Docker**.
- Services register themselves via **Eureka** at runtime.
- Internal communication is secured through token validation on the gateway level.

---

### [⬅️ Back to Home](Home)
