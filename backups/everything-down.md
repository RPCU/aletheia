# Everything is down

The servers are gone, and `sunraku` too, or neither can be reached. Every backup is still in the [Google Drive copy](./google-drive.md), and this page gets them back on any computer, with no cluster and no Vault.

## What you need

From the password manager:

| What                         | Used for                                                       |
| ---------------------------- | -------------------------------------------------------------- |
| The **restic password**      | Decrypts every backup                                          |
| **2 of the 3** unseal keys   | Only to read the other secrets of the applications, from Vault |
| The **Google account** login | Downloads the copy                                             |

And these tools: [restic](https://restic.net/) and, depending on what you restore, [rclone](https://rclone.org/install/), the PostgreSQL client (`pg_restore`), and [Vault](https://developer.hashicorp.com/vault/install). With Nix:

```bash
nix shell nixpkgs#restic nixpkgs#rclone nixpkgs#postgresql
NIXPKGS_ALLOW_UNFREE=1 nix shell --impure nixpkgs#vault   # Vault's licence isn't free
```

## 1. Download the backups

**In a browser**: open [drive.google.com](https://drive.google.com), then `rpcu-backups` → `current`. Right-click a folder, or `current` itself for everything, and choose **Download**. Google sends one or more zip files: unzip them all into the same folder, `rpcu-backups`.

**Or with rclone**, which can resume and is faster for everything (about 2 GB in December 2026):

```bash
rclone config create gdrive drive scope=drive.readonly   # opens the browser: sign in
rclone copy gdrive:rpcu-backups/current ./rpcu-backups --progress
```

This uses rclone's own access to Google, read-only, so nothing from Vault is needed. One backup only: `rclone copy gdrive:rpcu-backups/current/postgres-twenty ./rpcu-backups/postgres-twenty`.

::: tip A backup deleted in the last 30 days
Its files are in `rpcu-backups/deleted/<date>`. Copy them into the backup's folder, keeping the same subfolders (`data/`, `index/`, `snapshots/`).
:::

## 2. Decrypt

Each folder is one restic repository. To see its backups and restore the latest:

```bash
export RESTIC_PASSWORD='…'   # from the password manager
restic -r ./rpcu-backups/postgres-twenty snapshots
restic -r ./rpcu-backups/postgres-twenty restore latest --target ./restored/postgres-twenty
```

An older one: use its ID from `snapshots` instead of `latest`. One file only: add `--include <path>`.

## 3. What each folder holds

| Folder                                          | What you get                                                                          |
| ----------------------------------------------- | ------------------------------------------------------------------------------------- |
| `vault-mgmt`                                    | `snapshot/vault.snap`: Vault's snapshot, see [Vault](#vault)                          |
| `postgres-<app>`                                | `dump/<database>.dump`: the database, see [A Postgres database](#a-postgres-database) |
| `<app>-config`, `-data`, `-storage`, `-uploads` | The volume's files, as they were                                                      |

## 4. Use them

### A volume

The files are ready to copy back into a new volume. SQLite databases (`*.db`) open with any SQLite tool.

### A Postgres database

The dump restores into any PostgreSQL of the same version or newer. Check it first, then restore into an empty database:

```bash
pg_restore --list ./restored/postgres-twenty/dump/twenty.dump | grep -c 'TABLE DATA'   # tables with data
createdb twenty
pg_restore --no-owner --dbname twenty ./restored/postgres-twenty/dump/twenty.dump
```

### Vault

Vault holds the secrets the applications need to read their own data again, such as database passwords and encryption keys. Load its snapshot into a temporary Vault on your computer:

::: danger Never on a network that reaches the real Vault
If the real Vault still runs somewhere, a restored copy that can reach it could revoke credentials in use.
:::

```bash
mkdir -p vault-restore/data && cd vault-restore
cat > vault.hcl <<'EOF'
storage "raft" {
  path    = "./data"
  node_id = "restore"
}
listener "tcp" {
  address     = "127.0.0.1:8200"
  tls_disable = true
}
api_addr      = "http://127.0.0.1:8200"
cluster_addr  = "http://127.0.0.1:8201"
disable_mlock = true
# Since Vault 2 (CVE-2026-5807), making a root token needs a login otherwise
enable_unauthenticated_access = ["generate-root"]
EOF
vault server -config vault.hcl &
export VAULT_ADDR=http://127.0.0.1:8200

# Temporary keys, only to load the snapshot
vault operator init -key-shares=1 -key-threshold=1
vault operator unseal <temporary unseal key>
vault login <temporary root token>
vault operator raft snapshot restore -force ../restored/vault-mgmt/snapshot/vault.snap
```

Vault locks itself. Unlock it with the **original** keys, from the password manager:

```bash
vault operator unseal <original key 1>
vault operator unseal <original key 2>
```

Then make a root token, again with the original keys:

```bash
vault operator generate-root -init          # prints a Nonce and an OTP
vault operator generate-root -nonce=<Nonce> # asks for original key 1
vault operator generate-root -nonce=<Nonce> # asks for original key 2: prints an Encoded Token
vault operator generate-root -decode=<Encoded Token> -otp=<OTP>
vault login <the token it printed>
```

Read what you need, for example:

```bash
vault secrets list
vault kv get -mount=secrets-production volsync/garage
```

When done, stop Vault (`kill %1`) and delete `vault-restore`.

## 5. Rebuild

To bring the services back rather than just read the data, follow [Everything is gone](./restore.md#everything-is-gone), with the backups from here.

## Tested

Done from the Google Drive copy itself, in an isolated pod:

| Test                                                                       | Date       | Result                                         |
| -------------------------------------------------------------------------- | ---------- | ---------------------------------------------- |
| Download and decrypt `vault-mgmt`, `postgres-twenty`, `seerr-config`       | 2026-12-30 | Passed                                         |
| Twenty's dump read by `pg_restore`                                         | 2026-12-30 | Passed, 130 tables with data                   |
| Vault's snapshot inspected and loaded into a temporary Vault               | 2026-12-30 | Passed. It locked itself, as expected          |
| `generate-root` on a temporary Vault, with the configuration above         | 2026-12-30 | Passed: the new root token works               |
| Unlocking with the original keys, `rclone config create` with your account | –          | **Not tested** (needs the keys and your login) |
