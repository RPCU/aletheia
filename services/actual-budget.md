# Actual Budget

[Actual Budget](https://actualbudget.org/) is a personal budgeting app (envelope budgeting, bank sync). RPCU runs **one server per person**:

- each server lives at `https://<name>.actual.production.rpcu.lan`;
- it is only reachable over the [NetBird VPN](/infrastructure-notes/netbird-vpn);
- sign-in goes through RPCU's Zitadel, there are no passwords.

The portal at [actual.production.rpcu.lan](https://actual.production.rpcu.lan) asks for a server name and opens that server.

Servers are `ActualBudget` objects, declared in the [Atlas](https://github.com/RPCU/atlas) repository. The production cluster creates everything else.

## Get a server

Add a file named after you (your pseudo) in `clusters/production/actual-budgets/`, for example `alice.yaml`:

```yaml
apiVersion: rpcu.io/v1alpha1
kind: ActualBudget
metadata:
  name: alice # https://alice.actual.production.rpcu.lan
spec:
  storage: 5Gi
  backupSchedule: "3 6 * * *" # UTC, empty = no backup
```

Then list the file in `clusters/production/actual-budgets/kustomization.yaml` and open a pull request. If you don't have access to the repository, ask an RPCU admin to do it.

The server is up a few minutes after the merge. To check it, run `kubectl get actualbudget` on the production cluster: it shows the hostname, the storage, the backup schedule and whether the server is ready.

::: warning Sign in right away
The **first person to sign in owns the server**. Open your server and sign in with Zitadel as soon as it is ready. After that, nobody else can get in unless the owner adds them from Actual's user settings.
:::

## Fields

| Field                 | Default | Description                                                                                             |
| --------------------- | ------- | ------------------------------------------------------------------------------------------------------- |
| `metadata.name`       | —       | Server name and first part of its address. Lowercase letters, digits and dashes, 30 characters at most. |
| `spec.storage`        | `5Gi`   | Size of the server's volume. It can grow later, never shrink.                                           |
| `spec.backupSchedule` | empty   | Cron schedule, in **UTC**, of the nightly backup. Empty means no backup.                                |

The name must be unique: two servers can't have the same name.

## Backups

With a `backupSchedule`, the server's volume is copied every night to RPCU's off-site storage (Garage). The last 7 daily and 4 weekly copies are kept.

Pick a time at least 6 minutes away from the other backups. The other schedules are in Atlas: `infrastructure/backups/volumes/` and the files in `clusters/production/actual-budgets/`.

Your budgets are also stored on every device where you use Actual, and each device can upload them again.

To restore a backup, ask an RPCU admin.

## Bank sync

Bank sync uses [Enable Banking](https://enablebanking.com/). Enter your Enable Banking credentials in Actual's settings: each server has its own. Banks only allow access for 90 days at most. After that, use **Reauthorize** on the account in Actual.

## Change or delete a server

- **More space**: raise `spec.storage` and open a pull request.
- **Delete**: run `kubectl delete actualbudget <name>`, then remove the file. This deletes the server's volume and the budgets on it. The off-site backup stays.

Removing the file alone does **not** delete the server.
