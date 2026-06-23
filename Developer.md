## Analysis

Based on the provided **Project Documents** (User Stories/BRD, Technical Spec, Domain Knowledge) and the User Query, we are building an **end-to-end, production-grade Automated Job Application Platform** with secure authentication, user profile management, resume upload/storage, automated job matching (with local AI for resume customization), application submissions, audit/compliance, and supporting observability and DevOps.

The required architecture is **React (frontend) + FastAPI microservices (backend) + PostgreSQL + MinIO/Filesystem for resume files + Redis + Ollama local AI + ELK Stack + Docker Compose for deployment**. The primary users are job applicants (with RBAC for admin support) and the platform is self-hosted with open-source tools.

The following sections provide an end-to-end artifact/instruction file: directories, file purposes, coding/logic guidelines, infrastructure, and testing—suitable for an autonomous agent/dev team to build & deploy the platform.

---

## Directory Structure

```
project-root/
├── backend/
│   ├── user_service/
│   │   ├── main.py                # FastAPI app for user/profile API
│   │   ├── models.py              # SQLAlchemy models: User, Profile schema
│   │   ├── schemas.py             # Pydantic schemas for API validation
│   │   ├── auth.py                # OAuth2/JWT logic & RBAC/roles
│   │   ├── crud.py                # User/profile DB operations
│   │   ├── logging_utils.py       # Audit logging utils
│   │   ├── tests/
│   │   │   └── test_user.py       # Pytest for user CRUD, auth
│   │   └── Dockerfile
│   ├── resume_service/
│   │   ├── main.py                # FastAPI app for resume API (upload, download)
│   │   ├── storage.py             # Filesystem/MinIO integration
│   │   ├── models.py              # Resume metadata model (Postgres)
│   │   ├── schemas.py             # Resume API Pydantic schemas
│   │   ├── validation.py          # File type/size validation logic
│   │   ├── logging_utils.py       # Audit logging for resume uploads
│   │   ├── tests/
│   │   │   └── test_resume.py     # Pytest for resume endpoints
│   │   └── Dockerfile
│   ├── job_service/
│   │   ├── main.py                # FastAPI app for job APIs
│   │   ├── jobsync.py             # Scheduled job ingest from external APIs
│   │   ├── matching.py            # Job matching/business logic
│   │   ├── ai_customizer.py       # Ollama local AI resume customization
│   │   ├── models.py              # Job listing model, matching status
│   │   ├── schemas.py             # Pydantic schemas for Jobs/Matching
│   │   ├── logging_utils.py       # Audit logging for matches/customization
│   │   ├── tests/
│   │   │   └── test_matching.py   # Pytest for matching logic
│   │   └── Dockerfile
│   ├── application_service/
│   │   ├── main.py                # FastAPI app for application submission & status
│   │   ├── submission.py          # Submission logic & retry scheduler
│   │   ├── models.py              # Application status model
│   │   ├── schemas.py             # Application submission/status
│   │   ├── notifications.py       # Pub/Sub notifications (Redis)
│   │   ├── logging_utils.py       # Submission/audit logs
│   │   ├── tests/
│   │   │   └── test_submission.py # Pytest for applications
│   │   └── Dockerfile
│   ├── shared/
│   │   ├── db.py                  # Shared DB (PostgreSQL) connection & base
│   │   ├── config.py              # Shared config/env loader
│   │   ├── utils.py               # Common helpers
│   │   ├── pubsub.py              # Redis Pub/Sub wrapper
│   │   └── audit_log.py           # Centralized audit logging interface
│   ├── Dockerfile                 # Dev container
│   └── requirements.txt           # Python dependencies
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── LoginPage.jsx                # OAuth2 login UI
│   │   │   ├── UserProfileForm.jsx          # User profile form
│   │   │   ├── ResumeUpload.jsx             # Resume upload page
│   │   │   ├── JobDashboard.jsx             # Dashboard: matches/apps/status
│   │   │   ├── AdminAuditLog.jsx            # Admin: Audit log viewer
│   │   │   └── NotificationSnackbar.jsx     # Status/errors
│   │   ├── App.jsx
│   │   ├── api/
│   │   │   ├── auth.js                      # Auth/login/logout calls
│   │   │   ├── profile.js                   # Profile API calls
│   │   │   ├── resume.js                    # Resume upload/download
│   │   │   ├── jobs.js                      # Jobs/match API
│   │   │   └── application.js               # Application status API
│   │   ├── context/
│   │   │   ├── AuthContext.jsx
│   │   │   └── NotificationContext.jsx
│   │   ├── styles/
│   │   │   └── main.css
│   │   ├── App.test.jsx
│   │   └── index.js
│   ├── public/
│   │   └── index.html
│   ├── package.json
│   ├── .env
│   └── Dockerfile
├── deployments/
│   ├── docker-compose.yml         # All-in-one CI/CD Compose
│   ├── nginx/
│   │   ├── nginx.conf
│   │   └── Dockerfile
│   ├── ansible/
│   │   └── playbook.yml           # Infra setup (optional)
│   └── README.md
├── infra/
│   ├── postgres/
│   │   └── init.sql               # Schema initialization
│   ├── minio/
│   │   └── config/
│   ├── redis/
│   │   └── config/
│   └── elk/
│       ├── logstash.conf
│       ├── docker-compose-elk.yml
│       └── README.md
├── tests/
│   └── e2e/
│       ├── playwright.config.js
│       └── job_app_platform.spec.js
├── scripts/
│   ├── backup.sh                  # Backup/restore scripts
│   └── purge_data.py              # Data retention/purge scripts
├── .env.example                   # Sample env vars for local/dev
├── README.md
└── docs/
    ├── architecture.md
    ├── api.md
    ├── security.md
    └── user_guide.md
```

