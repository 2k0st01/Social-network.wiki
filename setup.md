### [🔙 BACK TO HOME](Home)
---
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
## 🔧 Docker Compose: MySQL, Redis, Kafka

Open a `docker-compose.yml` in the folder.

Find:

```yaml
CLUSTER_ID: 'your_cluster_ID'
```

### 🧠 How to generate the `CLUSTER_ID`:

```bash
uuidgen
# OR
openssl rand -hex 16
```

Copy the result and replace `'your_cluster_ID'`.

---
## Set up files

You need a set up two files (.env - working with docker) (/.congif/common.properties - working, when you start project in Idea)

### RENAME 

**.env example -> .env**

**common.properties example -> common.properties**


Next, configure them according to the requests.

You can find more details below.

---

### 🔐 Generate a JWT Secret Key

You need a secret key to sign and validate JWT tokens in your authentication service.

To generate a secure key:

```bash
openssl rand -hex 64
```

This will return a random 128-character string (512 bits), which is ideal for HMAC algorithms (like `HS512`).

Add it to your config:

```properties
settings for .env and common.properties

JWT_SECRET=PASTE_GENERATED_SECRET_HERE
```

> ✅ Make sure to **never share this secret** publicly or commit it to Git.  
> For production, store it securely using AWS Secrets Manager, Vault, or environment variables.

---

## How to Create an AWS S3 Bucket

1. Go to [AWS S3 Console](https://console.aws.amazon.com/s3/)
2. Click **"Create bucket"**
3. Fill in:
   - **Bucket name**: `your-bucket-name`
   - **Region**: e.g. `us-east-1`
   - (Optional) Disable "Block all public access" if required for file viewing
4. Click **Create Bucket**

### 🔐 Generate AWS Credentials:

1. Open [IAM Console](https://console.aws.amazon.com/iam/)
2. Go to **Users → [your-user] → Security credentials**
3. Click **Create access key**
4. Save:
   - `accessKeyId`
   - `secretAccessKey`

Add them to your environment config:

```properties
settings for .env and common.properties

AWS_KEY=YOUR_KEY
AWS_SECRET=YOUR_SECRET
AWS_STORAGE=your-bucket-name
aws.region=us-east-1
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

### [🔙 BACK TO HOME](Home)
