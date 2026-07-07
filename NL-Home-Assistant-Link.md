[🇬🇧 English](Home-Assistant-Link) | 🇳🇱 Nederlands

# Home Assistant-koppeling

Elke code heeft een optioneel gedeelte **Home Assistant-koppeling (optioneel)**
(standaard ingeklapt — opent automatisch als de code er al een heeft).

- Kies een **Apparaat** uit de keuzelijst — elk Home Assistant-apparaat met minstens één
  entiteit staat erin, op naam.
- Zodra een apparaat gekozen is, verschijnt een link **Open apparaat in Home Assistant**
  die je direct naar de eigen pagina van dat apparaat in Home Assistant brengt
  (`/config/devices/device/<id>`).

Dit is puur een navigatie-snelkoppeling: Anti-Matter leest of wijzigt nooit iets aan het
apparaat zelf, het onthoudt alleen bij welk apparaat een code hoort zodat je er met één
klik naartoe kunt.

## Hoe de apparatenlijst wordt opgebouwd

Er bestaat geen REST-endpoint voor het Home Assistant-apparaatregister, dus Anti-Matter
vraagt dit op via een Home Assistant-**template** (hetzelfde mechanisme als voor
ruimte-suggesties): het loopt de `device_id()` van elke entiteit langs, ontdubbelt, en
leest de naam van elk apparaat via `device_attr()`. Dit gebeurt eenmalig bij het laden van
de app; voeg je een nieuw apparaat toe in Home Assistant, herlaad dan de Anti-Matter-pagina
om 'm in de keuzelijst te zien.

## Als de keuzelijst leeg is

- Controleer of de add-on `homeassistant_api: true` heeft (staat standaard aan — zie
  [Installatie](NL-Installation)) en dat de add-on ook echt draait (niet alleen
  geïnstalleerd is).
- De keuzelijst is leeg als Home Assistant helemaal geen apparaten heeft, wat ongebruikelijk
  is — de meeste installaties hebben er op zijn minst een paar.
- Bekijk het add-on-logboek op waarschuwingen van `ha_client` als apparaten na een
  herlaadbeurt nog steeds niet verschijnen.
