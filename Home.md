🇬🇧 English | [🇳🇱 Nederlands](NL-Home)

# Anti-Matter

Anti-Matter is a local, cloud-free vault for your **Matter**, **HomeKit** and **Z-Wave**
pairing codes and QR payloads, running inside Home Assistant as an add-on. It parses each
code, stores it, and renders a scannable QR card so you can re-commission a device without
hunting for the original label or sticker.

No account, no cloud sync, no outbound connections — everything lives in the add-on's own
config folder, reachable over SAMBA and included in Home Assistant's own backups.

## Wiki contents

- [Installation](Installation)
- [Features & Usage](Features)
- [Home Assistant Link](Home-Assistant-Link)
- [Trash & Backups](Trash-and-Backups)
- [Configuration](Configuration)
- [Screenshots](Screenshots)
- [Troubleshooting](Troubleshooting)

## Links

- [Source code](https://github.com/Cl3tus/Anti-Matter-HA)
- [Changelog](https://github.com/Cl3tus/Anti-Matter-HA/blob/main/anti_matter/CHANGELOG.md)
- [Combined add-on repository (Anti-Matter + E-Ink Studio)](https://github.com/Cl3tus/HA-Addons)
- [Report an issue](https://github.com/Cl3tus/Anti-Matter-HA/issues)

## Privacy

Anti-Matter makes no outbound internet connections except to the official CSA Distributed
Compliance Ledger (DCL) when decoding a Matter payload, to look up the vendor/product's
public certification record — this lookup is best-effort and never required. It only
otherwise talks to your Home Assistant Supervisor (to read entity/device/area data) and
stores everything locally.

## Credits

Anti-Matter is a rewrite of **[Rematters](https://github.com/Rematters/Rematters-HA)** by
**Jesse Hulswit ([JesseFPV](https://rematters.casa/))**, reworked into a cloud-free,
local-only add-on (no account, no cloud sync — everything stays in your own Home Assistant
config folder). Full credit to Jesse for the original Rematters add-on and its design.
