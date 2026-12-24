# AURA Technical Architecture Specification

**Project:** AURA — Automated Universal Rendering & Art  
**Document:** Technical Architecture Specification  
**Status:** Proposed — Business and Execution Rules Aligned  
**Version:** 0.4  
**Scope:** Web-First Delivery; Android Subsequent Expansion; Windows Later Expansion  
**Product References:**
- Media Library Specification v1.1
- Workspace Specification v1.1
- Business Model, Subscription and Quota Specification v0.1
- Platform Delivery and Quality Governance Specification v1.0
- Runner Architecture and Governance Specification v1.0

---

# 1. Purpose

This document defines the proposed technical architecture for AURA.

It establishes the system structure, service responsibilities, data relationships, media-processing lifecycle, Agent execution architecture, storage strategy, security boundaries, and operational requirements.

The architecture must support AURA's approved product specifications without changing established product behavior.

This document is an architectural foundation. It does not authorize implementation or introduce unapproved product features.

# 2. Architecture Principles

AURA's technical architecture follows these principles:

1. **Cloud-First Processing:** Media processing and AI orchestration are handled through backend infrastructure and external model services.
2. **No Local LLM Requirement:** The initial platform does not require users to run local language models or local AI infrastructure.
3. **Unified Agent Execution:** Normal Mode and Preview Mode use one Agent execution foundation.
4. **Modular Architecture:** Core capabilities are separated into independently maintainable services or modules.
5. **Asset Independence:** Editing Bubbles and Media Library assets have separate ownership and retention lifecycles.
6. **No Unnecessary Media Duplication:** Existing source and reference assets are reused whenever possible.
7. **Explicit Result Saving:** Generated editing results enter Media Library only through an explicit user action.
8. **Reliable Processing:** Jobs must support failure handling, retry control, execution state persistence, and duplicate prevention.
9. **Secure by Default:** User data, media, credentials, and model-provider access must be protected.
10. **Provider Flexibility:** AI model providers and media-processing engines should be replaceable without redesigning the entire platform.
11. **Scalable Infrastructure:** The architecture should support growth in users, media volume, and processing demand.
12. **User Choice and Intent First:** User-selected instructions and explicit output constraints are authoritative; internal execution methods must adapt without silently changing the requested outcome.
13. **Technical Validity:** Successful completion requires technically valid output that satisfies explicit user constraints, not subjective creative-quality scoring.

# 3. System Architecture Overview

AURA is designed as a cloud-backed application with Web and Android clients.

The clients communicate with AURA backend services through authenticated APIs.

The backend coordinates user identity, Workspace sessions, media assets, Agent execution, processing jobs, storage, and external AI providers.

## 3.1 Logical Architecture

The proposed architecture consists of these layers:

### A. Client Layer

- Web Application
- Android Application

Responsibilities:
- User interaction and navigation.
- Workspace interface.
- Editing Bubble conversation.
- Media Library interface.
- Preview Canvas.
- Revision Gallery.
- Upload and download interaction.
- Execution status display.
- Save to Library actions.

The client does not directly access private storage credentials, AI provider secrets, or internal processing infrastructure.

### B. API and Application Layer

- API Gateway / Backend API
- Authentication and Authorization
- User Management
- Workspace Service
- Media Library Service
- Asset Management Service
- Agent Orchestration Service
- Execution Management Service
- Notification Service
- Subscription and Entitlement Service
- Quota Ledger Service
- Payment Integration Service

Responsibilities:
- Validate requests.
- Enforce user permissions.
- Maintain application state.
- Coordinate services.
- Provide consistent client-facing APIs.
- Protect internal infrastructure.

### C. AI and Processing Layer

- Unified Agent Orchestrator
- Intent Understanding
- Target Identification
- Context Management
- Model Provider Adapter
- Media Processing Adapter
- Agent Input and Constraint Verification
- Recovery Controller

Responsibilities:
- Interpret editing instructions.
- Identify targets and constraints.
- Prepare model requests.
- Coordinate media-processing operations.
- Evaluate generated results.
- Control recovery attempts.
- Persist execution results.

The Agent Orchestrator is not itself a media-processing engine.

### D. Data and Storage Layer

- Relational Database
- Object Storage
- Job Queue
- Cache
- Search Index, if later required

Responsibilities:
- Persist user and application data.
- Store media files.
- Maintain asset relationships.
- Track execution state.
- Coordinate asynchronous processing.
- Support retention and deletion.

### E. External Provider Layer

- AI Model APIs
- Image Processing Providers
- Video Processing Providers
- Additional Media Processing Providers

External providers are accessed through controlled backend adapters.

No external provider receives unrestricted access to AURA's database or object storage.

# 4. Recommended System Topology

The initial implementation should use a modular backend architecture rather than immediately splitting every component into independent microservices.

A modular monolith with asynchronous processing workers is the recommended starting point.

This keeps deployment and operational complexity manageable while preserving clear service boundaries.

Logical modules should be independently testable and designed so that high-load components can later be extracted into separate services.

## 4.1 Initial Deployment Units

The proposed deployment units are:

1. **Client Applications**
   - Web frontend.
   - Android frontend.

2. **Core Backend**
   - API endpoints.
   - Authentication integration.
   - Workspace management.
   - Media Library operations.
   - Asset metadata.
   - Agent orchestration.
   - Execution coordination.

3. **Processing Workers**
   - Media preparation.
   - AI provider communication.
   - Image and video processing.
   - Technical output validation.
   - Result registration.

4. **Database**
   - Persistent relational application data.

5. **Object Storage**
   - Uploaded media.
   - Reference media.
   - Generated results.
   - Revision assets.
   - Temporary processing artifacts.

6. **Queue and Event Infrastructure**
   - Asynchronous execution.
   - Job status transitions.
   - Retention scheduling.
   - Internal service events.

The deployment units may share infrastructure initially, but their responsibilities must remain logically separated.

# 5. Client Architecture

## 5.1 Web Application

The Web Application is the primary desktop editing interface.

It contains:

- Workspace Landing Page.
- New Editing flow.
- Reference-Based Creation.
- AI Editing Mode.
- Previous Editing.
- Editing Bubble.
- Agent Execution panel.
- Media panel.
- Preview Canvas.
- Before and After comparison.
- Revision Gallery.
- Object selection and comments.
- Media Library.

The frontend should use reusable components and a centralized application state model.

The frontend must not independently determine whether an execution succeeded or whether an asset was saved. These states must be confirmed by backend responses.

## 5.2 Android Application

The Android Application uses the same backend services and application rules as the Web Application.

It must not introduce a separate media-processing or Agent execution implementation.

Core shared behavior includes:

- Authentication.
- Workspace sessions.
- Editing Bubble state.
- Media Library.
- Upload and download.
- Execution status.
- Revision history.
- Save to Library.
- Retention notifications.

