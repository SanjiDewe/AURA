# AURA Business Model, Subscription and Quota Specification

**Project:** AURA — Automated Universal Rendering & Art  
**Document:** Business Model, Subscription and Quota Specification  
**Status:** Approved Product Rules — Commercial Values Partially Pending  
**Version:** 0.1  
**Scope:** Initial Web and Android Platform

---

## 1. Purpose

This document records AURA's subscription, account access, quota, top-up, execution charging, and AI-provider orchestration rules. It defines user-facing commercial behavior and the rules that technical implementation must preserve.

Commercial examples are illustrative unless explicitly marked approved. This document does not authorize application implementation or infrastructure provisioning.

## 2. Core Business Principles

- Users purchase AURA outcomes and capacity, not direct access to third-party AI providers.
- AURA manages provider selection, provider costs, failover, and operational orchestration internally.
- All subscription packages use the same professional quality standard. Package differences concern capacity and explicitly defined entitlements, not an undisclosed reduction in output quality.
- The user's selected instructions, preferences, constraints, and requested output properties are authoritative. AURA must adapt its execution strategy to satisfy them where technically and legally possible.
- AURA must not silently replace a user's creative choice with an alternative.
- AURA must communicate limitations clearly when a request cannot be fulfilled.

## 3. Subscription Packages

AURA uses monthly subscription packages. The current package names and example prices/capacities are planning examples only and are not final commercial commitments.

| Example Package | Example Monthly Price | Example Daily Image Quota | Video Quota |
|---|---:|---:|---|
| Basic | USD 15 | 5 images | Seconds allocation pending |
| Menengah | USD 25 | 10 images | Seconds allocation pending |
| Pro | USD 35 | 15 images | Seconds allocation pending |
| Editor | USD 65 | 25 images | Seconds allocation pending |

All packages must follow the same professional quality standard. Final prices, image allocations, video-seconds allocations, resolution entitlements, and package-specific limits remain pending commercial approval.

## 4. Subscription Billing

- Billing is monthly only in the initial business model.
- Subscriptions renew automatically unless the user cancels.
- Cancellation stops the next renewal; paid access remains active until the current paid billing period ends.
- Annual and lifetime subscriptions are not part of the approved initial model.
- A global payment gateway architecture is required; the payment provider is not yet selected.

## 5. Account Access and Entitlements

### 5.1 New Users

New users must purchase a paid subscription before accessing creation and editing capabilities. There is no free trial or free creation allowance for new users.

### 5.2 Existing Subscribers After Expiration

An existing subscriber whose paid period ends without renewal transitions to the Free Plan account state. This state provides account access only; it does not provide free media creation or editing.

### 5.3 Account-Only Access

Users without an active paid subscription may:
- Sign in and manage their account profile.
- View available packages and prices.
- View billing and payment history.
- Purchase or reactivate a subscription.

They may not access Workspace, AI generation, editing execution, or Media Library functionality while they lack an active paid entitlement.

## 6. Payment Failure

- AURA performs three automatic payment retries.
- Each retry is scheduled 24 hours after the preceding failed attempt.
- There is no paid-feature grace period beyond the active billing period.
- Paid access remains available through the already-paid period.
- If the billing period ends without successful payment, paid features are locked even if payment retries continue afterward.

## 7. Upgrade and Downgrade

### 7.1 Upgrade

- An upgrade takes effect immediately after full payment for the new package is confirmed.
- No prorated credit or partial refund is applied to the previous package.
- New package entitlements and quota caps take effect after payment confirmation.
- The upgrade transaction starts a new billing cycle.
- Quota already consumed during the current UTC day remains consumed; upgrading does not reset daily usage.

### 7.2 Downgrade

- A downgrade is scheduled for the next billing cycle.
- The current package remains active until that cycle ends.
- The lower package takes effect at the next billing cycle.
- No mid-cycle refund or price adjustment is applied.
- The user may change or cancel a scheduled downgrade before its effective date.
- If existing daily usage exceeds the lower package's cap when the downgrade takes effect, no additional daily allowance is available until the next daily reset. Usage history is retained.

## 8. Quota Model

AURA maintains separate quota balances for:
- Image generation/editing.
- Video generation/editing, measured in Video Seconds.

Quota is based on successful user-approved output, not the provider's internal cost. Provider costs, provider usage, and provider switching are managed internally by AURA and are not exposed as provider-level charges to users.

