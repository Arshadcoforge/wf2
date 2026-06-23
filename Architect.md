# Technical Specification Document
## Automated Job Application Platform
**Date:** 2026-06-23

---

### 1. Executive Summary

#### 1.1 Purpose
This document specifies the architecture and design for a web application that automates the job application process for users. The solution provides secure authentication, collects applicant data, manages resume uploads, matches users with relevant jobs, generates customized resumes (using local AI), and submits applications autonomously.

#### 1.2 Scope
The system covers all user-facing and backend workflows: authentication, profile management, resume upload, automated job matching, resume customization (using local AI), and automated job application submission. Integration with external job listing sources is included.

---

### 2. System Architecture

#### 2.1 High-Level Architecture

```mermaid
graph TD
    A["Web UI (React)"] --> B["API Gateway (FastAPI)"]
    B --> C[User Service]
    B --> D[Resume Service]
    B --> E[Job Matching Service]
    B --> F[Application Submission Service]
    C --> G["(PostgreSQL: User Profiles)"]
    D --> H["(Filesystem: Resume Files)"]
    E --> I["(PostgreSQL: Job Listings)"]
    F --> J["(PostgreSQL: Application Records)"]
    E -->|Events| K["Redis Pub/Sub"]
    F -->|Status Updates| K
    B --> L["Auth Service (Self-hosted)"]
    E --> M[External Job Boards API]
    E --> N[Ollama Local AI]
```

#### 2.2 System Components

- **Presentation Layer:** Web UI (React), secured via open source auth (e.g., OAuth2 Proxy, Authentik)
- **Application Services:** FastAPI-based microservices for User, Resume, Job Matching, and Application Submission
- **Data & Infrastructure Components:** PostgreSQL (open source DB), Filesystem or MinIO (for resume storage), Redis (for messaging), Ollama local AI

---

### 3. System Flows

#### 3.1 Primary Business Flow

```mermaid
sequenceDiagram
    participant User
    participant WebUI
    participant API
    participant UserSvc
    participant ResumeSvc
    participant MatchSvc
    participant AppSvc

    User->>WebUI: Login (Self-hosted Auth)
    WebUI->>API: Authenticated API call
    API->>UserSvc: Create/Update Profile
    User->>WebUI: Upload Resume
    WebUI->>API: Upload Resume
    API->>ResumeSvc: Store Resume
    ResumeSvc->>UserSvc: Link Resume to User
    UserSvc->>MatchSvc: Trigger Matching
    MatchSvc->>MatchSvc: Fetch Job Listings, Match
    MatchSvc->>AppSvc: Generate Custom Resume (Ollama), Submit Application(s)
    AppSvc->>User: Application Submitted Notification
```

#### 3.2 Supporting Flows

- **Job Listing Sync:** Scheduled fetch from external job boards to PostgreSQL
- **Resume Customization:** On-demand per matched job, using stored user data and local Ollama AI

#### 3.3 Error and Retry Handling

- All service-to-service calls use idempotent APIs and async retries (exponential backoff)
- Application submissions tracked with status; failed submissions retried up to 3 times
- User-facing errors surfaced via UI notifications

---

### 4. Data Architecture

#### 4.1 Entity & Data Model

- **User Profile:** userId (PK), name, email, contactInfo, resumeId, profileStatus
- **Resume:** resumeId (PK), userId (FK), filePath, uploadedAt, version
- **Job Listing:** jobId (PK), source, title, description, requirements, ingestedAt
- **Job Application:** applicationId (PK), userId, jobId, resumeId, status, submittedAt

#### 4.2 Data Storage Strategy

| Data Type          | Storage                       | Retention       | Backup Frequency        |
|--------------------|------------------------------|-----------------|------------------------|
| User Profiles      | PostgreSQL                   | 7 years         | Automated, Daily       |
| Resumes            | Filesystem/MinIO, Metadata in PostgreSQL | 7 years         | Automated, Daily       |
| Job Listings       | PostgreSQL                   | 1 year          | Automated, Daily       |
| Applications       | PostgreSQL                   | 7 years         | Automated, Daily       |
| Audit Logs         | File/ELK Stack               | 1 year          | Automated, Daily       |

---

### 5. Technology Stack

#### 5.1 Backend & Runtime

- FastAPI (async) with Python 3.11+
- Deployed as Docker containers (self-hosted, e.g., on a single VM or VPS)

