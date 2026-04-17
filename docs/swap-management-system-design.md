# Swap Management System for College Students

## 1) Overview

The **Swap Management System** is a web application where students can request swaps (class, hostel, lab), and Admin/HOD users can review and decide each request.

### Core goals
- Secure login for students and admins
- Easy request submission and tracking
- Reliable approval workflow
- Audit-friendly logging for transparency
- Scalable backend and database design

---

## 2) System Architecture

### High-level architecture

```mermaid
flowchart LR
    U[Student/Admin Browser] --> FE[Frontend SPA\nReact]
    FE -->|HTTPS REST API| BE[Backend API\nNode.js + Express]
    BE --> DB[(MySQL/PostgreSQL)]
    BE --> CACHE[(Redis - optional)]
    BE --> LOGS[(Audit Logs)]
    BE --> NOTIF[Email/SMS/In-app Notifications]
```

### Layered architecture

1. **UI Layer**
   - Student dashboard
   - Swap request forms
   - Admin/HOD review panel

2. **Frontend Layer**
   - Route handling and navigation
   - Form validation
   - Token/session management
   - State management (Redux Toolkit / React Query)

3. **Backend Layer**
   - Authentication and authorization
   - Request lifecycle management
   - Approval/rejection business rules
   - Logging and notification triggers

4. **Data Layer**
   - Users, roles, swap requests, action logs
   - Indexes for fast status/search operations
   - Partitioning/archive options for long-term scaling

---

## 3) End-to-End Workflow

### Student flow
1. Student logs in.
2. Student opens "Create Swap Request".
3. Student fills swap details (type, current allocation, desired allocation, reason, evidence).
4. Frontend validates and sends request to backend.
5. Backend validates, stores request as **Pending**, and writes audit log.
6. Student sees request in dashboard with current status.

### Admin/HOD flow
1. Admin logs in to admin panel.
2. Admin views pending requests with filters (department, date, type).
3. Admin opens a request and reviews details.
4. Admin selects **Approve** or **Reject** and adds remarks.
5. Backend updates status and writes action log.
6. Student dashboard reflects updated status instantly (polling/WebSocket).

---

## 4) Flow Diagram

```mermaid
flowchart TD
    A[User Login] --> B{Role?}
    B -->|Student| C[Create Swap Request]
    C --> D[Frontend Validation]
    D --> E[POST /api/swaps]
    E --> F[Backend Validation]
    F --> G[(Store Request: Pending)]
    G --> H[Notify Admin Queue]
    H --> I[Admin Reviews Request]
    I --> J{Decision}
    J -->|Approve| K[Update Status: Approved]
    J -->|Reject| L[Update Status: Rejected]
    K --> M[Write Audit Log]
    L --> M
    M --> N[Notify Student]
    N --> O[Student Dashboard Updated]

    B -->|Admin/HOD| I
```

---

## 5) Database Schema

## Recommended DB
- **Primary choice:** PostgreSQL (strong relational features, indexing, JSON fields)
- **Alternative:** MySQL 8+

### Main entities

#### `users`
- `id` (PK, UUID or BIGINT)
- `college_id` (unique)
- `full_name`
- `email` (unique)
- `password_hash`
- `role` (ENUM: `STUDENT`, `ADMIN`, `HOD`)
- `department_id` (FK)
- `is_active` (boolean)
- `created_at`, `updated_at`

#### `departments`
- `id` (PK)
- `name`
- `code` (unique)
- `created_at`

#### `swap_requests`
- `id` (PK)
- `student_id` (FK -> users.id)
- `swap_type` (ENUM: `CLASS`, `HOSTEL`, `LAB`)
- `current_slot` (text/json)
- `requested_slot` (text/json)
- `reason` (text)
- `attachment_url` (nullable)
- `status` (ENUM: `PENDING`, `APPROVED`, `REJECTED`)
- `reviewed_by` (FK -> users.id, nullable)
- `review_comment` (nullable)
- `created_at`, `updated_at`, `reviewed_at`

#### `swap_request_logs`
- `id` (PK)
- `swap_request_id` (FK -> swap_requests.id)
- `actor_id` (FK -> users.id)
- `action` (ENUM: `CREATED`, `UPDATED`, `APPROVED`, `REJECTED`, `COMMENTED`)
- `old_status` (nullable)
- `new_status` (nullable)
- `remarks` (nullable)
- `metadata` (JSONB)
- `created_at`

#### `sessions` (if stateful auth)
- `id` (PK)
- `user_id` (FK)
- `refresh_token_hash`
- `ip_address`, `user_agent`
- `expires_at`, `created_at`

### Indexing strategy
- `swap_requests(status, created_at)` for pending queue
- `swap_requests(student_id, created_at)` for student dashboard
- `swap_requests(swap_type, status)` for admin filtering
- `swap_request_logs(swap_request_id, created_at)` for audit trails

