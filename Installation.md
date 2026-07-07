🇬🇧 English | [🇳🇱 Nederlands](NL-Installation)

# Installation

[![Open your Home Assistant instance and show the add add-on repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FCl3tus%2FAnti-Matter-HA)

Click the badge above, or add the repository by hand:

1. In Home Assistant go to **Settings → Add-ons → Add-on Store → ⋮ → Repositories**.
2. Add this repository URL:
   ```
   https://github.com/Cl3tus/Anti-Matter-HA
   ```
3. Find **Anti-Matter** in the store, install it, and start it.
4. Open it from the Home Assistant sidebar — it runs entirely through Home Assistant
   ingress, so no ports are exposed on your network.

## Permissions the add-on asks for

Anti-Matter requests a few things in its `config.yaml` so features work out of the box —
you don't need to configure any of this yourself:

| Permission | Why |
| --- | --- |
| `addon_config:rw` (mapped to `/config`) | Stores the vault (`anti_matter.json`), the trash file (`anti-matter-bin.json`) and timestamped backups, reachable over SAMBA and included in HA's own backups. |
| `media:rw` (mapped to `/media`) | Optional — lets **Download** also save a copy of a code's image under Home Assistant's Media folder (`media/anti_matter/`). |
| `homeassistant_api: true` | Read-only access to entity states, areas and devices (for Area suggestions and the Home Assistant device link). Anti-Matter never changes anything in your Home Assistant configuration. |

## Updating

Home Assistant shows an update badge on the add-on when a new version is released. After
updating, reload the add-on's page (or close and reopen it from the sidebar) — a stale
browser cache should no longer be an issue as of v1.0.19, since the entry page is served
with `Cache-Control: no-store`.

## Uninstalling

Stop and uninstall the add-on from **Settings → Add-ons → Anti-Matter**. This does **not**
delete `anti_matter.json`, `anti-matter-bin.json` or the `backups/` folder from
`\\<HA-IP>\addon_configs\<slug>_anti_matter\` — remove those manually over SAMBA if you
want a clean slate, or keep them to reinstall later with your data intact.
