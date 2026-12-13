# omc branding

The omc identity is a single mark: **a commit node with a signature check**.
A horizontal line (the history), a filled node (the commit), and a check cut
into that node (the signature). It reads as one object at 16 px and as a
diagram at 512 px. The style follows the sibling `goproxy` project icon: a
rounded squircle tile with an indigo→cyan gradient and a near-black glyph.

## Files

| File | Use |
| --- | --- |
| `omc-icon.svg` | Primary app/social icon. Gradient tile, dark glyph. 512 × 512. |
| `omc-mark.svg` | Glyph only, transparent background, gradient fill, check knocked out. Use on any background. |
| `../hero-dark.svg` | Dark-theme animated README banner: brand lockup, headline, value chips, command box and a numbered seven-step release pipeline. 1400 × 600. |
| `../hero-light.svg` | Light-theme counterpart of `hero-dark.svg`. Same geometry, light palette. |
| `../established-dark.svg` | Dark-theme release strip: established 2026, 70 tagged releases, current version, commit history. 1200 × 180. |
| `../established-light.svg` | Light-theme counterpart of `established-dark.svg`. |
| `../gophers/gopher-stage.svg` | **Indexer** — stages every change, holds the file cards. 200 × 190. |
| `../gophers/gopher-scribe.svg` | **Scribe** — writes the commit message, wears the round glasses. |
| `../gophers/gopher-signer.svg` | **Warden** — holds the shield and the pulsing security key. |
| `../gophers/gopher-shipper.svg` | **Pilot** — pilot cap, `v1.0.0` tag and a paper plane. |
| `../screenshots/` | Real `omc` terminal captures rendered as SVG (run, full pipeline, FIDO2 touch, CI mode). |

## Palette

| Token | Value | Role |
| --- | --- | --- |
| Indigo | `#6366f1` | Gradient start (20 % stop), brand primary |
| Cyan | `#22d3ee` | Gradient end (100 % stop), interactive accent |
| Glyph ink | `#04060d` | Tile glyph, terminal-dark contrast |
| Check | `#67e8f9` | Verification accent inside the node |
| Gopher body | `#a5b4fc` | Mascot fur, indigo-300 |
| Gopher outline | `#3730a3` | Mascot line work |
| Gopher ear | `#f9a8d4` | Mascot ears, pink-300 |
| Success | `#3fb950` | Signed, tagged, pushed |
| Warning | `#d29922` | Touch pending, degraded |
| Failure | `#f85149` | Failed touch, failed step |

Gradient is `linear-gradient(135deg, #6366f1 20%, #22d3ee)`, matching the
`goproxy` dashboard logo so the two tools read as one family. The light theme
lifts the ink to `#0f172a` and deepens the gradient to `#4f46e5 → #0891b2` for
contrast on near-white backgrounds.

## Geometry

- Icon canvas 512 × 512, corner radius 128 (25 %), the same optical weight as
  the 46 px / 13 px goproxy logo.
- History line at `y=256`, 42 px stroke, round caps, inset 96 px each side.
- Commit node `r=100`, centered.
- Check stroke 24 px, round joins, sitting inside the node.
- Top gloss is a white gradient clipped to the tile, never a separate shape.
- Gopher canvas 200 × 190: a 78 px medallion centered at `(100,94)`, the gopher
  capsule from `y=38` to `y=166`, and one content object per mascot.

## Motion

The SVGs are self-contained SMIL animations, so they move in GitHub and in any
browser without JavaScript:

- the hero title has a slow shine sweep and a soft violet/cyan orb pulse;
- the command-box cursor blinks once per 1.2 s;
- the pipeline check badges light up in sequence, and a cyan dot travels the
  release track;
- each gopher bobs a few pixels and blinks on its own offset timer;
- the security key's touch ring pulses, the paper plane climbs, and the
  established strip's history dot runs commit → sign → tag.

Every animation is decorative: the static frame remains readable, and no
information is encoded only in motion.

## Usage

README head:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/hero-light.svg">
  <img src="docs/hero-dark.svg" width="100%" alt="omc: one command, zero flags">
</picture>
```

Mascot row:

```html
<img src="docs/gophers/gopher-signer.svg" width="150" alt="Warden gopher with a shield and a security key">
```

Favicon or launcher icon:

```html
<link rel="icon" href="docs/branding/omc-mark.svg" type="image/svg+xml">
```

## Rules

- Keep clear space of at least 25 % of the tile width on every side.
- Never stretch, rotate, or re-color the tile; the gradient is the brand.
- On light backgrounds use `omc-mark.svg` or the primary icon; both keep the
  near-black glyph and cyan check contrast.
- Keep the gophers flat, rounded and unshaded. No gradients on fur, no outlines
  on the accessories except the shared 2–2.5 px ink.
- Minimum sizes: icon 24 px, mark 16 px, gopher medallion 48 px.