The Android interface may adapt to smaller screens, but its underlying business rules must remain consistent with Web.

## 5.3 Client State Management

Client state should distinguish between:

- Temporary interface state.
- Persisted Workspace state.
- Persisted Bubble conversation state.
- Server-confirmed execution state.
- Server-confirmed asset state.

Examples of temporary state:

- Current panel arrangement.
- Preview zoom.
- Selected comparison versions.
- Open comment thread.
- Current selection in the Revision Gallery.

Examples of persisted state:

- Bubble title.
- Conversation history.
- Media relationships.
- Generated revision records.
- Save-to-Library status.

The backend remains authoritative for persisted state.

# 6. Backend Architecture

## 6.1 API Gateway / Backend API

The API layer is the controlled entry point for client applications.

Responsibilities:

- Request validation.
- Authentication verification.
- Authorization.
- Rate limiting.
- Request correlation.
- API versioning.
- Response normalization.
- Error handling.

Client requests must be scoped to the authenticated user.

No client may access another user's Bubble, assets, execution records, or private storage objects.

## 6.2 Authentication and User Management

The authentication module manages:

- User identity.
- Session validation.
- Access tokens.
- Account status.
- Authorization context.

Authentication provider selection is not finalized.

The system should support secure authentication integration without tightly coupling Workspace or Media Library logic to a specific identity provider.

## 6.3 Workspace Service

The Workspace Service manages:

- Editing Bubble creation.
- Bubble title updates.
- Bubble retrieval.
- Conversation persistence.
- Bubble status.
- Bubble asset relationships.
- Bubble deletion.
- Bubble retention metadata.

Each Bubble must have an independent identity and context.

Opening a Bubble must retrieve its persisted conversation and state rather than reconstructing the session from a summary.

## 6.4 Media Library Service

The Media Library Service manages:

- Four fixed categories.
- Media listing.
- Category-specific filename search.
- Metadata retrieval.
- Manual deletion.
- Bulk deletion.
- Rename operations for Editing Results.
- Retention timestamps.
- Expiration warnings.
- Save-to-Library operations.

The service must enforce category and naming rules from Media Library Specification v1.1.

## 6.5 Asset Management Service

The Asset Management Service manages the relationship between physical media objects and their logical usage.

Responsibilities:

- Asset registration.
- Asset metadata.
- Storage references.
- Ownership relationships.
- Source and reference associations.
- Generated result associations.
- Revision associations.
- Asset deletion state.
- Storage lifecycle coordination.

A physical file and its logical application references must not be treated as the same object.

## 6.6 Agent Orchestration Service

The Agent Orchestration Service coordinates the editing intelligence.

It receives an editing request and coordinates:

1. Context retrieval.
2. Intent interpretation.
3. Target identification.
4. Constraint extraction.
5. Media and reference preparation.
6. Model selection.
7. Processing execution.
8. Result evaluation.
9. Recovery handling.
10. Result registration.

The Agent Orchestrator is not itself a media-processing engine.

It coordinates external models and processing workers through controlled interfaces.

## 6.7 Execution Management Service

This module manages the lifecycle of processing jobs.

Responsibilities:

- Execution creation.
- Execution ownership.
- Queue submission.
- Active-job enforcement.
- Status transitions.
- Progress events.
- Failure handling.
- Retry limits.
- Result registration.

It must enforce the Workspace rule that only one execution can be active per Editing Bubble.

# 7. Unified Agent Execution Architecture

## 7.1 Single Execution Foundation

AURA must use one Unified Agent Execution Engine for Normal Mode and Preview Mode.

Normal Mode and Preview Mode are different interaction surfaces, not separate Agents.

The execution architecture must prevent duplicate jobs for the same Bubble.

## 7.2 Execution Lifecycle

1. User prepares an editing request and may review or preview it.
2. The Agent interprets intent, target, selected working version, references, and explicit constraints.
3. The system validates request support and provider capability compatibility.
4. The backend calculates and displays the exact AURA quota amount.
5. The user completes mandatory final confirmation.
6. The submitted input and approved quota amount are locked.
7. Execution Management enforces one active execution per Bubble and reserves quota atomically.
8. A worker performs processing through a compatible provider.
9. The system validates output integrity and all applicable explicit user constraints.
10. For video, exact requested duration is validated before success.
11. If a provider fails or cannot meet the required capability, AURA may fail over to other compatible providers within bounded operational limits.
12. Validated output is registered and the approved quota is settled.
13. If compatible providers and internal technical handling fail, execution is Failed and the original quota reservation is refunded in full.
14. The final outcome is persisted and the client is notified.

The selected duration is a hard output constraint. A 60-second request requires a final video of exactly 60 seconds; a shorter or longer output is not successful. AURA must adapt generation and processing rather than silently substituting a different duration.

Users cannot cancel or modify an execution after it starts. Internal provider termination for timeout, failure, or cleanup is system-controlled and is not a user cancellation.

The system must not report completion before the result has been persisted and validated.

## 7.3 Execution Status Model

The client-facing statuses follow Workspace Specification:

- Pending
- Processing
- Completed
- Failed

Internal processing may use additional detailed states, but these must map consistently to the approved client-facing statuses.

Example internal states:

- Context Loading.
- Intent Analysis.
- Target Resolution.
- Media Preparation.
- Provider Submission.
- Provider Processing.
- Result Retrieval.
- Technical Output Validation.
- Recovery.
- Result Registration.

These are internal implementation states. The user-facing execution panel should remain concise and must display only stages that reflect actual work.

## 7.4 Execution Locking

An active execution lock must be associated with each Bubble.

The lock should be enforced by the backend using a transactional or atomic mechanism.

A frontend-only lock is insufficient because multiple clients or duplicate network requests may submit work simultaneously.

The lock must be released or reconciled after:

- Successful completion.
- Failure.
- Worker termination.
- Recovery from infrastructure interruption.

Stale execution locks require controlled recovery.

## 7.5 Progress Reporting

Progress events must be based on actual execution state.

AURA must not invent percentages or display simulated processing stages as real progress.

If an external provider does not provide measurable progress, the interface should display the actual current stage or a non-numeric processing indicator.

## 7.6 System-Controlled Provider Termination

Users cannot cancel or modify an execution after it starts. The API must reject user cancellation or mutation requests for an active execution.

The system may terminate provider-side operations internally for timeout, provider failure, execution failure, or cleanup. This internal action is not a user-initiated cancellation.

If a provider cannot cancel a submitted operation, the system must prevent late output from being registered as the active successful result. Late output must be discarded or retained only as a temporary artifact under cleanup policy.

A failed execution triggers the approved quota refund workflow. Provider termination does not create a separate user charge.

# 8. Agent Intelligence Architecture

## 8.1 Intent Understanding

The Agent must identify:

- Target.
- Intent.
- Constraints.

