[🇬🇧 English](Screenshots) | 🇳🇱 Nederlands

# Screenshots

_Deze pagina is een placeholder — er zijn nog geen screenshots geüpload._

## Waar je ze toevoegt

Deze wiki is zijn eigen git-repository, los van de broncode van de add-on. Screenshots
toevoegen:

1. Ga naar **een willekeurige pagina van deze wiki → Edit**, en gebruik GitHub's
   sleep-en-plaats afbeelding-upload in de werkbalk van de editor — GitHub slaat de
   afbeelding op en voegt automatisch een Markdown-link toe. Dit is de makkelijkste manier
   en vereist geen git-toegang.
2. Of kloon de wiki-repository rechtstreeks en zet afbeeldingen in een map `images/`:
   ```
   git clone https://github.com/Cl3tus/Anti-Matter-HA.wiki.git
   cd Anti-Matter-HA.wiki
   mkdir -p images
   cp /pad/naar/screenshot.png images/grid-view.png
   git add images/grid-view.png
   git commit -m "Screenshot rasterweergave toegevoegd"
   git push
   ```
   Verwijs er dan vanaf elke wiki-pagina naar met:
   ```markdown
   ![Rasterweergave](images/grid-view.png)
   ```

## Aanbevolen screenshots

Een goede set om de belangrijkste schermen van de app te dekken:

- De **rasterweergave (QR-kaarten)** met een paar codes en categorieën zichtbaar.
- De **tabelweergave** (raster/tabel-wisselknop, rechtsonder).
- Het **Nieuw/Bewerk code-dialoogvenster**, bij voorkeur met het Matter-decodeergedeelte
  uitgeklapt.
- De **Connectiviteit-filterkeuzelijst** open, met de selectievakjes zichtbaar.
- De **quickview-popup** van een code.
- Het **Prullenbak-dialoogvenster**.
- Het **Back-up-dialoogvenster** met een ingesteld schema.
- Donker thema versus licht thema, naast elkaar.

Zodra hier afbeeldingen staan, vervang de inhoud van deze pagina door de afbeeldingen
(Nederlands bijschrift) en houd [Screenshots](Screenshots) gelijk (dezelfde afbeeldingen,
Engels bijschrift) — of verwijs simpelweg terug naar die pagina als je liever geen
afbeeldingen per taal dupliceert.
