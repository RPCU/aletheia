# Restoring

Pick the case that matches. The volume and database commands run against the `production` cluster.

::: tip Restore somewhere else first
If the application still runs, restore into a **new** volume or database, look at the result, and only then replace the original.
:::

## An application's volume

This example puts Komga's volume back as it was. Every volume works the same: take the names, and the `moverSecurityContext`, from its file in `infrastructure/backups/volumes/`.

**1. Stop Flux and the application.** Nothing may write to the volume during a restore.

```bash
flux suspend kustomization atlas -n flux-system
kubectl -n media scale deployment komga --replicas=0
```

**2. Restore.** Save this as `restore.yaml` and run `kubectl apply -f restore.yaml`:

```yaml
apiVersion: volsync.backube/v1alpha1
kind: ReplicationDestination
metadata:
  name: komga-restore
  namespace: media
spec:
  trigger:
    manual: restore-1 # change it to run the restore again
  restic:
    repository: komga-backup
    customCA:
      secretName: komga-backup
      key: ca.crt
    destinationPVC: komga-config
    enableFileDeletion: true
    copyMethod: Direct
    storageClassName: csi-cinder-sc-delete
    cacheStorageClassName: csi-cinder-sc-delete
    cacheCapacity: 1Gi
    # restoreAsOf: "2026-12-20T00:00:00Z" # an older copy instead of the latest
    moverSecurityContext:
      runAsUser: 1000
      runAsGroup: 1000
      fsGroup: 1000
```

::: warning Keep `enableFileDeletion: true`
It removes files that aren't in the backup. Without it, leftovers from a newer SQLite database can stay next to the restored one and corrupt it.
:::

**3. Wait for `Successful`:**

```bash
kubectl -n media get replicationdestination komga-restore \
  -o jsonpath='{.status.latestMoverStatus.result}{"\n"}'
```

**4. Clean up and start again:**

```bash
kubectl -n media delete replicationdestination komga-restore
kubectl -n media scale deployment komga --replicas=1
flux resume kustomization atlas -n flux-system
```

**To restore next to the original**, create an empty volume of the same size first and use its name as `destinationPVC`. Steps 1 and 4 are then not needed.

## A Postgres database

Use the [web interface](./web-ui.md#restoring-a-database): it takes a safety backup and changes nothing if it fails. The manual way below is for when it isn't available, or to restore next to the live database.

This example uses AirTrail (namespace and database `airtrail`).

**1. Fetch the dump.** Garage only accepts the servers' addresses, so this goes through a temporary pod. Save as `fetch.yaml` and apply it:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: postgres-restore
  namespace: airtrail
spec:
  restartPolicy: Never
  automountServiceAccountToken: false
  containers:
    - name: restic
      image: restic/restic:0.20.0
      command: ["sleep", "3600"]
      env:
        - name: RESTIC_REPOSITORY
          value: s3:https://garage.rpcu.io:3943/rpcu-backups/postgres-airtrail
        - name: RESTIC_CACERT
          value: /ca/ca.crt
      envFrom:
        - secretRef:
            name: postgres-backup
      volumeMounts:
        - name: ca
          mountPath: /ca
  volumes:
    - name: ca
      secret:
        secretName: postgres-backup
```

```bash
kubectl -n airtrail exec postgres-restore -- restic snapshots
kubectl -n airtrail exec postgres-restore -- restic dump latest /dump/airtrail.dump > airtrail.dump
kubectl -n airtrail delete pod postgres-restore
```

**2. Restore into a new database**, next to the live one:

```bash
DB=$(kubectl -n airtrail get pods -l cnpg.io/instanceRole=primary -o name)
kubectl -n airtrail exec "$DB" -c postgres -- createdb -O airtrail airtrail_restore
kubectl -n airtrail exec -i "$DB" -c postgres -- \
  pg_restore --exit-on-error -d airtrail_restore < airtrail.dump
```

**3. Check it, then swap.** Stop the application first, as in the volume example, then rename both databases:

```sql
ALTER DATABASE airtrail RENAME TO airtrail_old;
ALTER DATABASE airtrail_restore RENAME TO airtrail;
```

Drop `airtrail_old` once everything works, and delete `airtrail.dump` from your machine.

## Vault

Follow the steps in [Argus' Vault README](https://github.com/RPCU/argus/blob/main/infrastructure/vault/README.md#backup-and-restore). In short: load the snapshot into a fresh Vault, then unlock it with the **original** unseal keys.

::: danger
Never unlock a restored copy while the real Vault is running and reachable from it. It could revoke credentials that are in use.
:::

## Everything is gone

If the bare-metal servers are lost but `sunraku` survives, rebuild in this order:

1. **Servers**, with NixOS: [Operating System](../operating-system/)
2. **OpenStack cluster**: [Bootstrap](../bootstrap/openstack-cluster.md)
3. **Management cluster**: [Bootstrap](../bootstrap/management-cluster.md)
4. **Vault**, from its backup. Until it is back, no other secret is available, so this is where the password manager matters
5. **Production cluster**: Argus and Atlas recreate it from Git
6. **Volumes and databases**, from their backups

`sunraku` only accepts known addresses. If the new servers have different ones, update `allowedClients` in Hephaestus **and** the hosting provider's firewall first. Or, faster, read the backups from the [Google Drive copy](./google-drive.md#restoring-from-google-drive), which any computer can reach.

**If `sunraku` is gone too**, everything is in the [Google Drive copy](./google-drive.md#restoring-from-google-drive): the same steps apply, with the backups downloaded from there.

## What has been tested

| Test                                                               | Date       | Result                                                         |
| ------------------------------------------------------------------ | ---------- | -------------------------------------------------------------- |
| All 14 volumes downloaded and verified                             | 2026-12-24 | Passed. Every SQLite database opened for the checks was intact |
| A volume restored over existing, newer files                       | 2026-12-24 | Passed, on a test volume                                       |
| All 4 Postgres dumps restored into an empty server                 | 2026-12-24 | Passed, row counts identical                                   |
| Vault snapshot loaded into an isolated Vault                       | 2026-12-24 | Passed. It asked for the original keys                         |
| Swapping a live database, unlocking a restored Vault, full rebuild | –          | **Not tested**                                                 |
