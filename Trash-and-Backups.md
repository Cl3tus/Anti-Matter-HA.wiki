🇬🇧 English | [🇳🇱 Nederlands](NL-Trash-and-Backups)

# Trash & Backups

## Storage layout

Everything lives in the add-on config folder, reachable over SAMBA at:

```
\\<HA-IP>\addon_configs\<slug>_anti_matter\
    anti_matter.json          # the active vault (categories + codes)
    anti-matter-bin.json      # trashed categories + codes, until restored or purged
    backups/                  # timestamped backups
        anti_matter_20260707_030000.json
        ...
```

Because this is the add-on config folder, all of it is automatically included in Home
Assistant's own backups.

## Trash

- Deleting a code or category (from the card menu, the table row, or a multi-select bulk
  delete) moves it to **Trash** — it disappears from the vault immediately but isn't gone.
- The **Trash** button (top bar, between Scan and Backup) opens a dialog listing everything
  currently trashed, split into Categories and Codes.
- **Restore** puts an item back into the active vault.
  - If a restored code now duplicates one already in your vault (same QR payload or
    manual/pairing code), you're asked to **Cancel** (leave it in Trash) or **Merge**
    (permanently discard the trashed copy, keeping the one already in your vault).
- **Delete forever** removes an item permanently (with a confirmation) — this is the only
  action that can't be undone.
- Trashed items live in their own file, `anti-matter-bin.json`, separate from the active
  vault — if you're browsing the SMB share directly, that's where to look for something
  you deleted.

## Backups

- The **Backup** button opens a schedule: enable automatic backups **Hourly, Daily,
  Weekly** or **Monthly**, pick the time (and weekday/day-of-month where relevant), and
  how many backups to keep.
- **Backup now** in the same dialog runs one immediately.
- Timestamped copies are written to `backups/`; once you're over the configured keep
  count, the oldest ones are pruned automatically.
- Backups are a plain copy of `anti_matter.json` — they do **not** include trashed items
  from `anti-matter-bin.json`.

## Export / Import

- **Export** downloads the whole active vault as a single JSON file — a manual, on-demand
  alternative/companion to the automatic backups above.
- **Import** loads a previously exported file back in, asking whether to **Replace**
  (overwrite everything) or **Merge** (add the imported categories/codes to what you
  already have, skipping anything that already exists by id).
