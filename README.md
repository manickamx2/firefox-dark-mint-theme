# Nocturne Mint

A clean, elegant Firefox browser theme built around deep navy surfaces, quiet blue depth, and mint green accents.

## Palette

- Background: `#050b14`
- Frame: `#07111f`
- Toolbar: `#0b1626`
- Selected tab: `#12233a`
- Mint accent: `#68f5c8`
- Blue accent: `#4aa8ff`
- Text: `#e6fff8`

## Try It Locally

1. Open Firefox.
2. Go to `about:debugging#/runtime/this-firefox`.
3. Click `Load Temporary Add-on...`.
4. Select `manifest.json` from this folder.

Temporary themes are removed when Firefox restarts. To keep it permanently, package and sign it through Mozilla Add-ons.

## Package

From this folder, run:

```sh
zip -r nocturne-mint-theme.zip manifest.json README.md
```

Then upload the zip file to Mozilla Add-ons for signing.

Generated `.zip` and `.xpi` files are intentionally ignored by git.

## Customize

Edit `manifest.json` and reload the temporary add-on from `about:debugging`. The most visible values are `frame`, `toolbar`, `tab_selected`, `tab_line`, `toolbar_field`, and `icons_attention`.
