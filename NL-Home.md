[🇬🇧 English](Home) | 🇳🇱 Nederlands

# Anti-Matter

Anti-Matter is een lokale, cloud-vrije kluis voor je **Matter**-, **HomeKit**- en
**Z-Wave**-koppelcodes en QR-payloads, als add-on binnen Home Assistant. Het leest elke
code uit, slaat 'm op, en genereert een scanbare QR-kaart zodat je een apparaat opnieuw
kunt koppelen zonder het originele label of stickertje te hoeven zoeken.

Geen account, geen cloud-sync, geen uitgaande verbindingen — alles staat in de eigen
config-map van de add-on, bereikbaar via SAMBA en meegenomen in Home Assistant's eigen
back-ups.

## Inhoud van deze wiki

- [Installatie](NL-Installation)
- [Functies & gebruik](NL-Features)
- [Home Assistant-koppeling](NL-Home-Assistant-Link)
- [Prullenbak & back-ups](NL-Trash-and-Backups)
- [Configuratie](NL-Configuration)
- [Screenshots](NL-Screenshots)
- [Probleemoplossing](NL-Troubleshooting)

## Links

- [Broncode](https://github.com/Cl3tus/Anti-Matter-HA)
- [Changelog](https://github.com/Cl3tus/Anti-Matter-HA/blob/main/anti_matter/CHANGELOG.md)
- [Gecombineerde add-on repository (Anti-Matter + E-Ink Studio)](https://github.com/Cl3tus/HA-Addons)
- [Meld een probleem](https://github.com/Cl3tus/Anti-Matter-HA/issues)

## Privacy

Anti-Matter maakt geen uitgaande internetverbindingen, behalve naar het officiële CSA
Distributed Compliance Ledger (DCL) bij het decoderen van een Matter-payload, om de
publieke certificeringsgegevens van fabrikant/product op te zoeken — deze opzoeking is
best-effort en nooit verplicht. Verder praat de add-on alleen met je Home Assistant
Supervisor (om entiteit-, apparaat- en ruimte-gegevens te lezen) en slaat alles lokaal op.

## Credits

Anti-Matter is een herschrijving van **[Rematters](https://github.com/Rematters/Rematters-HA)**
door **Jesse Hulswit ([JesseFPV](https://rematters.casa/))**, omgebouwd tot een cloud-vrije,
lokale add-on (geen account, geen cloud-sync — alles blijft in je eigen Home
Assistant-config-map). Alle credit voor de originele Rematters add-on en het ontwerp gaat
naar Jesse.
