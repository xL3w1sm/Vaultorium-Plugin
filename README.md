# Vaultorium plugin for Jellyfin

The companion plugin for the Vaultorium app. It adds houses, profiles, email invites, sign-in codes and optional Seerr and TMDB support to your own Jellyfin server.

## Install

1. In Jellyfin, open **Dashboard > Plugins > Repositories** and add this repository:

   ```
   https://raw.githubusercontent.com/xL3w1sm/Vaultorium-Plugin/main/manifest.json
   ```

2. Open **Catalog**, find **Vaultorium** and click **Install**.
3. Restart Jellyfin.
4. Set it up under **Dashboard > Plugins > Vaultorium**.
5. Turn on **Quick Connect** (Dashboard > General).

Needs Jellyfin 12.4 or newer.

## Source and licence

The plugin's source code is in [`src/`](src/), released under the GPL 3.0 (see [LICENSE](LICENSE)), like Jellyfin's own plugins. The Vaultorium app itself is not part of this repository.

To build it: `dotnet build src/Jellyfin.Plugin.Vaultorium -c Release` (needs the .NET 10 SDK).