The Agent uses:

- User instructions.
- Selected media.
- Object selection.
- Marked areas.
- Comment threads.
- Attached references.
- Selected revision context.

The Agent should handle ordinary editing reasoning autonomously.

It should request clarification only when ambiguity could materially affect the result.

## 8.2 Target Identification

Target identification should combine available signals:

- Explicit object selection.
- User-marked region.
- Object metadata or visual analysis.
- Comment thread context.
- Attached reference media.
- User instruction.

The Agent must not silently substitute another object or target.

When multiple candidates exist, the system must provide a way for the user to select the intended target.

When the target remains uncertain, execution must not proceed with a target-specific revision.

## 8.3 Context Isolation

Each Editing Bubble has its own context.

Each object comment thread must maintain its own target context and history.

References assigned to one object or thread must not be included in another object's processing context unless explicitly assigned there.

The backend must validate these relationships before constructing model requests.

## 8.4 Revision Context

A revision request must reference the version selected by the user.

The system must persist the selected working version as part of the execution request.

The Agent must not silently replace the selected version with the latest version.

A revision request should contain:

- Bubble ID.
- Selected working asset ID.
- Target identifier, when applicable.
- Comment thread ID, when applicable.
- User instruction.
- Relevant constraints.
- Reference asset identifiers.

## 8.5 Model Provider Adapter

AURA should use a provider adapter layer.

The Agent Orchestrator communicates with a normalized internal interface rather than depending directly on one provider's API format.

This allows providers to be changed or additional providers to be integrated without rewriting Workspace or Media Library services.

The adapter must normalize:

- Request construction.
- Authentication.
- Provider response.
- Error classification.
- Timeout handling.
- Usage and cost metadata.
- Result retrieval.

The initial model provider and model selection remain undecided.

# 9. Media Processing Architecture

## 9.1 Processing Pipeline

The media-processing pipeline must be separated from Agent reasoning and preserve explicit user constraints.

1. Receive the confirmed, immutable execution request.
2. Validate subscription entitlement, quota reservation, media ownership, and access.
3. Retrieve source and reference assets.
4. Inspect media format, technical properties, target, and explicit constraints.
5. Prepare inputs and select a provider whose declared capabilities satisfy the request.
6. Submit the task through the appropriate processing adapter.
7. Receive generated output.
8. Validate output integrity and explicit user constraints.
9. For video, verify the exact requested duration. A mismatch is a technical validation failure, not success.
10. Perform bounded internal technical recovery or automatic failover to another compatible provider without changing user requirements.
11. Register the result only after all required validations pass.
12. Settle the approved quota on success, or refund the original reservation in full on terminal technical failure.
13. Notify the client.

## 9.2 Processing Adapters

Each media-processing capability should use an adapter interface.

Potential adapter categories:

- Image generation and editing.
- Video generation and editing.
- Media transformation.
- Media validation.
- Thumbnail generation.
- Preview rendering.

The exact provider and engine choices require separate technical evaluation.

## 9.3 Temporary Processing Assets

Temporary files may be required during processing.

Temporary artifacts must be distinguished from:

- Media Library assets.
- Bubble-owned generated results.
- Persisted revisions.

Temporary artifacts must have controlled expiration and must not accidentally appear in the user's Media Library.

Temporary processing output must not be treated as a successfully generated result until validation and registration are complete.

# 10. Asset and Storage Architecture

## 10.1 Logical Asset Model

AURA should distinguish between:

**Asset Record:** The logical record representing a media item.

**Storage Object:** The physical file stored in object storage.

**Asset Relationship:** The relationship between an asset and a Bubble, Library entry, source, reference, or revision.

This model supports reuse without requiring duplicate physical files.

## 10.2 Asset Types

The logical asset model should support:

- Uploaded source media.
- Reference media.
- Generated editing results.
- Revisions.
- Temporary processing artifacts.

The four Media Library categories remain unchanged:

- IMAGES.
- VIDEO.
- AUDIO.
- EDITING RESULT.

Internal asset types do not create additional user-facing Library categories.

## 10.3 Storage Strategy

Object storage is recommended for media files.

The relational database stores metadata and storage references, not the media binary itself.

Storage should support:

- Private object access.
- Unique object identifiers.
- Upload validation.
- Controlled download.
- Temporary signed access URLs.
- Lifecycle tracking.
- Deletion coordination.

Publicly accessible permanent media URLs should not be used for private user content.

## 10.4 No Media Duplication

When a user selects an existing Library asset for editing, AURA should reference the existing asset.

It should not create another permanent copy merely because the asset is used in another Bubble.

A new physical object may be created only when processing genuinely produces new media or when an explicitly required transformation creates a distinct output.

## 10.5 Bubble and Library Ownership

AURA must model Bubble and Library relationships independently.

A generated result may exist within a Bubble before it is saved to Media Library.

When the user chooses Save to Library, the Library receives an independent logical asset record or ownership relationship.

Saving must not remove the Bubble result.

Deleting the Bubble must not delete Library assets already saved independently.

Deleting a Library entry must not delete the corresponding result retained by an active Bubble.

The storage implementation must preserve these rules even when logical assets reuse the same underlying physical object.

## 10.6 Storage Deletion

Deletion should use a controlled lifecycle:

1. Validate the deletion request.
2. Mark the relevant logical record as deleted or expired.
3. Remove its user-visible access.
4. Update dependent status relationships.
5. Identify whether other valid ownership relationships remain.
6. Schedule physical object removal when no valid relationship requires the object.
7. Remove derived temporary artifacts and associated indexes according to retention policy.
8. Record the deletion outcome for operational verification.

The implementation must distinguish logical deletion from physical storage deletion.

The final retention and purge policy must account for object versions, replicas, caches, derived files, provider-side copies, and backups.

AURA must not claim that data has been physically erased from every infrastructure layer until the relevant deletion process has been verified.

# 11. Media Library Architecture

## 11.1 Category Assignment

Category assignment is performed by backend logic.

Users cannot create custom categories, folders, subfolders, tags, or manually move assets between categories.

Generated editing results saved by the user are assigned to EDITING RESULT.

Uploaded source and reference media are assigned to their appropriate existing media categories.

## 11.2 File Naming

The filename convention is:

`{source_name}_edited_{sequence}.{extension}`

The first selected source media determines the base filename.

The sequence must never be reused after deletion or expiration.

The backend must allocate sequence numbers atomically to prevent collisions during concurrent save requests.

The precise sequence scope and collision policy require final technical definition.

## 11.3 Metadata

Saved editing results must support:

- Creation timestamp in UTC.
- Localized display of creation date.
- Agent-generated instruction or prompt.
- Shortened prompt preview.
- Copy full prompt.

The original user prompt and Agent-generated instruction must be stored as distinct fields.

The metadata interface must not allow editing the Agent-generated instruction.