Before execution, AURA must display the exact AURA quota amount that will be consumed. The user must approve that amount before execution begins. AURA must not add a user charge because a provider is more expensive or a failover occurs.

## 9. Daily Quota

- Daily quota resets at 00:00 UTC.
- The reset is global and corresponds to 07:00 WIB.
- Unused daily quota does not roll over.
- When daily quota is exhausted, users may purchase an eligible Top-Up and/or upgrade their subscription.
- Consumption order is daily quota first, then Top-Up.
- Image and video balances remain separate.

## 10. Video Seconds and Exact Duration

**Owner-confirmed rule:** Video quota is measured in individual seconds of final video duration, not in 5-second units. Each subscription plan allocates a balance of Video Seconds. The requested duration maps directly to that usage: a 30-second video consumes 30 Video Seconds, a 1-minute-35-second video consumes 95 Video Seconds, and a 2-minute video consumes 120 Video Seconds.

### 10.1 User-Selected Duration Is a Required Output Constraint

The duration selected by the user is the required duration of the final output, not an estimate or a soft target.

- If the user selects 60 seconds, the final video must be exactly 60 seconds.
- A 55-second or 65-second output does not satisfy a 60-second request and must not be registered as a successful final result.
- AURA must adapt its generation, processing, provider selection, and any supported duration-adjustment steps to meet the selected duration.
- Provider capability checks must consider whether the provider and processing pipeline can produce the exact requested duration.
- Automatic provider failover may be used when a provider cannot complete the required operation or satisfy the duration constraint.
- AURA must not silently change the requested duration or ask the user to accept a different duration as though it were equivalent.
- If AURA cannot produce and technically validate the exact requested duration after bounded compatible-provider and internal recovery handling, the execution is Failed and the reserved quota is fully restored according to the original quota source and its original expiry.

The exact provider-specific method for achieving duration accuracy, including generation segmentation, extension, trimming, frame-rate/time-base handling, and final container validation, is a technical design matter. It must preserve the user's requested content and must not be assumed to be supported by every provider.

### 10.2 Video Quota Charging

The Video Seconds amount displayed and approved before execution is the amount charged for a successful output. Usage is calculated directly from the final output duration in seconds: a successful 120-second video consumes 120 Video Seconds. The output must pass exact-duration validation before the execution is marked successful and quota is settled. Failed executions restore the reserved quota under the failure and refund rules in this specification.

## 11. Top-Up Products

- Image Top-Up and Video Top-Up are separate products.
- Video Top-Up is denominated in Video Seconds.
- Top-Up products use predefined packages and fixed prices; arbitrary user-entered quantities are not supported.
- Each purchase transaction contains one Top-Up package of one type.
- Multiple purchases are allowed, including repeated purchases of the same package.
- Top-Up may be purchased even when daily quota remains.
- Credit is added only after successful payment confirmation.
- Multiple successful purchases accumulate as separate credits.
- Daily quota is consumed before Top-Up.
- When multiple Top-Up credits exist, the credit with the nearest expiry is consumed first (FEFO).
- Each Top-Up credit expires at the end of the billing period applicable when it was purchased. Package upgrades, downgrades, or later purchases do not change its original expiry.
- Top-Up remains available after subscription cancellation until its original expiry. If the user reactivates after that expiry, expired credit is not restored.
- Successful Top-Up purchases are non-refundable, except where a system error requires restoration of a lost balance.
- Duplicate payment notifications must not duplicate credit. Two separate successful payment transactions create two separate credits.

Top-Up package quantities and prices remain pending commercial approval.

## 12. Quota Ledger, Reservation, Settlement, and Refunds

AURA must maintain an auditable quota ledger that distinguishes daily quota and each individual Top-Up credit.

- Quota reservation, settlement, and refund operations must be atomic and idempotent.
- The exact amount is displayed and approved before execution.
- Successful execution settles the approved amount.
- Failed execution restores 100% of the reserved amount.
- A refund restores the original quota source and preserves its original expiry.
- If the original daily quota has already expired, the refund is recorded but does not create usable quota in a later daily period.
- If the original Top-Up credit has expired, the refund does not extend or recreate that expired credit.
- Provider failover and internal technical retries do not consume additional user quota.
- AURA must prevent duplicate settlement or duplicate refunds.

## 13. Pre-Execution Review and Confirmation

The user may review or preview the proposed editing request before execution. This review is optional.

A final confirmation step is mandatory before execution starts. The confirmation must make clear the requested output constraints and the exact quota amount to be consumed.

