🇬🇧 English | [🇳🇱 Nederlands](NL-Screenshots)

# Screenshots

_This page is a placeholder — screenshots aren't uploaded yet._

## Where to add them

The wiki is its own git repository, separate from the add-on's source code. To add
screenshots:

1. Go to this wiki's **any page → Edit**, and use GitHub's drag-and-drop image upload in
   the editor toolbar — GitHub stores the image and inserts a Markdown link automatically.
   This is the easiest way and needs no git access.
2. Or, clone the wiki repository directly and add images under an `images/` folder:
   ```
   git clone https://github.com/Cl3tus/Anti-Matter-HA.wiki.git
   cd Anti-Matter-HA.wiki
   mkdir -p images
   cp /path/to/screenshot.png images/grid-view.png
   git add images/grid-view.png
   git commit -m "Add grid view screenshot"
   git push
   ```
   Then reference it from any wiki page as:
   ```markdown
   ![Grid view](images/grid-view.png)
   ```

## Suggested screenshots

A good set to cover the app's main views:

- The **grid (QR card) view** with a few codes and categories visible.
- The **table view** (grid/table toggle, bottom-right).
- The **New/Edit code dialog**, ideally with the Matter decode section expanded.
- The **Connectivity filter dropdown** open, showing the checkboxes.
- The **quick-view popup** for a code.
- The **Trash dialog**.
- The **Backup dialog** with a schedule configured.
- Dark theme vs. light theme, side by side.

Once images are added here, replace this page's content with the images (English) and
update [NL-Screenshots](NL-Screenshots) to match (same images, Dutch captions) — or simply
link back to this page if you'd rather not duplicate images per language.