## 11.4 Search

Search is category-specific and filename-based.

The backend must not expose cross-category, creation-date, or Agent-instruction searching as part of the approved initial Library behavior.

## 11.5 Bulk Deletion

Bulk deletion must operate within one category.

The backend must validate every selected asset and the user's ownership before deletion.

The deletion request must be handled safely if some selected items have already expired or been deleted.

The client must receive an accurate outcome for the operation.

# 12. Save to Library Transaction Architecture

This workflow is a critical consistency boundary between Workspace and Media Library.

## 12.1 Save Request

The client submits:

- Bubble ID.
- Generated result asset ID.
- User identity from the authenticated session.
- Idempotency key.

The backend verifies:

- The Bubble belongs to the authenticated user.
- The generated result belongs to that Bubble.
- The result is eligible for saving.
- The result has not already been saved as the same active Library entry.

## 12.2 Save Transaction

The proposed sequence is:

1. Receive Save to Library request.
2. Validate the user and Bubble.
3. Validate the generated result.
4. Check the idempotency key.
5. Allocate a new filename sequence safely.
6. Create the Library asset relationship.
7. Assign EDITING RESULT.
8. Persist the Library metadata.
9. Update the Bubble result's save status.
10. Return the confirmed saved state.

The result remains available inside the Bubble.

## 12.3 Idempotency

Save requests must be idempotent.

If the original save succeeds but the client does not receive the response, retrying must return or reconcile the original successful operation rather than create another Library entry.

A unique constraint or equivalent transactional mechanism must prevent duplicate active save relationships.

## 12.4 Save Failure

If saving fails:

- The Bubble result remains available.
- The result must not be incorrectly marked as saved.
- The client receives a failure response.
- The user can choose Try Again.
- A retry must not repeat the editing process.

## 12.5 Deletion Synchronization

When a saved Library item is deleted or expires while its Bubble remains active:

- The Library entry becomes unavailable.
- The Bubble result remains available.
- Its save status returns to Save to Library.
- A future save receives a new sequence number.

This synchronization must be handled by backend events or a transactional equivalent, not only by client-side state.

# 13. Database Architecture

A relational database is recommended for transactional application data and relationships.

The following is a logical data model, not a finalized SQL schema.

## 13.1 Proposed Core Entities

| Entity | Responsibility |
|---|---|
| Users | User identity and account references |
| User Sessions | Authentication/session references |
| Editing Bubbles | Editing session identity, title, status, and retention |
| Bubble Messages | Conversation messages |
| Bubble Assets | Assets associated with a Bubble |
| Media Assets | Logical media asset metadata |
| Storage Objects | Physical storage object references |
| Asset Relationships | Reuse, ownership, source, reference, and revision relationships |
| Library Entries | User-visible Media Library records |
| Editing Executions | Processing job lifecycle |
| Execution Events | Execution state and progress history |
| Revision Records | Revision lineage and selected working versions |
| Object Targets | Selected objects or marked editing regions |
| Comment Threads | Object-level conversation context |
| Thread Messages | Messages belonging to comment threads |
| Thread References | References assigned to a specific thread or target |
| Save Operations | Save-to-Library transaction and idempotency tracking |
| Retention Records | Scheduled expiration and deletion state |
| Notifications | Expiration warnings and execution notifications |

## 13.2 Important Relationships

- One user can own multiple Editing Bubbles.
- One Bubble contains multiple messages.
- One Bubble can reference multiple assets.
- One asset may be reused by multiple valid relationships.
- One Bubble can contain multiple generated results and revisions.
- One generated result may have a corresponding Library entry after explicit saving.
- One Library entry belongs to one user and one fixed category.
- One Bubble can contain multiple execution records over time.
- One execution references its selected working version.
- One object may have multiple comment threads.
- One comment thread may have multiple assigned references.

## 13.3 Data Integrity

The database must enforce:

- User ownership boundaries.
- Unique asset identifiers.
- Valid Bubble-to-asset relationships.
- Unique execution identifiers.
- One active execution per Bubble.
- Unique idempotency keys within their defined scope.
- Non-reusable filename sequences.
- Valid Library category assignment.
- Valid retention timestamps.
- Valid revision relationships.

Foreign keys, unique constraints, transactions, and appropriate locking should be used where applicable.

# 14. API Architecture

The API should be organized around application domains.

The following are proposed endpoint groups, not finalized endpoint contracts.

## 14.1 Authentication

- Register or authenticate user.
- Refresh session.
- Retrieve current user.

## 14.2 Workspace

- Create Bubble.
- List Bubbles.
- Retrieve Bubble.
- Update Bubble title.
- Delete Bubble.
- Retrieve Bubble conversation.

## 14.3 Editing Execution

- Submit editing instruction.
- Retrieve execution status.
- Retrieve execution events.
- Request internal provider-operation termination for timeout, failure, or cleanup (system-controlled only).
- Retrieve generated results.
- Retrieve revision history.

## 14.4 Preview and Revision

- Retrieve selected preview version.
- Select working revision context.
- Submit target-based revision.
- Retrieve Before and After comparison assets.
- Retrieve object-level comment threads.
- Create comment thread.
- Add thread message.
- Attach reference to a specific target or thread.

## 14.5 Media Library

- List category assets.
- Search within category.
- Retrieve asset metadata.
- Upload source or reference media.
- Rename Editing Result.
- Delete asset.
- Bulk delete assets.
- Save generated result to Library.

## 14.6 Upload and Download

Large media files should use controlled upload and download workflows.

A recommended approach is direct client-to-object-storage transfer using short-lived signed URLs, with backend authorization and completion validation.

The backend must verify uploaded file ownership, expected object location, size, and integrity before registering the media as an available asset.

# 15. Asynchronous Processing and Event Architecture

Media processing should not depend on a single long-running synchronous API request.

The API accepts a request, persists execution state, and submits work to a queue.

Workers consume jobs and report state changes.

## 15.1 Queue Responsibilities

The queue supports:

- Editing execution jobs.
- Media preparation jobs.
- Result validation.
- Thumbnail generation.
- Retention processing.
- Deletion processing.
- Notification delivery.

## 15.2 Event Examples

Proposed internal events:

- `bubble.created`
- `bubble.deleted`
- `execution.created`
- `execution.started`
- `execution.completed`
- `execution.failed`
- `execution.provider_operation_terminated` (internal event only)
- `asset.registered`
- `asset.deleted`
- `library.item.saved`
- `library.item.deleted`
- `library.item.expired`
- `retention.warning_due`

These are internal event names and do not define additional user-facing product features.

## 15.3 Reliable Event Handling

The system should use durable event delivery or an equivalent transactional outbox approach for critical state transitions.

Consumers must tolerate duplicate event delivery.

Event processing must be idempotent where duplicate execution could otherwise create duplicate records or inconsistent state.

