# AURA RUNNER Architecture and Governance Specification

**Project:** AURA — Automated Universal Rendering & Art  
**Document:** RUNNER Architecture and Governance Specification  
**Version:** 1.0  
**Status:** Approved Architecture and Governance Decisions — Implementation Not Authorized  
**Scope:** Centralized audit orchestration, specialized inspection, coverage proof, finding management, evidence, resource governance, and audit reporting

**Related Documents**
- Technical Architecture Specification v0.4
- Technology Stack and Infrastructure Decision v1.1
- Platform Delivery and Quality Governance Specification v1.0
- Business Model, Subscription and Quota Specification v0.1
- Workspace Specification v1.1
- Media Library Specification v1.1

---

## 1. Purpose

This specification defines AURA RUNNER: a controlled, read-only, full-codebase audit system with runtime verification.

RUNNER identifies, substantiates, tracks, and reports defects and risks across the AURA project. It is not an automatic code-repair system and must not modify project source code during an audit.

This document records approved decisions and implementation requirements. It does not claim that RUNNER has already been implemented and does not authorize application development, infrastructure provisioning, or execution against Production.

## 2. Architectural Principles

RUNNER follows these principles:

1. Centralized orchestration through one Central Runner.
2. Domain specialization through dedicated inspection Runners.
3. Full-codebase coverage and applicable runtime verification.
4. Read-only inspection of project source and configuration.
5. Controlled sequential execution, one specialized Runner at a time.
6. Conservative resource use and automatic waiting under resource pressure.
7. Evidence-based findings with evidence proportional to risk and complexity.
8. Stable finding identities and traceable history across audit cycles.
9. Explicit finding disposition; findings must not silently disappear.
10. Tool-agnostic architecture with mandatory Tool Registry approval.
11. Honest reporting of unavailable, blocked, and unperformed checks.
12. Human accountability for high-risk closure and exceptional dispositions.

## 3. Centralized Orchestrator

AURA RUNNER uses a Centralized Orchestrator architecture.

The Central Runner is the single coordination point responsible for:

- Creating and identifying each audit run.
- Establishing the audit scope and repository revision.
- Loading the approved specialist inventory and Tool Registry.
- Building and controlling the sequential execution queue.
- Checking resource availability before a specialist starts.
- Starting one specialized Runner at a time.
- Collecting and validating specialist outputs.
- Tracking coverage and incomplete checks.
- Correlating and deduplicating findings without discarding distinct evidence.
- Maintaining audit and finding relationships.
- Producing the consolidated audit result.
- Marking the audit complete, incomplete, or blocked according to actual verification results.

Specialized Runners return structured results to the Central Runner. They cannot independently declare the entire audit complete.

The Central Runner must preserve each finding's originating specialist, evidence, rationale, and execution metadata.

## 4. Specialized Runner Inventory

The approved baseline contains seven domain-specific Runners.

| Specialized Runner | Primary inspection responsibility |
|---|---|
| Frontend Runner | UI, pages, components, state management, client-side validation, and user interactions |
| Backend Runner | APIs, services, business logic, authorization enforcement, validation, and backend execution paths |
| Database Runner | Schema, migrations, queries, constraints, transactions, data integrity, and database access patterns |
| Security Runner | Authentication, authorization, secrets handling, trust boundaries, input handling, and security weaknesses |
| AI Provider Runner | Agent/model integrations, provider adapters, capability compatibility, routing, failover, and provider error handling |
| Infrastructure Runner | Environment configuration, deployment definitions, infrastructure resources, queues, storage, networking, and operational configuration |
| Integration Runner | Cross-domain contracts, inter-service behavior, workflow integration, event/state consistency, and end-to-end integration paths |

### 4.1 Domain Boundaries and Overlap

The inventory is a baseline and may evolve as AURA grows.

A technical component may be relevant to more than one domain. This is not a reason to omit it. The Central Runner correlates overlapping findings and retains distinct evidence and perspectives supplied by each specialist.

A shared underlying defect should normally produce one canonical Finding ID with references to all relevant domains. Separate findings are appropriate when causes, impacts, or remediation requirements are materially different.

## 5. Inspection Scope

