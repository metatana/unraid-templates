# MetaTana — Unraid Templates

Unraid Community Applications template for **[MetaTana](https://metatana.com)**. It turns messy movie,
TV, and anime folders into a clean, complete media library.

| | |
| --- | --- |
| Template | [`templates/metatana.xml`](templates/metatana.xml) |
| Image | `ghcr.io/metatana/metatana-app:stable` |
| Architectures | `linux/amd64`, `linux/arm64` |
| Web UI | port `3000` |

## Install

Search for **MetaTana** in **Apps** (Community Applications) on your Unraid server.

Full walkthrough: **<https://metatana.com/install/unraid>**

### Settings at a glance

| Setting | Value |
| --- | --- |
| App Data | `/app/data` → `/mnt/user/appdata/metatana` (Read/Write) |
| Media | `/media` → your share, e.g. `/mnt/user/Media` |
| Web UI Port | `3000` |
| PUID / PGID | `99` / `100` |

Map **App Data** to `/app/data` so your library, settings, and thumbnails survive a container update.
Use **Read/Write** on media so MetaTana can rename files and write artwork, or **Read Only** to scan
without changing anything. Unraid share paths are case-sensitive.

MetaTana publishes `stable`, `latest` (the same image) and versioned tags. Leave the Docker **User**
override blank. Keep the template's **Extra Parameters** (`--restart unless-stopped --health-cmd
/usr/local/bin/metatana-health`): the restart policy brings MetaTana back after a crash or a refused
upgrade, and the health check waits while MetaTana upgrades its library.

**Group Read** (`METATANA_DATA_GROUP_READ`, advanced, off by default): MetaTana keeps App Data readable
only by its own user. Set it to `1` only when a backup job running as the `PGID` group must read App
Data; that group can then also read the saved provider keys and sign-ins, which are plain text in a
container.

## Support

Questions and problems: **<https://github.com/metatana/support/discussions>**

## Notes

MetaTana is metadata-only and downloader-agnostic. It works alongside any media library and any player,
including Plex, Jellyfin, Kodi, and Emby.

## Licensing

This repository contains **only Unraid packaging metadata** — the template XML, the CA profile, and this
README. It contains no MetaTana source code.

Those packaging files are MIT licensed so Community Applications can freely redistribute and adapt them.

**MetaTana itself is proprietary and closed source.** It is distributed only as a container image and as
signed desktop builds. The MetaTana name, wordmark, and logo are brand assets; all rights in them are
reserved and they are not covered by the MIT license in this repository.

MetaTana is a product of Watari Labs Pty Ltd (ABN 84 696 983 829).