# 16. Retention and Deletion Architecture

## 16.1 Independent Retention Clocks

AURA has two independent retention systems.

**Editing Bubble:**
- 30 days from Bubble creation.
- Activity does not reset the timer.
- Warning three days before deletion.

**Media Library:**
- 30 days from the time each item enters the Library.
- Each item has an independent timer.
- Warning three days before deletion.

The architecture must never use one shared retention clock for both systems.

## 16.2 Retention Scheduler

A scheduled backend process should identify records approaching expiration.

It should:

- Generate warnings three days before expiration.
- Identify expired records.
- Initiate the appropriate deletion workflow.
- Update relevant Bubble or Library statuses.
- Record processing outcomes.
- Retry failed deletion operations safely.

## 16.3 Deletion Dependencies

Deleting a Bubble must not delete independently saved Library assets.

Deleting a Library item must not delete a result retained by an active Bubble.

Deleting an individual Bubble asset must not cascade to unrelated assets or revisions.

The storage layer must preserve physical data while another valid logical ownership relationship still requires it.

## 16.4 Permanent Deletion Requirements

AURA must define a verifiable purge process covering:

- Primary object storage.
- Object versions.
- Replicas.
- CDN caches, if used.
- Temporary processing files.
- Derived thumbnails and previews.
- Search indexes, if used.
- Backups.
- Provider-side temporary data, where applicable and contractually controllable.

Backup deletion may follow a technically constrained lifecycle, but the actual policy and user-facing explanation must be transparent.

The architecture must not claim immediate physical erasure from backups unless the storage system can guarantee it.

# 17. Security Architecture

## 17.1 Authentication and Authorization

All private API operations require authenticated access.

Authorization must be checked at the resource level.

A valid user session alone does not grant access to arbitrary Bubble or asset identifiers.

## 17.2 Data Isolation

User data must be isolated.

The system must validate ownership for:

- Bubbles.
- Messages.
- Assets.
- Library entries.
- Executions.
- Revisions.
- Comment threads.
- References.

## 17.3 Secrets Management

AI provider API keys and infrastructure credentials must remain on trusted backend infrastructure.

They must never be embedded in:

- Web frontend bundles.
- Android application packages.
- Public repositories.
- Client-side configuration.
- User-visible logs.

Secrets should be managed through a dedicated secret-management mechanism or secure environment configuration.

## 17.4 Media Access

Media objects should remain private by default.

Signed access URLs should be:

- Short-lived.
- Restricted to the intended object.
- Issued only after authorization.
- Unusable as permanent public links.

## 17.5 Upload Security

Upload validation should include:

- File size limits.
- File type validation.
- MIME verification.
- File signature inspection.
- Malformed file handling.
- Abuse and rate controls.
- Malware scanning where appropriate and available.

File extensions alone must not be trusted to determine file type.

## 17.6 AI Provider Data Protection

Provider requests should include only the information necessary for the requested operation.

Provider integrations must be evaluated for:

- Data retention.
- Training and secondary use policies.
- Processing region.
- Security controls.
- Contractual commitments.
- Deletion behavior.
- Availability and rate limits.

No unapproved assumption about model training or additional use of user data should be encoded into the architecture.

# 18. Reliability and Failure Management

## 18.1 Failure Categories

The system should distinguish:

- Client connectivity failure.
- Authentication failure.
- Invalid editing request.
- Invalid or unsupported media.
- Queue submission failure.
- Worker failure.
- Model provider failure.
- Processing timeout.
- Result retrieval failure.
- Explicit output-constraint validation failure.
- Storage failure.
- Database transaction failure.
- Retention deletion failure.

## 18.2 Retry and Failover Strategy

Retries and failover must be bounded by operation type and operational limits.

- Provider selection and failover are fully automatic.
- AURA prioritizes the best potential output quality while considering capability, availability, latency, and internal cost controls.
- AURA may attempt all compatible providers, subject to bounded time, retry, and cost limits.
- Compatibility includes every explicit user constraint, including exact requested video duration.
- A provider unable to satisfy required constraints is not a compatible candidate for that execution.
- Provider switching and internal technical retries do not increase user quota.
- Exact operational limits remain pending technical design.

Subjective creative-quality scoring is not a success gate. Technical integrity and explicit user constraints are valid completion checks.

## 18.3 Recovery and Reconciliation

The system should periodically reconcile:

- Active executions with worker state.
- Save operations with Library entries.
- Library entries with Bubble save status.
- Logical asset relationships with storage objects.
- Expired records with deletion state.

Reconciliation must correct incomplete operations without duplicating assets or deleting data that remains validly referenced.

# 19. Observability and Operations

AURA should provide operational visibility across backend services and processing workers.

## 19.1 Logging

Logs should include:

- Request correlation ID.
- User ID in appropriately protected form.
- Bubble ID.
- Execution ID.
- Asset ID.
- Provider request reference.
- Error category.
- Processing duration.

Logs must not expose API secrets, authentication tokens, or unnecessary private media content.

## 19.2 Metrics

Recommended operational metrics:

- API latency.
- API error rate.
- Queue depth.
- Queue wait time.
- Active executions.
- Execution success rate.
- Execution failure rate.
- Processing duration.
- Provider error rate.
- Media upload failure rate.
- Storage usage.
- Save-to-Library success rate.
- Deletion completion rate.
- Retention scheduler failures.

## 19.3 Alerting

Operational alerts should cover:

- Sustained provider failures.
- Queue backlog.
- Worker unavailability.
- Database connection problems.
- Storage access failures.
- Unusual processing costs.
- Failed deletion operations.
- Retention scheduler interruptions.

# 20. Scalability Architecture

The architecture should scale according to actual workload.

Potential scaling dimensions:

- API request volume.
- Concurrent active users.
- Media upload bandwidth.
- Image processing throughput.
- Video processing throughput.
- Queue depth.
- Object storage volume.
- External provider rate limits.

The initial modular architecture should allow processing workers to scale independently of the API layer.

Image and video workloads may require different worker resource profiles.

The system should apply provider concurrency limits, per-user rate controls, queue prioritization policies, and resource quotas.

Exact limits require workload measurement and business decisions.

# 21. Testing Strategy

Testing should cover both business rules and technical reliability.

## 21.1 Unit Testing

Test individual modules:

- Naming and sequence allocation.
- Category assignment.
- Asset relationship validation.
- Bubble ownership.
- Retention calculations.
- Save status transitions.
- Execution state transitions.
- Retry counters.

## 21.2 Integration Testing

Test interactions between:

- API and database.
- API and object storage.
- Execution service and queue.
- Agent Orchestrator and provider adapters.
- Media Library and Asset Management.
- Workspace and Execution Management.
- Retention scheduler and deletion service.

## 21.3 Critical Workflow Testing

The following scenarios require explicit integration tests:

