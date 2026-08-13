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

A double-click on a code — grid card or table row — opens its **quick-view**; a right-click
opens it for editing instead. Quick-view is built for pairing:

- The QR is shown large right in the popup, with the **Invert** toggle still available so it
  stays scannable on dark screens. Double-clicking the QR image *inside* quick-view (Matter/
  Z-Wave only) opens the decode view there instead — from the grid or table, double-clicking
  a card/row always opens quick-view; reach decode from a card via its small decode icon
  (shown on hover) instead.
- **Open device in Home Assistant** appears here when the code is linked to a device.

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
