[🇬🇧 English](Home-Assistant-Link) | 🇳🇱 Nederlands

# Home Assistant-koppeling

Elke code heeft in het bewerkvenster een optioneel gedeelte **Home Assistant-koppeling
(optioneel)** (standaard ingeklapt — opent automatisch als de code er al een heeft).

## Een apparaat zoeken en koppelen

- Het veld **Apparaat** is een zoekveld: begin te typen en het filtert elk Home
  Assistant-apparaat met minstens één entiteit. Apparaten met dezelfde naam krijgen hun
  ruimte erbij (bijv. `TRÅDFRI bulb — Woonkamer`) zodat je ze uit elkaar houdt.
- Kies een apparaat en er verschijnt een knop **Open apparaat in Home Assistant**. Die opent
  de eigen pagina van dat apparaat (`/config/devices/device/<id>`) in een **nieuw
  browsertabblad**, zodat de add-on erachter open blijft.

Dit is puur een navigatie-snelkoppeling: Anti-Matter leest of wijzigt nooit iets aan het
apparaat zelf, het onthoudt alleen bij welk apparaat een code hoort.

## Automatische suggestie

Open je een code die nog niet aan een apparaat gekoppeld is, dan stelt Anti-Matter de beste
match voor door de naam / fabrikant / product van de code te vergelijken met je
apparaatnamen. Dat verschijnt als een regel **Suggestie: &lt;apparaat&gt;** onder het veld —
klik erop om het apparaat in te vullen. Het is alleen een suggestie en overschrijft nooit een
koppeling die je zelf hebt gezet.

## Vanuit de quickview: hulp bij koppelen

Dubbelklik op een code — kaart of tabelrij — om de **quickview** te openen; rechtsklikken
opent 'm juist om te bewerken. Quickview is gemaakt voor het koppelen:

- De QR staat groot in de popup, met de knop **Inverteren** nog steeds beschikbaar zodat hij
  scanbaar blijft op donkere schermen. Dubbelklikken op de QR-afbeelding *binnen* de
  quickview (alleen Matter/Z-Wave) opent daar de decodeerweergave — vanuit het raster of de
  tabel opent dubbelklikken op een kaart/rij altijd de quickview; gebruik het kleine
  decodeer-icoon (zichtbaar bij hover) op een kaart om bij decode te komen.
- **Open apparaat in Home Assistant** verschijnt hier als de code aan een apparaat
  gekoppeld is.

## Hoe de apparatenlijst wordt opgebouwd

Er bestaat geen REST-endpoint voor het Home Assistant-apparaatregister, dus Anti-Matter
vraagt dit op via een Home Assistant-**template** (hetzelfde mechanisme als voor
ruimte-suggesties): het loopt de `device_id()` van elke entiteit langs, ontdubbelt, en leest
de naam en ruimte van elk apparaat via `device_attr()` / `area_name()`. Het resultaat wordt
kort server-side gecachet, dus het opnieuw openen van het bewerkvenster is meteen klaar in
plaats van de template elke keer opnieuw te draaien. Voeg je een nieuw apparaat toe in Home
Assistant, herlaad dan de Anti-Matter-pagina om 'm te zien.

## Als de apparatenlijst leeg is

- Controleer of de add-on `homeassistant_api: true` heeft (staat standaard aan — zie
  [Installatie](NL-Installation)) en dat de add-on ook echt draait (niet alleen
  geïnstalleerd is).
- De lijst is leeg als Home Assistant helemaal geen apparaten heeft, wat ongebruikelijk is —
  de meeste installaties hebben er op zijn minst een paar.
- Bekijk het add-on-logboek op waarschuwingen van `ha_client` als apparaten na een
  herlaadbeurt nog steeds niet verschijnen.
