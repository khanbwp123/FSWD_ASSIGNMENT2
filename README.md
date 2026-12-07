# FixFlow — Campus Maintenance & Service Dispatch System

**Course:** Full Stack Web Development (CS-301) — Fall 2026, Assignment 2  
**Campus:** Air University Islamabad Campus  
**Roll Number:** 241921  
**Tested Runtime:** Node.js `v26.14.0`, NestJS `^10.4.15`, TypeScript `^5.7.2`

---

## 1. Setup & Commands

1. **Install dependencies:**
   ```bash
   npm install
   ```
2. **Configure environment:**
   Copy `.env.example` to `.env` and set a strong `JWT_SECRET` (optional for local dev; defaults are provided for dev convenience, never commit `.env`).
   ```bash
   cp .env.example .env
   ```
3. **Seed demonstration data (standalone command):**
   ```bash
   npm run seed
   ```
4. **Start the API server:**
   ```bash
   npm run start:dev
   ```
   Base URL: `http://localhost:3000/api`
5. **Run the full E2E, concurrency, and storage-replacement test suite:**
   ```bash
   npm run test:e2e
   ```
6. **Run the custom storage provider replacement demo:**
   ```bash
   npm run demo:fake-store
   ```

---

## 2. Demonstration Accounts (Seeded)

All seeded demonstration accounts use password: `Password123!`

| Role | Full Name | Email | Supported Categories |
| :--- | :--- | :--- | :--- |
| `REQUESTER` | Ayesha Khan | `ayesha.requester@air.edu.pk` | — |
| `REQUESTER` | Bilal Ahmed | `bilal.requester@air.edu.pk` | — |
| `TECHNICIAN` | Usman Tariq | `usman.tech@air.edu.pk` | Electrical (1), IT Support (3) |
| `TECHNICIAN` | Hamza Raza | `hamza.tech@air.edu.pk` | Plumbing (2), Furniture (4) |
| `TECHNICIAN` | Saad Mahmood | `saad.tech@air.edu.pk` | IT Support (3), Furniture (4) |
| `DISPATCHER` | Zainab Malik | `zainab.dispatcher@air.edu.pk` | — |

**Seeded Categories:** `1: Electrical`, `2: Plumbing`, `3: IT Support`, `4: Furniture`.

---

## 3. API Endpoints & Sample Payloads

All routes are prefixed with `/api`. Protected routes require `Authorization: Bearer <accessToken>`. All successful JSON responses are wrapped as `{ "success": true, "data": ..., "requestId": "<uuid>" }` and include the `X-Request-Id` header.

### Auth
- `POST /api/auth/register` (Public — always creates `REQUESTER`, `201`):
  ```json
  { "fullName": "Sara Ali", "email": "sara.new@air.edu.pk", "password": "SecurePass1" }
  ```
- `POST /api/auth/login` (Public — `200`):
  ```json
  { "email": "ayesha.requester@air.edu.pk", "password": "Password123!" }
  ```

### Categories
- `GET /api/categories` (Authenticated — lists active categories, `200`)
- `POST /api/categories` (`DISPATCHER` — `201`):
  ```json
  { "name": "HVAC", "description": "Air conditioning and ventilation maintenance", "active": true }
  ```
- `PATCH /api/categories/:id` (`DISPATCHER` — `200`):
  ```json
  { "active": false }
  ```

### Service Requests & Workflow
- `POST /api/requests` (`REQUESTER` — max 5 active requests, `201`):
  ```json
  {
    "title": "Broken smartboard cable in Room 105",
    "description": "The USB-C display cable is frayed and does not project to the smartboard.",
    "categoryId": 3,
    "building": "Academic Block A",
    "room": "A-105",
    "priority": "HIGH"
  }
  ```
- `GET /api/requests` (Authenticated, role-scoped — supports `search`, `categoryId`, `status`, `priority`, `page` [default 1], `limit` [default 10, max 50], `200`)
- `GET /api/requests/:id` (Scoped owner / assigned technician / dispatcher — returns request, active assignment, chronological status history, and feedback, `200`)
- `PATCH /api/requests/:id` (Owning `REQUESTER`, `OPEN` only — `200`)
- `POST /api/requests/:id/cancel` (Owning `REQUESTER`, `OPEN` -> `CANCELLED`, `200`)
- `POST /api/requests/:id/assign` (`DISPATCHER`, `OPEN` -> `ASSIGNED`, max 3 active jobs per tech, `200`):
  ```json
  { "technicianId": 3 }
  ```
- `POST /api/requests/:id/start` (Assigned `TECHNICIAN`, `ASSIGNED` -> `IN_PROGRESS`, `200`)
- `POST /api/requests/:id/resolve` (Assigned `TECHNICIAN`, `IN_PROGRESS` -> `RESOLVED`, `200`):
  ```json
  { "resolutionNote": "Replaced damaged USB-C cable and verified 4K display output." }
  ```
- `POST /api/requests/:id/close` (Owning `REQUESTER`, `RESOLVED` -> `CLOSED`, `200`)
- `POST /api/requests/:id/reopen` (Owning `REQUESTER`, `RESOLVED` -> `OPEN`, clears assignment, `200`):
  ```json
  { "reason": "Display flickers again after 10 minutes of use." }
  ```
- `POST /api/requests/:id/feedback` (Owning `REQUESTER`, `CLOSED` only, one per request, `201`):
  ```json
  { "rating": 5, "comment": "Fast and reliable repair." }
  ```

### Dashboards
- `GET /api/dashboard` (Authenticated — returns role-specific counts, technician workload, and average ratings rounded to 2 decimal places, `200`)

---

## 4. Storage-Reset Behavior & Limitations

- **In-memory storage (`InMemoryFixFlowStore`)**: Data is stored in memory behind the `FIXFLOW_STORE` injection token. Restarting the server resets all data and re-seeds the initial demonstration dataset when `SEED_ON_BOOT=true`. Calling `SeedService.resetAndSeed()` clears all collections and resets ID sequences to `1`.
- **Postman Collection:** Located in `postman/FixFlow.postman_collection.json` and `postman/FixFlow.postman_environment.json`.
- **Architecture & Lifecycle Evidence:** See `docs/ARCHITECTURE_AND_LIFECYCLE.md`.
- **AI Assistance Acknowledgement:** AI coding assistance was used to scaffold boilerplate, structure DTO validation, and draft the automated test suite; all business rules, architecture, and verification outputs were reviewed and tested locally.
