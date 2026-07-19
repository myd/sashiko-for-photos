# Photoembroidery Skill for Claude

A [Claude Cowork](https://claude.ai) skill that guides you through creating
print-ready **sashiko photoembroidery stitch guides** — photographs with
running-stitch markers overlaid on the background, which you print and embroider on top of.

## What it does

1. **Reads your photo** — analyzes the background content (leaves, water, architecture, sky) and derives a sashiko pattern that feels made for that specific image
2. **Masks the people** — uses pixel-accurate saturation detection to keep all stitching in the background only, never over faces or subjects
3. **Designs the layout** — waves as the dominant element, with strategic accents (ripples, maple leaves, simple florals) placed without overlap
4. **Produces two print-ready files** at your chosen size (5×7 or 4×6) at 300 DPI:
   - `PRINT_dot_guide.jpg` — small dots at every needle pierce point; print this and stitch directly on it
   - `PREVIEW_stitched.jpg` — rendered stitch lines in your thread color; keep beside you as a reference while stitching

## Example output

| Dot guide (print & stitch on) | Stitched preview (follow while stitching) |
|------|------|
| Small gold dots mark every pierce point on a selective-color family photo | Gold wave rows + ripple accents rendered on the B&W background |

## Patterns supported

- **Waves / Nami** — horizontal running-stitch sine curves (recommended dominant element)
- **Ripples** — concentric dashed arcs from a focal point
- **Maple leaf outlines** — running-stitch leaf shapes with central vein
- **Simple floral** — 6-petal oval petals around a center ring
- **Diamond / Hishi** — diagonal crossing lines
- **Square grid** — horizontal + vertical running stitch

## Technical approach

- **Masking**: compares saturation between original and selective-color edit to find pixel-accurate people vs. background boundary; erodes inward and feathers for clean stitch placement
- **Performance**: draws pattern elements on a transparent overlay, then applies mask as a single numpy alpha multiply (avoids per-point mask checks and timeouts)
- **Exclusion zones**: circular no-go areas around accent motifs prevent wave stitches from overlapping them
- **Output**: PIL/Pillow + numpy; saves with `dpi=(300,300)` metadata so photo labs print at correct physical size

## Installation

1. Download `photoembroidery.skill` from the [Releases](../../releases) page
2. In Claude Cowork, go to **Settings → Capabilities → Skills**
3. Click **Install skill** and select the `.skill` file

## Usage

Just mention photoembroidery or sashiko + photo in Claude Cowork:

> "I want to do some photoembroidery with this family portrait"
> "Create a sashiko stitch guide for my 5×7 photo"
> "I want to embroider on a printed photo"

Upload your photos and Claude will analyze them, suggest a design, iterate with you, and produce the final files.

## Files

```
photoembroidery-skill/
├── SKILL.md          # The skill instructions loaded into Claude
├── evals/
│   └── evals.json    # Test prompts for evaluating skill quality
└── README.md
```

## Credits

Designed through an iterative session with [Claude Cowork](https://claude.ai),
working through a real family photoembroidery project with sashiko patterns.
