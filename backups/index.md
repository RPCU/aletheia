# Backups

Every night, the clusters send encrypted backups to [Garage](./garage.md), an S3 server on a separate VPS (`sunraku`). They protect against a deleted volume, a broken upgrade, and the loss of the Ceph storage.

::: danger Keep these outside the infrastructure
Without the first two, the backups **cannot be read by anyone**. Store them in a password manager:

1. the **restic password**: it encrypts every backup
2. at least **2 of the 3 Vault unseal keys**: a restored Vault stays locked without them
3. the **Garage access key, secret and `ca.crt`**: replaceable, but having them saves time
4. access to the **Google account** that holds the [second copy](./google-drive.md)

If everything is down, start with [Everything is down](./everything-down.md).

:::

## What is backed up

| What                                                                                                                                                                                        | How                                                              | When (UTC)    | Repository       |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- | ------------- | ---------------- |
| Vault                                                                                                                                                                                       | Raft snapshot                                                    | 01:50         | `vault-mgmt`     |
| Postgres: Dawarich, AirTrail, SparkyFitness, Jellystat, Twenty, Vaultwarden, Ente Photos, Paperless-ngx                                                                                     | `pg_dump`                                                        | 02:10 – 03:10 | `postgres-<app>` |
| Volumes: Jellyfin, Seerr, Radarr, Sonarr, Chaptarr, Prowlarr, Bazarr, Komga, Omnibus, qBittorrent, Jellysweep, Ente Photos, and the uploads of Dawarich, AirTrail, SparkyFitness and Twenty | Volume snapshot, with [VolSync](https://volsync.readthedocs.io/) | 04:15 – 06:15 | `<volume name>`  |

Each keeps **7 daily and 4 weekly** copies.

The documents of Paperless-ngx are saved more often: every 6 hours it writes its own export (documents plus a list of everything known about them), and its volume is backed up 30 minutes later. It keeps 8 six-hourly, 14 daily, 8 weekly and 12 monthly copies. To restore, import the export into an empty Paperless-ngx of the same version.

All of them are encrypted by [restic](https://restic.net/) before leaving the cluster.

## What is not

| What                                   | Why                                                                                                     |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Films, series, comics (`media` volume) | Too large, can be downloaded again                                                                      |
| Game servers                           | Deliberate choice                                                                                       |
| Caches, Redis                          | Rebuilt by the applications                                                                             |
| etcd                                   | Deliberate choice. The Kamaji datastores have a daily local snapshot (7 kept), on the same Ceph storage |
| The developer platform's database      | Not yet                                                                                                 |

A second copy of everything goes to [Google Drive](./google-drive.md) every day, so losing `sunraku` too doesn't lose the backups.

## How it works

```
volume ── snapshot ──► VolSync ─┐
Postgres ── pg_dump ────────────┼─► restic (encrypts) ── HTTPS ──► Garage on sunraku
Vault ── Raft snapshot ─────────┘
                                                                      │
                                                                      └─ daily copy ──► Google Drive
```

- **Volumes** are copied from a snapshot, so applications keep running.
- **Postgres** is dumped rather than copied, because a dump also restores into a newer version.
- **Vault** encrypts its own snapshot, so that one is encrypted twice.

The definitions are in Atlas (`infrastructure/backups/`), and in Argus for Vault (`infrastructure/vault/backup.yaml`).

## Knowing when a backup fails

Grafana sends a Discord message when:

| Alert                  | Meaning                                                                            |
| ---------------------- | ---------------------------------------------------------------------------------- |
| `BackupVolumeFailing`  | A volume backup has been failing or stuck for 2 hours                              |
| `BackupVolumeMissed`   | A volume backup didn't complete on schedule                                        |
| `BackupDatabaseMissed` | The last good Postgres or Vault backup, or Google Drive copy, is over 27 hours old |
| `BackupControllerDown` | VolSync has stopped reporting                                                      |

To look yourself, open the [web interface](./web-ui.md), or:

```bash
kubectl get replicationsource -A          # volumes: last and next run
kubectl get cronjob -A | grep backup      # databases
```

## Adding a backup

### A volume

Copy a file in `infrastructure/backups/volumes/` and list it in `kustomization.yaml`. Change:

- the names, the namespace, and `sourcePVC`
- the end of `RESTIC_REPOSITORY`: **one repository per volume**, with the same name as the `ReplicationSource`, or the web interface won't find it
- `schedule`: 6 minutes after the last one
- `moverSecurityContext`: the user that owns the files. Check with `ls -ln` inside the application

::: warning Add at most three at a time
A new backup runs **immediately**, not at its scheduled time. Each run attaches two extra disks to a worker, and a worker has a limited number of [disk slots](../operations/storage.md#disk-slots-per-worker). Starting 13 at once filled them and overloaded the OpenStack API.
:::

### A Postgres database

Add a folder in `infrastructure/backups/postgres/`. Its image must match the database's version, because `pg_dump` refuses to dump a newer server.

### Then test it

A backup that was never restored is a guess. Restore it once somewhere harmless: see [Restoring](./restore.md).
