# Blue Moon — Apartment Management System

A full-stack web application for centralizing apartment building operations, financial billing, and resident services. Built as a 5-member team project for the **Software Engineering (`IT4082`)** course at **Hanoi University of Science and Technology (HUST)** following an **Agile/Scrum** workflow (4 one-week sprints).

> *Originally developed on GitLab with Feature Branch workflow, Merge Requests, and automated SAST & Secret Detection CI (`.gitlab-ci.yml`), then mirrored to GitHub for portfolio showcase.*

---

## Key Features

### 1. Authentication, Registration & Role-Based Access Control (RBAC)
- Stateless **JWT authentication** (12-hour tokens), **BCrypt** password hashing, and two-layer authorization (React route guards + Spring Security `@PreAuthorize`).
- Three dedicated roles: **`ADMIN`**, **`ACCOUNTANT`**, and **`RESIDENT`**.
- **Resident Self-Registration & Admin Approval** workflow: residents register with hierarchical *Building → Floor → Apartment* selection (`PENDING` status); administrators review, link 1-to-1 with an existing resident profile, and approve or reject with reason (`APPROVED` / `REJECTED`).
- Password reset flow via one-time tokens and comprehensive **`AuditLog`** tracking for critical administrative and financial operations.

### 2. Management Portal (`ADMIN` & `ACCOUNTANT`)
- **Property Hierarchy:** Manage *Buildings → Floors → Apartments* with automatic status transition history (`apartment_status_history`) and Excel bulk import.
- **Households & Residents:** Manage households, resident profiles, time-bound resident–apartment relations (`OWNER`, `TENANT`, `FAMILY_MEMBER`), population movements (`MOVE_IN`, `MOVE_OUT`, `HOUSEHOLD_TRANSFER`), and temporary residence/absence records.
- **Finance, Billing & Reconciliation:** Flexible fee configuration (fixed, per-area, utility-metered, vehicle-based), billing periods, bulk Excel utility meter import (**Apache POI**) with verification workflow, batch invoice preview/generation/issuance/cancellation, multi-installment payment allocation (`payment_allocations`), debt tracking, and CSV reconciliation export.
- **Operations & Reporting:** Vehicle registration approval, elevator/parking access card requests & assignments, maintenance ticket tracking, targeted announcements, and KPI dashboards (**Recharts**).

### 3. Resident Portal (`RESIDENT`)
- Isolated tenant-scoped portal allowing residents to view their apartment and household details, inspect itemized invoices and payment history, submit maintenance requests with image uploads, apply for vehicle parking/access cards, and receive personal notifications.

### 4. User Experience & AI Enhancements
- **3D Interactive Login Scene** (`Three.js` / `@react-three/fiber`) with a **Low-Graphic Mode** toggle for mobile and low-spec devices.
- **Bilingual UI (Vietnamese / English)** and light/dark theme switching.
- **Context-Aware AI Assistant** (side-panel chat with OpenAI `gpt-4o-mini` integration and conversation history) and interactive per-tab **Guided Onboarding Tours**.

---

## Architecture & Database Design

The system follows a decoupled **Client–Server architecture**:

```text
React 19 + TypeScript SPA  ──(HTTPS / Bearer JWT)──▶  Nginx / Vercel Reverse Proxy
                                                             │
                                                             ▼
PostgreSQL 16 / H2  ◀──(Spring Data JPA / Flyway)──  Spring Boot 3.5 REST API (Java 21)
                                                             │
                                                             ▼
                                                  OpenAI API & Apache POI
```

- **Database Schema:** Normalized **30-table relational database** organized into **7 business domains** (Auth/RBAC/Audit, Property, Households & Residents, Finance & Billing, Utility Meters, Vehicles & Access Cards, Notifications & Maintenance).
- **Schema Versioning:** Managed via **6 Flyway SQL migrations (`V1`–`V6`)** with strict `UNIQUE`, `CHECK`, foreign-key, and composite-key constraints ensuring cross-compatibility between local **H2 (`MODE=PostgreSQL`)** and production **PostgreSQL 16**.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, TypeScript 5.9, Vite 7, Ant Design 6, React Router 7, Axios, Recharts, Three.js / React Three Fiber, GSAP |
| **Backend** | Java 21, Spring Boot 3.5, Spring Security, JJWT, Spring Data JPA / Hibernate, Flyway, Apache POI, Springdoc OpenAPI (Swagger UI) |
| **Database & AI** | PostgreSQL 16 (Production/Docker), H2 Database (Local Dev), OpenAI API (`gpt-4o-mini`) |
| **DevOps & Tools** | Docker, Docker Compose, Nginx 1.27, GitLab CI (SAST & Secret Detection), Vercel / Render / Railway |

---

## Project Structure

```text
Bluemoon-Apartment-Management/
├── backend/                     # Java 21 + Spring Boot 3.5 RESTful API
│   ├── Dockerfile               # Multi-stage Docker build (JDK 21 -> JRE 21)
│   └── src/main/
│       ├── java/com/bluemoon/   # config, security, domain, repo, service, seed, web
│       └── resources/db/migration/  # Flyway SQL scripts (V1__schema.sql .. V6)
├── frontend/                    # React 19 + TypeScript + Vite SPA
│   ├── Dockerfile               # Vite build served via Nginx 1.27-alpine
│   ├── nginx.conf               # Reverse proxy for /api/, /swagger-ui/, /v3/api-docs
│   └── src/                     # components, context, layouts, lib, pages (admin & resident)
├── docker-compose.yml           # Orchestrates postgres, backend, and frontend containers
├── TUTORIAL.md                  # Detailed local setup guide (Vietnamese)
└── .env.example                 # Environment variable template (OPENAI_API_KEY, OPENAI_MODEL)
```

---

## Quick Start

### Option 1: Docker Compose (Recommended — PostgreSQL 16)
```bash
# (Optional) Copy .env.example to .env and set OPENAI_API_KEY to enable the AI Assistant
cp .env.example .env

# Build and start all 3 containers (postgres, backend, frontend)
docker compose up --build -d
```
- **Web App:** `http://localhost:5173`
- **Swagger API Docs:** `http://localhost:8080/swagger-ui.html`

### Option 2: Local Development (H2 Embedded Database)
Requires **JDK 21+** and **Node.js 20+**.
```bash
# Terminal 1 — Backend (port 8080, auto-runs Flyway V1–V6 & sample DataSeeder)
cd backend
./mvnw spring-boot:run

# Terminal 2 — Frontend (port 5173)
cd frontend
npm install
npm run dev
```
*(Windows users can also run `.\run-local.ps1` / `.\stop-local.ps1`. See [TUTORIAL.md](TUTORIAL.md) for detailed instructions.)*

### Default Demo Accounts *(Password: `123456`)*
- **Admin:** `admin`
- **Accountant:** `ketoan`
- **Resident:** `resident`

---

## Team & My Contributions

Developed by **Group 13 — HUST SoICT (`IT4082`, 2026.1)** (5 members).

**My Role — Nguyen Quoc Khanh (Database & Backend Developer):**
- Designed the **30-table relational database schema (ERD)**, table specifications, integrity constraints, and **Flyway migrations (`V1`–`V6`)**.
- Implemented the backend logic and REST APIs for **Resident Self-Registration & Admin Approval** (Flyway `V2`, Spring Boot, Spring Security, status workflow `PENDING/APPROVED/REJECTED`, 1-to-1 resident profile linking, and audit logging).
- Co-authored the software engineering report covering project planning, system architecture, and database design.