After the user confirms and execution begins:
- The submitted execution input is locked.
- The user cannot cancel or modify the active execution.
- The system may internally terminate provider operations for timeout, failure, or cleanup, but this is not a user cancellation.
- Any new user-requested change must be submitted as a new execution after the current execution reaches a terminal state.

The user is responsible for the submitted instructions and inputs after execution begins. AURA remains responsible for internal technical failures and must apply the approved failure/refund policy.

## 14. Execution Outcomes and Quota Treatment

### 14.1 Successful Execution

An execution is successful only when the requested operation is complete and the generated output passes applicable technical integrity and explicit user-constraint validation. For video, exact requested duration is a required technical constraint.

A successfully generated result consumes the exact quota amount approved before execution.

### 14.2 Subjective Dissatisfaction

If an output satisfies the explicit technical constraints and is successfully generated but is not to the user's personal taste, the quota remains consumed. AURA does not guarantee subjective perfection.

This rule does not permit AURA to ignore explicit user instructions or objective constraints such as selected video duration.

### 14.3 Failed Execution

If all compatible providers fail, or an AURA internal technical failure prevents successful output, the execution is Failed and 100% of the reserved user quota is refunded using the original quota source and expiry.

An output that fails required technical validation, including exact video duration, is not a successful output and must not consume quota.

## 15. Agent Verification and Quality Boundary

The Agent must verify its understanding of:
- User intent.
- Selected target and working revision.
- Supplied source and reference media.
- Object/reference assignments.
- Explicit constraints and requested output properties.

The Agent may ask a focused clarification when material ambiguity prevents reliable execution. It must not ask unnecessary questions about routine technical details.

This verification is not subjective creative-quality scoring. AURA must not reject a technically valid result merely because an automated subjective score considers it insufficiently artistic. Technical integrity and explicit user constraints remain valid completion checks.

## 16. AI Provider Selection and Orchestration

- Provider selection is fully automatic and controlled by AURA.
- The end user does not need to select an AI model or provider.
- Provider routing prioritizes the best potential output quality while considering required capabilities, availability, latency, and internal cost constraints.
- AURA may automatically fail over across all compatible providers.
- Compatibility must include the user's explicit output constraints, including exact video duration, media type, format, and required operation.
- Failover attempts must be bounded by operational limits to prevent infinite retries and unbounded cost. Exact limits remain a technical decision.
- Provider switching must not silently weaken or alter user requirements.
- If all compatible providers fail, the execution is Failed and 100% of the reserved quota is restored.
- AURA manages provider cost differences internally. User quota does not increase due to provider choice, failover, or provider cost differences.

## 17. Provider Cost Management

Provider costs are internal AURA operating costs. Users see AURA quota consumption only.

AURA must monitor provider costs, usage, latency, availability, and failure rates to protect subscription economics without violating user-approved output requirements or reducing the quality standard across packages.

## 18. Security and Operational Integrity

The implementation must protect payment records, quota balances, provider credentials, user media, and execution records. Payment webhooks, quota ledger operations, and provider callbacks must be authenticated, idempotent, and auditable.

## 19. Pending Commercial and Technical Decisions

The following remain pending and must not be treated as approved values or vendor choices:

- Final subscription prices and package names.
- Daily image quota and Video Seconds allocation for each package.
- Top-Up package quantities and prices.
- Package-specific resolution or other entitlements.
- Payment gateway vendor and integration.
- Exact technical methods for producing and validating arbitrary requested video durations across providers.
- Provider list, provider-specific capability matrix, and provider terms.
- Operational limits for provider timeouts, retries, failover, and cost ceilings.
- Monitoring thresholds and commercial cost guardrails.

## 20. Relationship to Other Specifications

- Workspace Specification defines editing interaction, Bubbles, Preview, revisions, and result saving.
- Technical Architecture Specification defines service boundaries, execution lifecycle, provider adapters, persistence, and operational controls.
- Technology Stack and Infrastructure Decision defines the selected initial technology baseline.
- Media Library Specification defines Library categories, metadata, naming, saving, retention, and deletion.

Where implementation details are not defined, the relevant product rule in this document remains authoritative for subscription, quota, execution charging, provider orchestration, and exact requested video duration.

## 21. Implementation Boundary

This document records product and business rules. It does not authorize application code, infrastructure provisioning, payment activation, or external provider contracts. Those require separate implementation and operational approval.
