# DiceForge — macOS

**A desktop studio for designing 3D-printable dice.**

Pick a shape, number it, engrave it with real fonts or your own artwork, add
print supports, and export a clean STL or 3MF — all on your machine, no
account, no servers. Engraving is true vector geometry cut with a CAD
boolean kernel, so exports are always watertight and print-ready.

> This is the **macOS release channel** for DiceForge — currently
> **experimental / alpha**. The Windows build lives at
> [DiceForge-Releases](https://github.com/josephfthe2nd/DiceForge-Releases).

## Download

Grab the latest **`DiceForge-<version>-macos.zip`** from the
[**Releases**](https://github.com/josephfthe2nd/DiceForge-Releases-Mac/releases)
page, unzip it, and run **`DiceForge.app`**. No Python required.

The build is **not yet code-signed or notarized**, so on first launch macOS
Gatekeeper will block it. To open it anyway: **right-click (or Control-click)
`DiceForge.app` → Open → Open**, or run
`xattr -dr com.apple.quarantine DiceForge.app` once in Terminal.

DiceForge checks this repository for updates on launch.

## Features

- **50+ dice shapes** across eight families, each labeled fair / approximate
  / novelty, with a live balance report.
- **Reshape your dice** — stretch crystal points, shorten barrels, reshape
  teardrops.
- **Vector engraving** — a themed font library (plus your own .ttf/.otf),
  pips on d6 (round or stylised), two-tone number inlays, outlined numbers,
  6/9 markers, engraved face borders, and logo / image / SVG engraving.
- **Counter & spindown dice** — true store-bought standard d20, real MTG
  +1/+1 and -1/-1 counter dice, life/loyalty spindowns.
- **Per-face & d4 control** — restyle one face, edit all faces at once, or
  edit the caltrop d4 corner by corner.
- **Print supports** — resin-tuned fins (pointed tips, twin fins, mass-based
  presets, printer profiles), pins, or trees, with simulated-overhang
  detection and hand-editing; they never scar your numbers.
- **Export** — die only, die + supports, supports only, two-tone bodies, or
  the whole set plated. STL or 3MF.

## License

DiceForge is **free for public and private use** — use it however you like,
including to design dice that you sell. The application's source is kept in a
private repository and is **not** licensed for copying, modification,
redistribution, or rebranding. See [`LICENSE`](LICENSE) for the full terms.

If you use DiceForge to design dice for sale, a
[**Patreon**](https://www.patreon.com/c/TheNerdocracy?vanity=user) donation
is greatly appreciated.
