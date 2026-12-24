# Garage

[Garage](https://garagehq.deuxfleurs.fr/) is the S3 server that receives the [backups](./). It runs on `sunraku`, a VPS outside the bare-metal servers, and is installed by a NixOS module in [Hephaestus](https://github.com/RPCU/hephaestus) (`nixosModules/garageBackup/`).

| Setting     | Value                                                         |
| ----------- | ------------------------------------------------------------- |
| Address     | `https://garage.rpcu.io:3943`                                 |
| Region      | `garage`                                                      |
| Bucket      | `rpcu-backups`                                                |
| Style       | Path-style (`https://host/bucket`)                            |
| Size limit  | 10 GB. Beyond it uploads fail, existing backups stay readable |
| Certificate | Self-signed: clients need the matching `ca.crt`               |

Use the name, never the IP address: the certificate and the access rules are tied to it.

## Who can connect

Only the bare-metal servers' addresses are accepted, which covers every pod in every cluster. Two separate layers enforce this: the hosting provider's firewall and the web server on `sunraku`. From a laptop, the port looks closed.

::: info Why not over NetBird?
Pods can't reach other NetBird machines, only operators' devices can. So the endpoint is public HTTPS, limited to known addresses.
:::

## Web interface

1. Connect [NetBird](../infrastructure-notes/netbird-vpn.md) and open [garage.production.rpcu.lan](https://garage.production.rpcu.lan).
2. Log in with Zitadel.
3. Paste the admin token, which you can read on `sunraku`:

   ```bash
   sudo grep ADMIN_TOKEN /var/lib/garage-backup/garage.env
   ```

It manages buckets, keys and the storage itself.

::: danger
The admin token can delete every backup. Keep it in a password manager and never paste it in a chat.
:::

**If production is down**, the proxy is too. Go straight to the server:

```bash
ssh -L 3903:localhost:3903 sunraku
```

Then open `http://localhost:3903`.

## Credentials

They are generated on `sunraku` at first start and never enter Git. To read them there:

```bash
sudo garage key info --show-secret rpcu-backups   # access key and secret
sudo cat /var/lib/garage-backup/tls.crt           # the ca.crt clients need
```

The clusters read them from Vault, at `secrets-production/volsync/garage`, along with the restic password.

## Updating

Bump the `nixpkgs-unstable` pin in Hephaestus and open a pull request. **Merging to `main` deploys to `sunraku` automatically**, through [ginx](../operating-system/installation/apply.md). Before a new Garage version, check that a restore still works; downgrading hasn't been tested.
