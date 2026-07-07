[🇬🇧 English](Trash-and-Backups) | 🇳🇱 Nederlands

# Prullenbak & back-ups

## Opslagstructuur

Alles staat in de config-map van de add-on, bereikbaar via SAMBA op:

```
\\<HA-IP>\addon_configs\<slug>_anti_matter\
    anti_matter.json          # de actieve kluis (categorieën + codes)
    anti-matter-bin.json      # verwijderde categorieën + codes, tot teruggezet of gewist
    backups/                  # tijdgestempelde back-ups
        anti_matter_20260707_030000.json
        ...
```

Omdat dit de config-map van de add-on is, wordt alles automatisch meegenomen in Home
Assistant's eigen back-ups.

## Prullenbak

- Het verwijderen van een code of categorie (via het kaartmenu, de tabelrij, of een
  meervoudige selectie) verplaatst 'm naar de **Prullenbak** — hij verdwijnt direct uit de
  kluis, maar is niet weg.
- De knop **Prullenbak** (bovenbalk, tussen Scannen en Back-up) opent een dialoogvenster met
  alles wat momenteel in de prullenbak zit, opgesplitst in Categorieën en Codes.
- **Terugzetten** plaatst een item terug in de actieve kluis.
  - Blijkt een teruggezette code nu een dubbele van iets dat al in je kluis staat (zelfde
    QR-payload of handmatige/koppelcode), dan krijg je de keuze **Annuleren** (blijft in de
    prullenbak) of **Samenvoegen** (de kopie in de prullenbak definitief weggooien, de
    bestaande in je kluis blijft staan).
- **Definitief verwijderen** verwijdert een item permanent (met bevestiging) — dit is de
  enige actie die niet ongedaan gemaakt kan worden.
- Items in de prullenbak staan in hun eigen bestand, `anti-matter-bin.json`, los van de
  actieve kluis — blader je rechtstreeks door de SMB-share, dan vind je daar iets dat je
  hebt verwijderd.

## Back-ups

- De knop **Back-up** opent een schema: schakel automatische back-ups in **Elk uur,
  Dagelijks, Wekelijks** of **Maandelijks**, kies de tijd (en dag van de week/maand waar
  relevant), en hoeveel back-ups je wilt bewaren.
- **Nu back-uppen** in hetzelfde dialoogvenster maakt er direct een.
- Tijdgestempelde kopieën komen in `backups/` terecht; zit je boven het ingestelde aantal
  te bewaren back-ups, dan worden de oudste automatisch opgeruimd.
- Back-ups zijn een simpele kopie van `anti_matter.json` — ze bevatten **geen** items uit
  de prullenbak (`anti-matter-bin.json`).

## Exporteren / importeren

- **Exporteren** downloadt de hele actieve kluis als één JSON-bestand — een handmatig,
  op-aanvraag alternatief/aanvulling op de automatische back-ups hierboven.
- **Importeren** laadt een eerder geëxporteerd bestand weer in, en vraagt of je wilt
  **Vervangen** (alles overschrijven) of **Samenvoegen** (de geïmporteerde
  categorieën/codes toevoegen aan wat je al hebt, waarbij alles met een al bestaand id
  wordt overgeslagen).
