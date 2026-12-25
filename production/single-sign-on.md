# Single Sign-On

People log in to RPCU services with one account, managed by [Zitadel](https://zitadel.com/). Nearly every application is an OIDC client declared in Git and created by Crossplane.

## Groups

| Group          | Gives                                                   |
| -------------- | ------------------------------------------------------- |
| `public-user`  | Normal use of the public applications                   |
| `public-admin` | Admin rights in the public applications that support it |
| `rpcu-admin`   | Infrastructure tools, including Vault                   |
| `kube-user`    | Read access to the management cluster                   |
| `kube-admin`   | Administrator access to the clusters                    |

Zitadel puts them in the `groups` claim of the login token. The groups themselves are declared in Argus (`clusters/openstack/crossplane/zitadel/`).

## Two patterns

### The application supports OIDC

Preferred. The application talks to Zitadel itself, so it knows who the user is. Jellyfin, Seerr, Komga, Dawarich, AirTrail, SparkyFitness, Omnibus, Jellysweep, the VolSync interface, Twenty and zot work this way.

If the application maps groups to roles, enable role assertion on its `Oidc` resource so the `groups` claim is sent.

### The application does not

An `oauth2-proxy` stands in front of it and only lets logged-in users through. The `HTTPRoute` points at the proxy, never at the application. Radarr, Sonarr, Prowlarr, Bazarr, qBittorrent, Jellystat and the Garage UI work this way.

The redirect address is always `https://<app>.production.rpcu.lan/oauth2/callback`.

ntfy is the exception: it has its own accounts, because phones and scripts connect to it with tokens.

## Local logins are hidden

Password forms are hidden or disabled on applications that support Zitadel, so there is one way in. Emergency administrator passwords, where they exist, are kept in Vault.

## Declaring an application

Copy an `oidc-*.yaml` from `clusters/production/crossplane/`:

- `oidc-radarr.yaml` for the proxy pattern (project "administration")
- `oidc-komga.yaml` for native login (project "public")

Crossplane creates the client and writes its ID and secret to a Kubernetes `Secret` in the application's namespace. Nothing has to be copied by hand.

::: danger Removing the file doesn't remove the client
Pruning is off for these resources on purpose. Deleting an `oidc-*.yaml` leaves the client in Zitadel, where it has to be removed by hand.
:::
