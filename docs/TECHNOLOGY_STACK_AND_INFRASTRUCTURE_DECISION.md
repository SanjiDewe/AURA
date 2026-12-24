# AURA Technology Stack and Infrastructure Decision

**Project:** AURA — Automated Universal Rendering & Art  
**Document:** Technology Stack and Infrastructure Decision  
**Status:** Approved Baseline — Provider Selections Deferred  
**Version:** 1.1  
**Scope:** Web-First Delivery; Android Subsequent Expansion; Image and Video Editing Priorities  
**Related Documents:**
- Technical Architecture Specification v0.4
- Media Library Specification v1.1
- Workspace Specification v1.1
- Platform Delivery and Quality Governance Specification v1.0
- Runner Architecture and Governance Specification v1.0

---

## 1. Purpose

This document records the approved initial technology stack and infrastructure direction for AURA. It explains the selected technologies, their responsibilities, the boundaries between application components, and the decisions that remain open.

This decision establishes a practical cloud-first foundation while preserving the ability to scale and evolve the platform. It does not authorize implementation by itself.

## 2. Decision Summary

The following baseline is approved for the initial architecture:

| Area | Selected Technology | Decision |
|---|---|---|
| Web application | Next.js, React, TypeScript | Approved |
| Android application | Kotlin, Jetpack Compose | Approved |
| Core backend API | NestJS with Fastify adapter, TypeScript | Approved |
| AI and media workers | Python | Approved |
| Relational database | PostgreSQL, managed through Amazon RDS | Approved |
| Object storage | Amazon S3, private buckets | Approved |
| Job queue | Amazon SQS | Approved |
| Cache | Amazon ElastiCache for Redis | Optional; introduce when justified |
| Container compute | Amazon ECS with AWS Fargate | Approved |
| Content delivery | Amazon CloudFront | Approved |
| Authentication | Amazon Cognito | Candidate; evaluation required before final adoption |
| Telemetry instrumentation | OpenTelemetry | Approved |
| Dashboards and operations visualization | Grafana | Approved direction; hosting model to be decided |
| CI/CD | GitHub Actions | Approved |
| Infrastructure as Code | Terraform | Approved |
| Cloud baseline | Amazon Web Services (AWS) | Approved direction |
| Initial deployment region | Singapore is a candidate | Not approved; validate before deployment |

“Approved” means the technology is the selected architectural baseline. It does not mean accounts, service tiers, configurations, quotas, or production resources have been provisioned.

## 3. Architecture Principles

The selected stack must preserve these principles:

1. Cloud-first processing; end users are not required to run local language models or media-generation infrastructure.
2. One Unified Agent Execution Engine for Normal Mode and Preview Mode.
3. Separate Agent reasoning from image/video processing execution.
4. Multi-provider support for Agent models and media-processing providers.
5. Provider-specific APIs must remain behind internal adapters and normalized contracts.
6. The backend remains authoritative for identity, authorization, execution state, asset relationships, and save operations.
7. Media binaries belong in object storage, not relational database rows.
8. Long-running media tasks execute asynchronously through workers and durable queues.
9. Start with a modular backend and clear module boundaries rather than premature microservices.
10. Preserve the approved Workspace and Media Library product rules.

## 4. Application Technology Decisions

### 4.1 Web — Next.js, React, and TypeScript

Next.js with React and TypeScript is the selected Web application stack.

Responsibilities include:
- Workspace and Editing Bubble interfaces.
- Media Library interface.
- Preview Canvas and Revision Gallery.
- Upload, download, and execution-status interaction.
- Authenticated communication with AURA backend APIs.

The Web client must not hold provider secrets, directly invoke private AI-provider credentials, or make authoritative decisions about execution completion and asset persistence.

### 4.2 Android — Kotlin and Jetpack Compose

Kotlin with Jetpack Compose is the selected native Android stack.

The Android application uses the same backend APIs and business rules as Web. It must not create a separate Agent execution engine or independent media-processing implementation.

Platform-specific UI adaptation is permitted, but Workspace, asset, retention, execution, and save semantics remain consistent across clients.

### 4.3 Core Backend — NestJS, Fastify, and TypeScript

NestJS using the Fastify adapter is the selected core backend framework.

