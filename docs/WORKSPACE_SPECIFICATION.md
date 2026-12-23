# Workspace Specification

**Project:** AURA — Automated Universal Rendering & Art  
**Document:** Workspace Specification  
**Status:** Approved  
**Version:** 1.1

## 1. Overview

Workspace is AURA's media editing environment. It is dedicated to creating, editing, reviewing, and managing editing sessions. It is not a project-management or task-management system.

Users can enter an editing workflow from Workspace or from Media Library:

- From Workspace, the user selects **New Editing** and then selects the media to process.
- From Media Library, the user selects media and chooses **Edit**.

Both entry points lead to the same editing system and execution foundation.

## 2. Workspace Landing Page

The Workspace landing page provides access to the main editing entry points and ongoing work.

The established landing-page options are:

- **New Editing** — Start an editing process by selecting media.
- **Reference-Based Creation** — Create or edit media using visual references that the Agent analyzes and adapts to the user's selected media.
- **AI Editing Mode** — Request edits through natural-language interaction with the Agent.
- **Previous Editing** — Return to existing editing sessions, including unfinished and completed sessions.
- **Quick Access** — Provide shortcuts to relevant Workspace content and actions.

Reference-Based Creation and AI Editing Mode use the same production foundation. They are interaction modes, not separate execution systems.

The detailed content and ordering of Quick Access remain a UI design matter.

## 3. Editing Bubbles

Each editing process is maintained in an independent Editing Bubble. The interaction model is conversation-based, similar to a chat session.

### 3.1 Bubble Behavior

- Each editing process has its own Bubble and independent conversation context.
- The Bubble title can be edited by the user.
- The user can permanently delete a Bubble.
- Starting another editing process does not remove or replace an existing Bubble.
- Opening a Bubble returns directly to its last conversation state rather than showing only a summary.
- The Agent interacts with the user through the Bubble conversation.

### 3.2 Previous Editing

Previous Editing provides access to both unfinished and completed sessions. Sessions are separated by their status so users can identify work that is still in progress and work that has been completed.

### 3.3 Auto-Save and Retention

Editing Bubble state and conversation progress are automatically saved.

Each Bubble and its internal content follow a 30-day retention period calculated from the Bubble's creation time.

- Activity does not reset or extend the retention period.
- A warning is displayed three days before scheduled deletion and communicates the scheduled deletion date.
- Manual deletion is permanent.
- There is no Archive, Trash, Recycle Bin, or restore feature.

Deleting a Bubble permanently removes its conversation and all content that remains internal to that Bubble. It does not delete assets already saved independently to Media Library.

## 4. Media Sources and Asset Relationships

A Bubble can use source and reference media uploaded from the user's device or selected from Media Library.

- Existing Library assets are reused rather than unnecessarily duplicated.
- Newly uploaded source and reference media are stored once in their appropriate Media Library categories.
- Source media, reference media, generated results, and revisions are distinct assets or asset references within the editing workflow.
- Deleting one Bubble asset does not automatically delete another asset.
- Deleting a source or reference does not delete generated results that already exist.
- Deleting an individual generated result or revision does not delete other revisions.
- Deleting a Bubble removes its internal assets and history, while independently saved Library assets remain available.

Media Library and Workspace have independent lifecycles. The detailed Library rules are defined in the Media Library Specification.

## 5. Workspace Layout

The editing workspace contains a Preview Canvas and two supporting panels:

- **Agent Execution panel** — Displays processing information.
- **Media panel** — Displays the media being processed.

The user-defined layout reference identifies the media area as the blue panel and the execution information area as the red panel.

### 5.1 Normal Mode

In Normal Mode:

- The Agent Execution panel is positioned on the right side.
- The Media panel is positioned on the right side, below the Agent Execution panel.
- The Preview Canvas occupies the main working area.

### 5.2 Preview Mode

In Preview Mode:

- The Agent Execution panel moves to the left side.
- The Media panel moves to the left side, below the Agent Execution panel.
- The Preview Canvas occupies the main working area.

The user can adjust the layout, including panel sizes.

## 6. Unified Execution Engine

Normal Mode and Preview Mode use one Unified Execution Engine.

Preview Mode is an interaction and review surface. It is not a second Agent or an independent execution system.

The active mode determines which interaction surface is active:

- When Normal Mode is active, Preview Agent interaction is inactive.
- When Preview Mode is active, Normal Mode Agent interaction is inactive.

There must be no duplicate execution or parallel Agent jobs for the same active editing process.

A Preview requires a processed media result. Once a result exists, the user can enter Preview Mode and request revisions from there. Those revisions are executed by the same Unified Execution Engine.

