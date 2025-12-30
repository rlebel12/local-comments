# Design Summary: Workspace Folder Save Location

**Status:** Pending Review

## Problem Statement

When using VS Code with a multi-root workspace (multiple folders open), the current "workspace" save location option saves all comments to the first workspace folder. This doesn't work well when:
- Working in Claude Code from a directory that isn't the "main" workspace folder
- Different projects in the workspace should have isolated comment storage
- Users want comments to travel with their project when moving folders

## Proposed Solution

Add a new `saveLocation` option called `"workspaceFolder"` that saves comments to the workspace folder containing the commented file. Each workspace folder gets its own `local-comments.json` file, and the sidebar aggregates comments from all workspace folders.

**Example:**
```
Workspace with two folders:
  /home/user/repo-a/
  /home/user/repo-b/

With saveLocation: "workspaceFolder":
  Comment on /home/user/repo-a/src/file.ts → saved to /home/user/repo-a/local-comments.json
  Comment on /home/user/repo-b/lib/file.ts → saved to /home/user/repo-b/local-comments.json
```

## Design Decisions

### Decision 1: Use VS Code Workspace Folder API (not Git)

**Context:** How should we determine which "project root" a file belongs to?

**Options Considered:**
- **Git root detection**: Walk up directories looking for `.git`, or use `git rev-parse --show-toplevel`
  - Pros: Handles git worktrees, submodules accurately
  - Cons: Requires git, doesn't work for non-git projects, adds complexity
