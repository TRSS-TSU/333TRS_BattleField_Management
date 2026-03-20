# 334 TRS Battlefield Management

Training asset repository for the **334th Training Squadron (TRS)** — Battlefield Management map reading aids.

## Contents

| Image | Type | Description |
|---|---|---|
| `images/1A.png` | Azimuth Diagram | Polar/azimuth circle with numbered reference points 1–6 |
| `images/2A.png` | Coordinate Grid | Lat/Lon grid (81°–86° E, 29°–33° N) with reference points 1–6 |
| `images/3A/` | MGRS Composite | Topographic background + MGRS grid overlay (Grid Zone 16S, 100K Sq FL, 1:25000) |
| `images/4A.png` | Grid Zone Map | Military grid zone map (KZ–LC rows, 183–185 Easting columns) |
| `images/5A.png` | Grid Square Reference | 3×3 grid square reference map (1A–3C) |
| `images/download.jpg` | Terrain Map | Full-color topographic terrain reference |
| `images/Protractor.png` | Instrument | Coordinate Scale and Protractor (GTA 5-2-12) |

## Usage

Open `index.html` in any modern browser to review all training images in a single-column layout. No server or build step required.

## 3A Composite

The `3A` image is a two-layer composite:

- **Background**: `images/3A/3A_bk_img.png` — topographic contour map
- **Foreground**: `images/3A/3A_no_bk.png` — MGRS grid overlay

CSS `mix-blend-mode: multiply` is used to visually merge the two layers in-browser, making the white background of the grid overlay transparent.

## Project Structure

```
334TRS_Battle_Field_Management/
├── images/          # Training image assets
├── index.html       # Image review page
├── styles.css       # Stylesheet
├── CLAUDE.md        # Claude Code configuration
└── docs/            # Design documentation
```

## Repository

`https://github.com/TRSS-TSU/333TRS_BattleField_Management.git`
