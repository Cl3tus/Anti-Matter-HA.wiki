[🇬🇧 English](Installation) | 🇳🇱 Nederlands

# Installatie

[![Open your Home Assistant instance and show the add add-on repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FCl3tus%2FAnti-Matter-HA)

Klik op de badge hierboven, of voeg de repository handmatig toe:

1. Ga in Home Assistant naar **Instellingen → Add-ons → Add-on store → ⋮ → Repositories**.
2. Voeg deze repository-URL toe:
   ```
   https://github.com/Cl3tus/Anti-Matter-HA
   ```
3. Zoek **Anti-Matter** in de store, installeer 'm, en start 'm.
4. Open de add-on vanuit het Home Assistant-menu — hij draait volledig via Home Assistant
   ingress, dus er staan geen poorten open op je netwerk.

## Rechten die de add-on aanvraagt

Anti-Matter vraagt een paar dingen aan in zijn `config.yaml` zodat functies direct werken —
je hoeft hier zelf niets voor te configureren:

| Recht | Waarom |
| --- | --- |
| `addon_config:rw` (gekoppeld aan `/config`) | Slaat de kluis (`anti_matter.json`), het prullenbak-bestand (`anti-matter-bin.json`) en tijdgestempelde back-ups op, bereikbaar via SAMBA en meegenomen in HA's eigen back-ups. |
| `media:rw` (gekoppeld aan `/media`) | Optioneel — laat **Downloaden** ook een kopie van een code-afbeelding opslaan in Home Assistant's Media-map (`media/anti_matter/`). |
| `homeassistant_api: true` | Alleen-lezen toegang tot entiteiten, ruimtes en apparaten (voor ruimte-suggesties en de Home Assistant-apparaatkoppeling). Anti-Matter wijzigt nooit iets in je Home Assistant-configuratie. |

## Bijwerken

Home Assistant toont een update-badge op de add-on zodra er een nieuwe versie is. Ververs
na het bijwerken de pagina van de add-on (of sluit en heropen 'm vanuit het menu) — een
verouderde browser-cache zou sinds v1.0.19 geen probleem meer moeten zijn, omdat de
startpagina nu met `Cache-Control: no-store` wordt verzonden.

## Verwijderen

Stop en verwijder de add-on via **Instellingen → Add-ons → Anti-Matter**. Dit verwijdert
**niet** `anti_matter.json`, `anti-matter-bin.json` of de map `backups/` uit
`\\<HA-IP>\addon_configs\<slug>_anti_matter\` — verwijder die handmatig via SAMBA voor een
schone start, of laat ze staan om later opnieuw te installeren met je data intact.
