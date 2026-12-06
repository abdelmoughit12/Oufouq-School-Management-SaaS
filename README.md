# Oufouq — Multi-Tenant School Management SaaS ERP 🎓

[![Next.js](https://img.shields.io/badge/Frontend-Next.js%2016%20%7C%20React%2019-black?logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/Language-TypeScript-blue?logo=typescript)](https://www.typescriptlang.org/)
[![Python](https://img.shields.io/badge/Backend-Python%203.13%20%7C%20Django%20REST-green?logo=django)](https://www.django-rest-framework.org/)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL%2015%20(RLS)-336791?logo=postgresql)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Cache-Redis%207-DC382D?logo=redis)](https://redis.io/)
[![Docker](https://img.shields.io/badge/DevOps-Docker%20Compose-2496ED?logo=docker)](https://www.docker.com/)
[![Tests](https://img.shields.io/badge/Tests-359%20Passed-brightgreen)](#-software-quality--testing)

> **Oufouq** is a multi-tenant B2B SaaS School Management ERP designed to digitalize the entire lifecycle of educational institutions, from kindergarten to high school.
>
> It brings together school management, academic activities, administration, finance, transportation, and communication within a unified platform.

---

## 🚀 Project Overview

Oufouq addresses the fragmentation of school management tools, repetitive administrative tasks, and the lack of centralized decision-making information.

The platform provides:

- **Centralized Management:** A unified system for academic records, attendance, billing, and school logistics.
- **Multi-Profile Access:** Dedicated interfaces for directors, teachers, parents, students, drivers, and cafeteria supervisors.
- **Multi-Tenant SaaS Architecture:** Multiple schools operate on shared infrastructure with tenant-level data isolation.
- **Mobile-Ready Experience:** Progressive Web App (PWA) capabilities for accessible use across devices.

---

## 🏗️ System Architecture

Oufouq follows a **Decoupled Three-Tier Architecture (API-First)**. Its backend is organized as a **Modular Monolith**, guided by Domain-Driven Design (DDD) principles.

### Architecture Overview

```mermaid
flowchart LR
    subgraph Clients["Tier 1: Presentation Layer"]
        UI["Next.js 16<br/>React 19 + TypeScript + PWA"]
        UI -->|Zustand| State["Client Session State"]
    end

    subgraph API["Tier 2: Business Logic Layer"]
        DRF["Django REST Framework API"]
        MID["TenantRLSMiddleware<br/>SQL Session Context"]
        RBAC["RBAC<br/>Access Control"]

        subgraph ModularMonolith["Modular Monolith (DDD)"]
            SEL["SELECTORS<br/>Optimized Read Queries & BI"]
            SERV["SERVICES<br/>Business Logic & Transactions"]
        end
    end

    subgraph Data["Tier 3: Data & Cache Layer"]
        PG[("PostgreSQL 15<br/>Native Row-Level Security (RLS)<br/>Oufouq_app Role")]
        RD[("Redis 7<br/>Tenant-Partitioned Cache")]
    end

    UI -->|"HTTPS + Bearer JWT"| DRF
    DRF --> MID --> RBAC
    RBAC --> SEL
    RBAC --> SERV
    SEL -->|"Read Operations"| PG
    SERV -->|"Transactional Writes"| PG
    DRF -.->|"Cache Hit / Miss"| RD
```

### Key Architectural Principles

**1. API-First Decoupling**

The frontend (Next.js) and backend (Django) communicate through documented REST APIs. API documentation is generated using OpenAPI / Swagger with `drf-spectacular`.

**2. Modular Monolith & Service Layer**

The backend is organized into modular business domains rather than independent microservices.

- **Selectors:** Handle read-only ORM queries and data aggregations, particularly for dashboards and financial reporting.
- **Services:** Encapsulate business rules, complex operations, and transactional database writes.

Examples include `FinanceReportingSelector`, `PdfExportService`, and `DossierInscriptionService`.

**3. Tenant-Aware Cache Partitioning**

Redis cache keys are isolated by tenant using a structured naming convention:

`tenant:<tenant_id>:<namespace>:<params>`

This allows targeted cache management and tenant-level separation.

---

## 🔐 Governance, Security & Compliance

Oufouq incorporates security and privacy considerations into its architecture through a **Security & Privacy by Design** approach.

### 1. Multi-Tenant Isolation — Defense in Depth

Data isolation does not rely exclusively on application-level checks.

- **PostgreSQL Row-Level Security (RLS):** Native RLS with `FORCE ROW LEVEL SECURITY` enabled on business tables.
- **Restricted Database Role:** The application uses the `Oufouq_app` PostgreSQL role, configured with `NOSUPERUSER` and `NOBYPASSRLS`.
- **Dynamic Tenant Middleware:** `TenantRLSMiddleware` extracts the school identifier from the JWT context and sets the tenant context in the SQL session for each HTTP request.
- **Database-Level Isolation:** RLS policies enforce tenant-level data access at the database layer.

### 2. Role-Based Access Control (RBAC) & Least Privilege

The platform defines strict roles and permissions:

- **Roles:** `DIRECTEUR`, `PROFESSEUR`, `PARENT`, `ELEVE`, `CHAUFFEUR`, `SURVEILLANT_CANTINE`, `SUPER_ADMIN`.
- **Granular DRF Permissions:** Object-level permissions such as `IsTenantMember`, `PeutGererAbsences`, and `EstProfesseur`.
- **Separation of Duties:** Drivers and cafeteria staff cannot access financial records or academic grades.
- **Least Privilege:** Each user receives access only to the features and information required by their responsibilities.

### 3. CNDP / GDPR Principles & Auditability

The platform incorporates data protection and traceability practices relevant to educational data, particularly information concerning minors.

- **Data Minimization:** Collection is limited to information required for school administration and student safety.
- **Audit Trail:** Sensitive records track the author and timestamps of modifications through fields such as `cree_le`, `cree_par`, `modifie_le`, and `modifie_par`.
- **Soft Delete & Archiving:** Financial and academic records are archived instead of being physically deleted, using fields such as `deleted_at`. This preserves historical integrity and traceability.

---

## 📚 Functional Scope — 16 Modules

The ERP is organized into **5 major business areas**, covering 16 functional modules.

| Business Area | Included Modules | Key Features |
|---|---|---|
| **1. Management & Business Intelligence** | General Dashboard, Reporting & Analytics (BI) | Consolidated KPIs, collection rates, attendance alerts, PDF and Excel exports. |
| **2. Academic Management** | School Structure, Student Records, Timetable, Attendance, Assessments & Report Cards, E-Learning | Management of school cycles, classes and subjects; classroom and teacher conflict detection; digital attendance; automated grade calculations and PDF report cards; course materials and assignments. |
| **3. Administration & HR** | Admissions CRM, Online Request Desk, Staff & HR | Admission and prospect registration workflows, online certificate requests, administrative document processing, and staff management. |
| **4. Financial Management** | Billing & Payment Collection | Custom payment schedules, recurring invoice generation, partial payments, and outstanding payment tracking. |
| **5. Logistics & Digital Services** | School Transportation, Cafeteria & Catering, Communication, School Website (CMS) | Bus routes and stops management, mobile attendance tracking, meal and dietary management, secure internal messaging, and public school landing pages. |

---

## 🛠️ Technology Stack

### Frontend
- **Framework:** [Next.js 16](https://nextjs.org/) (App Router, Server & Client Components)
- **UI Library:** [React 19](https://react.dev/)
- **Language:** [TypeScript](https://www.typescriptlang.org/)
- **Styling:** [Tailwind CSS 4](https://tailwindcss.com/)
- **Animations:** [Framer Motion](https://www.framer.com/motion/)
- **State Management:** [Zustand 5](https://github.com/pmndrs/zustand)
- **Data Visualization:** [Recharts 3](https://recharts.org/)
- **PWA:** `@ducanh2912/next-pwa`
- **Icons:** Lucide React

### Backend
- **Language:** [Python 3.13](https://www.python.org/)
- **Framework:** [Django](https://www.djangoproject.com/)
- **REST API:** [Django REST Framework](https://www.django-rest-framework.org/)
- **Authentication:** Stateless JWT with `djangorestframework-simplejwt`
- **API Documentation:** OpenAPI 3 / Swagger with `drf-spectacular`
- **Background Tasks:** Celery and `django-celery-beat`

### Database & Cache
- **Database:** [PostgreSQL 15](https://www.postgresql.org/) with native Row-Level Security (RLS)
- **Cache & Message Broker:** [Redis 7](https://redis.io/) with `django-redis`

### DevOps, Quality & Tools
- **Containerization:** Docker & Docker Compose
- **Testing:** Pytest, Pytest-Django, Playwright E2E
- **Static Analysis:** Ruff, ESLint, SonarQube
- **CI/CD:** GitLab CI (`.gitlab-ci.yml`) and GitHub Actions (`.github/workflows/ci.yml`)

---

## 🧪 Software Quality & Testing

The project includes automated testing at backend and end-to-end levels to validate application behavior and reduce regression risks.

### Test Results

| Test Category | Results |
|---|---:|
| Backend Unit & Integration Tests (Pytest) | 347 passed |
| Frontend End-to-End Tests (Playwright) | 12 passed |
| **Total Automated Tests** | **359 passed** |
| **Overall Code Coverage** | **71%** |
| Core Business Logic Coverage | **Above 90%** |

### Playwright E2E Coverage

The automated end-to-end scenarios cover key user journeys:

- `parcours-directeur.spec.ts`: Navigation, configuration, and financial management.
- `parcours-professeur.spec.ts`: Grade entry and classroom attendance.
- `parcours-parent.spec.ts`: Report cards and invoice consultation.
- `parcours-eleve.spec.ts`: Assignments and timetable access.
- `securite-navigation.spec.ts`: Navigation redirects and token access checks.

---

## ⚙️ Installation & Quick Start

> **Note:** The source code repository is private. Access is required before running the application. The commands below are a general starting point and must match the actual repository configuration.

### Prerequisites

- Git
- Docker and Docker Compose
- Access to the private source code repository

### Steps

```bash
# 1. Clone the repository
git clone <PRIVATE_REPOSITORY_URL>

# 2. Enter the project directory
cd <PROJECT_DIRECTORY>

# 3. Configure environment variables
cp .env.example .env

# 4. Build and start the services
docker compose up --build
```

To stop the application:

```bash
docker compose down
```

**Configuration:** Environment variables must be configured according to the project's actual `.env.example` file and Docker Compose setup. Never commit credentials, secret keys, or production environment files.

---

## 👥 Authors & Project Context

Developed as a two-person engineering project at **ENSIASD — National School of Artificial Intelligence and Data Sciences, Taroudant, Morocco**.

- **Chaimaa El Khoudri** — Governance Lead, Co-design & Full-Stack Development
- **Abdelmoughit Mouradi** — Co-design, Full-Stack Development & Software Quality Assurance (Testing)

Initially developed to address the needs of the pilot school Manahil Al Ilm, the project was designed with a broader multi-tenant SaaS B2B vision.

---

## 📄 License & Source Code

Oufouq is a proprietary SaaS project. The source code is maintained in a private repository and is not publicly distributed.

This repository provides a technical overview and project documentation only.

All rights reserved.
