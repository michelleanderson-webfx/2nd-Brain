# Data backups

Put the `2nd-brain-backup-YYYY-MM-DD.json` (or `.xlsx`) files from the app's backup buttons in this folder **on your own computer or a private place**, not in GitHub.

This repository is public, and the backups contain your notes. `.gitignore` blocks `*.json` and `*.xlsx` here so they cannot be committed by accident.

## Using a backup
1. Before testing a change, load the latest backup into the TEST artifact (ask Claude to do the load).
2. The JSON file has `app`, `format`, `exportedAt`, `count` and `items` (one entry per card, with its original id). Images are stored as references to the app's image storage and are not inside the file.
