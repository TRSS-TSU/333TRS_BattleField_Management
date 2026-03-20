---
name: Image Review Page Design
description: Design spec for 334 TRS Battlefield Management image review page and project initialization
type: project
date: 2026-03-20
---

# Image Review Page — Design Spec

## Context

The `334TRS_Battle_Field_Management` project is a collection of military map-reading training assets for the 334th Training Squadron. The repository contains 7 images (including a 2-file composite) but no web presentation layer.

**Goal:** Create a minimal single-column HTML page to display all training images so the author can evaluate each image's appearance and size relationships on screen.

## Design Decisions

### Page Structure
- Single `index.html` + external `styles.css`
- No JavaScript, no build step
- `<section class="img-section">` per image, `<h2>` label only (no filenames)
- Order: 1A → 2A → 3A → 4A → 5A → Download → Protractor

### Image Sizing
- `max-width: 800px`, `width: 100%`, `height: auto`
- Proportional scaling preserves aspect ratios while constraining large images
- User can evaluate size relationships from the natural proportional differences

### 3A Composite Technique
Both `3A_bk_img.png` (topographic contour map) and `3A_no_bk.png` (MGRS grid overlay) have white backgrounds. Standard stacking would hide the background completely.

**Solution: CSS `mix-blend-mode: multiply`**

```css
.composite-wrap {
  background-image: url('images/3A/3A_bk_img.png');
  background-size: cover;
}
.composite-wrap img {
  mix-blend-mode: multiply;
}
```

`multiply` blends pixel values by multiplication. White (1.0) × any color = that color, so white pixels become fully transparent, revealing the topo background. Green pixels in the grid are preserved. No image editing required.

### Visual Theme
- Dark navy `#1a1a2e` page background provides contrast for the white-background training images
- Green `#00cc66` section headings echo the green line art in all training diagrams
- Monospace font reinforces the military/technical aesthetic

## Project Initialization

### Claude Code Structure
- `CLAUDE.md` — project overview, structure, dev notes
- `.claude/settings.local.json` — project name
- `.claude/skills/` — project-local skills (empty, ready for future use)

### Git Repository
- Remote: `https://github.com/TRSS-TSU/333TRS_BattleField_Management.git`
- Initial commit includes all created files

## Files Created
| File | Description |
|---|---|
| `index.html` | Image review page |
| `styles.css` | Page styles |
| `CLAUDE.md` | Claude Code project config |
| `README.md` | Repository documentation |
| `.claude/settings.local.json` | Local Claude settings |
| `.claude/skills/` | Skills directory |
| `docs/superpowers/specs/` | Design documentation |
