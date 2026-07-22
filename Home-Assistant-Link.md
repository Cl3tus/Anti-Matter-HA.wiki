🇬🇧 English | [🇳🇱 Nederlands](NL-Home-Assistant-Link)

# Home Assistant Link

Each code has an optional **Home Assistant link (optional)** section in the edit dialog
(collapsed by default — it opens automatically if the code already has one set).

## Search and link a device

- The **Device** field is a type-to-search box: start typing and it filters every Home
  Assistant device that has at least one entity. Devices with the same name are shown with
  their area (e.g. `TRÅDFRI bulb — Living room`) so you can tell them apart.
- Pick a device and an **Open device in Home Assistant** button appears. It opens that
  device's own page in Home Assistant (`/config/devices/device/<id>`) in a **new browser
  tab**, so the add-on stays open behind it.

This is a pure navigation shortcut: Anti-Matter never reads or changes anything about the
device, it only remembers which device a code belongs to.

## Auto-match suggestion

When you open a code that isn't linked to a device yet, Anti-Matter suggests the best match
by comparing the code's name / vendor / product against your device names. It shows up as a
**Suggested: &lt;device&gt;** line under the field — click it to fill the device in. It's a
suggestion only and never overwrites a link you set yourself.

## From the quick-view: pairing assist

Single-click a code (a card, or a name in table view) to open its **quick-view**. This is
built for pairing:

- **Tap the QR image** to blow it up **fullscreen** for scanning — a phone camera or Home
  Assistant reads it far more easily at that size. The **Invert** toggle still applies, so
  it stays scannable on dark screens. (Double-click still opens the Matter/Z-Wave decode
  view.)
- **Add in Home Assistant** jumps straight to the matching integration's *add device* page
  — Matter, Z-Wave JS or HomeKit — in a new tab. Home Assistant has no way to pre-fill the
  setup code, so this opens the add page; you then start the flow there and scan the
  enlarged QR.
- **Open device in Home Assistant** also appears here when the code is linked to a device.

## How the device list is built

There is no REST endpoint for the Home Assistant device registry, so Anti-Matter asks for
it via a Home Assistant **template** (the same mechanism used for Area suggestions): it
walks every entity's `device_id()`, deduplicates, and reads each device's name and area with
`device_attr()` / `area_name()`. The result is cached briefly server-side, so reopening the
editor is instant instead of re-running the template every time. If you add a new device in
Home Assistant, reload the Anti-Matter page to see it.

## If the device list is empty

- Confirm the add-on has `homeassistant_api: true` (this is set by default — see
  [Installation](Installation)) and that it's running (not just installed).
- The list is empty if Home Assistant has no devices at all, which is unusual — most
  installs have at least a few.
- Check the add-on log for warnings from `ha_client` if devices still don't show up after
  a reload.
