# Spring Boot Docker Demo 🚀

A production-ready Spring Boot REST API containerized with Docker, featuring a full CRUD Product API, H2 (dev) and PostgreSQL (prod) database profiles, and VS Code integration.

---

## 📁 Project Structure

```
springboot-docker/
├── src/
│   └── main/
│       ├── java/com/example/demo/
│       │   ├── DemoApplication.java
│       │   ├── controller/
│       │   │   ├── ProductController.java
│       │   │   └── HealthController.java
│       │   ├── model/Product.java
│       │   ├── repository/ProductRepository.java
│       │   └── service/ProductService.java
│       └── resources/
│           ├── application.properties         # Common config
│           ├── application-dev.properties     # H2 in-memory
│           ├── application-prod.properties    # PostgreSQL
│           └── data.sql                       # Dev seed data
├── .vscode/
│   ├── launch.json       # Debug configurations
│   ├── settings.json     # Java/Docker settings
│   └── extensions.json   # Recommended extensions
├── Dockerfile            # Multi-stage production build
├── docker-compose.yml    # App + PostgreSQL
├── docker-compose.dev.yml # App only (H2)
├── .env.example          # Environment variable template
├── .dockerignore
├── api-tests.http        # VS Code REST Client tests
└── pom.xml
```

---

## ⚡ Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| Java JDK | 17+ | https://adoptium.net |
| Maven | 3.9+ | https://maven.apache.org |
| Docker Desktop | Latest | https://docker.com |
| VS Code | Latest | https://code.visualstudio.com |

---

## 🖥️ Option 1 — Run Locally in VS Code (No Docker)

### Step 1: Install VS Code Extensions
Open VS Code → press `Ctrl+Shift+P` → **Extensions: Show Recommended Extensions** → Install all.

Or install manually:
```
- Extension Pack for Java      (vscjava.vscode-java-pack)
- Spring Boot Extension Pack   (vmware.vscode-spring-boot)
- Spring Boot Dashboard        (vscjava.vscode-spring-boot-dashboard)
- Docker                       (ms-azuretools.vscode-docker)
- REST Client                  (humao.rest-client)
```

### Step 2: Open Project
```bash
code springboot-docker/
```

### Step 3: Run via Spring Boot Dashboard
1. Click the **Spring Boot Dashboard** icon in the left sidebar (leaf icon)
2. Click ▶ next to `demo`
3. App starts on `http://localhost:8080` with H2 in-memory database

### Step 4: Run via Launch Config
Press `F5` → select **"Run Spring Boot (Dev/H2)"**

### Step 5: Test APIs
Open `api-tests.http` → click **"Send Request"** above any request block.

---

## 🐳 Option 2 — Docker (Dev mode, H2 database)

```bash
# Build and run with H2 in-memory DB
docker-compose -f docker-compose.dev.yml up --build

# Stop
docker-compose -f docker-compose.dev.yml down
```

App runs at → `http://localhost:8080`

---

## 🐳 Option 3 — Docker Compose (Production, PostgreSQL)

### Step 1: Set up environment
```bash
cp .env.example .env
# Edit .env and set your DB_PASSWORD
```

### Step 2: Build and start
```bash
docker-compose up --build -d
```

### Step 3: Check logs
```bash
docker-compose logs -f app
```

### Step 4: Stop
```bash
docker-compose down

# To also remove database volume:
docker-compose down -v
```

---

## 🔧 Individual Docker Commands

```bash
# Build image
docker build -t springboot-demo:latest .

# Run with H2 (dev)
docker run -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=dev \
  springboot-demo:latest

# Run with PostgreSQL (prod) — requires external DB
docker run -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=prod \
  -e DB_URL=jdbc:postgresql://host.docker.internal:5432/productdb \
  -e DB_USERNAME=postgres \
  -e DB_PASSWORD=secret \
  springboot-demo:latest
```

---

## 🌍 Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `SPRING_PROFILES_ACTIVE` | `dev` | `dev` (H2) or `prod` (PostgreSQL) |
| `SERVER_PORT` | `8080` | App listening port |
| `DB_URL` | `jdbc:postgresql://db:5432/productdb` | JDBC connection URL |
| `DB_USERNAME` | `postgres` | Database username |
| `DB_PASSWORD` | `secret` | Database password |
| `DB_NAME` | `productdb` | PostgreSQL database name |

---

## 📡 API Endpoints

| Method | URL | Description |
|--------|-----|-------------|
| GET | `/api/health` | Health check |
| GET | `/api/products` | List all products |
| GET | `/api/products?search=laptop` | Search products |
| GET | `/api/products/{id}` | Get product by ID |
| POST | `/api/products` | Create product |
| PUT | `/api/products/{id}` | Update product |
| DELETE | `/api/products/{id}` | Delete product |
| GET | `/actuator/health` | Spring Actuator health |

### Sample Request Body (POST/PUT)
```json
{
  "name": "Webcam HD",
  "description": "1080p HD webcam",
  "price": 59.99,
  "stock": 15
}
```

### H2 Console (dev only)
URL: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:devdb`
- Username: `sa`
- Password: *(empty)*

---

## ☁️ Cloud Deployment

### Heroku
```bash
# Install Heroku CLI, then:
heroku login
heroku create your-app-name
heroku addons:create heroku-postgresql:mini

# Set env vars
heroku config:set SPRING_PROFILES_ACTIVE=prod

# Deploy
git push heroku main

# Open
heroku open
```

### DigitalOcean App Platform
1. Push code to GitHub
2. Go to https://cloud.digitalocean.com/apps → **New App**
3. Connect your GitHub repo
4. Set **Run Command**: `java -jar app.jar`
5. Add environment variables from the table above
6. Add a **PostgreSQL** managed database component
7. Click **Deploy**

---

## 🐛 Debugging in VS Code (Docker)

Add `-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005` to Dockerfile ENTRYPOINT,
expose port `5005`, then use the **"Attach Remote Debugger (Docker)"** launch config.

---

## 🔍 Useful Docker Commands

```bash
# View running containers
docker ps

# View logs
docker logs springboot_app -f

# Shell into container
docker exec -it springboot_app sh

# Inspect health
docker inspect --format='{{json .State.Health}}' springboot_app

# Remove everything
docker-compose down -v --rmi all
```
