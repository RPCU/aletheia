# Developer Platform

Hestia turns a Git repository into a running application, without its author having to write Kubernetes manifests. It is built on [OpenChoreo](https://openchoreo.dev/) and runs on the `platform` cluster.

Everything is defined in the [Hestia](https://github.com/RPCU/hestia) repository and applied by Flux.

## Addresses

They need [NetBird](../infrastructure-notes/netbird-vpn.md).

| Address                                                            | What                                            |
| ------------------------------------------------------------------ | ----------------------------------------------- |
| [console.platform.rpcu.lan](https://console.platform.rpcu.lan)     | The portal (Backstage): start here              |
| [thunderid.platform.rpcu.lan](https://thunderid.platform.rpcu.lan) | The platform's login service, linked to Zitadel |

## How it works

```
Git push ──► build (Argo Workflows) ──► registry ──► development ──► staging ──► production
                                                                             └──► public
```

| Term               | Meaning                                                                                    |
| ------------------ | ------------------------------------------------------------------------------------------ |
| **Project**        | A group of related components                                                              |
| **Component**      | One application or service, built from a Git repository or an image                        |
| **Component type** | What kind it is: web application or service                                                |
| **Trait**          | An optional extra: persistent volume, public route, load balancer, Dragonfly (Redis), RBAC |
| **Environment**    | A stage it is deployed to                                                                  |

Builds can start from a Dockerfile, Nix, or buildpacks (Paketo, Google Cloud, Ballerina).

## Where applications run

The platform cluster builds and coordinates. The applications themselves run on other clusters, each with a small agent that connects back.

| Environment              | Cluster      | Reachable             |
| ------------------------ | ------------ | --------------------- |
| `development`, `staging` | `test`       | Internal              |
| `production`             | `mgmt`       | Internal (NetBird)    |
| `public`                 | `production` | Internet, `*.rpcu.io` |

A cluster joins with the `openchoreo-data-plane` [add-on](../workload-clusters/addons.md).

::: info
The `test` cluster usually has no workers, to save resources. Add some before using `development` or `staging`.
:::

[Chihiro](../workload-clusters/chihiro.md) is deployed this way.

## Hestia, Argus or Atlas?

- **Argus** builds and runs _clusters_.
- **Hestia** runs the _platform_ on top of one of them, for applications developed by the team.
- **[Atlas](../production/)** runs ready-made applications directly on `production`.
