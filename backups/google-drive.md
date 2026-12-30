# Google Drive copy

Every day at 08:00 UTC, after the last backup of the night, a job copies the whole [Garage](./garage.md) bucket to a Google Drive. It is the second off-site copy: if `sunraku` is lost too, the backups are still there.

Google only stores what restic already encrypted. Without the restic password, the files are unreadable, to Google as to anyone.

| Setting | Value                                                                     |
| ------- | ------------------------------------------------------------------------- |
| Job     | CronJob `offsite-copy`, namespace `backups-offsite`, cluster `production` |
| Folder  | `rpcu-backups/current` in the Drive: one folder per backup, as in Garage  |
| Deleted | `rpcu-backups/deleted/<date>`: files Garage removed, kept 30 days         |
| Access  | Only the files the job created (`drive.file`), not the rest of the Drive  |
| Size    | About 2 GB (December 2026), well within Google's free 15 GB               |
| Source  | Atlas, `infrastructure/backups/offsite/`                                  |

## How it works

```
Garage on sunraku ── rclone sync ──► Google Drive: rpcu-backups/current
                                        └─ files Garage deleted ─► rpcu-backups/deleted/<date> (30 days)
```

1. **Copies** what changed since the day before.
2. **Checks** that both sides have the same files, with the same size and, where both sides know it, the same checksum.
3. **Removes** the `deleted` folders older than 30 days.

Each night, restic removes old backups from Garage. On Drive, those files go to `deleted/<date>` first, so a mistake on Garage can be undone for 30 days.

::: warning If Garage is almost empty, nothing is copied
When Garage holds less than half the files of the copy, the job fails instead of copying, and the copy stays as it is. Look at `sunraku` before doing anything else.
:::

## Setting it up

This is done once, by the owner of the Google account. Nothing here goes into Git.

**1. Create a Google OAuth client.** In the [Google Cloud console](https://console.cloud.google.com/):

1. Create a project, for example `rpcu-backups`.
2. **APIs & Services → Library**: enable the **Google Drive API**.
3. **Google Auth Platform → Branding**: give an app name and your email.
4. **Audience**: choose **External**, add yourself as a test user, then **Publish app**. While it is in testing, Google stops the token after 7 days. This scope needs no review from Google.
5. **Data Access → Add or remove scopes**: add `.../auth/drive.file`.
6. **Clients → Create client**, type **Desktop app**. Note the client ID and secret.

**2. Get a token**, on a computer with a browser and [rclone](https://rclone.org/install/):

```bash
rclone authorize drive "$(printf '{"client_id":"%s","client_secret":"%s","scope":"drive.file"}' \
  'CLIENT_ID' 'CLIENT_SECRET' | base64 | tr -d '\n')"
```

Sign in with the Google account that will hold the copy. rclone then prints a token: a line starting with `{"access_token":`.

**3. Store it in Vault** at `secrets-production/backups/gdrive`, from Vault's web interface:

| Key             | Value                         |
| --------------- | ----------------------------- |
| `client-id`     | the client ID                 |
| `client-secret` | the client secret             |
| `token`         | the whole line rclone printed |

**4. Turn it on**: in Atlas, remove `suspend: true` from `infrastructure/backups/offsite/cronjob.yaml`, and add `offsite-copy` to the `BackupDatabaseMissed` alert in Argus.

::: danger Keep the Google account safe
Whoever controls it can delete the copy. Use a strong password and two-step verification.
:::

## Restoring from Google Drive

No cluster and no `sunraku` are needed: any computer with [restic](https://restic.net/) and the **restic password** will do.

**1. Download one backup's folder**, for example `postgres-twenty`, from `rpcu-backups/current` on [drive.google.com](https://drive.google.com). Or, with rclone set up as in step 2 above:

```bash
rclone copy gdrive:rpcu-backups/current/postgres-twenty ./postgres-twenty
```

**2. Read it with restic:**

```bash
export RESTIC_PASSWORD='…'       # from the password manager
restic -r ./postgres-twenty snapshots
restic -r ./postgres-twenty restore latest --target ./restore
```

Vault's own backup is the folder `vault-mgmt`: restore it as described in [Restoring](./restore.md#vault).

::: tip A backup removed in the last 30 days
Its files are in `rpcu-backups/deleted/<date>`. Copy them back into the backup's folder, then run `restic -r <folder> snapshots` again.
:::

## Checking it

```bash
kubectl -n backups-offsite get cronjob offsite-copy             # last success
kubectl -n backups-offsite logs job/<latest job>                # what was copied, free space left
```

Once it is turned on, `BackupDatabaseMissed` sends a Discord message when the last good copy is over 27 hours old.