- **VS Code workspace folder API**: Use `vscode.workspace.getWorkspaceFolder(uri)`
  - Pros: Works for any project type, integrates with VS Code's model, simple
  - Cons: Less granular than git (doesn't handle nested repos)

**Decision:** Use VS Code's `getWorkspaceFolder()` API

**Rationale:** More general-purpose, simpler implementation, aligns with VS Code's workspace model. Users who need git-specific behavior can use submodules or separate workspaces.

**Tradeoffs:** Won't automatically detect nested git repos within a workspace folder. Users with monorepos containing multiple git repos would need to add them as separate workspace folders.

### Decision 2: Error on Files Outside Workspace Folders

**Context:** What happens when commenting on a file not in any workspace folder?

**Options Considered:**
- **Fall back to home directory**: Save to `~/local-comments.json`
- **Fall back to file's parent directory**: Save next to the file
- **Raise error**: Show error message, don't save comment

**Decision:** Raise an error

**Rationale:** With `workspaceFolder` mode, the user explicitly wants per-project storage. Silently falling back could cause confusion about where comments are stored. An explicit error guides users to either add the folder to their workspace or switch save location modes.

**Tradeoffs:** Less permissive than fallback approaches. Users commenting on standalone files must change settings.

### Decision 3: Aggregate Comments from All Workspace Folders

**Context:** How should the sidebar display comments when using multiple workspace folders?

**Decision:** Load and display comments from all workspace folder comment files in a single unified view.

**Rationale:** Users expect to see all their comments regardless of which project they're in. The file path display already shows relative paths, making it clear which project each comment belongs to.

### Decision 4: Don't Modify .gitignore

**Context:** Should we automatically add `local-comments.json` to `.gitignore`?

**Decision:** No, users manage `.gitignore` themselves.

**Rationale:** Modifying repository files without explicit user action is surprising. Users may want to share comments (team annotations) or have their own gitignore conventions.

### Decision 5: Keep In-Memory Structure Unchanged, Partition on Save

**Context:** The global `commentData` is keyed by absolute file path. How should we handle partitioning when saving to multiple workspace folder files?

**Options Considered:**
- **Change in-memory structure**: Add workspace folder grouping to `commentData`
  - Pros: Clear separation, faster saves
  - Cons: Breaking change, affects all code touching `commentData`
- **Partition on save**: Keep flat structure, group by workspace folder only during save
  - Pros: Minimal code changes, existing code unchanged
  - Cons: Slightly more work on each save

**Decision:** Keep the flat `commentData` structure. Partition by workspace folder only when saving.

**Rationale:** The absolute file paths already encode which workspace folder each comment belongs to. We can derive the workspace folder from the file path using `getWorkspaceFolder()`. This avoids breaking changes to the data model.

**Algorithm for saveComments():**
1. Group `commentData` entries by workspace folder root
2. For each workspace folder with comments, write a separate JSON file
3. For workspace folders with no comments, optionally delete the JSON file or leave it empty

## Component Scope

**In Scope:**
- New `"workspaceFolder"` option for `saveLocation` setting
- New `getWorkspaceFolderRoot(filePath)` utility function
- Modified `getCommentFilePath(filePath?)` - add optional parameter and new case
- New `getAllCommentFilePaths()` function for loading from multiple files
- Modified `loadComments()` to aggregate from all workspace folder files
- Modified `saveComments()` to partition and save to correct workspace folder files
- Error handling for files outside workspace folders
- Updated enum and description in `package.json`

**Out of Scope:**
- Git root detection (explicitly not implementing)
- Automatic `.gitignore` modification
- Migration from existing comment files to new locations
- Per-file or per-directory granularity (only workspace folder level)
- Sidebar filtering by workspace folder

## Interface Definitions

```typescript
/**
 * Get the workspace folder root for a given file path.
 * @param filePath Absolute path to a file
 * @returns Workspace folder fsPath, or null if file is outside all workspace folders
 */
function getWorkspaceFolderRoot(filePath: string): string | null

/**
 * Get the comment file path for a given file.
 * When saveLocation is "workspaceFolder", returns path based on the file's workspace folder.
 * For other modes, returns the single configured path (ignores filePath parameter).
 *
 * @param filePath Optional file path to determine workspace folder (required for "workspaceFolder" mode)
 * @returns Absolute path to the comment file
 * @throws Error if saveLocation is "workspaceFolder" and file is outside all workspace folders
 */
function getCommentFilePath(filePath?: string): string

/**
 * Get all comment file paths that should be loaded.
 * For "workspaceFolder" mode, returns paths for all workspace folders.
 * For other modes, returns single path array.
 */
function getAllCommentFilePaths(): string[]
```

**Updated Configuration Schema (package.json):**

```json
{
    "localComments.saveLocation": {
        "type": "string",
        "default": "home",
        "enum": ["home", "workspace", "custom", "workspaceFolder"],
        "enumDescriptions": [
            "Save to user's home directory",
            "Save to the first workspace folder (existing behavior)",
            "Save to a custom specified path",
            "Save to each file's workspace folder (per-project isolation)"
        ],
        "description": "Choose where to save the comments JSON file"
    }
}
```

**Note:** The existing `"workspace"` option description in package.json says "Save to workspace root directory" but the code uses `workspaceFolders[0]` (first folder only). The new `"workspaceFolder"` option provides true per-folder isolation. Consider updating the `"workspace"` description to clarify it uses only the first folder.

## Dependencies

**Internal Dependencies:**
- `getCommentFilePath()` - existing function (lines 27-51), needs optional parameter added
- `loadComments()` - existing function (lines 53-92), needs multi-file aggregation
- `saveComments()` - existing function (lines 108-130), needs partitioning logic
- `commentData` - existing global (line 25), structure unchanged

**External Dependencies:**
- `vscode.workspace.getWorkspaceFolder(uri)` - VS Code API (not currently used, will add)
- `vscode.workspace.workspaceFolders` - VS Code API (already used at line 34)

## Testing Strategy

**Approach:** Manual testing in Extension Development Host with multi-folder workspace

**Key Test Areas (mapped to requirements):**

| Requirement | Test Case |
|-------------|-----------|
| Per-project isolation (Problem Statement) | Comments on files in different workspace folders save to separate JSON files |
| Comments travel with project (Problem Statement) | Moving a workspace folder preserves its local-comments.json |
| Multi-folder aggregation (Decision 3) | Sidebar shows comments from all workspace folders |
| Error on external files (Decision 2) | Commenting on file outside workspace shows error message |
| Single folder behavior | With one workspace folder, behaves like current "workspace" option |
| Mode switching | Changing saveLocation reloads comments from new location(s) |
| Dynamic folders | Adding/removing workspace folders updates available comment files |

## Risks and Tradeoffs

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Comments "disappear" when switching modes | Medium | High | Document in setting description; no automatic migration |
| Confusion between "workspace" and "workspaceFolder" | Medium | Medium | Clear enum descriptions differentiate first-folder vs per-folder behavior |
| Performance with many workspace folders | Low | Low | Comment files are small; synchronous file I/O acceptable |
| Race condition when saving to multiple files | Low | Medium | Save operations are synchronous; partition before writing |
| Caller breakage from getCommentFilePath parameter | Low | Low | Parameter is optional; existing callers work unchanged for non-workspaceFolder modes |

---

_This summary is ephemeral - it will be deleted with the plan after implementation completes._
