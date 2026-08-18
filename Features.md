🇬🇧 English | [🇳🇱 Nederlands](NL-Features)

# Features & Usage

## Adding a code

- **New** (top bar) opens the code dialog. Pick the protocol — **Matter**, **Z-Wave**,
  **Zigbee**, **HomeKit**, **Tuya** or **Other** — fill in the name, and paste the manual
  code and/or QR payload.
- Zigbee and Tuya get their own branded card, same as Matter/HomeKit/Z-Wave — under the
  hood they're stored the same way as **Other** (protocol "other" plus a standard name).
- **Other** covers anything Anti-Matter doesn't natively parse (Wyze, Zigbee 3.0, …): type
  a free-text **Standard** name plus a manual code/QR payload, stored and shown as-is, no
  validation. A recognized name ("Zigbee", "Tuya") shows that standard's own logo on the
  card; anything else shows the typed name as plain text.
- **Scan** (top bar, or the Scan/Upload buttons inside the dialog) opens the camera. Point
  it at the QR on the device or its manual. On phones the rear camera is used, with
  **pinch-to-zoom** (two fingers) and **tap-to-focus** where the browser/camera supports
  it. If the camera can't be used, **Upload a photo** instead — fully offline, nothing is
  loaded from a CDN. A QR that doesn't match Matter/HomeKit/Z-Wave is captured as an
  **Other** code instead of being rejected.
- **Category** has an inline **+** next to the dropdown to create a new category without
  leaving the form; it's selected automatically once saved.
- **Device details**: device type (a suggest-dropdown — light, switch, sensor, lock,
  cover, …, but free text is accepted too), vendor, product name, area, description,
  connectivity (WiFi / Thread / Zigbee / Bluetooth / Z-Wave), in-use toggle, and notes.

## Matter payload decode

Opening or editing a Matter code decodes its QR/manual payload in the background — vendor
ID, product ID, passcode, discriminator, discovery capabilities and commissioning flow. If
the CSA Distributed Compliance Ledger (DCL) has a public record for that vendor/product,
the official name and links (vendor site, product page, support page) are shown too. The
resolved vendor/product name **auto-fills Device vendor / Device product** — but only
while those fields are still empty or untouched; typing something by hand always wins and
is never overwritten.

You can also open the decode view directly via the small decode icon on a Matter card (shown
on hover), or by double-clicking the QR image *inside* the quick-view popup.

## Duplicate detection

Saving a code that matches an existing one by QR payload or manual/pairing code is caught
before it's created or updated — you're offered a choice to cancel or open the existing
one. The same check runs when **restoring a code from Trash**: if it now duplicates one
already in your vault, you can Cancel (leave it in Trash) or **Merge** (discard the
trashed copy for good, keeping the one already in your vault).

## Home Assistant link

See [Home Assistant Link](Home-Assistant-Link).

## Filtering and views

- The search box, the **Vendor / Product / Type / Area** dropdowns (built from your own
  data) and the **Connectivity** dropdown (checkboxes — matches any type you check) combine
  with the category selection in the sidebar; click several categories to filter by all of
  them at once.
- The grid/table toggle (bottom-right, next to the code count) swaps the QR card grid for
  a filterable, spreadsheet-style table (your filters stay active).
  - Both views use the same interaction: a double-click on a card or table row opens the
    quick-view popup (see [Home Assistant Link](Home-Assistant-Link)); a right-click opens it
    for editing instead.
- In grid view, the bottom-left status bar has a zoom control: −/+ buttons, a percentage
  that opens a 50–150% preset dropdown when clicked, and a reset-to-100% button. Ctrl+scroll
  (or a trackpad pinch) also zooms. Not shown in table view.
- Double-click a Matter/Z-Wave QR image *inside* the quick-view popup to open the decode view
  there instead. From the grid or table, double-clicking always opens quick-view — reach
  decode from a card via its small decode icon (shown on hover) instead.
- The **Invert** button (top bar) renders QR codes in a dark-friendly negative for reading
  on dark screens — its icon shows black/white to match whichever mode is active.

## Trash

Deleting a code or category moves it to **Trash** instead of removing it immediately — see
[Trash & Backups](Trash-and-Backups) for where it's stored and how restore/merge works.

## Export / Import

- **Export** downloads the whole active vault as a single JSON file.
- **Import** asks whether to **Replace** (overwrite everything) or **Merge** (add the
  imported categories/codes to what you already have) before loading it.

## Language & theme

- **Language**: set a default on the Configuration tab (`Auto` follows Home Assistant,
  then the browser; or force `Nederlands` / `English`), and switch anytime in-app with the
  flag menu.
- **Theme**: `Auto` matches Home Assistant's light/dark setting; force `Light` / `Dark` on
  the Configuration tab, or switch anytime in-app with the theme menu.