#### 5.2 Technology Components

| Component                    | Technology               | Purpose                                  | Rationale & Alternatives                |
|------------------------------|-------------------------|------------------------------------------|-----------------------------------------|
| Web UI                       | React                   | User interface                           | Modern SPA, open source                 |
| API Layer                    | FastAPI                 | Async API, OpenAPI 3.0+                  | High perf., async, OpenAPI native       |
| AuthN/AuthZ                  | OAuth2 Proxy/Authlib/Authentik | Secure user authentication          | Free, self-hosted, open standards       |
| User/Resume/Job Services     | Microservices (FastAPI) | Business logic separation                | Fault isolation, scalability            |
| User Data                    | PostgreSQL              | User profiles, job apps, job listings    | Free, open source, SQL                  |
| Resume Files                 | Filesystem/MinIO        | Store uploaded resumes                   | Free, open source, S3-compatible        |
| Messaging                    | Redis Pub/Sub           | Event-driven automation                  | Free, open source                       |
| CI/CD                        | GitHub Actions          | Build, test, deploy                      | Free for public repos                   |
| IaC                          | Ansible/Docker Compose  | Infra provisioning                       | Free, open source, simple               |
| Observability                | ELK Stack/Prometheus/Grafana | Logging, tracing, metrics             | Free, open source                       |
| Secrets                      | Environment variables/local vault | Manage credentials, keys            | Free, self-managed                      |
| AI Resume Customization      | Ollama (local)          | AI-powered resume customization          | Free, runs locally on user's system     |

---

### 6. Integration Architecture

#### 6.1 Integration Patterns & Events

- **Event-Driven:** Job matching & application submission via Redis Pub/Sub
- **RESTful APIs:** For all UI-to-backend and service-to-service interactions
- **External API Integration:** Pull job listings from third-party job boards via REST, scheduled jobs
- **AI Integration:** Calls to local Ollama instance for AI-based resume customization

#### 6.2 API Endpoints

| Endpoint                         | Method | Description                                   | Auth / Rate Limits         |
|-----------------------------------|--------|-----------------------------------------------|---------------------------|
| /auth/login                      | POST   | User login via OAuth2 Proxy/Authlib           | OAuth2 / 5 req/min        |
| /users/me                        | GET    | Get current user profile                      | OAuth2 / 30 req/min       |
| /users/me                        | PUT    | Update user profile                           | OAuth2 / 10 req/min       |
| /resumes                         | POST   | Upload resume                                 | OAuth2 / 5 req/min        |
| /resumes/me                      | GET    | Get user resume info                          | OAuth2 / 10 req/min       |
| /jobs/match                      | POST   | Trigger job matching and applications         | OAuth2 / 2 req/min        |
| /applications/me                 | GET    | List submitted applications                   | OAuth2 / 10 req/min       |

---

### 7. Deployment Architecture

#### 7.1 Infrastructure Design

- All services containerized (Docker), deployed on a single VM or VPS (e.g., Hetzner, local server)
- PostgreSQL for main data, Filesystem/MinIO for resumes, Redis for messaging
- All services run on private network, reverse proxy for secure access

#### 7.2 Scaling Strategy

- **API & Microservices:** Manual or Docker Compose scaling; designed for modest user numbers
- **PostgreSQL:** Tuned for local performance, regular backups
- **Redis:** Lightweight, suitable for event and queueing needs

#### 7.3 IaC & CI/CD

- Infrastructure provisioned with Ansible or Docker Compose
- CI: Lint, test, build on PR via GitHub Actions (free)
- CD: Manual deploy or simple scripts for updates

---

### 8. Security Architecture

#### 8.1 Security Layers