1. A user creates multiple independent Bubbles.
2. A user reuses an existing Library asset without unnecessary duplication.
3. A generated result remains in its Bubble until explicitly saved.
4. A successful Save to Library creates one Library entry.
5. A delayed save response does not create duplicate entries on retry.
6. A Library deletion does not delete an active Bubble result.
7. A Bubble deletion does not delete independently saved Library assets.
8. Library expiration does not reset Bubble retention.
9. Bubble expiration does not reset Library retention.
10. Sequence numbers are never reused.
11. Only one execution can run per Bubble.
12. Preview and Normal Mode do not start duplicate executions.
13. A revision uses the selected working version.
14. References remain isolated to their assigned target or thread.
15. Results that fail technical integrity or explicit user constraints do not enter Revision Gallery.
16. Provider failover and internal technical recovery remain bounded by operational limits; exact limits are pending technical design.
17. A failed worker can be recovered without duplicate visible results.
18. Permanent deletion follows the defined storage purge policy.

## 21.4 Load and Resilience Testing

Testing should include:

- Concurrent uploads.
- Concurrent save requests.
- Queue backlog.
- Provider timeouts.
- Worker crashes.
- Database interruption.
- Storage interruption.
- Duplicate event delivery.
- Retention scheduler interruption.

# 22. Deployment and Environment Architecture

AURA must maintain three distinct environments: **Development, Testing, and Production**.

- **Development** supports implementation, debugging, experimentation, and early verification.
- **Testing** supports controlled, realistic validation before Production, including internal real-world testing.
- **Production** serves real users and real commercial transactions.

Staging is not the name or replacement for the approved Testing environment.

Each environment must have appropriately isolated database resources, object storage, queues, application configuration, API and provider credentials, payment configuration, logs/monitoring, and deployment configuration.

Development must not require a dependency, credential, account, dataset, or service that exists only in Production. Features must have an appropriate non-production path, such as a simulator, sandbox, or isolated non-production credential, where applicable. Environment differences must be explicit and documented while preserving equivalent application behavior and contracts.

Production data must not be copied into Development or Testing without an approved data-protection process.

Deployments should support versioned releases, database migration management, rollback planning, secret rotation, health checks, background-worker compatibility, and controlled configuration changes.

The environment model, internal testing account, and quality pipeline are governed by **Platform Delivery and Quality Governance Specification v1.0** at docs/PLATFORM_DELIVERY_AND_QUALITY_GOVERNANCE_SPECIFICATION.md.

# 23. Approved Technology Baseline Reference

The technology and infrastructure baseline is recorded in **Technology Stack and Infrastructure Decision v1.1**. That decision selects Next.js/React/TypeScript for Web, Kotlin/Jetpack Compose for Android, NestJS/Fastify for the core backend, Python for AI/media workers, PostgreSQL on Amazon RDS, Amazon S3, Amazon SQS, ECS/Fargate, and CloudFront. Redis remains optional. OpenTelemetry, Grafana, GitHub Actions, and Terraform are the approved operational directions.

The stack decision is a separate decision record and must be read together with this architecture specification. It does not select specific Agent/model vendors or media-processing providers. Those integrations remain multi-provider and provider-neutral, with vendor selection deferred. Authentication and deployment region also retain their pending status.

The selected stack must preserve the product and architecture constraints defined in this document.

# 24. Architecture Risks and Mitigations

| Risk | Impact | Proposed Mitigation |
|---|---|---|
| AI provider outage | Editing unavailable or delayed | Provider adapters, timeout handling, bounded retries |
| Provider cost escalation | Uncontrolled operating costs | Usage tracking, quotas, cost monitoring |
| Duplicate execution | Duplicate processing and charges | Backend execution locks and idempotency |
| Duplicate Library saves | Conflicting assets and sequence numbers | Transactional save and unique constraints |
| Incorrect asset deletion | User data loss | Ownership relationships and deletion reconciliation |
| Retention mismatch | Incorrect data lifecycle | Independent Bubble and Library schedulers |
| Storage duplication | Increased cost | Asset reuse and logical relationship model |
| Large video workload | Slow processing and high resource usage | Asynchronous workers and workload separation |
| Target misidentification | Incorrect editing result | Target confirmation and context validation |
| Revision context mismatch | Wrong version modified | Persisted selected working version |
| Reference leakage | Cross-object context contamination | Strict reference-to-target relationships |
| Worker interruption | Incomplete processing | Durable queue and execution reconciliation |
| Incomplete physical deletion | Privacy and compliance exposure | Verified purge workflows and transparent policy |
| Explicit output constraint failure | Poor user experience | Capability-aware routing, technical validation, bounded compatible-provider failover, and full quota refund on terminal failure |
| Concurrent clients | Inconsistent UI and state | Server-authoritative state and event synchronization |

# 25. Product Rules That Must Remain Unchanged

The technical implementation must preserve these established rules:

1. Media Library has exactly four fixed categories.
2. Users cannot create custom folders, categories, or tags.
3. Search is filename-based within the current category.
4. Existing source and reference media should be reused without unnecessary duplication.
5. Generated editing results are never automatically saved to Media Library.
6. Every successful generated result provides Save to Library.
7. Saving does not remove the result from its Bubble.
8. Bubble and Library retention are independent.
9. Bubble retention is 30 days from Bubble creation.
10. Library retention is 30 days per item from Library entry.
11. Activity does not reset or extend either retention period.
12. Manual deletion is permanent and has no Trash or restore feature.
13. Deleting a Bubble does not delete independently saved Library assets.
14. Deleting a Library item does not delete a result retained in an active Bubble.
15. Normal Mode and Preview Mode use one Unified Execution Engine.
16. Only one execution may be active per Bubble.
17. Preview interactions are locked during processing.
18. Revision requests use the selected working version.
19. Object references remain isolated to their assigned target or thread.
20. Results that fail technical integrity or explicit user constraints do not appear in Revision Gallery.
21. Subjective creative-quality scoring is not a success gate; explicit user constraints and technical integrity are validated.
22. The Agent should handle routine editing reasoning without unnecessary user configuration.

# 26. Open Technical Decisions

The following decisions are not established by the current product specifications and must be evaluated before implementation.

They are technical choices, not permission to change product behavior.

## 26.1 Infrastructure

- Final production deployment region (Singapore remains a candidate).
- Backup architecture, recovery objectives, and verified purge policy.
- Production service sizing, quotas, and configuration.

## 26.2 AI and Processing Providers

- Specific Agent/model vendors and model versions (deferred; multi-provider architecture required).
- Specific image and video processing providers (deferred; multi-provider architecture required).
- Exact provider routing thresholds, provider compatibility matrix, timeout/retry/failover limits, and internal cost ceilings.
- Provider data retention and training policies.
- Provider concurrency and rate limits.