RUNNER performs static inspection across the complete discovered repository inventory, including files that are inactive or not reached by normal user flows. Runtime verification applies to executable components, services, workflows, and paths for which runtime execution is meaningful and the required environment and dependencies are available. A non-executable file is not required to be executed; it remains subject to applicable static, configuration, dependency, or other inspection.

Scope includes, where present:

- Active and inactive source code.
- Frontend, backend, APIs, workers, shared modules, and internal tools.
- Database schemas, migrations, queries, transactions, and data-integrity rules.
- Business rules, subscriptions, entitlements, payments, quota, and refunds.
- Agent orchestration and AI/media provider adapters.
- Image/video processing and output-validation paths.
- Authentication, authorization, access boundaries, and secret handling.
- Environment, deployment, infrastructure, and CI/CD configuration.
- Direct and transitive dependencies and their configuration.
- Build definitions, scripts, test code, and automation.
- Legacy, deprecated, unused, unreachable, hidden, and rarely used files or paths.
- Error handling, concurrency, race conditions, idempotency, retries, recovery, and failure paths.

A file or execution path must not be excluded solely because it is not reached through the normal frontend.

### 5.1 Static and Runtime Verification

Static inspection and runtime verification serve different purposes and must be reported distinctly.

- Static inspection analyzes source, configuration, dependency relationships, and other artifacts without requiring normal application execution.
- Runtime verification executes approved checks in an appropriate non-Production environment to validate actual behavior.

A static check is not proof of runtime behavior. A simulated provider response is not proof of a real provider integration. Real external-provider tests must follow the non-Production provider testing and cost-control requirements in the Platform Delivery and Quality Governance Specification.

### 5.2 Unavailable Checks

If a check cannot be performed because of missing credentials, unavailable services, unsupported platforms, environment limitations, or another prerequisite, the item must be marked accordingly with a reason.

RUNNER must never convert an unperformed check into a passed check.

## 6. Access and Safety Boundaries

RUNNER has read-only access to project source and configuration, with permission to execute approved verification tools.

### 6.1 Permitted Activities

Subject to the approved Tool Registry and environment safeguards, RUNNER may:

- Read repository files and metadata.
- Inspect source code, configuration, dependency manifests, and documentation.
- Run approved build commands.
- Run approved unit, integration, and runtime tests.
- Run approved linting, static-analysis, dependency, and security scans.
- Execute approved non-Production verification workflows.
- Create audit records, temporary evidence, and generated reports in designated audit storage.
- Read logs and diagnostic outputs available to the audit environment.

### 6.2 Prohibited Activities

RUNNER must not:

- Edit, rewrite, delete, or automatically repair project source files.
- Modify project configuration or dependency manifests.
- Commit, push, merge, or deploy project changes.
- Change Production data or Production configuration.
- Provision or alter cloud infrastructure as part of an audit.
- Run destructive commands against project or user data.
- Bypass access controls or use unregistered tools.
- Treat a tool's ability to write files as permission to modify the project.

Temporary files and generated reports must be isolated from the project source tree or placed in explicitly designated audit-output locations. Any test that inherently changes test data must use isolated, disposable, non-Production test data and must not alter the source repository.

## 7. Controlled Sequential Execution and Resource Governance

The approved execution policy is **Controlled Sequential Execution**.

The priority is stability, low resource contention, and orderly verification rather than maximum audit speed.

### 7.1 One Specialized Runner at a Time

- Only one specialized Runner may be active at a time within an audit run.
- The Central Runner owns the execution queue.
- The next Runner starts only after the current Runner has completed, its output has been collected, and its execution resources have been released.
- Verification tools invoked by a specialist follow the same resource policy. A specialist must not create uncontrolled parallel workloads.
- Independent audit runs must not bypass the same host-level resource coordination controls.

The architecture must not launch all seven specialized Runners concurrently.

### 7.2 Resource Monitoring

Before and during execution, the system monitors relevant host and process resources, including:

- CPU utilization and available processing capacity.
- RAM utilization and available memory.
- GPU utilization and memory, where a GPU exists.
- Disk space and disk I/O pressure.
- Network usage and relevant connection constraints.
- Active audit processes and child processes.