Preview remains visible while a revision is processing. During processing, Preview interactions are locked. When execution completes, the Preview updates to the resulting version and interactions are unlocked.

Only one execution may be active for an Editing Bubble at a time.

## 7. Agent Execution Panel

The Agent Execution panel presents a concise, interactive view of the current processing activity, similar to a running machine.

It displays:

- Process or stage name.
- Current execution status.
- Progress indicator.

The panel does not provide detailed technical drilldowns.

Supported execution statuses are:

- **Pending**
- **Processing**
- **Completed**
- **Failed**


Execution stages are dynamic and must reflect work actually being performed. AURA must not display fabricated stages or progress. Once execution starts, users cannot cancel or modify that active execution. Internal termination of provider operations for failure, timeout, or cleanup is system-controlled and must not be presented as a user cancellation.

## 8. Preview Mode

Preview Mode provides a focused environment for reviewing processed media and requesting revisions. It is not intended to be a full professional manual editor.

### 8.1 Basic Canvas Controls

The Preview Canvas provides:

- Zoom In.
- Zoom Out.
- Fit to Screen.
- Reset View.
- Pan Canvas.

Advanced professional editing controls are outside the established Preview Mode scope.

### 8.2 Before and After Comparison

Preview supports side-by-side Before and After comparison.

- The default Before version is the previous version.
- The default After version is the currently selected version.
- The user can manually change the version shown in either comparison position.

### 8.3 Revision Gallery

The Revision Gallery displays revision thumbnails in a horizontal row.

- Selecting a thumbnail opens that revision in Preview.
- Selection is for preview; there is no separate Set as Active action or confirmation step.
- If the user requests a new revision while a particular version is selected, the Agent uses that selected version as the working context.
- A result that fails technical integrity checks or explicit user constraints is not added to the Revision Gallery. Subjective creative-quality scoring must not be used to reject an otherwise technically valid result.

The current revision is the active result by default. Earlier versions remain available for comparison and selection.

## 9. Target-Based Object Comments and References

Users can select an object or mark an area in Preview and attach comments to that target.

### 9.1 Comment Threads

- Multiple comment threads can exist for the same object.
- Each thread maintains its own context and history.
- A thread may be used to request revisions.
- Comments and resulting revisions remain associated with their intended target.

### 9.2 Additional Object References

Users can attach additional media as references to a selected object or its comment thread.

References may be uploaded from the device or selected from Media Library. Multiple references may be attached.

Each reference must be explicitly assigned to its intended object or thread. References assigned to one object or thread must not be mixed into another object's context.

### 9.3 Target Identification

The Agent attempts to identify the intended target from the user's selection, marked area, comments, and supplied references.

If multiple candidate targets exist, the Agent presents the candidates for the user to choose. If the target remains uncertain, the Agent asks for clarification. The Agent must not execute a target-specific revision until the target is confirmed.

### 9.4 Contextual Adjustment

When editing a selected target, the Agent may adjust surrounding visual elements when needed to produce a natural result. Such adjustments must remain relevant to the user's instruction and must not substantively change other objects without user intent.

## 10. Intent Understanding and Confirmation

The Agent interprets an editing request using three core elements:

- **Target** — What object, area, or media the user intends to change.
- **Intent** — What outcome or change the user wants.
- **Constraints** — Conditions and boundaries that must be respected.

The Agent uses available visual selection, marked areas, comments, natural-language instructions, and references to understand the request.

AURA follows Adaptive Confirmation with Preview Interpretation:

- When the target, intent, and constraints are sufficiently clear, the Agent proceeds without unnecessary confirmation.
- When ambiguity could materially affect the result, the Agent asks a focused clarification.
- When useful, the Agent may show its visual interpretation before performing the revision.

The Agent should handle routine editing reasoning autonomously rather than requiring users to configure ordinary technical details. User-selected instructions, preferences, and explicit output constraints take precedence over the Agent's default creative choices. The Agent must not silently replace or weaken them.

## 11. Revision History and Version Selection

Workspace maintains both object-level revision context and full Preview history.

- The user can review revisions associated with an object.
- The user can review the broader sequence of Preview versions.
- The current revision is active by default.
- Previous versions remain available for comparison and selection.
- Selecting a version in the Revision Gallery changes the working context for a subsequent revision request.
- Each generated result or revision is an independent asset.
- Deleting one revision does not delete another revision.

Revision Gallery selection is a preview and working-context selection. It does not create a separate Set as Active workflow.

## 12. Agent Verification and Result Validation