## 26.3 Application Technology

- API contract format and versioning.
- Realtime communication mechanism.
- Authentication provider adoption (Amazon Cognito remains a candidate pending evaluation).

## 26.4 Storage and Lifecycle

- Exact filename sequence scope.
- Filename collision handling.
- Asset ownership and reference-counting implementation.
- Physical purge guarantees.
- Backup expiration and deletion policy.
- Temporary artifact retention.

## 26.5 Reliability and Operations

- Execution timeout policy.
- Infrastructure retry limits.
- Queue priority strategy.
- Provider-operation termination and late-result handling when providers do not support cancellation.
- Cost limits and usage quotas.
- Monitoring and alert thresholds.

## 26.6 Security and Privacy

- Authentication provider.
- Account recovery.
- Data processing region.
- Provider contractual requirements.
- Malware scanning implementation.
- Detailed deletion verification policy.

# 27. Recommended Implementation Phases

Implementation should proceed only after the remaining architecture and operational decisions are reviewed and the user gives explicit implementation approval. The baseline technology stack has been selected in Technology Stack and Infrastructure Decision v1.1.

## Phase 1 — Platform Foundation

- Authentication.
- User isolation.
- Backend API foundation.
- Database foundation.
- Object storage integration.
- Core asset model.

## Phase 2 — Workspace and Media Library

- Editing Bubble management.
- Conversation persistence.
- Media upload.
- Media Library categories.
- Asset relationships.
- Filename and metadata rules.
- Manual deletion.
- Retention scheduler.

## Phase 3 — Agent and Execution Infrastructure

- Unified Agent Orchestrator.
- Execution Management.
- Durable queue.
- Provider adapters.
- Execution status synchronization.
- Failure handling.

## Phase 4 — Media Editing Capabilities

- Initial image editing pipeline.
- Initial video editing pipeline.
- Result registration.
- Preview asset delivery.
- Technical output validation.
- Recovery controller.

## Phase 5 — Revision and Preview Experience

- Revision Gallery.
- Before and After comparison.
- Target identification.
- Object comment threads.
- Reference isolation.
- Selected working-version context.

## Phase 6 — Reliability and Production Readiness

- Save transaction hardening.
- Deletion verification.
- Load testing.
- Security testing.
- Failure recovery testing.
- Monitoring and alerting.
- Production deployment preparation.

The phases are an implementation proposal. They do not authorize starting development.

# 28. Final Architecture Position

AURA uses the approved technology baseline recorded in **Technology Stack and Infrastructure Decision v1.1**: a cloud-first modular backend, shared Web and Android service foundation, PostgreSQL application state, private object storage, durable asynchronous processing, and provider-neutral AI/media adapters.

The Unified Agent Execution Engine is the central orchestration component for editing workflows. Asset relationships and independent retention lifecycles remain foundational requirements.

The architecture must preserve the approved Workspace and Media Library behavior. Specific Agent/model and media-processing vendors remain deferred under a mandatory multi-provider strategy. Authentication and production region remain pending decisions.

**Current document status: Proposed technical architecture with the approved technology baseline recorded separately. Version 0.4 aligns the architecture decision register with the approved stack record.**

This document does not authorize application implementation or cloud resource provisioning.


# 29. Lifecycle and Ownership Clarifications

This section makes the technical interpretation of the approved independent-lifecycle rules explicit. It does not introduce new user-facing product behavior.

## 29.1 Separate Logical Relationships from Physical Files

AURA must not equate a Library entry, a Bubble asset relationship, and a physical storage object.

They are separate records with separate lifecycle rules:

- A **Storage Object** represents the physical bytes.
- A **Media Asset** represents the logical media identity and metadata.
- A **Library Entry** makes an asset visible and manageable in Media Library.
- A **Bubble Asset Relationship** makes an asset available within a specific Editing Bubble.
- A **Revision Relationship** connects a generated result to its revision lineage and working context.

One logical asset may have more than one valid relationship. A single physical object may be reused by multiple relationships when the content is identical and access boundaries permit it.

## 29.2 Bubble Deletion

When a Bubble is deleted:

1. Its conversation and Bubble-owned state are permanently removed from the active product.
2. Its Bubble-specific relationships to source, reference, and generated assets are removed.
3. Assets independently represented by Library entries remain available in Media Library.
4. Assets referenced by another active Bubble remain available to that Bubble.
5. A physical storage object is eligible for purge only when no valid Library entry, Bubble relationship, or other authorized retention relationship still requires it.

This means deleting a Bubble removes its internal session and relationships; it must not cascade into independently stored Library media.

## 29.3 Library Deletion or Expiration

When a Library entry is manually deleted or expires:

1. The Library entry becomes unavailable in Media Library.
2. The Library retention lifecycle ends for that entry.
3. If an active Bubble still has a valid relationship to the asset, that Bubble relationship remains available according to the Bubble's independent lifecycle.
4. If the item is a generated result retained in a Bubble, its save status returns to Save to Library.
5. Physical storage is purged only after no valid Bubble or other authorized relationship requires the object.

This interpretation preserves independent lifecycles without making an active Bubble lose media solely because a separate Library entry expired.

## 29.4 Individual Bubble Asset Deletion

When a user deletes an individual asset from a Bubble, AURA removes that Bubble's relationship to the asset and the relevant Bubble-level history or references.

It must not delete a Library entry or another Bubble's relationship.

If the asset has no remaining valid relationships, its physical object may enter the purge workflow.

## 29.5 Source and Reference Media Uploaded During Editing

Newly uploaded source and reference media are registered as Library assets in their appropriate categories and are also associated with the Bubble that uses them.

The Library entry and Bubble relationship have independent lifecycles.

Deleting the Bubble does not remove the Library entry. Deleting or expiring the Library entry does not remove an active Bubble relationship.

This relationship model avoids storing unnecessary duplicate physical files while preserving the distinct lifecycle rules.

# 30. Filename Sequence Allocation

The product specification requires sequence numbers to start at 01 and never be reused, including after deletion or expiration. It does not yet define the exact sequence namespace.

The recommended technical default is:

- Allocate sequences per user and normalized source filename base plus output extension.
- Apply the sequence across all Bubbles owned by that user, not separately per Bubble.
- Treat filename allocation as a backend transaction.
- Persist a sequence ledger or monotonic counter that is not deleted when a Library entry is deleted or expires.
- Never decrement or recycle a counter.
- Resolve concurrent save requests through a database lock or atomic counter update.
- Preserve the generated filename if the original source is later deleted.

This is a technical recommendation, not a newly approved product rule. The exact sequence namespace remains an open decision until confirmed.

# 31. Revision Pointer Semantics

The Workspace specification distinguishes the current revision from the version selected in the Revision Gallery.

To prevent implementation ambiguity, the backend should maintain separate references:

- **Latest Successful Revision:** The most recently completed revision that passed technical integrity and explicit user-constraint validation.
- **Selected Working Revision:** The version currently selected by the user as the context for a subsequent revision request.
- **Execution Parent Revision:** The exact version recorded as the parent of a submitted revision execution.

Selecting an older revision for preview must not silently overwrite the Latest Successful Revision pointer.

When a user submits a revision while an older version is selected, the new execution must use that selected version as its Execution Parent Revision.

After a new revision succeeds, it becomes the Latest Successful Revision. The user may still select another version for a later revision.

These pointers are internal state-management details. They do not add a Set as Active action or change the Revision Gallery interaction.

# 32. Save-to-Library Operation Identity

Save-to-Library requires two distinct identities:

1. **Save Request Idempotency Key:** Identifies one client request and its retries. Repeating the same request must return the same operation outcome.
2. **Save Operation Record:** Records the successful or failed attempt to create a Library entry for a Bubble result.

A later save after the Library entry has been deleted or expired is a new save operation and must be permitted while the Bubble result still exists.

The new save operation receives a new filename sequence. The previous sequence remains permanently consumed.

The system should enforce at most one active Library entry for the same Bubble result at a time, while retaining historical sequence allocation records.

# 33. Execution and Recovery Boundary Clarifications

## 33.1 One Active Execution

The one-active-execution-per-Bubble rule must be enforced in the database or another shared atomic coordination layer.

A request must not be accepted as a second active execution merely because it originates from another device, browser tab, or network retry.

## 33.2 Terminal Execution States

Completed and Failed are terminal client-facing states. Provider-side cancellation or termination is internal and must not appear as a user-terminal execution.

A later user-requested editing attempt creates a new execution record.

Internal technical recovery and provider failover attempts remain associated with the original execution and must not be presented as independent user-requested revisions.

## 33.3 Late Results After System-Terminated Provider Operations

If a provider returns output after a provider operation has been terminated internally or an execution has reached a terminal state, the worker must not register that output as the successful result of the terminal execution.

The output must be discarded or handled as a non-user-visible temporary artifact under the applicable cleanup policy.

## 33.4 Separate Retry Counters

AURA must maintain separate counters for:

- Infrastructure retries, such as retrying a transient network or worker failure.
- Provider attempts and internal technical recovery operations.

Each category must have bounded operational limits. Infrastructure retries, provider attempts, and internal recovery must not alter the user's approved quota or weaken explicit output constraints.

# 34. Retention Time Calculation

The recommended technical interpretation of the 30-day retention periods is an exact UTC duration:

- Bubble expiration timestamp = Bubble creation timestamp + 30 days.
- Library item expiration timestamp = Library entry timestamp + 30 days.
- Warning eligibility begins 72 hours before the relevant expiration timestamp.

All calculations should use server-side UTC timestamps. Local timezone conversion is for display only and must not alter the underlying expiration instant.

The retention scheduler must be idempotent. Repeated scheduler runs must not issue duplicate deletion operations or reset an expiration timestamp.

This defines a technical calculation method for the already approved 30-day and three-day rules.

# 35. Clarification Register

The following items are now clarified at the architecture level:

| Topic | Architecture clarification |
|---|---|
| Bubble deletion vs Library media | Remove Bubble relationships; retain independent Library entries |
| Library deletion vs active Bubble | Remove Library visibility; preserve valid active Bubble relationship |
| Shared source/reference assets | Reuse one logical/physical asset where valid; maintain independent relationships |
| Sequence non-reuse | Preserve a permanent sequence ledger |
| Re-saving a deleted/expired result | Create a new save operation and consume a new sequence |
| Revision selection | Separate latest successful revision from selected working revision |
| Late provider output | Never register terminal execution output as a successful result |
| Retry and failover accounting | Bound provider attempts and infrastructure retries separately; do not change user quota |
| Retention clock | Use server-side UTC timestamps and a 72-hour warning threshold |
| Technology stack | Use the approved baseline in Technology Stack and Infrastructure Decision v1.1 |
| Agent and media providers | Defer vendor selection; multi-provider adapter architecture is mandatory |
| Authentication | Amazon Cognito remains a candidate pending evaluation |
| Deployment region | AWS is the selected cloud baseline; Singapore remains an unapproved candidate |

The following remain technical or operational decisions requiring evaluation before implementation:

- Exact filename sequence namespace.
- Final AWS deployment region and regional architecture.
- Final authentication provider adoption and account-recovery design.
- API contract format, versioning, and realtime communication mechanism.
- Grafana and telemetry hosting model.
- Database sizing, backup configuration, and recovery objectives.
- S3 versioning, lifecycle, and verifiable physical purge policy.
- SQS visibility, retry, dead-letter, and queue-priority configuration.
- Specific Agent/model and image/video provider vendors and versions (multi-provider required; automatic quality-first routing and compatible-provider failover approved).
- Provider-side retention, training, and deletion guarantees.
- Worker sizing, infrastructure retry limits, execution timeouts, and cost quotas.

No unresolved item in this register authorizes changing an approved product rule.


# 36. Approved Technology Stack Reference

Technology selection is governed by **Technology Stack and Infrastructure Decision v1.1** at `docs/TECHNOLOGY_STACK_AND_INFRASTRUCTURE_DECISION.md`.

That decision supersedes the generic technology-category recommendations previously listed in Section 23. The selected baseline is approved, while specific Agent/model and media-processing vendors remain deferred. Both provider domains must use provider-neutral adapters and support multiple vendors. Authentication provider adoption, production region, service sizing, and operational configuration remain open as documented in the decision record.

Subscription, entitlement, quota, execution charging, exact video duration, and provider orchestration rules are defined in Business Model, Subscription and Quota Specification v0.1 at `docs/BUSINESS_MODEL_SUBSCRIPTION_AND_QUOTA_SPECIFICATION.md`.

This section records cross-document relationships and does not authorize implementation.


# 37. Platform Delivery and Quality Governance Reference

Platform delivery order, Web maturity criteria, Development/Testing/Production environment boundaries, internal real-testing account requirements, AI provider testing strategy, formal quality pipeline, and release verification rules are governed by **Platform Delivery and Quality Governance Specification v1.0** at `docs/PLATFORM_DELIVERY_AND_QUALITY_GOVERNANCE_SPECIFICATION.md`. Runner architecture, specialist domains, read-only execution, resource controls, coverage proof, finding lifecycle, and audit evidence are governed by **Runner Architecture and Governance Specification v1.0** at `docs/RUNNER_ARCHITECTURE_AND_GOVERNANCE_SPECIFICATION.md`.

The architecture may describe shared Web and Android capabilities, but this does not imply simultaneous platform release. Web must mature first, Android follows, and Windows is a later expansion. Environment separation must use Development, Testing, and Production; the former generic staging reference is superseded by this approved model.
