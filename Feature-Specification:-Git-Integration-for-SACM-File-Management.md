# Feature Specification: Git Integration for SACM File Management

## 1. Purpose

Enable the tool to integrate with a Git repository for managing SACM XML files, providing:

- Version control
- Change tracking
- History and traceability
- Collaboration workflows

The feature replaces the need for a custom history/versioning system while preserving full user control over their data.

---

## 2. Scope

### Included

- Load SACM files from a local Git repository
- Edit SACM files through the tool
- Save changes back to the filesystem
- Detect file modifications (dirty state)
- Stage and commit changes via the UI
- Display basic repository status

### Not Included (Phase 1)

- Remote operations (push/pull)
- Merge conflict resolution UI
- Branch management (beyond current branch display)
- Semantic diff (future phase)
- Automatic commit per change

---

## 3. Core Principles

- Git is the versioning layer, not the editing model
- All data remains local
- User retains full control over commits
- Tool must never corrupt SACM structure
- No hidden persistence outside the repository

---

## 4. User Workflow

### 4.1 Open Repository

1. User selects a local folder
2. Tool validates:
   - Folder is a Git repository (.git exists)
   - SACM files are present (.xml)
3. Tool loads SACM files into memory

---

### 4.2 Edit SACM Content

User can:

- Add elements (Claim, Strategy, Solution, etc.)
- Modify text
- Create/remove relationships
- Move elements within the model

Changes are stored in memory until saved.

---

### 4.3 Save Changes

- Tool writes updated SACM XML files to disk
- Formatting should remain stable and readable
- IDs and references must be preserved

---

### 4.4 Detect Changes

Tool detects:

- Modified files
- Added files
- Deleted files

Display:

- File list with status:
  - Modified
  - New
  - Deleted

---

### 4.5 Commit Changes

User initiates commit:

1. Select files (default: all changed)
2. Enter commit message
3. Tool performs:
   - git add
   - git commit

---

## 5. Functional Requirements

### 5.1 Repository Detection

- Must detect valid Git repository
- Must fail gracefully if not valid

---

### 5.2 File Handling

- Support multiple SACM files per repo
- Maintain file structure (folders, modules)
- No automatic file renaming

---

### 5.3 Change Tracking

- Detect file-level changes
- Show status in UI
- Update in real-time or on save

---

### 5.4 Commit Interface

- Input field for commit message
- Show staged files
- Confirm before commit

---

### 5.5 Error Handling

Handle:

- Invalid repo
- Git command failure
- File write failure
- Permission issues

---

## 6. Non-Functional Requirements

### 6.1 Safety

- Must never corrupt SACM XML
- Validate before save (basic structure)

---

### 6.2 Performance

- Must handle large safety cases (1000+ nodes)
- File operations should be fast (<100ms typical)

---

### 6.3 Offline Capability

- Must work fully offline
- No external dependencies required

---

### 6.4 Transparency

- No hidden commits
- No background Git operations without user awareness

---

## 7. Architecture Overview

### Layers

1. Editor Model — In-memory SACM representation
2. Persistence Layer — Load/save XML files
3. Validation Layer — Ensure structural correctness
4. Git Integration Layer — Status, Add, Commit

---

## 8. Data Flow

User Action → Editor Model → Save → XML Files → Git Status → Commit

---

## 9. Acceptance Criteria

### AC1: Open Repository
- Given a valid Git repo
- When user opens it
- Then SACM files are loaded successfully

### AC2: Edit and Save
- Given a loaded SACM file
- When user modifies content and saves
- Then XML file reflects changes correctly

### AC3: Change Detection
- Given modified files
- When viewing repo status
- Then changes are correctly listed

### AC4: Commit Changes
- Given modified files
- When user commits
- Then commit is created with correct message

### AC5: No Data Loss
- Given any edit operation
- Then no data is lost or corrupted

---

## 10. Risks and Mitigations

| Risk | Mitigation |
|------|-----------|
| Corrupt XML | Validate before save |
| Broken references | Add validation layer (Phase 2) |
| Git complexity for users | Keep UI simple |
| Too many commits | Manual commit only |

---

## 11. Future Enhancements

### Phase 2
- Structural validation (IDs, references)
- Warning system for invalid SACM

### Phase 3
- Semantic diff (model-aware)
- Change summaries

### Phase 4
- Remote Git support (push/pull)
- Branch management
- Review workflows

---

## 12. Open Questions

- Should the tool auto-stage files on save?
- Should we support partial file commits?
- How strict should XML formatting preservation be?
- How to handle large modular SACM structures?

---

## 13. Summary

This feature provides:

- Immediate value through version control
- Strong alignment with SACM modular structure
- Foundation for advanced review and diff capabilities

Git integration should be implemented early, but incrementally.
