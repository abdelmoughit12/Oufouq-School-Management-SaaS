# Oufouq — School Management SaaS ERP 🎓

**A Multi-Tenant School Management Platform**

Oufouq is a SaaS platform designed to simplify school management by centralizing academic, administrative, financial, and operational activities in one system.

The platform connects school administrators, teachers, parents, students, and other staff through dedicated interfaces and role-based access.

## ✨ Key Features

Oufouq covers five main areas:

- **Academic Management:** Student records, classes, subjects, schedules, attendance, grades, and report cards.
- **Administration & HR:** Admissions, online requests, and staff management.
- **Financial Management:** Invoicing, payments, payment schedules, and outstanding balance tracking.
- **School Logistics:** Transportation and cafeteria management.
- **Communication & Digital Services:** Internal messaging, notifications, and school websites.

## 🏗️ System Architecture

Oufouq follows a three-tier architecture with a Next.js frontend and a Django REST Framework backend. The backend uses a modular monolithic architecture to organize business logic.

```mermaid
flowchart LR
    subgraph Clients["Presentation Layer"]
        UI["Next.js 16<br/>React 19 + TypeScript"]
    end

    subgraph Backend["Application Layer"]
        API["Django REST Framework"]
        MW["Tenant Middleware & RBAC"]
        LOGIC["Services & Selectors"]
        API --> MW --> LOGIC
    end

    subgraph Data["Data Layer"]
        PG[("PostgreSQL 15<br/>Row-Level Security")]
        RD[("Redis 7")]
    end

    UI <-->|REST API / HTTPS / JWT| API
    LOGIC <--> PG
    API <--> RD
```

### Key Architectural Principles

- **Multi-Tenant Architecture:** Data isolation between schools.
- **Modular Monolith:** Business logic organized into services and selectors.
- **API-First Design:** Communication through REST APIs.
- **Role-Based Access Control (RBAC):** Permissions based on user roles.

## 🔐 Security & Multi-Tenancy

Security and data isolation are important parts of the platform:

- PostgreSQL Row-Level Security (RLS) for tenant data isolation.
- JWT-based authentication.
- Role-Based Access Control (RBAC).
- Tenant context management through backend middleware.
- Data archiving instead of physical deletion for selected records.

## 🛠️ Technology Stack

**Frontend**
- Next.js 16, React 19, TypeScript
- Tailwind CSS 4
- Zustand

**Backend**
- Python 3.13, Django
- Django REST Framework
- Celery, Simple JWT

**Database & Cache**
- PostgreSQL 15
- Redis 7

**Testing & DevOps**
- Pytest, Playwright
- Ruff, ESLint, SonarQube
- Docker & Docker Compose
- GitLab CI/CD, GitHub Actions

## 🧪 Software Quality & Testing

The project includes automated testing at different levels:

| Test Category | Results |
|---|---:|
| Backend Unit & Integration Tests (Pytest) | 347 passed |
| Frontend End-to-End Tests (Playwright) | 12 passed |
| **Total Automated Tests** | **359 passed** |
| **Code Coverage** | **71%** |

Additional quality practices include:
- Static code analysis with SonarQube.
- Code quality checks using Ruff and ESLint.
- Automated CI workflows.

## 🚀 Installation & Setup

### Prerequisites

Make sure you have the following tools installed:

- Git
- Docker
- Docker Compose

### 1. Clone the Repository

The source code is hosted in a private repository. Access is required.

```bash
git clone <PRIVATE_REPOSITORY_URL>
cd <PROJECT_DIRECTORY>
```

### 2. Configure Environment Variables

Create the required environment configuration files using the provided examples:

```bash
cp .env.example .env
```

Configure the required database, authentication, and service settings in the environment files.

### 3. Start the Application

From the project root directory, run:

```bash
docker compose up --build
```

### 4. Stop the Application

```bash
docker compose down
```

*Note: Access to the private source repository and its configuration files is required to run the application. Refer to the project documentation for environment-specific settings.*

## 👨‍💻 Team & Contributions

This project was developed by a team of two engineering students as part of an engineering project at **ENSIASD – Taroudant**.

**Chaimaa El Khoudri**
- Co-design and Full-Stack Development.
- Lead on Information Systems Governance.

**Abdelmoughit Mouradi**
- Co-design and Full-Stack Development.
- Backend and frontend development.
- Implementation of application features and software quality practices.

## 📌 Project Information

Oufouq was initially designed to address the needs of a pilot educational institution and developed into a multi-tenant SaaS school management platform.

- **Project Type:** Academic Engineering Project
- **Development:** Team of two
- **Source Code:** Private repository
- **Public Repository:** Project documentation only

---

**Abdelmoughit Mouradi**  
Software Engineering Student | Full-Stack Development & QA  
GitHub: [@abdelmoughit12](https://github.com/abdelmoughit12)
