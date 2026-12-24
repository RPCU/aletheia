# Adding an Application

Everything happens in one pull request to [Atlas](https://github.com/RPCU/atlas). The easiest start is to copy an application that is exposed the same way: `radarr` for an internal one, `komga` for a public one with its own Zitadel login.

## 1. Create the folder

`clusters/production/<app>/` usually holds:

- `deploy.yaml`, `service.yaml`, `pvc.yaml`
- `httproute.yaml`: the address
- `secrets.yaml`: `ExternalSecret`s reading from [Vault](../operations/secrets.md)
- `kustomization.yaml`

Then list the folder in `clusters/production/kustomization.yaml`.

**Storage:** leave out `storageClassName` for a normal volume. Use `ceph-cephfs` with `ReadWriteMany` only if several pods must share it. See [Storage](../operations/storage.md).

## 2. Choose the address

| You want                    | Hostname in the `HTTPRoute` | Gateway          |
| --------------------------- | --------------------------- | ---------------- |
| Open to the internet        | `<app>.rpcu.io`             | `https-external` |
| Only reachable over NetBird | `<app>.production.rpcu.lan` | `https`          |

DNS and certificates follow by themselves.

::: warning Don't open the address before it exists
Unknown `*.production.rpcu.lan` names resolve to the public gateway, which resets the connection. If you try the address before ExternalDNS has created the record, your machine may remember the wrong answer for up to 50 minutes. See [Troubleshooting](../operations/troubleshooting.md#a-new-rpcu-lan-address-resets-the-connection).
:::

## 3. Add the login

Add `clusters/production/crossplane/oidc-<app>.yaml` and list it in that folder's `kustomization.yaml`. See [Single Sign-On](./single-sign-on.md).

## 4. Add it to the homepage

Add the address to `clusters/production/glance/glance.yml`: public applications on the main page, admin tools on the `Internal` page.

## 5. Back it up

If the application keeps data on a volume or in Postgres, add a backup in the same pull request. See [Adding a backup](../backups/#adding-a-backup).

## 6. Check and merge

```bash
devenv shell
kustomize build clusters/production/
```

After the merge, Flux picks the change up within about a minute. To force it:

```bash
flux reconcile source git atlas -n flux-system
flux reconcile kustomization atlas -n flux-system
```

## Checklist

- [ ] No secret in Git: everything sensitive comes from Vault
- [ ] Memory request and limit set, no CPU limit
- [ ] Login goes through Zitadel
- [ ] Listed on the homepage
- [ ] Backed up, or a note saying why not
- [ ] Atlas' `AGENTS.md` updated