Before execution, the Agent verifies its understanding of the user's intent, selected target and working version, source/reference assignments, and explicit constraints. It should handle routine technical reasoning autonomously and ask a focused clarification only when material ambiguity prevents reliable execution.

This verification is not subjective creative-quality scoring. AURA must not reject an otherwise technically valid result merely because an automated subjective score considers it insufficiently artistic.

After generation, the system performs technical integrity and explicit-constraint validation. This includes file readability, valid media structure, successful processing, and user-specified objective requirements. For video, the final output must match the exact duration selected by the user.

A result that fails technical integrity or an explicit user constraint is not a successful result and must not be added to the Revision Gallery. The system may perform bounded internal technical recovery or compatible-provider failover. Exact operational limits are defined by the technical architecture. If the system cannot satisfy the required constraints, the execution is Failed; the applicable quota refund rules are defined in the Business Model, Subscription and Quota Specification.

A successfully generated result that meets explicit constraints remains a successful result even if the user subjectively prefers a different creative outcome. The user may provide new instructions and request another revision.

## 13. Save to Media Library

Generated editing results are not automatically saved to Media Library.

Every successful generated editing result provides a **Save to Library** action. Saving is an explicit user action and does not require an additional naming, category, or confirmation dialog.

### 13.1 Save Behavior

- Only the result explicitly selected by the user is saved.
- The destination category is assigned automatically as **EDITING RESULT**.
- The filename is generated automatically using the Media Library naming convention: `{source_name}_edited_{sequence}.{extension}`.
- The first source media selected by the user determines the filename base.
- Sequence numbering starts at `01`, is unique within the applicable naming sequence, and is never reused, including after deletion or expiration.
- Existing Library assets must never be overwritten.
- Users may rename an Editing Result after it has been saved to Media Library.
- Saving a result does not remove it from the Bubble.
- Each result and revision can be saved independently. A Bubble may therefore have multiple results saved to Media Library.

### 13.2 Save Status

After a successful save, the result displays **Saved to Library** and the Save to Library action is disabled for that saved instance.

If the Library item is manually deleted or automatically expires while its Bubble still exists, the Bubble result remains available and its status returns to **Save to Library**. The user may save it again, using a new sequence number.

### 13.3 Save Failure and Retry

If saving fails:

- The result remains available in the Bubble.
- A failure notification is displayed.
- The user is offered **Try Again**.
- The user does not need to repeat the editing process.
- Retrying must not create duplicate Library assets if the original save operation succeeded but its response was delayed or lost.

## 14. Independent Retention and Deletion

Editing Bubble retention and Media Library retention are independent.

- Bubble content follows the Bubble's 30-day retention period from Bubble creation.
- Each Library item follows its own 30-day retention period from the time it enters Media Library.
- Activity does not reset or extend either retention period.
- Each system displays its own warning three days before scheduled deletion.
- Deleting a Bubble does not delete assets already saved to Media Library.
- Deleting or expiring a Library item does not delete its corresponding result from a Bubble that still exists.
- If a Library item is deleted or expires first, the result can be saved again while its Bubble remains available.
- If a Bubble expires first, independently saved Library assets remain available until their own retention periods expire.

Manual deletion of a Bubble is permanent. Individual Bubble assets can also be deleted permanently. Deleting an individual asset must not cascade to other assets or revisions.

## 15. Design Principles

Workspace follows these principles:

- **Editing-Focused:** Workspace is for media editing, not project or task management.
- **Independent Sessions:** Each editing process has its own persistent Editing Bubble.
- **Unified Execution:** Normal and Preview interactions use one execution foundation.
- **No Duplicate Processing:** Only one execution is active per Bubble at a time.
- **Target-Aware Editing:** Revisions remain tied to the selected object, thread, and working version.
- **Adaptive Confirmation:** The Agent proceeds when intent is clear and clarifies material ambiguity.
- **Quality-Controlled Revisions:** Failed results are not presented as successful revisions.
- **Explicit Library Saving:** Generated editing results enter Media Library only through user action.
- **Independent Lifecycles:** Bubble content and saved Library assets follow separate deletion and retention rules.


## 16. User Choice and Explicit Output Constraints

User-selected instructions, preferences, targets, references, and output constraints are authoritative. The Agent may choose routine technical methods and provider orchestration internally, but must not silently alter the user's requested creative outcome or explicit output properties.

For video, the selected duration is an exact requirement. If the user selects 60 seconds, the final validated video must be exactly 60 seconds. A shorter or longer output is not a successful result. AURA must adapt generation and processing to meet the requested duration; if it cannot, the execution fails and the applicable quota refund rules apply.

An alternative that changes the user's requested outcome or explicit constraints requires the user's approval before a new execution begins.
