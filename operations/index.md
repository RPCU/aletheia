# Operations

Running RPCU day to day: seeing what is wrong, finding secrets, looking after storage.

- [Monitoring and Alerts](./monitoring.md): dashboards, and what each Discord alert means
- [Secrets and Vault](./secrets.md): where secrets live and how applications get them
- [Storage](./storage.md): Ceph, volume types, and the limits to watch
- [Troubleshooting](./troubleshooting.md): problems we have already met, and their fix
- [Backups](../backups/): what is saved, and how to restore it

## The clusters

| Cluster      | Runs on               | Purpose                                           | Defined in     |
| ------------ | --------------------- | ------------------------------------------------- | -------------- |
| `openstack`  | Bare metal            | OpenStack and Ceph                                | Argus          |
| `mgmt`       | OpenStack VMs         | Creates the other clusters. Vault, Grafana, Mimir | Argus          |
| `production` | OpenStack VMs, Kamaji | [Applications](../production/)                    | Argus + Atlas  |
| `platform`   | OpenStack VMs, Kamaji | [Developer platform](../platform/)                | Argus + Hestia |
| `test`       | OpenStack VMs, Kamaji | Trying changes. Usually has no workers            | Argus          |

They depend on each other from top to bottom. Kamaji control planes run inside `mgmt` or `production`, so trouble there reaches the clusters they host.

## Where to look

| Address                                                            | What                        |
| ------------------------------------------------------------------ | --------------------------- |
| [grafana.mgmt.rpcu.lan](https://grafana.mgmt.rpcu.lan)             | Metrics and alerts          |
| [vault.mgmt.rpcu.lan](https://vault.mgmt.rpcu.lan)                 | Secrets                     |
| [os.rpcu.vpn](https://os.rpcu.vpn)                                 | OpenStack (Horizon)         |
| [ceph.rpcu.vpn](https://ceph.rpcu.vpn)                             | Storage                     |
| [volsync.production.rpcu.lan](https://volsync.production.rpcu.lan) | Volume and database backups |
| [garage.production.rpcu.lan](https://garage.production.rpcu.lan)   | Backup storage              |
| [chihiro.rpcu.io](https://chihiro.rpcu.io)                         | Clusters                    |

All but the last need [NetBird](../infrastructure-notes/netbird-vpn.md).

## Changing something

Every change goes through a pull request to the right repository. Flux, or ginx for NixOS machines, applies it after the merge. A manual `kubectl edit` is undone at the next reconciliation.

::: warning Merging deploys
This includes [Hephaestus](https://github.com/RPCU/hephaestus): merging there updates the bare-metal servers and the VPS within minutes.
:::
