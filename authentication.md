---

### [⬅️ Back to Home](Home)

---

# 🔐 Authentication Flow

This project uses **JWT-based authentication** to securely manage user access across all microservices.

Authentication is handled by the `authentication-client` service.  
Token validation is performed in the `gateway` before any request is forwarded to other services.

---

## 🔑 Flow Overview

1. **User submits login request** to:  
   `POST /api/login`  
   (via API Gateway → routed to authentication service)

2. **Authentication service**:
   - Validates credentials
   - Generates a **JWT** token
   - Returns the token either in:
     - `Authorization` header, **or**
     - **HttpOnly cookie** *(recommended)*

3. **Client stores the token** (preferably in HttpOnly cookie)

4. **All future requests** go through the **Gateway**, which:
   - Extracts the token
   - Sends it to the authentication service via `/validateToken`
   - Receives a user ID and roles (if valid)
   - Adds user details to the request headers
   - Forwards the request to the target microservice

---

## 📘 Token Flow Diagram


Frontend
   ↓
/api/login
   ↓
Authentication Service → [Generates JWT]
   ↓
Gateway (with JWT in Cookie or Header)
   ↓
/validateToken
   ↓
Gateway adds user info to headers
   ↓
Target Service (e.g., post-service)

---

## 🛠 Technologies Involved

- **Spring Security**
- **JWT (JSON Web Token)**
- **Custom Global Filter** in Gateway
- **/validateToken** endpoint (in authentication service)
- **HttpOnly cookies** (recommended for secure frontend storage)

---

## ⚠️ Note for Learners

In a real production setup, it's better to:
- Always use **HttpOnly + Secure cookies**
- Avoid exposing tokens to frontend JavaScript
- Add token expiration and refresh logic

This project keeps it simple to help you understand the basic flow first.

---

### [⬅️ Back to Home](Home)

---