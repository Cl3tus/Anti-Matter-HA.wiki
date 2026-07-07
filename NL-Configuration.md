[🇬🇧 English](Configuration) | 🇳🇱 Nederlands

# Configuratie

Stel standaarden in op het tabblad **Configuratie** van de add-on (**Instellingen →
Add-ons → Anti-Matter → Configuratie**):

| Optie | Waarden | Betekenis |
| --- | --- | --- |
| Taal | Auto / Nederlands / English | UI-taal. `Auto` volgt eerst Home Assistant's eigen taal, en valt daarna terug op de taal van de browser. |
| Thema | Auto / Light / Dark | `Auto` volgt de licht/donker-instelling van Home Assistant. |
| Back-ups om te bewaren | 1–100 | Hoeveel tijdgestempelde back-upkopieën in `backups/` bewaard blijven voordat de oudste worden opgeruimd. |

Alle drie zijn ook vanuit de app zelf te wijzigen, zonder dit tabblad aan te raken:

- **Taal**: het vlaggetjesmenu rechtsboven.
- **Thema**: het themamenu rechtsboven.
- **Back-ups om te bewaren** (en het automatische back-upschema): het dialoogvenster van de
  knop **Back-up**.

Wijzigingen vanuit de app worden per browser opgeslagen (taal/thema) of in de
back-upinstellingen van de kluis — de add-on hoeft hiervoor niet herstart te worden.

## Rechten (niet door de gebruiker instelbaar)

Anti-Matter's `config.yaml` declareert ook een paar rechten die niet op het
Configuratie-tabblad staan omdat er niets te kiezen valt — zie
[Installatie](NL-Installation#rechten-die-de-add-on-aanvraagt) voor waar elk recht voor
dient: `addon_config:rw`, `media:rw`, `homeassistant_api: true`.
