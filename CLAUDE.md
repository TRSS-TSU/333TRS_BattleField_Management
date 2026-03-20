# 334 TRS Battlefield Management

Military map-reading training asset repository for the 334th Training Squadron (TRS).

## Project Overview

This project contains training aids for land navigation and map reading:

- Azimuth/polar diagrams
- Coordinate grid references (lat/lon and MGRS)
- Topographic map composites
- Military grid zone and grid square reference maps
- Military protractor/coordinate scale tools

## Structure

```
334TRS_Battle_Field_Management/
├── images/              # All training image assets
│   ├── 1A.png           # Azimuth diagram
│   ├── 2A.png           # Lat/Lon coordinate grid
│   ├── 3A/              # Composite map (two files)
│   │   ├── 3A_bk_img.png    # Topographic background
│   │   └── 3A_no_bk.png     # MGRS grid overlay (foreground)
│   ├── 4A.png           # Military grid zone map
│   ├── 5A.png           # Grid square reference
│   ├── download.jpg     # Full-color terrain map
│   └── Protractor.png   # Coordinate Scale and Protractor (GTA 5-2-12)
├── index.html           # Browser-based image review page
├── styles.css           # Page styling
├── docs/                # Design documentation
│   └── superpowers/
│       └── specs/       # Design spec files
└── .claude/             # Claude Code local settings
    └── skills/          # Project-local skills
```

## Development

Open `index.html` directly in a browser — no build step, no server required.

## Notes

- **3A composite**: `images/3A/3A_bk_img.png` serves as the topographic background and `images/3A/3A_no_bk.png` is the MGRS grid foreground. CSS `mix-blend-mode: multiply` is used to blend the grid over the topo background, making white areas transparent.
- All images use a `max-width: 800px` constraint for side-by-side size comparison in the browser.

## Repository

`https://github.com/TRSS-TSU/333TRS_BattleField_Management.git`