Responsibilities include:
- Authenticated API endpoints.
- User and access-control enforcement.
- Workspace and Editing Bubble operations.
- Media Library and asset relationship management.
- Agent orchestration and provider routing.
- Execution lifecycle coordination.
- Save-to-Library transactions.
- Queue publication and event handling.

The initial backend should remain a modular application with explicit domain boundaries. Separate deployable services should be introduced only when scaling, reliability, or team ownership provides a concrete reason.

### 4.4 AI and Media Workers — Python

Python is selected for asynchronous AI and media-processing workers.

Workers are responsible for tasks such as:
- Media inspection and preparation.
- Provider-specific request/response integration.
- Image and video processing workflows.
- Output validation and metadata extraction.
- Technical output validation support.
- Thumbnail and preview preparation where required.

The Python worker layer communicates with the core backend through versioned internal job/event contracts and the queue. It must not bypass backend authorization or directly mutate unrelated application state.

## 5. Cloud and Infrastructure Decisions

### 5.1 AWS as the Initial Cloud Baseline

AWS is the selected initial cloud infrastructure direction.

The decision is based on the need for managed relational storage, private object storage, durable asynchronous messaging, container execution, and content delivery within one operational ecosystem.

The architecture must still avoid unnecessary dependence on proprietary behavior where portable interfaces or standard protocols are practical.

### 5.2 Compute — ECS and Fargate

Amazon ECS with AWS Fargate is selected for containerized backend and worker deployment.

Use separate task definitions or services for workloads with different resource and scaling profiles, such as:
- Core API.
- General orchestration workers.
- Image-processing workers.
- Video-processing workers.

Do not assume that all media workloads need identical CPU, memory, timeout, or concurrency settings. Those values require workload benchmarking.

Kubernetes is not selected for the initial deployment. Reconsider orchestration complexity only if operational requirements justify it.

### 5.3 Database — PostgreSQL on Amazon RDS

PostgreSQL is selected as the relational system of record, initially hosted through Amazon RDS.

It stores structured application data, including:
- Users and authorization relationships.
- Workspace and Bubble records.
- Asset metadata and logical relationships.
- Execution records and state transitions.
- Revision relationships.
- Media Library entries.
- Save-operation and idempotency records.
- Retention timestamps and sequence-allocation records.

Media binaries must not be stored as ordinary database payloads. Database backups, migrations, indexing, connection management, and recovery objectives require separate operational configuration.

### 5.4 Object Storage — Amazon S3

Amazon S3 is selected for private object storage.

It stores:
- Uploaded source media.
- Reference media.
- Generated results and revisions.
- Temporary processing artifacts.
- Derived previews and thumbnails where applicable.

The application must use private buckets and controlled access. Upload and download flows should use short-lived, scoped access mechanisms rather than exposing permanent public object URLs.

Storage keys must be opaque and must not expose sensitive user information. Object lifecycle and deletion policies must preserve the independent Bubble and Media Library lifecycles defined in the product specifications.

### 5.5 Queue — Amazon SQS

Amazon SQS is selected as the initial durable queue for asynchronous execution.

It decouples API request handling from long-running image and video processing. Queue messages should contain identifiers and execution metadata rather than large media binaries.

The design must account for at-least-once delivery, duplicate messages, visibility timeouts, dead-letter handling, idempotent workers, and reconciliation of interrupted executions. A queue message alone is not the authoritative execution record; PostgreSQL remains the system of record for execution state.

### 5.6 Cache — Redis Through Amazon ElastiCache

Redis through Amazon ElastiCache is optional, not a mandatory first deployment dependency.

Introduce it only when a measured need exists for caching, ephemeral coordination, rate limiting, or other suitable short-lived data. It must not become the only source of truth for critical execution locks, save idempotency, or asset ownership.

### 5.7 Content Delivery — Amazon CloudFront

Amazon CloudFront is selected as the content delivery layer for appropriate media delivery and static application content.

Private media delivery must use controlled authorization and short-lived access. Cache behavior must respect user privacy, asset deletion, and retention requirements. Sensitive media must never become publicly accessible merely because it is delivered through a CDN.

### 5.8 Region

AWS Singapore is a candidate deployment region because the initial product is being planned from Southeast Asia. It is not yet approved.

