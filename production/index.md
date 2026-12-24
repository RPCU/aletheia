# Production Cluster

The `production` cluster runs the applications people actually use: the media stack, travel and fitness trackers, game servers, the container registry, and more. It is a [workload cluster](../workload-clusters/) with a Kamaji control plane and OpenStack VMs as workers.

Its applications live in [Atlas](https://github.com/RPCU/atlas). Flux applies the `main` branch, so **merging a pull request deploys it**.

## Who provides what

Atlas only contains applications and a little glue. Everything underneath comes from [Argus](https://github.com/RPCU/argus), pushed by [Sveltos add-ons](../workload-clusters/addons.md).

| From Argus                                         | From Atlas                                        |
| -------------------------------------------------- | ------------------------------------------------- |
| The cluster itself, Cilium, Flux                   | Applications                                      |
| Storage classes                                    | Databases (CloudNativePG)                         |
| Internal gateway and `*.production.rpcu.lan` names | Public gateway and `*.rpcu.io` names              |
| Vault access and internal certificates             | Let's Encrypt certificates                        |
| Monitoring                                         | [Backups](../backups/) and login apps for Zitadel |

If something in Atlas doesn't reconcile, first check that the Argus side it relies on is healthy.

## Two ways in

Every application is exposed through one of two gateways.

|              | Public                        | Internal                                                    |
| ------------ | ----------------------------- | ----------------------------------------------------------- |
| Names        | `*.rpcu.io`                   | `*.production.rpcu.lan`                                     |
| Reachable    | From the internet             | Only over [NetBird](../infrastructure-notes/netbird-vpn.md) |
| Gateway      | `https-external`              | `https`                                                     |
| DNS          | ExternalDNS → Cloudflare      | ExternalDNS → Designate                                     |
| Certificates | Let's Encrypt                 | Vault, signed by the RPCU internal CA                       |
| Used for     | Applications people log in to | Admin tools, behind a Zitadel login proxy                   |

Nobody creates DNS records by hand. An `HTTPRoute` is enough: ExternalDNS sees it and creates the record.

```
laptop ── NetBird ──► internal gateway ──► oauth2-proxy (Zitadel login) ──► Radarr, Garage UI…
browser ─ internet ─► public gateway ────► Jellyfin, Komga…  (their own Zitadel login)
```

## In this section

- [Applications](./applications.md): what runs, where, and how people log in
- [Adding an Application](./adding-an-app.md): the steps and the checklist
- [Single Sign-On](./single-sign-on.md): Zitadel, groups, and the two login patterns