### Data integrity rules
- Only `ADMIN/HOD` can change request status.
- Status transition rule: `PENDING -> APPROVED/REJECTED` only.
- `reviewed_by` and `reviewed_at` required when not `PENDING`.

---

## 6) Modules and Responsibilities

## UI Module
- **Student Dashboard**
  - My requests list
  - Status chips (Pending/Approved/Rejected)
  - Submission date, admin remarks
- **Request Form**
  - Swap type selector
  - Current vs requested details
  - Reason and attachment
- **Admin Panel**
  - Pending queue
  - Detail drawer/page
  - Approve/Reject actions with comments

## Frontend Module
- React SPA with route guards
- Form validation (React Hook Form + Zod)
- API service layer (Axios/fetch wrapper)
- Real-time or interval refresh for status updates

## Backend Module
- Authentication endpoints (`/auth/login`, `/auth/refresh`, `/auth/logout`)
- Swap endpoints:
  - `POST /swaps`
  - `GET /swaps/me`
  - `GET /admin/swaps?status=PENDING`
  - `PATCH /admin/swaps/:id/decision`
- Role-based middleware
- Centralized validation and error handling

## Admin/HOD Module
- Dedicated admin authorization scope
- Request verification checklist
- Approve/Reject decision API
- Decision logging and optional notification dispatch

---

## 7) Authentication & Security Design

- Password hashing: **Argon2** (or bcrypt with strong cost factor)
- JWT access token + refresh token (or secure server sessions)
- RBAC: `STUDENT`, `ADMIN`, `HOD`
- HTTPS enforced
- Input validation and sanitization
- SQL injection prevention via parameterized queries/ORM
- CSRF protection (if cookie auth)
- Rate limiting on auth and sensitive endpoints
- Audit logging for all admin actions

---

## 8) Status Tracking Model

### Status values
- **Pending**: Submitted, waiting for review
- **Approved**: Accepted by admin/HOD
- **Rejected**: Denied with optional reason

### Tracking behavior
- Every status change creates a log entry
- Student dashboard shows latest status + last updated time
- Optional notifications on status changes (email/in-app)

---

## 9) Technology Stack Recommendation

- **Frontend:** React + TypeScript + React Router + Tailwind/Material UI
- **Backend:** Node.js + Express (or NestJS for structured architecture)
- **Database:** PostgreSQL (preferred) / MySQL
- **ORM:** Prisma or Sequelize/TypeORM
- **Auth:** JWT + Refresh Token + RBAC middleware
- **Caching/Queue (optional):** Redis + BullMQ
- **Deployment:** Docker, Nginx, CI/CD (GitHub Actions)
- **Monitoring:** Winston/Pino logs + Prometheus/Grafana (optional)

---

## 10) Sample UI Design Ideas

### A) Student Dashboard
- Header with profile + logout
- "Create New Swap Request" button
- Cards/table showing:
  - Request ID
  - Type (Class/Hostel/Lab)
  - Submitted Date
  - Status badge color:
    - Pending = amber
    - Approved = green
    - Rejected = red
  - Action: "View Details"

### B) Create Swap Request Page
- Step 1: Select swap type
- Step 2: Fill current and requested slots
- Step 3: Add reason + upload support docs
- Step 4: Review and submit
- Inline validation errors and confirmation toast

### C) Admin Panel
- Left sidebar: filters (status/type/department/date)
- Main table: pending requests
- Right detail pane:
  - Student details
  - Request details
  - History/log timeline
  - Buttons: **Approve** / **Reject**
  - Mandatory comment field (optional but recommended)

### D) Mobile responsiveness
- Card-based request list for small screens
- Sticky action buttons for admin decisions
- Compact status chips and timeline

---

## 11) Scalability Considerations

- Read-heavy optimization with indexed status queries
- Pagination and server-side filtering for admin queue
- Background jobs for notifications
- Archival strategy for old logs/requests
- Horizontal scaling for backend behind load balancer
- DB connection pooling and query performance monitoring

---

## 12) Suggested Milestones

1. **MVP**
   - Auth + student request submission + admin decision + status display
2. **V2**
   - Notifications, advanced filters, richer logs
3. **V3**
   - Analytics dashboard, SLA tracking, role hierarchy expansion

---

## 13) API Contract Snapshot (Example)

### Create request
`POST /api/swaps`

```json
{
  "swapType": "HOSTEL",
  "currentSlot": "Block A - Room 204",
  "requestedSlot": "Block C - Room 118",
  "reason": "Medical accessibility"
}
```

### Admin decision
`PATCH /api/admin/swaps/{id}/decision`

```json
{
  "decision": "APPROVED",
  "comment": "Verified with hostel office"
}
```

---

This design ensures secure authentication, clear request lifecycle tracking, robust admin governance, and scalable architecture suitable for a college environment.