Before selecting a production region, validate service availability, media-provider connectivity, expected user latency, pricing, data-residency obligations, and any contractual or regulatory constraints. Region selection must be recorded as a separate deployment decision.

## 6. Multi-Provider Architecture — Mandatory

### 6.1 Decision

AURA will implement a multi-provider architecture for both:

- Agent/model providers.
- Image, video, and future media-processing providers.

The platform must not be designed around one exclusive Agent model vendor or one exclusive media-generation vendor.

Specific Agent models, model vendors, media providers, and provider combinations are deliberately deferred. They require a separate capability, quality, cost, latency, reliability, privacy, and contractual evaluation.

### 6.2 Provider Adapter Boundary

The core application must communicate through AURA-owned internal interfaces. Provider-specific request formats, credentials, response formats, and error codes remain inside provider adapters.

The architecture should provide distinct adapter families for:
- Agent/model inference.
- Image generation and editing.
- Video generation and editing.
- Other media capabilities introduced later.

A provider adapter should normalize, where supported:
- Capability declaration and supported operations.
- Request and response schemas.
- Authentication and secret handling.
- Submission and asynchronous job polling/webhook handling.
- Result retrieval.
- Error classification.
- Timeout and cancellation behavior.
- Rate-limit information.
- Usage, billing, and cost metadata.
- Provider-specific safety or policy outcomes.

Normalization must not erase meaningful capability differences. The internal contract should expose capability constraints rather than pretending every provider supports identical operations.

### 6.3 Provider Registry and Routing

AURA should maintain a backend-controlled provider registry containing operational configuration and capability metadata.

A routing component may select an eligible provider based on:
- Required operation and media type.
- Input/output constraints.
- Quality requirements.
- Availability and health.
- Latency.
- Cost and usage limits.
- User, product, or operational policy.

Provider selection is fully automatic and controlled by AURA. Routing prioritizes the best potential output quality while considering required capabilities, availability, latency, and internal cost controls. End users do not select providers. AURA may automatically fail over across all compatible providers within bounded operational limits. Compatibility must include explicit user constraints, including exact requested video duration. Provider switching must not silently weaken user requirements or increase user quota. Exact routing thresholds, provider compatibility metadata, timeout/retry/failover limits, and internal cost ceilings remain technical decisions.

### 6.4 Resilience and Vendor Independence

Provider integration must support:
- Adding a provider without changing Workspace or Media Library domain logic.
- Disabling an unhealthy provider.
- Versioning adapters and internal contracts.
- Provider-specific rate limits and concurrency controls.
- Circuit breaking or equivalent outage protection.
- Auditable routing decisions.
- Bounded infrastructure retries and automatic failover across compatible providers; exact operational limits remain pending.
- Provider-specific data-retention and deletion assessment.

Provider adapters do not guarantee that outputs from different providers are interchangeable. A provider change may require capability checks, prompt/request adaptation, quality validation, and regression testing.

### 6.5 Credentials and Data Governance

Provider credentials must be stored in managed secret storage and accessed only by authorized backend services or workers. They must never be shipped to Web or Android clients.

Before enabling a provider, assess its data-processing terms, retention, training use, geographic processing, security controls, deletion behavior, rate limits, and commercial terms. AURA must not send user media to a provider until the applicable privacy and consent requirements are satisfied.

## 7. Observability, Delivery, and Infrastructure Management

### 7.1 OpenTelemetry and Grafana

OpenTelemetry is selected for application instrumentation and telemetry collection. Grafana is the selected direction for operational dashboards and visualization.

The observability design should cover:
- API latency and errors.
- Queue depth and message age.
- Worker utilization and failures.
- Execution lifecycle and recovery outcomes.
- Provider latency, availability, errors, and rate limits.
- Per-provider and per-capability usage and cost.
- Storage and database health.
- Retention and deletion workflow outcomes.

Telemetry must avoid logging raw media, secrets, access tokens, or unnecessary personal content. Trace and correlation identifiers should connect API requests, queue messages, executions, workers, and provider operations.

The hosting model and specific telemetry backends remain to be evaluated.

### 7.2 GitHub Actions

GitHub Actions is selected for CI/CD workflows.

Pipelines should support automated checks, tests, build artifacts, container image publishing, controlled deployment, and environment-specific approvals. Secrets must be managed through secure CI/CD configuration and must not be committed to the repository.