Resource limits must be conservative and account for actual machine capacity and current host activity. Exact thresholds and measurement intervals are implementation parameters and must be validated on supported environments; this specification does not prescribe arbitrary universal percentages.

### 7.3 Automatic Resource Waiting

When resource usage is above a safe operating threshold:

1. Do not start the next specialized Runner.
2. Wait automatically while monitoring relevant resources.
3. Resume the queue when monitored resources return to a safe state.
4. Record resource-related waiting periods and execution decisions in the audit log.
5. If safe execution cannot be established, do not force execution. Report affected checks as blocked or incomplete with the reason.

Ordinary resource pressure must not require the Owner to manually resume the audit.

### 7.4 GPU Policy

GPU usage is disabled by default for RUNNER inspection.

A GPU may be used only when a registered and approved inspection tool genuinely requires it, the environment supports it, and its resource impact is controlled. GPU availability must never be assumed.

### 7.5 Process Isolation and Cleanup

Each Runner execution must have an identifiable execution context and bounded child-process ownership. On completion or failure, the system collects available output, terminates or reconciles its owned processes, releases resources, and persists its execution state before advancing.

A failed or interrupted Runner must not leave unmanaged processes that compete with subsequent checks.

### 7.6 Execution Ordering

The Central Runner follows the approved specialist inventory in a controlled queue. The exact ordering may be selected by the orchestrator based on prerequisites and audit configuration, but execution remains sequential. A genuine prerequisite must be completed and recorded before a dependent check starts.

## 8. Tool Registry and Approval

RUNNER uses a tool-agnostic architecture. It is not permanently tied to one scanner, test framework, build system, or vendor.

Every tool used in an official audit must be registered and approved before use. The AURA Project Owner is the approval authority for adding a tool to the official Tool Registry and for approving material changes to its version, permissions, filesystem scope, network access, or execution behavior. A Developer may propose and technically assess a tool but may not self-approve its use in an official audit.

The Tool Registry records, as applicable:

- Tool identity and name.
- Purpose and inspection category.
- Version and supported platforms.
- Owning or invoking specialized Runner.
- Required permissions.
- Read/write behavior and filesystem scope.
- CPU, memory, GPU, disk, and network characteristics where known.
- Inputs, outputs, and evidence formats.
- Environment requirements.
- Known limitations and failure behavior.
- Approval state and approval history.

An unregistered or unapproved tool must not be used for an official audit. Tool replacement or version changes must be reviewed through the same governance process. The registry preserves which tool and version produced each audit result.

## 9. Coverage Proof

RUNNER uses **Hybrid Coverage Proof**, combining automated inventory with domain checklists.

### 9.1 Automated Inventory

The system enumerates applicable repository and project elements, including files, modules, dependencies, configurations, and identifiable execution paths.

The inventory preserves enough identity and context to compare what was discovered with what was actually inspected.

### 9.2 Domain Checklists

Each specialized Runner maintains an applicable checklist for its inspection domain. Checklists map to the discovered inventory and approved checks.

### 9.3 Coverage Status

Every applicable inventory item or check receives one of these statuses:

| Status | Meaning |
|---|---|
| CHECKED | Applicable inspection was performed and its result recorded |
| NOT CHECKED | Item was identified but has not been inspected |
| BLOCKED | Inspection could not proceed because of a documented blocker |
| NOT APPLICABLE | Check does not apply, with a recorded justification |

NOT APPLICABLE requires a reason. NOT CHECKED and BLOCKED remain visible in the coverage report and are not counted as successful checks.

### 9.4 Coverage Calculation and Audit Completeness

The Central Runner calculates coverage at the applicable inventory-check level. The coverage percentage is **CHECKED ÷ (CHECKED + NOT CHECKED + BLOCKED) × 100**. NOT APPLICABLE items are excluded from this percentage only when their non-applicability is justified and recorded; they remain visible in the report and in the total inventory counts. If there are no applicable checks, the percentage is reported as not applicable rather than 100%.

A percentage alone is insufficient. The report shows counts and identities for checked, not checked, blocked, and not applicable items, with reasons where required.

An audit with required checks still marked NOT CHECKED or BLOCKED is incomplete. RUNNER must not claim complete coverage or a successful full audit in that situation.

## 10. Finding Priority and Classification

