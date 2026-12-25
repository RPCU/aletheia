# Web interface

[volsync.production.rpcu.lan](https://volsync.production.rpcu.lan) shows the backups of every volume and works on them. It opens over NetBird, for RPCU administrators (the `rpcu-admin` role).

| Action      | What it does                                                                 |
| ----------- | ---------------------------------------------------------------------------- |
| Back up now | Starts a backup right away. The next scheduled one still happens             |
| Browse      | Opens the folders of a backup                                                |
| Download    | Saves one file as it is, or a folder as a `.zip`                             |
| Keep (pin)  | Protects a backup from the automatic cleanup, until you unpin or delete it   |
| Delete      | Removes one backup for good. The space comes back at the next weekly cleanup |

::: tip Before a risky change
Click **Back up now**, wait for "is backed up", then **pin** the new backup. Without the pin, the next backup of the same day replaces it.
:::

## What it doesn't do

- **Schedules, retention, new volumes**: these stay in Git. See [Adding a backup](./index.md#adding-a-backup).
- **Restoring into an application**: follow [Restoring](./restore.md). To get one file back, downloading it here is enough.
- **Postgres and Vault**: only volumes are listed.

## Good to know

- Three backups can run at once, because each one takes [disk slots](../operations/storage.md#disk-slots-per-worker) on a worker.
- A session lasts 8 hours. Someone who loses the `rpcu-admin` role keeps access until theirs ends.
- Creations, deletions, pins and downloads are logged with the person's name. In the logs, look for `audit`.

## How it is deployed

The code is in [RPCU/volsync-ui](https://github.com/RPCU/volsync-ui). A push to `main` builds the image, stores it in zot, and creates a release in the [developer platform](../platform/index.md). To put a release online, promote it to the `public` environment, the one on the production cluster. Despite that name, this application is only reachable internally.