### 7.3 Terraform

Terraform is selected for Infrastructure as Code.

Infrastructure definitions should be version-controlled, reviewed, environment-aware, and separated from application secrets. State storage and locking must be configured securely before team-based infrastructure changes.

## 8. Security and Reliability Requirements

The selected technologies must be configured to enforce:
- Least-privilege IAM and service-to-service access.
- Private database and object-storage access.
- Encryption in transit and at rest.
- Managed secret storage and rotation.
- Authenticated, authorized, and user-scoped API operations.
- Signed and time-limited media access.
- Input validation and media-file inspection.
- Rate limiting and abuse protection.
- Durable execution records and idempotent processing.
- Auditable administrative and provider operations.
- Backup, restore, and disaster-recovery procedures.

Service selection alone does not establish compliance or security. These controls require explicit configuration, testing, and operational ownership.

## 9. Decisions Still Pending

The following items are intentionally not approved by this document:

| Topic | Status | Required Next Evaluation |
|---|---|---|
| Agent/model vendors and specific models | Deferred | Capability, quality, cost, latency, privacy, terms, and multi-provider tests |
| Image processing providers | Deferred | Image editing capability matrix and comparative quality tests |
| Video processing providers | Deferred | Video capability, duration, resolution, latency, cost, and reliability tests |
| Provider routing implementation limits | Pending technical design | Provider compatibility matrix, routing thresholds, timeouts, bounded retries/failover, and internal cost ceilings; automatic quality-first routing and compatible-provider failover are approved |
| Authentication provider (Cognito) | Candidate | Auth flows, account lifecycle, security, pricing, and integration review |
| AWS deployment region | Pending; Singapore is a candidate | Availability, latency, cost, data residency, and provider connectivity |
| Redis adoption and scope | Optional | Measured performance and coordination requirements |
| Grafana and telemetry hosting | Pending | Operational model, cost, access control, and retention |
| API contract format and realtime transport | Pending | API and event architecture design |
| Database sizing and recovery objectives | Pending | Workload model, load tests, RPO/RTO requirements |
| S3 lifecycle, versioning, and purge configuration | Pending | Retention, deletion verification, recovery, and cost policy |
| Queue retry, visibility, and dead-letter configuration | Pending | Workload-specific reliability tests |
| Worker sizing and concurrency | Pending | Image/video benchmark results |
| Cost quotas and alert thresholds | Pending | Pricing model and expected usage assumptions |

## 10. Alternatives Considered and Trade-Offs

| Area | Selected Direction | Alternatives Considered | Rationale and Trade-Off |
|---|---|---|---|
| Web | Next.js / React / TypeScript | Other React frameworks and cross-platform web stacks | Strong component ecosystem and TypeScript alignment; introduces framework-specific conventions |
| Android | Kotlin / Jetpack Compose | Cross-platform mobile frameworks | Native Android integration and platform-first UI; Android-specific implementation effort |
| Backend | NestJS / Fastify | Express-based stacks, Python API frameworks, other TypeScript frameworks | Structured modular backend and shared TypeScript ecosystem; Python remains separate for worker/media workloads |
| Workers | Python | TypeScript-only workers | Broad media/AI tooling ecosystem; requires well-defined contracts across runtime languages |
| Database | PostgreSQL / RDS | Other relational or NoSQL databases | Relational integrity and transaction support fit asset relationships and save workflows; requires database operations and tuning |
| Object storage | S3 | Other object-storage services | Mature private object-storage and lifecycle capabilities; creates AWS integration dependence |
| Queue | SQS | Redis-backed queues and other managed brokers | Managed durable queue reduces broker operations; delivery is at least once and requires idempotent consumers |
| Compute | ECS / Fargate | Kubernetes and self-managed container orchestration | Lower initial orchestration burden; less low-level control than self-managed infrastructure |
| Cloud | AWS | Other major cloud providers | Integrated managed-service baseline; creates infrastructure vendor dependence that should be contained behind clear boundaries |

This is a decision record, not a claim that the selected technologies are universally best for every workload. Revisit a choice when measurable product, operational, financial, or compliance requirements justify it.

## 11. Known Risks and Mitigations