- **Perimeter:** Nginx reverse proxy (with free Let's Encrypt SSL)
- **App Layer:** OAuth2/JWT validation, RBAC (self-hosted)
- **Data Layer:** At-rest & in-transit encryption, local secret management

#### 8.2 Security Controls

| Layer        | Control                       | Implementation                                   |
|--------------|------------------------------|--------------------------------------------------|
| Perimeter    | HTTPS, Basic WAF             | Nginx + Let's Encrypt                            |
| App          | AuthN, AuthZ, RBAC           | OAuth2 Proxy/Authlib, role claims, FastAPI deps  |
| Data         | Encryption at rest           | PostgreSQL, Filesystem encryption                |
| Data         | Encryption in transit        | TLS 1.3, enforced everywhere                     |
| Secrets      | Environment/local vault      | Self-managed, limited scope                      |
| Audit        | Logging & Monitoring         | ELK Stack, Prometheus, Grafana                   |
| Compliance   | Data retention & purging     | Automated scripts/policies                       |

---

### 9. Performance & Capacity

#### 9.1 KPIs / NFRs

| Metric                           | Target                             | Measurement                |
|----------------------------------|------------------------------------|----------------------------|
| Application Latency (p95)        | < 300ms per API call               | Grafana/Prometheus         |
| Resume Upload Time (p95)         | < 2s for ≤5MB                      | Synthetic monitoring       |
| Automated Application Throughput | ≥ 10,000/day                       | Application logs           |
| Availability                     | 99.0% (single server)              | Prometheus/Grafana         |
| User Completion Rate             | ≥ 80%                              | Analytics events           |
| Data Consistency                 | Transactional (PostgreSQL)         | PostgreSQL settings        |

#### 9.2 Capacity Planning

- **PostgreSQL:** Start with default settings, monitor for local needs
- **Redis:** Single node, lightweight
- **Filesystem/MinIO:** Allocate storage as needed, basic backup scripts

#### 9.3 Cost Model

- **PostgreSQL/Redis/MinIO:** Free, self-hosted (runs on same server)
- **Docker/Nginx:** Free, open source
- **Ollama (AI):** Free, installed locally on user's system
- **Other (SSL, Monitoring):** Free (Let's Encrypt, open source stacks)
- **Hosting:** Cost of a single VM/VPS (if not self-hosted on local hardware)

---

### 10. Monitoring & Observability

- **Logging:** Structured logs via ELK Stack, stored locally
- **Metrics & Dashboards:** Prometheus metrics, Grafana dashboards for key KPIs
- **Tracing:** Basic tracing with open source libraries
- **Alerts & Runbooks:** Automated alerts for error rates, latency, failures; manual runbooks for incident triage
- **SLOs:** 99.0% availability, <300ms p95 latency, <1% application failure rate

---

### 11. Disaster Recovery

#### 11.1 Backup & Recovery Strategy

- **PostgreSQL:** Automated local backups, daily snapshots, point-in-time restore scripts
- **Filesystem/MinIO:** Versioning, daily backups
- **Config & Secrets:** Backed up via encrypted filesystem and backup scripts

#### 11.2 Recovery Objectives

| Scenario               | RTO    | RPO    |
|------------------------|--------|--------|
| PostgreSQL outage      | 2 hrs  | 15 min |
| Filesystem loss        | 2 hrs  | 15 min |
| Docker redeploy        | 1 hr   | 0      |

---

### 12. Implementation Roadmap

- **Phase 1 (2 weeks):** Core infrastructure (Docker Compose/Ansible), Auth proxy, basic FastAPI skeleton, PostgreSQL/MinIO/Redis setup
- **Phase 2 (3 weeks):** User onboarding, profile management, resume upload, authentication
- **Phase 3 (4 weeks):** Job listing ingestion, job matching, resume customization (via Ollama local AI)
- **Phase 4 (3 weeks):** Automated application submission, event-driven orchestration
- **Phase 5 (2 weeks):** Observability, dashboards, alerting, security hardening
- **Phase 6 (2 weeks):** UAT, load testing, cutover to production

---

### 13. Appendices

#### Glossary

- **Ollama:** Local AI engine for natural language processing, runs on user's system
- **OAuth2 Proxy/Authlib/Authentik:** Free, open source authentication solutions
- **PK:** Primary Key
- **FK:** Foreign Key
- **SPA:** Single Page Application

#### References

- [PostgreSQL documentation](https://www.postgresql.org/docs/)
- [FastAPI documentation](https://fastapi.tiangolo.com/)
- [Redis documentation](https://redis.io/documentation)
- [Ollama documentation](https://ollama.com/)
- [Docker Compose documentation](https://docs.docker.com/compose/)

#### Testing Strategy

- Automated unit/integration tests (pytest)
- End-to-end tests (Playwright, REST API tests)
- Security scans (Bandit, CodeQL)
- Load tests (Locust, k6)

#### Risks

- Resume parsing/formatting failures: Mitigated via library selection, test coverage
- External job board API changes: Mitigated by abstraction and scheduled syncs
- Data loss due to single server: Mitigated via regular backups and disaster recovery scripts

---