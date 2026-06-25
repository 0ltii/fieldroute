# FieldRoute

Field service dispatch platform built during internship at Genpact (2026).

Handles technician scheduling, job assignment, and real-time dispatch for field operations.

---

### Stack

| Layer | Tech |
|---|---|
| Frontend | React, TypeScript, Tailwind CSS |
| Backend | FastAPI (Python) |
| Database | PostgreSQL |
| Infrastructure | Docker, Docker Compose |

---

### Features

- Job creation and technician assignment
- Real-time dispatch board
- Route and schedule management
- REST API with FastAPI + PostgreSQL

---

### Local setup

```bash
# Clone the repo
git clone https://github.com/0ltii/fieldroute

# Start with Docker
docker compose up --build
```

Frontend runs on `localhost:3000`, API on `localhost:8000`.

---

### Context

Built as part of a 6-person team at Genpact. Managed sprint work via Kanban — responsible for frontend components, API integration, and Docker configuration.