| Risk | Mitigation |
|---|---|
| AWS vendor dependence | Keep application interfaces portable where practical; avoid leaking AWS-specific types into domain contracts |
| Provider lock-in | Mandatory multi-provider adapters, normalized contracts, capability metadata, and provider evaluation |
| Cross-language complexity | Versioned job/event contracts, contract tests, schema compatibility, and clear ownership |
| Video workload cost and resource spikes | Separate worker profiles, concurrency limits, queue controls, and cost telemetry |
| Duplicate queue delivery | Idempotent workers and database-authoritative execution state |
| Provider behavior differences | Capability-aware routing and output quality validation |
| Sensitive media exposure | Private storage, scoped signed access, least privilege, and cache-control review |
| Premature infrastructure complexity | Modular backend, managed services, optional Redis, and no initial Kubernetes requirement |
| Unverified deletion claims | Explicit purge workflows and verification across storage versions, caches, replicas, providers, and backups |

## 12. Relationship to Existing AURA Specifications

This document selects implementation technologies; it does not change product behavior.

The following remain authoritative:
- Media Library Specification v1.1.
- Workspace Specification v1.1.
- Technical Architecture Specification v0.4.
- Business Model, Subscription and Quota Specification v0.1.
- Technical Architecture Specification, including its lifecycle, asset, execution, revision, and retention clarifications.

In particular:
- Generated editing results are not automatically saved to Media Library.
- Bubble and Library lifecycles remain independent.
- Normal Mode and Preview Mode use one Unified Agent Execution Engine.
- Only one execution may be active per Bubble.
- Selected revision context and object-reference isolation must be preserved.
- Agent verification covers intent, target, references, selected revision, and explicit constraints; it is not subjective creative-quality scoring.
- Technical output validation must enforce explicit user constraints, including exact requested video duration.
- Users must confirm before execution; active execution input is immutable and users cannot cancel or modify it.
- Provider selection and failover are automatic across compatible providers within bounded operational limits.
- Quota is reserved before execution, settled only on validated success, and fully refunded on terminal technical failure.
- Provider integration must not bypass AURA authorization, asset ownership, or execution-state controls.

## 13. Implementation Readiness and Next Steps

The approved stack is an architectural baseline, not a complete production deployment specification.

Recommended sequence before implementation:
1. Resolve the remaining foundational decisions: authentication, region, API/event contracts, telemetry hosting, and data lifecycle configuration.
2. Define provider-neutral contracts and the multi-provider registry/routing design without selecting vendors prematurely.
3. Benchmark representative image and video workloads to size workers, queues, storage, and cost controls.
4. Define security, privacy, secret management, backup, restore, and deletion-verification procedures.
5. Produce an implementation plan with environment topology, deployment boundaries, migration strategy, and acceptance criteria.
6. Obtain explicit implementation approval before creating application code or provisioning production infrastructure.

## 13.1 Platform Delivery and Quality Governance

Platform sequencing, Web maturity criteria, Development/Testing/Production separation, internal real-testing accounts, simulation and real-provider testing, and the formal BUILD → CROSSCHECK → RUNNER → E2E quality process are governed by **Platform Delivery and Quality Governance Specification v1.0**. The Runner's specialist architecture, tool registry, resource controls, coverage proof, finding registry, evidence policy, and execution governance are defined in **Runner Architecture and Governance Specification v1.0**.

GitHub Actions remains the selected CI/CD technology. That selection does not imply that the full specialized RUNNER must execute on every commit. The formal Runner is invoked when the project is ready for its defined test cycle, as specified in the governance document. Exact workflow triggers and orchestration remain pending.

The stack must support environment-aware configuration, isolated non-production credentials, and deployment boundaries. Development must not depend on Production-only services or credentials. Exact environment resource topology remains pending.

## 14. Approval Boundary

The technology choices marked Approved in Section 2 are the selected initial baseline.

The following are explicitly not approved:
- Specific Agent model vendors or model versions.
- Specific image or video processing providers.
- Exact provider routing thresholds, provider compatibility matrix, timeout/retry/failover limits, and internal cost ceilings.
- AWS production region.
- Final authentication provider adoption.
- Production resource sizing, service tiers, and infrastructure provisioning.

No implementation or cloud resource provisioning is authorized solely by this document.

---

**Decision status:** Approved baseline recorded; deferred provider and operational decisions remain open.
