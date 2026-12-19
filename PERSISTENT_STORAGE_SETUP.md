# Keep website accounts across updates, source deletion, and re-downloads

Website accounts and coin balances are stored in one central data directory, separate from the replaceable application source:

- `users.sqlite3` — authoritative account database
- `users.json` — automatically refreshed backup/export

## Required hosting setup (do this once)

1. Create a persistent disk/volume with your hosting provider.
2. Mount it at `/data` (or another permanent mount path).
3. Set `PERSISTENT_DATA_DIR=/data` in the service environment. Optionally set `USERS_DB_PATH=/data/users.sqlite3`.
4. Deploy/redeploy the source ZIP without deleting, detaching, or recreating that disk.

The app automatically imports the old `users.json` file on first startup if the database is empty. It then writes the database and JSON backup to the persistent directory. Replacing or deleting the application source folder will not delete the accounts as long as the persistent volume remains attached.

## Important limitations

A ZIP file cannot itself preserve future registrations. If you delete the persistent volume, change to a different empty volume, or deploy on hosting without persistent storage, accounts cannot survive that operation. Back up `/data/users.sqlite3` and `/data/users.json` regularly. For multiple server instances, use a shared persistent database/storage service rather than separate local disks.

For local development, the fallback is `persistent_data/` inside the project and is not safe if the entire project folder is deleted.
