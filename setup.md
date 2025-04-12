```markdown
# 🚀 Setup & Run

This guide will help you run the project locally using **Docker** and **Docker Compose**.  
Make sure you have the required tools installed before starting.

---

## ✅ Requirements

- Java 17+
- Maven 3.8+
- Docker
- Docker Compose

---

## 📥 Clone the Repository

```bash
git clone https://github.com/2k0st01/Social-network.git
cd Social-network
```

---

## ⚙️ Build the Project

Before running the services, execute the build script:

```bash
./build.sh
```

This will:
- Build all microservices using Maven
- Prepare Docker images
- Copy necessary files

---

## 🐳 Start with Docker Compose

To run all services:

```bash
docker-compose up
```

You can also run it in detached mode:

```bash
docker-compose up -d
```

---

## 🌐 Accessing the Application

- API Gateway: [http://localhost:8763/](http://localhost:8763)  
- Eureka Dashboard: [http://localhost:8761/](http://localhost:8761)

Other services are accessible through the gateway and service discovery.

---

## 🧪 Testing the Setup

Once all containers are up, you can test:

```bash
curl http://localhost:8763/producer/auth/test
```

If everything works correctly, you should get a test response from the authentication service.

---

[[⬅️ Back to Home](https://chatgpt.com/c/Home)](Home)
```

---