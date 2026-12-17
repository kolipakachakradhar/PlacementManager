# PlacementManager — Phase 2

Campus Placement Eligibility, Multi-Company Drive Allocation, Multi-Stage Offer Choice, and Waitlist Cascade System built with Node.js, Express, MongoDB/Mongoose, Bootstrap 5.3.3, and Vanilla JavaScript.

---

## 1. Quick Start

### Prerequisites
- Node.js >= 18.11 (tested on Node 24)
- MongoDB Atlas or MongoDB Replica Set URI (required for Mongoose transactions)

### Setup
1. Install dependencies:
   ```bash
   npm install
   ```
2. Create `.env` from `.env.example` and provide your MongoDB connection string:
   ```env
   PORT=3000
   NODE_ENV=development
   MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/placementmanager?retryWrites=true&w=majority
   ```
3. Seed sample students and placement drives:
   ```bash
   npm run seed
   ```
4. Start the server:
   ```bash
   npm start
   # or auto-reload during development:
   npm run dev
   ```
5. Run tests:
   ```bash
   npm test
   ```

The server validates `MONGODB_URI`, connects to MongoDB first, and only begins listening after a successful database connection.

---

## 2. Key Features

### Core Infrastructure & Hard Rules
- **Atomic Transactions & Retries (`backend/services/mutationService.js`)**: `runMutation(req, callback)` wraps mutations in `session.withTransaction(...)` with snapshot/majority concerns.
- **Safe Retries / Idempotency (`backend/models/IdempotencyKey.js`, `backend/services/idempotencyService.js`)**: `Idempotency-Key` header uses unique-index atomic reservation (`IN_PROGRESS` → `COMPLETED`) and SHA-256 canonical request hashing to replay identical requests and reject mismatched payloads with `409 IDEMPOTENCY_CONFLICT`.
- **Audit Trail (`backend/models/AuditLog.js`, `backend/services/auditService.js`)**: Every `CREATE`, `UPDATE`, and `DELETE` records `collection`, `recordId`, `action`, `oldValue`, `newValue`, `time` in `auditlogs` within the active transaction session.
- **Soft Delete (`isDeleted: true`)**: Deleted students and drives are hidden from queries and aggregation reports. Soft-deleting a placed/offered student automatically releases their seat and promotes the next eligible unplaced waitlisted candidate.
- **MongoDB Aggregation Reports (`backend/services/reportService.js`)**: `GET /api/v1/dashboard` and `GET /api/v1/reports/departments` compute counts, eligibility, rankings, and department averages via MongoDB `$match`, `$addFields`, `$facet`, `$group`, `$sum`, `$avg`, `$sort`, `$project`.
- **Performance Indexes**: Partial unique index on active `Student.id`, `{ cgpa: -1, aptitude: -1 }` query index, and `{ isDeleted: 1, department: 1 }` index (verified via `node backend/scripts/explainIndexes.js`).