---

## Files to Create

### Backend Services

#### `user_service/main.py`

- FastAPI app that exposes `/auth/login`, `/users/me [GET|PUT]`.
- Integrates with `auth.py` for OAuth2/JWT.
- Handles role-based access control (see `auth.py`).
- Imports models and CRUD logic for profile management.
- Returns informative errors (as per Gherkin).
- Emits audit logs (login, profile change).

#### `user_service/models.py`

- SQLAlchemy models: `User`, `UserProfile`, with relationships.
- Fields: `userId (PK)`, `email`, `hashed_password`, `roles`, `profile fields`.

#### `user_service/schemas.py`

- Pydantic schema models for user and profile APIs.
- Input validation for all endpoints.

#### `user_service/auth.py`

- OAuth2/JWT middleware, login route, role-check dependencies.
- Rate limiting (e.g., via Memory store, or Redis if preferred).
- Session expiry/revocation, RBAC for all endpoints.

#### `user_service/crud.py`

- DB logic for CRUD: create/get/update user, manage profile associations.
- Secure password hashing.

#### `user_service/logging_utils.py`

- All login/profile actions logged with timestamp and user ID.

#### `resume_service/main.py`

- Exposes `/resumes [POST]`, `/resumes/me [GET]`.
- Auth middleware: only authenticated users can upload.
- Accepts/resumes PDF, DOCX only; <5MB.
- Duplicate uploads are rejected; allows single resume per user.
- On upload: store file (see `storage.py`), save metadata (Postgres), update audit logs.

#### `resume_service/validation.py`

- Checks file extension/mime content, enforce size (<5MB).
- Returns correct error strings as per user story.

#### `resume_service/storage.py`

- Pluggable local filesystem/MinIO client (choose via config/env).
- Functions: save, fetch, delete file given resumeId/userId.
- Integrates with `logging_utils.py`.

#### `resume_service/models.py`, `schemas.py`

- Resume metadata (userId, filePath, uploadedAt), pydantic validation.

#### `resume_service/logging_utils.py`

- All file operations logged with info: who, what, when.

#### `job_service/main.py`

- Expose: `/jobs/match [POST]`, scheduled job listings ingestion (see jobsync.py).
- Triggers job matching via `matching.py`.
- AI resume customization powered by `ai_customizer.py` (calls Ollama).
- User notifications via Redis pubsub or direct callback.

#### `job_service/jobsync.py`

- Scheduled sync job (e.g., using APScheduler).
- Calls external job board API, deduplicate, store in Postgres.
- Retry with exponential backoff, logs errors.

#### `job_service/matching.py`

- Loads user profiles + resumes, runs matching logic according to business rules.
- Matches jobs to user, triggers AI customization and creates matching records.

#### `job_service/ai_customizer.py`

- Communicates with local Ollama AI instance.
- For every user+job pair, produces tailored resumes.
- Retries on failure (up to 3), logs errors and success.

#### `job_service/models.py, schemas.py`

- Job, Matching, CustomResume models (Postgres).

#### `application_service/main.py`

- Expose `/applications/me [GET]` for status, `/applications/submit [POST]`.
- Submits app for every matched job with custom resume.
- Tracks submission status; manages retry on failure (with exponential backoff).
- Publishes notifications (see notifications.py).

#### `application_service/submission.py`

- Handles third-party API submission, updates status, audit logging.
- Implements retry as per DoD.

#### `application_service/models.py, schemas.py`

- Application: applicationId, userId, jobId, resumeId, status, timestamps.

#### `application_service/notifications.py`

- Publishes app/job/resume events using Redis Pub/Sub for UI and logs.

#### `shared/db.py`

- Shared SQLAlchemy/Postgres connector, DB session management for all services.

#### `shared/config.py`

- Loads all global env/infra configuration, service endpoints, secrets.

#### `shared/pubsub.py`

- Redis Pub/Sub utility (notification, events, orchestration).

#### `shared/audit_log.py`

- Central manager for audit logging; writes to ELK (Logstash) or file, depending on config.

---

### Frontend

#### `src/components/LoginPage.jsx`

- Login form integrating with OAuth2 Proxy.
- Handles all error/success cases (per Gherkin).
- Redirects to dashboard on success.

#### `src/components/UserProfileForm.jsx`

