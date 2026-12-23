# Media Library Specification

**Project:** AURA — Automated Universal Rendering & Art  
**Document:** Media Library Specification  
**Status:** Approved  
**Version:** 1.0

## 1. Overview

The Media Library is AURA's centralized media storage and management system.

It provides users with a structured location for managing uploaded media and generated editing results.

The Library uses fixed platform-defined categories. Users cannot create custom categories, folders, subfolders, or tags.

## 2. Library Categories

The Media Library consists of four fixed categories:

- **IMAGES** — Image and photo media.
- **VIDEO** — Video media.
- **AUDIO** — Audio media.
- **EDITING RESULT** — Media generated through AURA editing processes.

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

Reference media and user-provided source media are stored once in their appropriate Library categories.

During editing processes:

- Source media is used without creating additional stored copies.
- Reference media is not saved again as part of the editing output.
- User-provided source media is not saved again as part of the editing output.
- Only newly generated editing results are saved.

Every completed editing result is automatically stored in the EDITING RESULT category.

Editing results are independent media assets. Their continued availability does not depend on the existence of their original source or reference media.

## 5. Editing Result Metadata

Each editing result stores the following metadata:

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

Editing results receive an automatically generated filename based on the first source media selected by the user.

The default naming convention is:

`{source_name}_edited_{sequence}.{extension}`

Examples:

- `portrait_edited_01.jpg`
- `portrait_edited_02.jpg`
- `travel_video_edited_01.mp4`

Sequence numbers start at `01` and must never be reused, including after deletion.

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

## 11. Design Principles

The Media Library follows these principles:

- **Centralized Storage:** Uploaded media and editing results are managed through one Library.
- **Fixed Organization:** Media is organized using platform-defined categories.
- **No Media Duplication:** Editing processes must not create unnecessary stored copies of source media.
- **Independent Editing Results:** Generated results remain available independently of their original sources.
- **User-Controlled Deletion:** Users can manually delete any media in their Library.
- **Permanent Deletion:** Deleted media is not moved to a temporary Trash or Recycle Bin.
- **Automatic Retention:** Every media item follows its own fixed 30-day retention period.
- **Transparent Metadata:** Editing results expose their creation date and Agent-generated instruction.
