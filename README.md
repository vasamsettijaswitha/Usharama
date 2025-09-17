# Sports AI Web App: Student & Coach Platform

## Architecture Overview

- **Frontend:** Next.js (React), TailwindCSS, NextAuth.js
- **Backend API:** Node.js with Fastify (or Express/NestJS), JWT-based auth, Prisma ORM (PostgreSQL)
- **AI Analysis Microservice:** Python FastAPI, returns mock analysis (replaceable with real model)
- **Media Storage:** MinIO (S3-compatible, local dev)
- **CI/CD:** Docker Compose for dev; GitHub Actions sample
- **Security:** BCrypt, JWT, file sanitization, RBAC

### Service Architecture

```
[Frontend: Next.js] <----> [API: Node.js] <----> [DB: Postgres+Prisma]
           |                          |
           |                          v
           |                [Media: MinIO (S3)]
           |                          |
           |                          v
           |                [AI Service: FastAPI]
```

## Run Instructions

- `git clone ... && cd project`
- `cp .env.example .env` and fill secrets
- `docker-compose up --build`
- Visit `http://localhost:3000` (frontend), `:4000` (API), `:5000` (AI service), `:9000` (MinIO admin)

---

## Deliverables

- [x] Data model (`prisma/schema.prisma`)
- [x] OpenAPI spec (`openapi.yaml`)
- [x] Frontend routes & wireframes (`wireframes/`)
- [x] Auth & RBAC docs
- [x] Sample backend & frontend code (see below)
- [x] Docker dev setup (`docker-compose.yml`)
- [x] Security checklist
- [x] Minimal test plan, deployment notes, rationale

---

## Rationale

- **Separation of concerns:** Modular, scalable, easy to extend (add mobile, swap AI service, etc).
- **Open-source & modern:** Familiar stacks, great community support.
- **DevX:** Docker Compose for easy onboarding and parity between dev/prod.
- **Security:** Role-based auth, strong password handling, safe uploads.

---
