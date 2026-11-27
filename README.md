# NexusMart — Hyperlocal E-Commerce & Store Aggregator

NexusMart is a full-stack hyperlocal e-commerce platform built with **Java Spring Boot**, **React.js (Vite)**, and **MySQL 8.0**, and containerized with **Docker Compose**. It connects local shoppers with neighborhood kirana and general stores through multi-role workflows, secure authentication, transactional checkout, and local media storage.

---

## Key Features

- **Multi-Role Access Control (RBAC):** Supports `USER` (Customer), `MERCHANT` (Local Store Owner), and `ADMIN` roles with role-protected endpoints and views.
- **JWT Authentication & SMTP OTP Verification:** Stateless authentication using Spring Security and JWT (`OncePerRequestFilter`) paired with 6-digit email OTP verification via SMTP (`JavaMailSender`) and global CORS configuration (`CorsConfig`).
- **Merchant Catalog & Local Image Storage:** Enables merchants to add and manage products while storing and serving product images from a configured local `D:`-drive directory.
- **Cart & Atomic Checkout (`@Transactional`):** Converts cart items into order and order-item records while clearing the cart inside a single `@Transactional` service operation so failures roll back cleanly.
- **Order Tracking:** Lets customers view placed orders and merchants manage incoming order statuses.
- **Containerized Stack with Persistent Data:** Runs isolated MySQL, Spring Boot, and React/Nginx containers via Docker Compose with MySQL health checks (`mysqladmin ping`), `depends_on: service_healthy`, named volume persistence (`nexusmart_mysql_data`), and SQL dump restoration.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React.js (Vite), JavaScript, HTML5, CSS3, Axios, Nginx |
| **Backend** | Java, Spring Boot, Spring Security, JWT, Spring Data JPA, Hibernate, JavaMailSender (SMTP) |
| **Database** | MySQL 8.0 |
| **DevOps / Tooling** | Docker, Docker Compose, Git, GitHub, Postman |

---

## Architecture & Ports

```text
React / Vite Frontend (Nginx)  ──▶  Spring Boot REST API  ──▶  MySQL 8.0 Database
   localhost:5173 (80 in container)      localhost:2121          localhost:3307 (3306 inside)
```
## Project Structure


NexusMart-Backend/
├── src/                     # Spring Boot controllers, services, repositories, entities & security
├── nexusmart-frontend/      # React.js (Vite) UI, Axios client, Dockerfile & Nginx config
├── pom.xml                  # Maven dependencies and build configuration
├── Dockerfile               # Spring Boot container build instructions
├── docker-compose.yml       # Full-stack multi-container orchestration, health checks & volumes
└── nexusmart_backup.sql     # SQL dump for restoring existing database schema and records

git clone https://github.com/SAI212002TUMATI/NexusMart-Backend.git
cd NexusMart-Backend

docker compose up --build -d
docker exec -i nexusmart-mysql mysql -uroot -p<your_mysql_password> nexusmart_db < nexusmart_backup.sql

docker compose ps
## Local Development (without Docker)

./mvnw spring-boot:run


cd nexusmart-frontend
npm install
npm run dev

