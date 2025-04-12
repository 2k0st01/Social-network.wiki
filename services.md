### [⬅️ Back to Home](Home)
---
# 🔧 Services Breakdown

This section provides a high-level overview of each microservice in the project, including its responsibilities and key endpoints.

---

### 🛡️ authentication-client

**Purpose:**  
Handles user authentication, registration, email verification, token validation, and password management.

**Endpoints:**
- `POST /api/registration` – Register a new user
- `POST /api/login` – Authenticate and get JWT
- `POST /api/validateToken` – Validate JWT
- `POST /api/recoverPassword` – Request password reset
- `POST /api/changePassword` – Change or reset password
- `GET /scan/users` – Search users by username

**Depends on:** MySQL, Email service  
**Communicates with:** API Gateway, other services via headers  
**Notes:** Returns JWT; recommends storing it in HttpOnly cookie

---

### 🌐 api-gateway

**Purpose:**  
Routes all incoming requests to appropriate microservices and validates JWT tokens via a custom filter.

**Features:**
- Global CORS configuration
- Custom JWT filter that calls `/validateToken`
- Injects user ID/email into headers for downstream services

**Depends on:** authentication-client  
**Communicates with:** All services through Eureka

---

### 📍 eureka-server-application

**Purpose:**  
Central service registry that allows services to discover each other.

**Notes:**  
All services register themselves here and use it for load-balanced communication.

---

### 💬 eureka-client-messenger

**Purpose:**  
Handles private direct messages between users.

**Endpoints:**
- `POST /apis/createDirect`
- `GET /apis/direct`
- `POST /apis/send`
- `GET /apis/getMessages/{id}`

**Depends on:** Kafka (optional)  
**Notes:** Requires auth headers; uses pagination for messages

---

### 🖼️ eureka-file-store

**Purpose:**  
Handles image uploads and stores them in AWS S3.

**Endpoints:**
- `POST /files/upload` – Upload post images
- `POST /files/uploadUserPic` – Upload user avatar
- `GET /files/api/photos/{id}` – Get photo list

**Depends on:** AWS S3  
**Notes:** Validates JWT via headers before processing uploads

---

### 👥 eureka-friends-followers-service

**Purpose:**  
Manages user relationships: follow/unfollow, top users, followers/following count.

**Endpoints:**
- `POST /ff/create/{id}`
- `POST /ff/toggleFollow/{id}`
- `GET /ff/getFollowers/{id}`, `/getFollowing/{id}`
- `GET /ff/top10Users`

**Notes:** Secured via Gateway headers

---

### 📰 news-feed-service

**Purpose:**  
Builds personalized news feed based on followed users and their posts.

**Endpoint:**
- `GET /feed/getFeed?page=X`

**Notes:**  
Integrates with rating and post services to prioritize feed content

---

### ✍️ post-service

**Purpose:**  
Handles post creation, comments, likes, and avatars.

**Endpoints:**
- `POST /post/create` – Create new post
- `POST /post/addLike` / `addComment`
- `GET /post/getPosts` / `getComment` / `countPosts/{id}`
- `POST /post/createAvatar` / `getUserAvatar`

**Notes:**  
Post metadata is cached or stored in DB; interacts with FileStore for images

---

### 📈 rating-service

**Purpose:**  
Manages dynamic user rating based on interactions and social behavior.

**Endpoints:**
- `POST /rating/create`
- `POST /rating/isAddToRating`
- `POST /rating/incDecRating`
- `GET /rating/findByOwnIdSorted`

**Depends on:** User actions (likes/follows)  
**Notes:** Produces feed updates (via Kafka) based on rating

---

### 🔎 search-history

**Purpose:**  
Stores and retrieves users’ search history.

**Endpoints:**
- `POST /search/api/save`
- `GET /search/api/get`

**Notes:**  
Useful for analytics or personalized UX improvements

---

### [⬅️ Back to Home](Home)
