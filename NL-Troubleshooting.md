[🇬🇧 English](Troubleshooting) | 🇳🇱 Nederlands

# Probleemoplossing

## De add-on oogt/gedraagt zich nog oud na een update

Sinds v1.0.19 wordt de startpagina met `Cache-Control: no-store` verzonden, dus een
verouderde, browser-gecachte pagina zou niet meer moeten voorkomen. Gebeurt het toch: sluit
het add-on-tabblad volledig en open 'm opnieuw (of forceer een refresh), en controleer of
de versie naast de app-naam in de header overeenkomt met de versie in **Instellingen →
Add-ons → Anti-Matter**.

## Scan-/camera-problemen

- **Camera opent niet**: de meeste browsers vereisen HTTPS (of `localhost`) voor
  cameratoegang; Home Assistant via gewoon HTTP op een externe host benaderen blokkeert
  dit. Gebruik in dat geval **Upload een foto** — volledig offline, werkt overal.
- **Pinch-to-zoom doet niets**: de meeste telefooncamera's melden geen hardware-zoom-
  mogelijkheid aan de browser. Sinds v1.0.20 doet pinchen altijd *iets* — het valt terug op
  een software-zoom (CSS) op de camera-preview om te kunnen richten, ook zonder
  hardware-ondersteuning. Dit is puur een hulpmiddel om te richten; het verandert niet wat
  de scanner daadwerkelijk uitleest.
- **Scan-/Upload-knoppen in het Nieuw/Bewerk-dialoogvenster doen niets**: dit was een echte
  bug (opgelost in v1.0.16) waarbij die knoppen probeerden het al-geopende
  code-dialoogvenster opnieuw te openen. Zorg dat je op v1.0.16 of hoger zit.

## Home Assistant-koppeling

- **Apparaat-keuzelijst is leeg**: zie
  [Home Assistant-koppeling](NL-Home-Assistant-Link#als-de-keuzelijst-leeg-is).

## Matter-decodering / DCL-opzoekingen

- De opzoeking van fabrikant-/productnaam bij het CSA Distributed Compliance Ledger is
  best-effort: niet-toegewezen fabrikant-ID's, offline omgevingen, of een
  traag/onbereikbaar DCL tonen simpelweg geen officiële naam — dit is verwacht gedrag, geen
  fout, en blokkeert nooit het opslaan van de code.

## Waarschuwingen over dubbele codes

- Meldt het opslaan of terugzetten van een code dat deze al bestaat, dan is dat de
  ingebouwde controle op dubbele codes (op basis van QR-payload of
  handmatige/koppelcode) — zie [Functies & gebruik](NL-Features#detectie-van-dubbele-codes).

## Nog steeds vastgelopen?

Bekijk het logboek van de add-on (**Instellingen → Add-ons → Anti-Matter → Log**) op
waarschuwingen of fouten, en [meld een probleem](https://github.com/Cl3tus/Anti-Matter-HA/issues)
met wat je aan het doen was, wat je verwachtte, en de relevante logregels (het logboek
bevat nooit je daadwerkelijke koppelcodes — die worden voor het wegschrijven al
geredigeerd).