### Multi-Company Drives, Offer Choice & Waitlist Cascade
- **Company Location, Work Mode & Time Slots**: Drives store `location`, `workMode` (`ONSITE | HYBRID | REMOTE`), `driveDate`, `timeSlot` (`HH:MM-HH:MM`), `ctcLpa`, `seats`, `priority`, `criteria` (including `maxBacklogs`, `minTenth`, `minTwelfth`, `allowedDepartments`), and custom `weights`.
- **6-State Offer Lifecycle**:
  - `SHORTLISTED` (attending interview; students can be shortlisted for multiple drives simultaneously)
  - `OFFERED` (cleared interview; student can hold multiple offers and choose by location/role/CTC)
  - `ACCEPTED` (final 1 locked offer; auto-declines all other active offers/shortlists/waitlists for that student and triggers waitlist promotion)
  - `DECLINED` (refused by student for location/role preference; increments `declineCount` and promotes next eligible unplaced waitlisted student)
  - `REJECTED` (failed interview round; student's other active drives remain intact)
  - `WAITLISTED` (queued in rank order; skips anyone already placed or debarred/opted out)
- **Additional Policies**:
  - **Concurrent Last-Seat Protection**: `acceptOffer` checks seat capacity inside `runMutation`; concurrent last-seat accepts return `409 LIMIT_REACHED` to the loser.
  - **Max Decline Policy**: Warns at 2 declines and marks student `DEBARRED` on the 3rd decline, releasing remaining active entries.
  - **Optional Dream-Offer Upgrade**: Strict single-offer lock by default (`409 DUPLICATE`); passing `{ "allowDreamUpgrade": true }` when `newCTC >= 2 × currentCTC` allows upgrading and releases the lower offer.
  - **Same-Day Time Clash Detection**: Detects overlapping `driveDate` + `timeSlot` across active `SHORTLISTED`/`OFFERED` entries (back-to-back slots do not clash).

*(Note: At runtime, companies and allocation state are stored in the `shortliststates` collection under keys `company:<CODE>` and `allocations`, while `Company.js`, `Shortlist.js`, and `AllocationLock.js` provide schema definitions.)*

---

## 3. API Endpoints (`/api/v1`)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/health` | Server & database connectivity status |
| `GET` | `/api/v1/dashboard` | MongoDB aggregation dashboard snapshot |
| `GET` | `/api/v1/reports/departments` | Overall & department-wise counts and averages |
| `GET` | `/api/v1/auditlogs` | Chronological audit logs (`?recordId=<objectId \| studentId>`) |
| `GET` | `/api/v1/students` | List active students (`?search=`) with computed eligibility & active offer info |
| `GET` | `/api/v1/students/:id` | Get single student |
| `POST` | `/api/v1/students` | Create student (supports `Idempotency-Key`) |
| `PATCH` | `/api/v1/students/:id` | Update student & reconcile eligibility |
| `DELETE` | `/api/v1/students/:id` | Soft-delete student & auto-promote vacated waitlist seats |
| `POST` | `/api/v1/students/import` | Bulk import returning `{ added, rejected: [{ id, reason }] }` |
| `POST` | `/api/v1/import` | Idempotent Phase 1 LocalStorage migration |
| `GET` | `/api/v1/companies` | List drives with seat fill counts |
| `GET` | `/api/v1/companies/:id` | Get drive details |
| `GET` | `/api/v1/companies/:id/eligible` | Ranked eligible & ineligible preview for a drive |
| `GET` | `/api/v1/companies/:id/export` | Download company eligible or shortlisted/allocated candidates as CSV (`?type=eligible\|shortlisted`) |
| `POST` | `/api/v1/companies` | Create placement drive |
| `PATCH` | `/api/v1/companies/:id` | Update placement drive |
| `DELETE` | `/api/v1/companies/:id` | Soft-delete placement drive |
| `GET` | `/api/v1/shortlists` | Multi-company allocations, waitlists, history, and time clashes |
| `GET` | `/api/v1/shortlists/export` | Download multi-company shortlists as CSV (`?companyCode=` optional) |
| `GET` | `/api/v1/reports/departments/export` | Download department eligibility report as CSV |
| `POST` | `/api/v1/shortlists/allocate` | Priority-ordered atomic seat allocation + waitlist queueing |
| `POST` | `/api/v1/shortlists/drive-shortlist` | Shortlist eligible candidates for a drive interview (multi-drive) |
| `PATCH` | `/api/v1/shortlists/:id/offer` | Mark shortlisted/waitlisted candidate as `OFFERED` |
| `PATCH` | `/api/v1/shortlists/:id/accept` | Accept 1 offer, auto-decline others, promote waitlist (`allowDreamUpgrade` optional) |
| `PATCH` | `/api/v1/shortlists/:id/decline` | Decline offer with reason, track declines, promote waitlist |
| `PATCH` | `/api/v1/shortlists/:id/reject` | Mark candidate `REJECTED` in interview |
| `PATCH` | `/api/v1/shortlists/:id/withdraw` | Withdraw accepted/offered seat & promote waitlist |
| `GET` | `/api/v1/eligibility` | Base eligibility list |
| `GET/POST/DELETE` | `/api/v1/shortlist*` | Legacy Phase 1 shortlist compatibility endpoints |

A ready-to-import Postman collection is included in [postman_collection.json](file:///c:/Users/SUSHMA%20SHYAMALA/Downloads/PlacementManager/postman_collection.json).

---

## 4. Application Architecture — DOM and Runtime View

### 4.1 End-to-end architecture

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│                              PLACEMENT MANAGER                               │
├──────────────────────────────────────────────────────────────────────────────┤
│ USER / BROWSER                                                              │
│                                                                              │
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────────────────────┐  │
│  │ Dashboard       │  │ Students        │  │ Drives & Shortlisting        │  │
│  │ index.html      │  │ students.html   │  │ shortlist.html               │  │
│  │ dashboard.js    │  │ students.js     │  │ shortlist.js                 │  │
│  │                 │  │ migration.js    │  │                              │  │
│  │ KPIs, reports,  │  │ CRUD, search,   │  │ drives, eligibility, offers, │  │
│  │ ranking, export │  │ import, audits  │  │ waitlist, allocation, export │  │
│  └────────┬────────┘  └────────┬────────┘  └──────────────┬───────────────┘  │
│           └────────────────────┼───────────────────────────┘                  │
│                                ▼                                             │
│                     ┌───────────────────────┐                                │
│                     │ js/api.js             │                                │
│                     │ Shared Fetch client   │                                │
│                     │ JSON + CSV downloads  │                                │
│                     └───────────┬───────────┘                                │
└─────────────────────────────────┼────────────────────────────────────────────┘
                                  │ Same-origin HTTP: /api/v1/*
                                  ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ NODE.JS / EXPRESS SERVER                                                     │
│                                                                              │
│  server.js ──► MongoDB connect ──► app.js ──► static pages + REST API         │
│                                          │                                   │
│                                          ▼                                   │
│  Request pipeline: JSON parser → request logger → idempotency → router        │
│                                          │                                   │
│             ┌────────────────────────────┼────────────────────────────┐      │
│             ▼                            ▼                            ▼      │
│   Student / Import              Company / Shortlist          Dashboard/Audit │
│   controllers                   controllers                  controllers     │
│             └────────────────────────────┼────────────────────────────┘      │
│                                          ▼                                   │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ DOMAIN SERVICES                                                        │  │
│  │ eligibility + ranking │ shortlist rules │ reports/aggregation          │  │
│  │ transactions          │ idempotency     │ audit trail │ CSV generation │  │
│  └──────────────────────────────────────┬─────────────────────────────────┘  │
│                                         ▼                                    │
│                         Mongoose models / data access                         │
└─────────────────────────────────────────┬────────────────────────────────────┘
                                          │ Transactional reads/writes
                                          ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ MONGODB / ATLAS REPLICA SET                                                  │
│                                                                              │
│  students          shortliststates           auditlogs       idempotencykeys │
│  student profile   drives + allocations      before/after    retry/replay    │
│  eligibility data  waitlists + legacy state  history         response cache  │
└──────────────────────────────────────────────────────────────────────────────┘
```

The browser owns rendering and user interaction. Express owns validation and use-case orchestration. Domain services own placement rules. MongoDB is the system of record. The same Express application serves the frontend and the API, so no separate frontend server is required.

### 4.2 Frontend DOM structure

```text
PlacementManager browser application
│
├── Shared page shell — dashboard.js
│   ├── #app-navbar
│   │   └── Dashboard | Students | Shortlist navigation
│   ├── #pageMessage
│   │   └── success / warning / error alerts
│   └── #app-footer
│
├── index.html  [body data-page="dashboard"]
│   ├── #companySelector
│   ├── #companyCriteriaList
│   ├── KPI cards
│   │   ├── #totalStudents
│   │   ├── #eligibleCount
│   │   ├── #ineligibleCount
│   │   └── #shortlistedCount
│   ├── #companyAllocationsContainer
│   ├── #rankedTableBody
│   ├── #ineligibleTableBody
│   └── #departmentTableBody
│       └── dashboard.js → api.js → dashboard/company/shortlist/report endpoints
│
├── students.html  [body data-page="students"]
│   ├── #studentForm
│   │   └── identity + academics + assessments + preferences
│   ├── #bulkImportInput / #runBulkImportBtn
│   ├── #studentSearch / #studentTableBody
│   ├── #editStudentModal
│   ├── #auditModal
│   └── #migrationModal
│       ├── students.js → api.js → /students and /auditlogs
│       └── migration.js → legacy LocalStorage → POST /import
│
└── shortlist.html  [body data-page="shortlist"]
    ├── #shortlistWorkspaceTabs
    │   ├── #drives-preview-pane
    │   │   ├── #companyDrivesGrid
    │   │   ├── #eligibleTableBody
    │   │   └── #rejectedTableBody
    │   └── #allocations-pane
    │       └── #allocatedTablesContainer
    ├── #companyModal
    │   └── drive, criteria, weights, seats, priority, date/time
    └── #shareCompanyModal
        └── shortlist.js → api.js → /companies and /shortlists
```

All DOM content is rendered with native JavaScript. Bootstrap 5.3.3 supplies layout, components, modals, and responsive styling. The shared API client unwraps the standard `{ success, data }` response, normalizes errors, attaches optional idempotency keys, and handles CSV downloads.

### 4.3 Backend component structure

```text
backend/
│
├── server.js
│   └── load environment → validate configuration → connect MongoDB → listen
│
├── app.js
│   ├── serve index.html, students.html, shortlist.html
│   ├── serve /css and /js
│   ├── mount /api/v1
│   └── central 404 and error handler
│
├── routes/
│   ├── dashboardRoutes.js ──► dashboardController.js
│   ├── studentRoutes.js   ──► studentController.js
│   ├── importRoutes.js    ──► importController.js
│   ├── companyRoutes.js   ──► companyController.js
│   ├── shortlistRoutes.js ──► shortlistController.js
│   └── auditRoutes.js     ──► auditController.js
│
├── services/
│   ├── eligibilityService.js ──► criteria, scores, ranks, rejection reasons
│   ├── shortlistService.js   ──► legacy shortlist capacity and reconciliation
│   ├── reportService.js      ──► dashboard/department aggregation pipelines
│   ├── mutationService.js    ──► MongoDB transaction boundary
│   ├── idempotencyService.js ──► reserve, hash, replay, complete
│   └── auditService.js       ──► immutable mutation history
│
├── middleware/
│   ├── validateStudent.js
│   ├── idempotency.js
│   ├── requestLogger.js
│   └── errorHandler.js
│
└── models/
    ├── Student.js
    ├── ShortlistState.js
    ├── AuditLog.js
    └── IdempotencyKey.js

Reference schemas also exist for Company, Shortlist, and AllocationLock.
The active controllers store drive and allocation data in ShortlistState.
```

### 4.4 Request and transaction flow

```text
User action
    │
    ▼
DOM event handler
    │
    ▼
api.js Fetch request
    │
    ▼
Express middleware
    ├── parse JSON
    ├── log request
    └── check Idempotency-Key
            │
            ├── completed identical request ──► return cached response
            └── new request
                    │
                    ▼
            Router → validation → controller
                    │
                    ▼
              runMutation()
                    │
                    ├── reserve idempotency key
                    ├── begin MongoDB transaction
                    ├── enforce domain rules
                    ├── write business data
                    ├── write audit log
                    ├── save completed response
                    └── commit or roll back everything
                            │
                            ▼
                { success: true, data: ... }
                            │
                            ▼
                  DOM is rendered again
```

Read-only endpoints use normal queries or MongoDB aggregation pipelines. Create, update, delete, allocation, and offer-lifecycle endpoints use transactions with snapshot reads and majority writes. This requires MongoDB Atlas or another replica-set deployment.

### 4.5 MongoDB runtime document layout

```text
MongoDB
│
├── students
│   └── id, name, department, semester, CGPA, backlogs,
│       aptitude, coding, communication, 10th/12th,
│       preferredLocations, placementStatus, declineCount, isDeleted
│
├── shortliststates
│   ├── key = "placement-default"
│   │   └── Phase 1-compatible shortlist IDs, limit, revision
│   ├── key = "company:<CODE>"
│   │   └── company, role, location, work mode, CTC, seats, priority,
│   │       date/time, eligibility criteria, score weights, status
│   └── key = "allocations"
│       └── metadata.items[]
│           └── studentId, companyCode, score, rank, lifecycle status,
│               reason, timestamps, soft-delete flag
│
├── auditlogs
│   └── collection, recordId, action, oldValue, newValue, time
│
└── idempotencykeys
    └── key, method, path, SHA-256 requestHash,
        IN_PROGRESS/COMPLETED, statusCode, cached response
```

### 4.6 Core placement flow

```text
Active student
    │
    ├── fails company criteria ─────────────────────────► INELIGIBLE
    │
    └── passes criteria
            │
            ├── Drive interview flow ───────────────────► SHORTLISTED
            │                                                │
            │                                                ├── pass ─► OFFERED
            │                                                └── fail ─► REJECTED
            │
            └── Priority allocation
                    ├── seat available ─────────────────► SELECTED
                    └── seat unavailable ───────────────► WAITLISTED
                                                             │
                               seat released ────────────────┘
                                                             ▼
                                                          OFFERED
                                                             │
                                      ┌──────────────────────┼─────────────────┐
                                      ▼                      ▼                 ▼
                                  ACCEPTED                DECLINED         WITHDRAWN
                                      │                      │                 │
                                      │                      └──────┬──────────┘
                                      │                             ▼
                                      │                    promote next valid
                                      │                    waitlisted student
                                      │
                                      └── auto-decline every other active entry

Important rules
├── Rank: weighted score descending → CGPA descending → student ID ascending
├── One final accepted/selected placement per student
├── Optional dream upgrade: new CTC must be at least 2× current CTC
├── Third offer decline: student becomes DEBARRED
├── Concurrent last-seat acceptance: one winner; others receive 409
├── Same-day overlapping interview slots: time-clash warning
├── Student/company deletion: soft delete, preserve history
└── Released occupied seat: rank-ordered waitlist cascade
```

This view represents the code's actual runtime path: frontend DOM → shared API client → Express pipeline → controllers/services → Mongoose → MongoDB, with transactional audit and idempotency protection around mutations.
