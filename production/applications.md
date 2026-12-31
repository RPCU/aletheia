# Applications

[home.rpcu.io](https://home.rpcu.io) lists the applications with their live status. The **Internal** page there holds the admin tools, which only open over NetBird.

## Public

| Application   | Address                                            | Purpose                                                       |
| ------------- | -------------------------------------------------- | ------------------------------------------------------------- |
| Home          | [home.rpcu.io](https://home.rpcu.io)               | Directory of everything else (Glance)                         |
| Jellyfin      | [jellyfin.rpcu.io](https://jellyfin.rpcu.io)       | Watch films and series                                        |
| Seerr         | [seerr.rpcu.io](https://seerr.rpcu.io)             | Request films and series                                      |
| Jellysweep    | [jellysweep.rpcu.io](https://jellysweep.rpcu.io)   | See what will be deleted, keep or request deletion            |
| Komga         | [komga.rpcu.io](https://komga.rpcu.io)             | Read comics, manga and books                                  |
| Omnibus       | [omnibus.rpcu.io](https://omnibus.rpcu.io)         | Request and manage comics                                     |
| Dawarich      | [dawarich.rpcu.io](https://dawarich.rpcu.io)       | Location history                                              |
| AirTrail      | [airtrail.rpcu.io](https://airtrail.rpcu.io)       | Flight log                                                    |
| Vaultwarden   | [vaultwarden.rpcu.io](https://vaultwarden.rpcu.io) | Passwords, works with the Bitwarden apps                      |
| Ente Photos   | [photos.rpcu.io](https://photos.rpcu.io)           | [Photos, end-to-end encrypted](../services/ente-photos.md)    |
| Party         | [party.rpcu.io](https://party.rpcu.io)             | YouTube together with friends, in sync, from an invite link   |
| Jobs          | [jobs.rpcu.io](https://jobs.rpcu.io)               | Bots that find jobs and post them on Discord                  |
| SparkyFitness | [fit.rpcu.io](https://fit.rpcu.io)                 | Fitness and nutrition                                         |
| zot           | [zot.rpcu.io](https://zot.rpcu.io)                 | Container registry                                            |
| Chihiro       | [chihiro.rpcu.io](https://chihiro.rpcu.io)         | [Create and manage clusters](../workload-clusters/chihiro.md) |

## Internal

All of these need a Zitadel login and are at `<name>.production.rpcu.lan`.

| Application                     | Purpose                                                          |
| ------------------------------- | ---------------------------------------------------------------- |
| Radarr, Sonarr                  | Film and series library management                               |
| Chaptarr                        | Book library; its ebooks are read in Komga                       |
| Prowlarr                        | Indexers for the applications above                              |
| Bazarr                          | Subtitles                                                        |
| qBittorrent                     | Downloads, through a VPN                                         |
| Jellystat                       | Jellyfin statistics                                              |
| Twenty                          | Customers, contacts and deals (CRM)                              |
| Paperless-ngx                   | Scanned papers, searchable                                       |
| [VolSync](../backups/web-ui.md) | Backups of volumes and databases: view, start, download, restore |
| [Garage](../backups/garage.md)  | Backup storage administration                                    |

## Game servers

Don't Starve Together and Palworld (both currently switched off) live in the `gaming` namespace and are reached through playit.gg tunnels, not through the gateways. They are **not backed up**.

## How the media stack fits together

```
Seerr ── request ──► Radarr / Sonarr ──► Prowlarr (search)
                          │
                          ▼
                     qBittorrent ──► /media/downloads
                          │  hardlink
                          ▼
                     /media/movies, /media/tvshows ──► Jellyfin
                                                          │
                     Jellysweep ◄── what nobody watches ──┘
```

All of them share **one** volume, `media`. That is deliberate: a hardlink only works inside a single filesystem, and it lets a file be seeded and sit in the library without using the space twice.

::: warning Settings that are not in Git
Some settings live only in an application's own volume, for example qBittorrent's 10 MiB/s download limit and its "remove at ratio 1.0" rule. They survive restarts and are covered by [backups](../backups/), but Git will not bring them back.
:::

## Branding

Jellyfin, Seerr, Komga, Dawarich and Horizon share the look of the homepage. Each has a `branding/` folder (Horizon's is in Argus), and the colours follow the `theme` block of `clusters/production/glance/glance.yml`. Changing one of these files restarts the application.

::: tip Images must end in `.img`
Flux leaves `*.png` and other image extensions out of what it applies, which breaks the build. Commit logos as `*.img`.
:::
