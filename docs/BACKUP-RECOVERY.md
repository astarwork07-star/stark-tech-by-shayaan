# STARK TECH database backup and recovery runbook

## Scope

The production Worker stores the shop database in one SQLite-backed Durable Object:

- Worker: `stark-tech-by-shayaan`
- Durable Object class: `Shop`
- Durable Object name: `shop` (the Worker calls `idFromName('shop')`)

This runbook is for the Cloudflare account owner/operator. It is not an application dashboard feature. Never put Cloudflare API tokens, exported databases, customer records, or database credentials in GitHub or chat.

## Scheduled backup procedure

1. Use a trusted Windows machine with encrypted disk storage. Install the official Cloudflare CLI (`cf`) version 1.0.0 or newer and SQLite command-line tools. Confirm the CLI version with `cf --version`.
2. Sign in using an account with at least Editor access to the Worker. Prefer interactive authentication; do not paste API tokens into source files, shell history, or chat.
3. Create a private backup folder outside the repository. Restrict access to the Windows account and enable device encryption.
4. Export the named object:

   ```powershell
   cf durable-objects export --worker stark-tech-by-shayaan --class Shop --name shop --output .\stark-tech-shop.sqlite
   ```

5. Check the command result. Do not accept an export marked `incomplete: true`. The export is a point-in-time cold-storage snapshot and can omit very recent acknowledged writes; do not assume it is fully current.
6. Verify the SQLite file:

   ```powershell
   sqlite3 -readonly .\stark-tech-shop.sqlite "PRAGMA integrity_check;"
   ```

   The expected result is `ok`. Also inspect the schema with `.tables` and confirm expected business tables exist.
7. Encrypt the backup using an approved encrypted archive/container or encrypted backup destination before moving or uploading it. Keep the encryption key separately from the backup. Never store an unencrypted copy in a shared folder.
8. Record the backup date/time, export result (complete/incomplete), file size and integrity-check result in a backup log. Keep multiple dated backups and periodically verify that an older backup can still be opened.

## Important export limitations

- Cloudflare's export reads snapshots and WAL history from cold storage. Recent writes may not yet be included even when the export succeeds.
- Keep the exported SQLite file private: it contains customer details, device identifiers, repair records, user account data and password hashes.
- A successful export is not proof of a successful restore.
- Do not edit the exported database and upload it back to production. This export interface is for downloading/inspection; it is not a database-import workflow.

## Recovery options

### Accidental or unwanted changes within the last 30 days

SQLite-backed Durable Objects support Point-in-Time Recovery (PITR). It restores the same Durable Object in place, including SQL and Durable Object KV state. It replaces current state with the selected earlier state, so later transactions disappear.

**Do not initiate PITR casually.** First stop business writes using a controlled maintenance window, export and preserve the current state if possible, choose and independently verify the target time, and obtain owner approval. Cloudflare's PITR API requires an operator-controlled restore bookmark and a Durable Object restart. This repository does not currently expose a safe, audited recovery control in its dashboard. Perform PITR only with an experienced Cloudflare operator following the current Cloudflare documentation and a documented rollback plan.

Cloudflare documentation:
- SQLite storage and PITR: https://developers.cloudflare.com/durable-objects/api/sqlite-storage-api/
- Database export and its limitations: https://developers.cloudflare.com/durable-objects/observability/export-database/

### Disaster recovery outside the PITR window

A downloaded export is not, by itself, a supported import/restore path into a Durable Object. Do not create a new production namespace or overwrite live data based on an improvised SQLite upload. A separate, tested migration/rebuild procedure is required before claiming disaster recovery is complete.

## Release gate

Backup/recovery is **not signed off** until all of the following are demonstrated by the owner/operator:

- A complete export is produced from the actual production Worker.
- SQLite integrity check returns `ok`.
- The encrypted backup is stored in a separate, access-controlled location.
- A restore procedure is rehearsed safely (preferably in a disposable test Worker/namespace).
- The recovery point and recovery time objectives are documented.
- The owner knows who can access backups and how encryption keys are recovered.

Until then, do not enter real customer records or treat the system as production-ready.