Actionable findings use four approved priority levels.

| Priority | Classification | General meaning |
|---|---|---|
| P0 | Critical | Catastrophic operational risk, severe exposure, or inability of a critical system to operate |
| P1 | High | Major core-feature failure or high security/operational risk |
| P2 | Medium | Functional defect or issue with limited or contained impact |
| P3 | Low | Minor defect, maintainability issue, or low-impact risk |

Each finding also includes:

- Confidence level and rationale.
- Evidence and affected location.
- Impact on AURA.
- Recommended action.
- Originating Runner and relevant domain.
- Relevant audit and execution references.

Informational observations are reported separately from actionable findings and do not inflate P0–P3 counts.

Specialized Runners preserve domain-specific risk reasoning. The Central Runner may normalize the shared priority vocabulary but must not erase the evidence or rationale behind a specialist's assessment.

## 11. Finding Evidence Policy

RUNNER uses **Adaptive Evidence**.

### 11.1 P0 and P1

P0 and P1 findings require complete evidence. Where applicable, this includes:

- File, component, and line location.
- Relevant code or configuration excerpt.
- Error output, logs, and scan results.
- Reproduction steps or verification method.
- Observed and expected behavior.
- Impact and affected boundaries.
- Supporting test or runtime evidence.
- Evidence references suitable for independent review.

### 11.2 P2 and P3

P2 and P3 findings require evidence proportional to issue complexity and impact. Evidence must still be sufficient for a Developer to understand, investigate, and reproduce or independently verify the issue where feasible.

### 11.3 Mandatory Complete Evidence

Security findings and critical failures always require complete evidence, regardless of assigned priority.

### 11.4 Repair and Revalidation Evidence

When a finding is repaired, the record retains the original evidence and links it to the repair reference and revalidation result. New evidence must not overwrite historical evidence from the original audit.

## 12. Finding Registry and Audit Storage

The approved storage model is **Hybrid**.

### 12.1 PostgreSQL — Authoritative Finding Registry

PostgreSQL is the authoritative source for finding identity and lifecycle data.

The registry supports:

- Stable Finding IDs.
- Finding classification and priority.
- Confidence and rationale.
- Domain and originating Runner.
- File/component location.
- Evidence references.
- Impact and recommended action.
- Current status and disposition.
- Audit-cycle relationships.
- Repair and revalidation relationships.
- Owner approvals where required.
- Complete status and decision history.

### 12.2 JSON — Structured Exchange and Audit Snapshots

JSON is used for structured communication between specialized Runners and the Central Runner, and for a durable snapshot of each audit cycle.

A snapshot identifies its audit, project/revision context, execution status, coverage summary, findings, and supporting evidence references. A later status change in the Finding Registry must not silently rewrite a prior audit snapshot.

### 12.3 Markdown/HTML — Human-Readable Reports

Each audit produces a readable report for Developers and the Owner. It contains a concise summary, priority breakdown, coverage state, incomplete checks, findings, evidence references, and recommended actions.

The report is a view of the audit snapshot and registry state at a defined point in time. It does not replace the authoritative registry.

### 12.4 Illustrative JSON Structure

The following is illustrative only. It is not an actual finding or an implementation-mandated schema.

    {
      "audit_id": "AUDIT-YYYY-NNNN",
      "project": "AURA",
      "repository_revision": "<commit-or-revision>",
      "execution_status": "completed",
      "audit_outcome": "complete | incomplete | blocked",
      "coverage": {
        "checked": 0,
        "not_checked": 0,
        "blocked": 0,
        "not_applicable": 0
      },
      "summary": {
        "total_findings": 0,
        "p0": 0,
        "p1": 0,
        "p2": 0,
        "p3": 0
      },
      "findings": []
    }

## 13. Finding Lifecycle and Closure Authority

The normal finding lifecycle is:

**OPEN → IN PROGRESS → FIXED → REVALIDATION → CLOSED**

The statuses mean:

- OPEN — a finding has been recorded and requires investigation.
- IN PROGRESS — a Developer is investigating or addressing it.
- FIXED — a change has been made and is ready for verification.
- REVALIDATION — RUNNER is checking whether the issue is resolved.
- CLOSED — the finding has met the applicable closure requirements.

