# 2nd Brain

A personal, searchable notes library that runs as a Claude artifact. This repo holds the source of the app so every change is tracked and can be rolled back.

- `app/index.html` is the whole app (single file).
- `data-backups/` is where saved data backups go (see its README). Backup files are git-ignored because this repo is public.

## Live and test copies

| Copy | Purpose |
|---|---|
| Live "2nd Brain" artifact | The real app with real data |
| "2nd Brain TEST" artifact (private) | Sandbox. Every change is tried here first |

## How we work

Changes go on a branch, then a pull request. Nothing is pushed straight to `main`. After a publish, the version is tagged in GitHub.

## Changelog

### 2026-12-11: Add "Download backup (.json)" button
- **What changed:** A second backup button next to the existing spreadsheet one. It saves every card (all fields, archived ones included) as `2nd-brain-backup-YYYY-MM-DD.json`. The existing `.xlsx` button is untouched.
- **How to test:** Open the TEST artifact, click **Import from spreadsheet** if it is empty, click **Download backup (.json)**, confirm the save prompt, then open the file and check `count` matches the number of cards. Also confirm **Download backup (.xlsx)** still works.
- **How to restore:** The previous live version is saved in this repo's first commit (`app/index.html`, "baseline"). To roll back, republish that file's contents to the live artifact as a small edit. To restore data, see `data-backups/README.md`.

### 2026-12-11: Baseline
- Saved the live artifact as-is into `app/index.html`.
