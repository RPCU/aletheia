# Web interface

[volsync.production.rpcu.lan](https://volsync.production.rpcu.lan) shows the backups of every volume and Postgres database, and works on them. It opens over NetBird, for RPCU administrators (the `rpcu-admin` role).

| Action      | What it does                                                                 |
| ----------- | ---------------------------------------------------------------------------- |
| Back up now | Starts a backup right away. The next scheduled one still happens             |
| Browse      | Opens the folders of a backup (volumes)                                      |
| Download    | Saves one file as it is, a folder as a `.zip`, a database as a `.dump`       |
| Restore     | Puts a database back to a backup (databases only)                            |
| Keep (pin)  | Protects a backup from the automatic cleanup, until you unpin or delete it   |
| Delete      | Removes one backup for good. The space comes back at the next weekly cleanup |

::: tip Before a risky change
Click **Back up now**, wait for "is backed up", then **pin** the new backup. Without the pin, the next backup of the same day replaces it.
:::

## Restoring a database

Open the database, click the restore icon next to a backup, and type the database's name. It then:

1. fetches the backup, and stops there if it can't be read
2. backs up the **current** state, marked `Before restore`
3. replaces the content in a single transaction

If any step fails, the live database is not changed. To undo a restore, restore the `Before restore` backup. Those stay until you delete them.

::: warning Stop the application first if you can
What it writes during the restore, usually less than a minute, is lost. Afterwards, restart it if it misbehaves, especially if it was updated since that backup: it may need to upgrade the old data.

```bash
kubectl -n airtrail rollout restart deployment airtrail
```

:::

## What it doesn't do

- **Schedules, retention, new volumes**: these stay in Git. See [Adding a backup](./index.md#adding-a-backup).
- **Restoring a volume**: follow [Restoring](./restore.md). To get one file back, downloading it here is enough.
- **Vault**: see [Restoring](./restore.md#vault).

## Good to know

- Three backups can run at once, because each one takes [disk slots](../operations/storage.md#disk-slots-per-worker) on a worker.
- A session lasts 8 hours. Someone who loses the `rpcu-admin` role keeps access until theirs ends.
- Creations, restores, deletions, pins and downloads are logged with the person's name. In the logs, look for `audit`.
- The application can only start the backup and restore jobs defined in Atlas (`infrastructure/backups/postgres/`). A cluster policy refuses anything else.

## How it is deployed

The code is in [RPCU/volsync-ui](https://github.com/RPCU/volsync-ui). A push to `main` builds the image, stores it in zot, and creates a release in the [developer platform](../platform/index.md). To put a release online, promote it to the `public` environment, the one on the production cluster. Despite that name, this application is only reachable internally.
