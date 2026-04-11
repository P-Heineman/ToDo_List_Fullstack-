# 🚀 Enterprise-Grade Task Management System

![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen)
![.NET Version](https://img.shields.io/badge/.NET-8.0-512bd4)
![React Version](https://img.shields.io/badge/React-19.0-61dafb)
![Database](https://img.shields.io/badge/Database-MySQL-4479a1)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ed)

A high-performance, full-stack Task Management application engineered with **ASP.NET Core 8** and **React 19**. This project serves as a showcase for modern software engineering principles, including **Clean Architecture**, **Containerization**, and **RESTful API design**.

---

## 🏗️ System Architecture

The application is built on a decoupled, micro-service ready architecture, ensuring scalability and maintainability.

### 🧩 Architecture Diagram
```mermaid
graph LR
    subgraph Client_Tier [Client Tier (React)]
        A[React UI] --> B[Axios Service Layer]
        B --> C[HTTP Interceptors]
    end

    subgraph API_Tier [API Tier (.NET 8)]
        D[Minimal API Endpoints] --> E[Entity Framework Core]
        E --> F[Repository Pattern / DbContext]
    end

    subgraph Data_Tier [Data Tier]
        G[(MySQL Database)]
    end

    C -->|REST/JSON| D
    F -->|ORM| G
```

### 🛠️ Core Technology Stack
- **Backend:** .NET 8 (C#) utilizing **Minimal APIs** for low-latency request handling.
- **Frontend:** React 19 (JavaScript) with **Functional Components** and **Hooks**.
- **Data Persistence:** **Entity Framework Core** with **Code-First** approach.
- **API Documentation:** **OpenAPI (Swagger)** integration for interactive testing.
- **Containerization:** **Docker** & **Docker Compose** for seamless environment parity.
- **Cross-Origin Support:** Configured **CORS Policies** for secure frontend-backend communication.

---

## ✨ Key Engineering Features

- **⚡ High Performance:** Leverages .NET 8 Minimal APIs for reduced overhead and faster startup times.
- **🛡️ Robust Error Handling:** Implementation of global Axios interceptors for centralized frontend error management and professional logging.
- **🐳 DevOps Ready:** Multi-stage Docker builds optimized for production image size.
- **🎨 Modern UI/UX:** Clean, intuitive interface with real-time state synchronization.
- **🔍 API First:** Fully documented API schema, allowing for easy integration and third-party consumption.

---

## 🛠️ Project Structure

```text
├── TodoApi/                 # ASP.NET Core Backend
│   ├── Program.cs           # API Configuration & Endpoints
│   ├── ToDoDbContext.cs     # Database Context & Schema
│   ├── Item.cs              # Domain Model
│   └── Dockerfile           # Optimized Production Docker Build
├── ToDoListReact/           # React Frontend
│   ├── src/
│   │   ├── service.js       # API Client (Axios)
│   │   └── App.js           # Main UI Logic
│   └── package.json         # Dependency Management
└── docker-compose.yml       # Orchestration for the entire stack
```

---

## 🚀 Installation & Deployment

### 1️⃣ Option A: Standard Local Setup

**Backend:**
```bash
cd TodoApi
dotnet restore
dotnet run
```

**Frontend:**
```bash
cd ToDoListReact
npm install
npm start
```

### 2️⃣ Option B: Docker Orchestration (Recommended)
Launch the entire environment (API + DB) with a single command:
```bash
docker-compose up --build
```

---

## 📡 API Endpoints (Summary)

The API is fully documented via Swagger. Once the backend is running, visit: `http://localhost:8080/swagger`

| Method | Endpoint | Payload | Description |
| :--- | :--- | :--- | :--- |
| **GET** | `/items` | None | Fetch all tasks from DB |
| **POST** | `/items` | `{ "name": string }` | Add a new task |
| **PUT** | `/items/{id}` | `{ "name": string, "isComplete": int }` | Update task details |
| **DELETE** | `/items/{id}` | None | Remove task from system |

---

## 🔐 Best Practices Implemented
1.  **Asynchronous Programming:** Used `async/await` throughout the stack to ensure non-blocking I/O.
2.  **Environment Variables:** Secure configuration management using `.env` and `appsettings.json`.
3.  **Clean Code:** Adherence to SOLID principles and DRY (Don't Repeat Yourself).
4.  **Separation of Concerns:** Distinct separation between business logic, data access, and presentation layers.

---

## 👤 Author
**[Pessi Hineman]**  
*Full Stack Developer | .NET & React Specialist*

- 📧 Email: [Your Email]
- 💼 LinkedIn: [Your LinkedIn Profile]
- 🌐 Portfolio: [Your Portfolio Link]

---
*This project is part of my professional portfolio, demonstrating the ability to build and deploy modern web applications from scratch.*
