# 🛒 IGshop — Full Stack E-Commerce

Flipkart-inspired e-commerce platform built with React + Node.js + Spring Boot + MySQL.

---

## 📁 Project Structure

```
IGshop/
├── client/                 → React Frontend (Vite)
├── server/                 → Node.js API Server (Express)
├── security-gate/          → Java Spring Boot (JWT + BCrypt)
├── automation-engine/      → Windows Launcher (Loader.java)
└── db/                     → MySQL Schema + Seed Data
```

---

## ⚙️ Prerequisites

| Tool        | Version  | Download |
|-------------|----------|----------|
| Node.js     | v18+     | https://nodejs.org |
| Java JDK    | v17+     | https://adoptium.net |
| Maven       | v3.9+    | https://maven.apache.org |
| MySQL       | v8+      | https://dev.mysql.com/downloads |

---

## 🚀 Setup Steps

### Step 1 — Database
```bash
mysql -u root -p < db/init.sql
```

### Step 2 — Configure Passwords

**server/.env**
```
DB_PASSWORD=your_mysql_password
```

**security-gate/src/main/resources/application.yaml**
```yaml
password: your_mysql_password
```

### Step 3 — Install Node Dependencies
```bash
cd server   && npm install
cd ../client && npm install
```

### Step 4 — Compile Launcher
```bash
cd automation-engine
javac Loader.java
```

### Step 5 — Launch Everything!
```bash
java Loader
```

---

## 🌐 URLs

| Service        | URL                        |
|----------------|----------------------------|
| React App      | http://localhost:3000       |
| Node.js API    | http://localhost:5000/api   |
| Security Gate  | http://localhost:8080/auth  |

---

## 🔑 API Endpoints

| Method | Endpoint                           | Auth     |
|--------|------------------------------------|----------|
| POST   | /api/auth/register                 | Public   |
| POST   | /api/auth/login                    | Public   |
| GET    | /api/products                      | Public   |
| GET    | /api/products/featured             | Public   |
| GET    | /api/products/:id                  | Public   |
| GET    | /api/categories                    | Public   |
| GET    | /api/cart                          | 🔒 JWT   |
| POST   | /api/cart                          | 🔒 JWT   |
| PUT    | /api/cart/:id                      | 🔒 JWT   |
| DELETE | /api/cart/:id                      | 🔒 JWT   |
| POST   | /api/orders                        | 🔒 JWT   |
| GET    | /api/orders/me                     | 🔒 JWT   |
| POST   | /api/products/:id/reviews          | 🔒 JWT   |

---

## 🎨 Features

- ✅ Flipkart-style sliding banner
- ✅ Category browsing
- ✅ Product search + filter by price/rating/category
- ✅ Sort by price, rating, newest
- ✅ Product detail with reviews
- ✅ Add to cart / update quantity
- ✅ Checkout with address + payment selection
- ✅ Order tracking with status stepper
- ✅ JWT authentication (Spring Boot BCrypt)
- ✅ Register + Login pages
- ✅ Responsive design

---

## 🛑 Stopping

Press `Ctrl + C` in the Loader terminal to stop all services.
