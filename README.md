# Inventory Management System

A full-stack web application for managing inventory with role-based access control for Admin and Staff users.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Java (Spring Boot) |
| Frontend | React.js |
| Database | MySQL |
| Containerization | Docker |
| Version Control | Git / GitHub |
| API Style | REST APIs |

---

## Features

- **Role-Based Access Control** — Separate dashboards and permissions for Admin and Staff
- **Inventory CRUD** — Add, update, delete, and view stock items
- **Stock Summary Reports** — PDF reports generated for stakeholder review
- **Normalised Database Schema** — Designed for data integrity and scalability
- **Dockerised Deployment** — Application and database run in containers
- **Secure REST APIs** — Spring Boot backend with JWT-based authentication

---

## System Architecture

```
[React.js Frontend]
        |
    REST API (HTTP/JSON)
        |
[Spring Boot Backend]
        |
   [MySQL Database]
        |
  [Docker Container]
```

---

## Project Structure

```
inventory-management-system/
├── backend/
│   ├── src/
│   │   ├── controllers/       # REST API endpoints
│   │   ├── services/          # Business logic
│   │   ├── repositories/      # Database access layer
│   │   └── models/            # Entity classes
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── components/        # Reusable UI components
│   │   ├── pages/             # Admin and Staff pages
│   │   └── services/          # API call functions
│   └── Dockerfile
├── database/
│   └── schema.sql             # Normalised MySQL schema
└── docker-compose.yml
```

---

## Database Schema (Key Tables)

- **users** — id, name, email, role (ADMIN / STAFF), password_hash
- **products** — id, name, category, sku, unit_price, created_at
- **inventory** — id, product_id, quantity, location, last_updated
- **transactions** — id, product_id, type (IN/OUT), quantity, user_id, timestamp

---

## API Endpoints

| Method | Endpoint | Role | Description |
|---|---|---|---|
| GET | /api/inventory | Admin, Staff | Get all inventory items |
| POST | /api/inventory | Admin | Add new stock item |
| PUT | /api/inventory/{id} | Admin | Update stock quantity |
| DELETE | /api/inventory/{id} | Admin | Remove item |
| GET | /api/reports/stock-summary | Admin | Download PDF report |
| POST | /api/auth/login | Public | User login |

---

## How to Run

### Prerequisites
- Java 17+
- Node.js 18+
- Docker & Docker Compose
- MySQL 8+

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/tanishasahay/inventory-management-system.git
cd inventory-management-system

# 2. Start with Docker Compose
docker-compose up --build

# 3. Access the application
# Frontend: http://localhost:3000
# Backend API: http://localhost:8080
```

---

## SDLC Approach

This project followed a structured SDLC process:

1. **Planning** — Defined scope, user roles, and key features
2. **Requirements** — Documented functional and non-functional requirements
3. **Design** — Created database schema, API contracts, and UI wireframes
4. **Development** — Used Git feature branching; each feature developed on a separate branch
5. **Testing** — Wrote test cases for all API endpoints; validated role-based access
6. **Deployment** — Dockerised and deployed with documented deployment steps

---

## Author

**Tanisha Sahay**  
B.Tech CSE, GITAM University (2025)  
[LinkedIn](https://linkedin.com/in/tanishasahay) | tanishasahay2809@gmail.com
