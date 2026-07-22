[🇬🇧 English](Features) | 🇳🇱 Nederlands

# Functies & gebruik

## Een code toevoegen

- **Nieuw** (bovenbalk) opent het code-dialoogvenster. Kies het protocol — **Matter**,
  **HomeKit** of **Z-Wave** — vul de naam in, en plak de handmatige code en/of QR-payload.
- **Scannen** (bovenbalk, of de Scan/Upload-knoppen in het dialoogvenster) opent de camera.
  Richt 'm op de QR-code op het apparaat of de handleiding. Op telefoons wordt de
  achtercamera gebruikt, met **pinch-to-zoom** (twee vingers) en **tik-om-scherp-te-stellen**
  waar de browser/camera dat ondersteunt. Werkt de camera niet, gebruik dan **Upload een
  foto** — volledig offline, er wordt niets van een CDN geladen.
- **Categorie** heeft een **+** naast de keuzelijst om direct een nieuwe categorie aan te
  maken zonder het formulier te verlaten; deze wordt automatisch geselecteerd na opslaan.
- **Apparaatgegevens**: apparaattype (een suggestie-keuzelijst — light, switch, sensor,
  lock, cover, …, maar vrije tekst mag ook), fabrikant, productnaam, ruimte, omschrijving,
  connectiviteit (WiFi / Thread / Zigbee / Bluetooth / Z-Wave), in-gebruik-schakelaar, en
  notities.

## Matter-payload decoderen

Het openen of bewerken van een Matter-code decodeert de QR/handmatige payload op de
achtergrond — fabrikant-ID, product-ID, wachtwoord, discriminator, ontdekkingsmogelijkheden
en commissioning-flow. Heeft het CSA Distributed Compliance Ledger (DCL) een publiek record
voor die fabrikant/dat product, dan worden de officiële naam en links (fabrikantsite,
productpagina, supportpagina) ook getoond. De gevonden fabrikant-/productnaam vult
**automatisch Fabrikant / Productnaam** in — maar alleen zolang die velden nog leeg of
onaangeraakt zijn; handmatig typen wint altijd en wordt nooit overschreven.

Je kunt de decodeerweergave ook direct openen door dubbel te klikken op de QR-afbeelding
op een kaart of in de quickview-popup, of via het kleine decodeer-icoon op Matter-kaarten.

## Detectie van dubbele codes

Bij het opslaan van een code die overeenkomt met een bestaande op basis van QR-payload of
handmatige/koppelcode, krijg je een keuze om te annuleren of de bestaande te openen, vóórdat
deze wordt aangemaakt of bijgewerkt. Dezelfde controle draait ook bij het **terugzetten van
een code uit de prullenbak**: als die nu een dubbele blijkt van iets dat al in je kluis
staat, kun je Annuleren (blijft in de prullenbak) of **Samenvoegen** (de kopie in de
prullenbak definitief weggooien, de bestaande in je kluis blijft staan).

## Home Assistant-koppeling

Zie [Home Assistant-koppeling](NL-Home-Assistant-Link).

## Filteren en weergaven

- Het zoekveld, de keuzelijsten **Fabrikant / Product / Type / Ruimte** (gevuld met je eigen
  data) en de **Connectiviteit**-keuzelijst (selectievakjes — matcht elk type dat je
  aanvinkt) werken samen met de categorieselectie in de zijbalk; klik meerdere categorieën
  aan om op al die categorieën tegelijk te filteren.
- De raster/tabel-wisselknop (rechtsonder, naast het aantal codes) wisselt het
  QR-kaartenraster om voor een filterbare, spreadsheet-achtige tabel (je filters blijven
  actief).
  - In tabelweergave opent een enkele klik op de **naam** van een code de quickview-popup.
- In de quickview-popup vergroot je met één klik op de QR deze **schermvullend** om te
  scannen; diezelfde popup kan ook naar de *apparaat-toevoegen*-flow van Home Assistant
  springen (zie [Home Assistant-koppeling](NL-Home-Assistant-Link)).
- Dubbelklik op een QR-afbeelding (in het raster of in de quickview-popup) om direct de
  Matter-decodeerweergave te openen.
- De **Negatief**-knop (bovenbalk) toont QR-codes in negatief voor beter lezen op donkere
  schermen — het icoon toont zwart/wit passend bij de actieve stand.

## Prullenbak

Het verwijderen van een code of categorie verplaatst 'm naar de **Prullenbak** in plaats
van meteen te verwijderen — zie [Prullenbak & back-ups](NL-Trash-and-Backups) voor waar
dit wordt opgeslagen en hoe terugzetten/samenvoegen werkt.

## Exporteren / importeren

- **Exporteren** downloadt de hele actieve kluis als één JSON-bestand.
- **Importeren** vraagt of je wilt **Vervangen** (alles overschrijven) of **Samenvoegen**
  (de geïmporteerde categorieën/codes toevoegen aan wat je al hebt) voordat het wordt
  geladen.

## Taal & thema

- **Taal**: stel een standaard in op het tabblad Configuratie (`Auto` volgt Home Assistant,
  daarna de browser; of forceer `Nederlands` / `English`), en wissel op elk moment in de
  app via het vlaggetjesmenu.
- **Thema**: `Auto` volgt de licht/donker-instelling van Home Assistant; forceer
  `Licht` / `Donker` op het tabblad Configuratie, of wissel op elk moment in de app via het
  themamenu.