- After login, user is taken to this form to complete profile.
- All field validation logic as per business rules.
- Submit API triggers `PUT /users/me`.
- On save, route to ResumeUpload.

#### `src/components/ResumeUpload.jsx`

- Shows upload UI if user has completed profile.
- Allows single resume (PDF/DOCX, <5MB).
- Shows real-time progress/status, errors.
- If already uploaded, blocks repeat upload.

#### `src/components/JobDashboard.jsx`

- Shows matched jobs, applications statuses.
- Triggers custom resume actions, submits applications.
- Shows submission status, notifications.

#### `src/components/AdminAuditLog.jsx`

- Admin-only view to audit all user/system actions.

#### `src/components/NotificationSnackbar.jsx`

- Pop-up for errors, submission status, etc.

#### `src/api/` (auth.js, profile.js, resume.js, jobs.js, application.js)

- Fetch/post wrappers for all backend endpoints, with error/success handling.
- Auth headers, JWT/session persistence.

#### `src/context/AuthContext.jsx`

- Manages login status, JWT/session.

#### `src/context/NotificationContext.jsx`

- Global notification/event system (status, alerts).

---

### DevOps / Infra

#### `deployments/docker-compose.yml`

- Multi-service Compose for backend (FastAPI services), frontend (React), PostgreSQL, MinIO, Redis, ELK Stack, and Nginx (reverse proxy).
- Configurable using .env.

#### `infra/postgres/init.sql`

- Bootstraps DB schema (users, resume metadata, jobs, applications).

#### `infra/elk/`

- Logstash config for collecting all audit logs.
- Docker Compose ELK setup.

#### `scripts/backup.sh`, `purge_data.py`

- Backup: for Postgres and MinIO, daily cron.
- Purge: Python script to enforce data retention. Can be scheduled or triggered from admin UI.

---

### Testing & Validation

#### Backends

- `backend/<service>/tests/` :
  - `test_user.py`, `test_resume.py`, etc.: Unit+integration tests using Pytest.
  - Coverage for all endpoints, negative cases (invalid input, auth failures).

#### Frontend

- `App.test.jsx` and Playwright e2e scripts: Test all primary user flows.

#### Infra/Deployment

- Local build/test via `docker-compose up`; validate all dependencies connect and modules initialize.
- Health checks in Compose for Postgres, Redis, MinIO, /api/readyz endpoints.
- Synthetic tests for resume upload (<2s), app submission, etc.

---

## Step-by-Step Instructions

### 1. Environment Preparation

- Install Docker, Docker Compose, Python 3.11+, NodeJS >=18.
- Copy `.env.example` to `.env` and set secrets (DB, MinIO, Redis, OAuth2 client IDs, etc.).
- [Optional] Prepare Ansible inventory if using Ansible for infra.

### 2. Initial Build and Boot

```shell
cd project-root/deployments
docker-compose up --build
```

- All services will build, database and storage containers initialize, Nginx proxy starts.
- Visit `http://localhost` for React UI.

### 3. DB Migration

- Make sure `infra/postgres/init.sql` is executed (runs at DB container up).
- Migrate DB models if needed (e.g., Alembic).

### 4. Service Validation

- Run backend/unit tests:  
  ```
  docker-compose exec user_service pytest tests/
  ```
- Run frontend tests:  
  ```
  docker-compose exec frontend npm test
  ```
- Run e2e Playwright tests from `tests/e2e`.

### 5. Local AI (Ollama) Setup

- Install Ollama locally. Connect the Job Service to Ollama socket using config.

### 6. User Flow

- Register/Login via login page.
- Complete user profile.
- Upload resume.
- View job matches, submit applications on Dashboard.
- [Admin] View audit logs.
- [Automated] Job sync, matching, custom resume, and submission occur on schedule.

### 7. Backup, Retention, Monitoring

- Audit and operational logs flow to the ELK stack.
- Schedules and backup scripts in `/scripts` run via CRON in production.

---

## Implementation Notes

- **Security:** All data in motion is via HTTPS (Nginx+Let's Encrypt); JWT expirable session tokens, passwords hashed (bcrypt/argon2), all secrets from `.env`.
- **RBAC enforced** on every endpoint; admin roles for log retention/purge.
- **Scalability:** Designed for self-hosted single-node, can be scaled with Compose adjustments.
- **Audit Logs:** Sensitive events are always logged, access is protected via admin-only UI and RBAC.
- **Exponential Backoff:** For any retry (job sync, resume AI, application), backoff parameters in `config.py`.
- **Cleanups:** Scheduled data purge (see scripts/purge_data.py).

---

## Testing & Validation

- Run all provided tests for >85% coverage, check Gherkin edge cases.
- Validate with Playwright e2e: Login, profile, upload, submit jobs as per user flows.
- Security test: Try invalid tokens, privilege escalation, etc.
- Reliability test: Resume file upload of exact 5MB, too large, wrong formats, duplicate uploads.

---

## Documentation

- See `/docs/*.md` for full API spec, data model, architecture, dev guides, user instructions, and security/compliance notes.

---