A code change alone does not resolve a finding. Revalidation is required before normal closure.

### 13.1 Closure Authority by Priority

| Priority | Closure authority |
|---|---|
| P0 | Owner approval required after successful revalidation |
| P1 | Owner approval required after successful revalidation |
| P2 | Developer may close after successful revalidation |
| P3 | Developer may close after successful revalidation |

The Developer records the repair and verification references. RUNNER records the revalidation outcome. The Central Runner preserves the final disposition and history.

### 13.2 Exceptional Dispositions

Two exceptional dispositions are available:

- FALSE POSITIVE — evidence establishes that the reported issue is not a valid finding.
- ACCEPTED RISK — the Owner explicitly accepts a documented risk.

Both require Owner approval and recorded supporting evidence and rationale. They must not be used to bypass investigation or hide unresolved defects.

## 14. Recurring Findings and Identity

RUNNER uses a **Hybrid recurring-finding policy**.

- If a later audit confirms the same underlying issue, reopen the existing Finding ID and preserve its full history.
- If a later issue is materially different, create a new Finding ID.
- Similar symptoms alone are not sufficient to merge findings when causes, impacts, or required remediation differ.
- Correlation and duplicate decisions retain evidence and references from all relevant audit cycles.

A reopened finding returns to OPEN and must pass through the applicable lifecycle again.

## 15. Central Aggregation and Duplicate Handling

The Central Runner consolidates specialist outputs. It must:

- Detect likely duplicate findings across domains.
- Correlate findings that share an underlying cause.
- Preserve distinct findings when causes or impacts differ.
- Retain the originating specialist, evidence, and rationale.
- Link related audit executions and affected components.
- Avoid losing a lower-level symptom when it provides useful diagnostic evidence for a broader root-cause finding.

Deduplication must never mean deleting evidence or suppressing a distinct risk.

## 16. Audit Outputs

Every audit report provides:

1. Audit ID and repository revision/snapshot.
2. Overall audit status.
3. Summary of total actionable findings.
4. P0, P1, P2, and P3 breakdown.
5. Informational observations separately.
6. Coverage totals and calculation method.
7. Items marked NOT CHECKED, BLOCKED, or NOT APPLICABLE, with reasons.
8. Finding IDs, locations, impacts, confidence, and recommended actions.
9. Evidence references.
10. Tool names and versions used.
11. Resource waiting, execution interruptions, and relevant operational events.
12. Repair and revalidation status for findings carried over from earlier audits.

The execution status records whether the audit process itself completed, failed, or was interrupted. The audit outcome separately records whether required coverage is complete, incomplete, or blocked. An execution may complete while its audit outcome is incomplete; execution completion does not mean the audit passed, the findings are resolved, or the release is approved. A successful report must not conceal missing required checks.

## 17. Relationship to AURA Quality Pipeline

RUNNER is one stage of AURA's formal quality verification pipeline:

**BUILD → CROSSCHECK → RUNNER → E2E**

The stages retain distinct responsibilities.

- BUILD validates build success and expected artifacts.
- CROSSCHECK performs its separately defined technical consistency checks.
- RUNNER performs the full-codebase audit and finding management defined here.
- E2E validates end-to-end behavior.

RUNNER does not replace BUILD, CROSSCHECK, E2E, or the separate Correction + Repair Runner Result phase.

The formal pipeline runs when the project is ready for the relevant verification cycle. RUNNER is not required after every code edit or every commit.

After relevant repairs, impact-based revalidation is performed. Before release, the complete formal pipeline must run again under the release rules in the Platform Delivery and Quality Governance Specification.

## 18. Security, Privacy, and Environment Requirements

RUNNER operates within AURA's Development, Testing, and Production environment boundaries.

- Routine audit and runtime verification use Development or Testing.
- Production access is not implied by this specification and must not be assumed.
- Production secrets, customer data, and live payment operations must not be exposed to routine audit processes.
- Non-Production provider tests use environment-specific credentials and approved cost controls.
- Test data is isolated and disposable where mutation is necessary.
- Audit reports and evidence are access-controlled because they may contain sensitive implementation or security details.
- Secrets are redacted from logs, evidence, snapshots, and human-readable reports.
- Tool permissions follow least privilege.
- Audit records and approvals are attributable and traceable.

