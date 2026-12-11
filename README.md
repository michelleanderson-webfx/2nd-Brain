# 2nd Brain

A personal, searchable notes library that runs as a Claude artifact. This repo holds the source of the app so every change is tracked and can be rolled back.

- `app/index.html` is the whole app (single file).
- `data-backups/` is where saved data backups go (see its README). Backup files are git-ignored because this repo is public.

## Live and test copies

| Copy | Purpose |
|---|---|
| Live "2nd Brain" artifact | The real app with real data |
| "2nd Brain TEST" artifact (private) | Sandbox. Every change is tried here first. It has a very light pink page background so it is obvious which one you are in |

## How we work

Changes go on a branch, then a pull request. Nothing is pushed straight to `main`. We do not use version tags. Every published change is saved in GitHub's history, so any past version can be restored: ask Claude to restore a past version (by date or PR) and it republishes that version of `app/index.html`.

## TEST-only difference (never copy to live)
The TEST artifact is `app/index.html` plus one extra line, added just before `</style>` of the first style block:

```css
:root, :root[data-theme] { --bg: #ffeef4 !important; }
```

When publishing a change to TEST, add that line again. When publishing to live, do not include it. The repo's `app/index.html` is always the live version.

## Changelog

### 2026-12-11: Published to live
- Live artifact updated with the backup button as small edits (not a whole-file replace). Verified live file matches `app/index.html` (sha256 `ac80f80c...e4deb`).
- TEST copy given a light pink background (TEST only).

### 2026-12-11: Add "Backup to Drive + download (.json)" button
- **What changed:** A second backup button next to the existing spreadsheet one. One click downloads `2nd-brain-backup-YYYY-MM-DD.json` (every card, archived included) and also saves a copy in the Google Drive "backups" folder (timestamped name so nothing is overwritten). The existing `.xlsx` button is untouched. The page now declares the `mcp` capability for the Google Drive connector (`create_file` only).
- **How to test:** Open the TEST artifact, click **Import from spreadsheet** if it is empty, click **Backup to Drive + download (.json)**, allow the downloads and Google Drive prompts, then check the file landed in the Drive folder and `count` matches the number of cards. If Drive is declined, the download still happens and the status line says why. Also confirm **Download backup (.xlsx)** still works.
- **How to restore:** The previous live version is saved in this repo's first commit (`app/index.html`, "baseline"). To roll back, republish that file's contents to the live artifact (and remove the `mcp` declaration). To restore data, see `data-backups/README.md`.

### 2026-12-11: Baseline
- Saved the live artifact as-is into `app/index.html`.
