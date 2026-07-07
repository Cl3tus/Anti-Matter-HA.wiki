🇬🇧 English | [🇳🇱 Nederlands](NL-Home-Assistant-Link)

# Home Assistant Link

Each code has an optional **Home Assistant link (optional)** section (collapsed by
default — it opens automatically if the code already has one set).

- Pick a **Device** from the dropdown — every Home Assistant device that has at least one
  entity is listed by name.
- An **Open device in Home Assistant** link appears once a device is selected, which jumps
  straight to that device's own page in Home Assistant (`/config/devices/device/<id>`).

This is a pure navigation shortcut: Anti-Matter never reads or changes anything about the
device, it just remembers which device a code belongs to so you can get back to it in one
click.

## How the device list is built

There is no REST endpoint for the Home Assistant device registry, so Anti-Matter asks for
it via a Home Assistant **template** (the same mechanism used for Area suggestions): it
walks every entity's `device_id()`, deduplicates, and reads each device's name with
`device_attr()`. This runs once when the app loads; if you add a new device in Home
Assistant, reload the Anti-Matter page to see it in the dropdown.

## If the dropdown is empty

- Confirm the add-on has `homeassistant_api: true` (this is set by default — see
  [Installation](Installation)) and that it's running (not just installed).
- The dropdown is empty if Home Assistant has no devices at all, which is unusual — most
  installs have at least a few.
- Check the add-on log for warnings from `ha_client` if devices still don't show up after
  a reload.