Any exceptional Production verification requires separate, explicit operational authorization and safeguards. This document does not grant it.

## 19. Implementation Requirements

Implementation is designed around these logical capabilities:

- Central orchestration and audit-run state management.
- Specialized Runner contracts and domain checklists.
- Sequential queue and resource gate.
- Process ownership, timeout, and cleanup controls.
- Tool Registry and approval records.
- Repository inventory and coverage mapping.
- Finding Registry and lifecycle history.
- Evidence storage and redaction.
- JSON snapshot generation.
- Markdown/HTML report generation.
- Revalidation and release-pipeline integration.
- Access control and audit logging.

These are required capabilities, not a mandate to introduce a particular vendor, library, service, or microservice boundary. Concrete technology choices must align with the approved AURA Technology Stack and Infrastructure Decision.

## 20. Acceptance Criteria

A RUNNER implementation is not ready for official use until it demonstrates all of the following:

1. A Central Runner coordinates all seven baseline specialist domains.
2. Only one specialized Runner executes at a time under the controlled sequential policy.
3. Resource pressure automatically delays execution and safe conditions permit automatic continuation.
4. GPU use is disabled by default and cannot be activated by an unapproved tool.
5. Audit processes cannot modify project source code.
6. Approved build, test, lint, dependency, static-analysis, and security checks execute within declared permissions.
7. Full-codebase inventory and domain checklists produce traceable coverage results.
8. Unchecked and blocked checks remain visible and prevent a false claim of complete audit coverage.
9. Findings use P0–P3 and include required metadata and evidence.
10. Findings persist in the PostgreSQL registry and retain stable identities across audit cycles.
11. JSON snapshots and human-readable reports can be generated and traced to the same audit.
12. Finding lifecycle, closure authority, exceptional dispositions, and recurring-finding behavior are enforced.
13. Central aggregation detects duplicates without suppressing distinct evidence or risks.
14. Runtime checks distinguish real execution from simulation and clearly report unavailable prerequisites.
15. Audit evidence and reports protect secrets and remain access-controlled.
16. Audit completion, interruption, resource waiting, and blocked states are accurately recorded.

Failure to satisfy a required criterion is reported as an implementation gap; it must not be silently waived.

## 21. Deferred Implementation Parameters

The following are implementation parameters rather than additional Owner decisions. They must be selected, tested, documented, and kept consistent with the approved principles:

- Exact resource thresholds, sampling intervals, and safe-resume criteria.
- Process timeout and cleanup behavior.
- Supported host operating systems and minimum machine requirements.
- Exact specialist execution order where prerequisites exist.
- Repository inventory implementation and file/path identity rules.
- Tool versions, configuration, and domain-specific checklists.
- JSON schema versioning and evidence-reference conventions.
- Finding matching and duplicate-correlation algorithms.
- Evidence retention, report retention, and access-control implementation.
- Database schema, indexes, and registry transaction behavior.
- Audit-run interruption and recovery details.
- Runtime test data setup and cleanup.
- Integration points with BUILD, CROSSCHECK, E2E, and Correction + Repair Runner Result.

These parameters are resolved by the technical implementation team using conservative defaults and verification. They do not require repeated Owner decisions unless a proposed choice changes an approved principle, creates material cost or security exposure, or changes product behavior.

## 22. Approval and Change Control

The architecture and governance decisions recorded in this specification are approved as the baseline for future RUNNER design.

Any proposed change that affects the following requires explicit Owner approval:

- Centralized orchestration or the specialist-domain baseline.
- Read-only audit boundaries.
- Full-codebase and runtime-verification scope.
- Finding priority and closure authority.
- Finding Registry and audit snapshot principles.
- Coverage-proof requirements.
- Tool approval governance.
- Sequential execution and resource-protection principles.
- Production access or data boundaries.
- Release readiness and unresolved-finding rules.

Routine implementation details listed in Section 21 may be decided by the technical team without reopening the Owner decision process, provided they remain within the approved architecture and governance.

**Current status:** Architecture and governance baseline approved. Implementation, infrastructure provisioning, and Production operation are not authorized by this document alone.
