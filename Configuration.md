🇬🇧 English | [🇳🇱 Nederlands](NL-Configuration)

# Configuration

Set defaults on the add-on's **Configuration** tab (**Settings → Add-ons → Anti-Matter →
Configuration**):

| Option | Values | Meaning |
| --- | --- | --- |
| Language | Auto / Nederlands / English | UI language. `Auto` follows Home Assistant's own language, then falls back to the browser's language. |
| Theme | Auto / Light / Dark | `Auto` matches Home Assistant's light/dark setting. |
| Backups to keep | 1–100 | How many timestamped backup copies to retain in `backups/` before the oldest are pruned. |

All three can also be changed from inside the app itself without touching this tab:

- **Language**: the flag menu in the top-right.
- **Theme**: the theme menu in the top-right.
- **Backups to keep** (and the automatic backup schedule): the **Backup** button's dialog.

Changes made in-app are stored per-browser (language/theme) or in the vault's backup
settings — they don't need the add-on to be restarted.

## Permissions (not user-configurable)

Anti-Matter's `config.yaml` also declares a few permissions that aren't exposed on the
Configuration tab because there's nothing to choose — see
[Installation](Installation#permissions-the-add-on-asks-for) for what each one is for:
`addon_config:rw`, `media:rw`, `homeassistant_api: true`.
