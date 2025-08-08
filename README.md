# 🚀 Nginx Reverse Proxy for Dockerized Node.js App

This project demonstrates how to use **Nginx** as a **reverse proxy** in front of a **Node.js Express API**, both running in separate containers using Docker. Nginx forwards incoming client requests to the Node.js backend seamlessly.

---

## 📁 Project Structure

```
nginx-node-proxy/
├── docker-compose.yml
├── node-app/
│   ├── Dockerfile
│   ├── index.js
│   └── package.json
└── nginx/
    └── default.conf
```

---

## 🔧 Technologies Used

- Node.js
- Express.js
- Nginx
- Docker
- Docker Compose

---

## ✅ Key Features

- Dockerized Node.js backend app
- Nginx configured as a reverse proxy
- Custom Nginx configuration
- Clean container networking using Docker Compose
- Organized project structure with `.gitignore`

---

## 📦 API Details

**Endpoint:**  
```
GET http://localhost
```

**Response:**  
```json
{ "message": "Welcome to the Node.js app running behind Nginx!" }
```

---

## 🛠️ Setup & Usage

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/nginx-node-proxy.git
cd nginx-node-proxy
```

### 2️⃣ Build & Run the Containers

```bash
docker-compose up --build
```

> 🟢 The app will be accessible at: `http://localhost`

### 3️⃣ Stop the Containers

```bash
docker-compose down
```

---

## 📁 .gitignore (Best Practices)

```gitignore
node_modules
.env
*.log
```

---

## 🔚 Final Result

Once everything is up and running:
- Visiting `http://localhost` routes traffic through Nginx
- Nginx forwards the request to the Node.js app
- You receive a clean JSON response from the API

---

## 👨‍💻 Author

**Nikhil B**  
GitHub: [nikhil3939](https://github.com/nikhil3939)  
LinkedIn: [Nikhil B on LinkedIn](https://www.linkedin.com/in/nikhil-b-23b89327a)

---

## 📌 Note

This is a foundational DevOps task to understand container networking and reverse proxy configurations using Nginx. Ideal for CI/CD pipelines and scalable architectures.

---