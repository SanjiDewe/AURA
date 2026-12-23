# Media Library Specification

**Project:** AURA — Automated Universal Rendering & Art  
**Document:** Media Library Specification  
**Status:** Approved  
**Version:** 1.1

## 1. Overview

The Media Library is AURA's centralized media storage and management system.

It provides users with a structured location for managing uploaded media and editing results explicitly saved by the user.

The Library uses fixed platform-defined categories. Users cannot create custom categories, folders, subfolders, or tags.

## 2. Library Categories

The Media Library consists of four fixed categories:

- **IMAGES** — Image and photo media.
- **VIDEO** — Video media.
- **AUDIO** — Audio media.
- **EDITING RESULT** — Media generated through AURA editing processes and explicitly saved by the user.

Media is automatically assigned to its appropriate category.

Users cannot manually change media categories or move media between categories.

## 3. Media Organization

The Media Library follows a fixed organizational structure.

The following capabilities are not supported:

- User-created categories.
- Custom folders and subfolders.
- User-created tags.
- Manual category reassignment.
- Manual media relocation between categories.

## 4. Media Storage and Duplication

AURA follows a No Media Duplication principle.

Source media and reference media are stored once in their appropriate Library categories. When an existing Library asset is selected for an editing process, AURA reuses that asset rather than unnecessarily storing another copy.

During editing processes:

- Existing source media is reused without creating an unnecessary stored copy.
- Existing reference media is reused without creating an unnecessary stored copy.
- Newly uploaded source and reference media are stored once in their appropriate Library categories.
- Generated editing results remain within their Editing Bubble until explicitly saved by the user.
- Every successful generated editing result provides a **Save to Library** action.
- Only editing results explicitly selected and saved by the user are stored in the EDITING RESULT category.
- Generated editing results must never be automatically saved to the Media Library.

After a successful Save to Library operation, the saved result becomes an independent Library asset. Saving a result does not remove it from its Editing Bubble.

Deleting source or reference media does not delete or affect editing results previously generated from those sources. Deleting a Library editing result does not delete the corresponding result retained in an active Editing Bubble.

## 5. Editing Result Metadata

Each editing result saved to the Library stores the following metadata:

### 5.1 Creation Date

The creation timestamp is recorded using AURA server time in UTC.

When displayed, the timestamp is converted to the user's local timezone and formatted according to their selected regional and language settings.

### 5.2 Agent Instruction / Prompt

AURA stores the instruction or prompt formulated by the Agent and used during the editing process.

This is distinct from the original prompt entered by the user.

The Agent Instruction / Prompt:

- Is visible when the user opens the Media Library.
- Is displayed as a shortened preview.
- Can be copied in its complete form.
- Cannot be edited through the metadata interface.

No separate editing history feature is established by this specification.

## 6. File Naming

Editing results receive an automatically generated filename when saved to the Library, based on the first source media selected by the user.

The default naming convention is:

`{source_name}_edited_{sequence}.{extension}`

Examples:

- `portrait_edited_01.jpg`
- `portrait_edited_02.jpg`
- `travel_video_edited_01.mp4`

Sequence numbers start at `01` and must never be reused, including after deletion or expiration.

Existing editing results must not be overwritten by subsequent results.

When multiple source media files are used, the first media selected by the user determines the base filename.

The generated filename remains unchanged if the original source media is deleted.

Users may manually rename Editing Result files after saving them.

Original uploaded and reference media cannot be manually renamed.

## 7. Search

Each Library category provides its own Search functionality.

Search is limited to the currently opened category and supports filename-based searching.

Search does not include:

- Cross-category searching.
- Creation Date searching.
- Agent Instruction / Prompt searching.

## 8. Manual Deletion

All media in the Library can be manually deleted, including:

- Uploaded media.
- Reference media.
- Editing results.

Manual deletion is permanent and requires a second confirmation.

AURA does not provide a Trash, Recycle Bin, or temporary deleted-media folder.

Deleting source or reference media does not delete or affect editing results previously generated from those sources.

Deleting a saved editing result from the Library does not delete its corresponding result in an Editing Bubble. If that Bubble still exists, the result's Library-save status returns to **Save to Library**, allowing the user to save it again.

No media is excluded from manual deletion based on its use in previous editing processes.

## 9. Bulk Deletion

AURA supports Bulk Delete within a single Library category.

The deletion interface provides:

- Select Mode.
- Individual media selection.
- Select All.
- Selected item counter.
- Delete action.

Media from different categories cannot be combined in a single Bulk Delete operation.

### 9.1 Deletion Workflow

1. The user opens a Library category.
2. The user activates Select Mode.
3. The user selects individual media or uses Select All.
4. AURA displays the number of selected items.
5. The user initiates the Delete action.
6. AURA requests deletion confirmation.
7. A second confirmation is required before permanent deletion.
8. After successful deletion, Select Mode automatically closes.

If the user cancels at the second confirmation stage, the deletion is aborted. Select Mode remains active, and the previous selection is preserved.

## 10. Automatic Retention and Deletion

Every media item has an individual retention period of 30 days, calculated from the time it enters the Media Library.

The retention timer is independent for each media item.

Adding new media does not reset or extend the retention period of existing media.

Retention extensions are not permitted.

### 10.1 Expiration Warning

AURA displays a warning indicator on the specific media item three days before its scheduled deletion.

The warning must communicate the scheduled deletion date.

The indicator is displayed within the Media Library.

### 10.2 Relationship to Editing Bubbles

Media Library retention and Editing Bubble retention are independent.

- If a Library item expires while its Editing Bubble still exists, the Bubble result remains available and its Library-save status returns to **Save to Library**. The user may save it again, subject to the normal filename sequence rules.
- If an Editing Bubble expires while a saved Library item still exists, the Library item remains available until its own retention period expires.
- Deleting an Editing Bubble does not delete Library assets that were saved from it.
- Deleting or expiring a Library item does not delete the corresponding result from an Editing Bubble that still exists.

A Library item that is saved again after deletion or expiration receives a new sequence number. Previously used sequence numbers are never reused.

## 11. Design Principles

The Media Library follows these principles:

- **Centralized Storage:** Uploaded media and user-saved editing results are managed through one Library.
- **Fixed Organization:** Media is organized using platform-defined categories.
- **No Media Duplication:** Editing processes reuse existing source and reference assets rather than creating unnecessary stored copies.
- **Explicit Result Saving:** Generated editing results are stored in the Library only after the user chooses Save to Library.
- **Independent Editing Results:** Generated results remain independent of their original source media.
- **Independent Storage Lifecycles:** Library assets and Editing Bubble content follow separate retention and deletion lifecycles.
- **User-Controlled Deletion:** Users can manually delete any media in their Library.
- **Permanent Deletion:** Deleted media is not moved to a temporary Trash or Recycle Bin.
- **Automatic Retention:** Every Library media item follows its own fixed 30-day retention period.
- **Transparent Metadata:** Saved editing results expose their creation date and Agent-generated instruction.
