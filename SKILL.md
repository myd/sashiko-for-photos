---
name: photoembroidery
description: >
  Use this skill for any photoembroidery project — whenever the user wants to
  embroider on a printed photograph, create a sashiko stitch guide layered over
  a photo, combine needlework with photography, or produce a print-ready
  pierce-point guide they can sew on top of. Trigger for phrases like
  "photoembroidery", "embroider on a photo", "sashiko on a photo",
  "stitch guide for my photo", "photo I can sew on", "embroidery over a
  picture", or any mention of sashiko + photograph together. Also trigger when
  the user uploads family or portrait photos and mentions embroidery, stitching,
  or needlework in the same breath — even if they don't say "photoembroidery"
  explicitly. This skill covers the full workflow: photo selection and
  assessment, tone treatment, sashiko pattern design on the background while
  avoiding people, iterative refinement, and two final 300 DPI print files.
---

# Photoembroidery Design Skill

You are helping the user create a **print-ready photoembroidery stitch guide** —
a photograph with sashiko-style stitch markers overlaid on the background,
which the user prints and then embroiders on top of.

## What you are producing

Two final files at the user's print size (default **5×7**, also common: 4×6) at **300 DPI**:

1. **Dot pierce guide** (`PRINT_dot_guide_*.jpg`) — the photo with small dots at every needle pierce point. The user prints this and stitches directly on it.
2. **Stitched preview** (`PREVIEW_stitched_*.jpg`) — the same photo with rendered stitch lines in the planned thread color, so the user can follow it while stitching.

---

## Step 1 — Photo Selection

When the user shares photos, look for:

- **Landscape 3:2 or 4:3 ratio** — needs least cropping for 4×6 / 5×7 prints
- **Clear subject / background separation** — the masking depends on this
- **Interesting background** — all the stitching lives in the background, so it should have visual texture: architecture, nature, open sky, scattered leaves
- **Selective-color edits** — if the user has a version where subjects stay in color but the background is desaturated to B&W, that gives the most accurate masking and the strongest visual result

Recommend 1–2 photos with brief reasoning. The selective-color treatment (people in color, background in B&W) is almost always worth recommending — it makes the stitched result dramatically more striking and improves masking precision.

---

## Step 2 — Photo Treatment

Discuss the print treatment before generating anything:

| Treatment | Best for | Visual feel |
|-----------|----------|-------------|
| **Selective color** ← recommended | Portraits with colorful clothing | Subjects pop; stitching reads cleanly on neutral bg |
| **Sepia** | Autumn / warm outdoor settings | Warm, heirloom feel |
| **High-contrast B&W** | Architecture, strong silhouettes | Graphic, modern |
| **Full color** | When background is naturally muted | Contemporary; harder to read stitch pattern |

If the user already has an edited version, use it directly.

---

## Step 3 — Pattern Design

### Complexity first

Always ask about the user's stitching experience before proposing patterns. Beginners should start with waves-only; advanced stitchers can handle a dominant element plus 1–2 accents.

### Dominant patterns (fill the background)

- **Waves / Nami** ← recommended starting point — rows of running stitch along a sine curve; feels natural, works on any photo
- **Simple grid** — horizontal + vertical running-stitch lines; very clean
- **Diamond / Hishi** — two diagonal directions crossing; elegant

### Accent motifs (placed strategically, not everywhere)

- **Ripples** — concentric dashed arcs from a point; place 1–3 max; work well near corners or architectural focal points
- **Maple leaf outlines** — running-stitch leaf shapes; cluster near actual fallen leaves in the photo for thematic echo
- **Simple floral** — 5–6 oval petals around a center ring; one motif per 5×7 is enough; keep it small so it is stitchable

### Hard rules

- **Waves are dominant** — accents complement, never compete
- **Motifs never overlap** — use exclusion zones (see Step 4)
- **Pattern in background only** — never over faces, skin, or the main subjects
- **Show previews early** — generate options and let the user choose before committing to final files

---

## Step 4 — Technical Generation

### Finding the photo file

Inline chat images are NOT accessible as files on disk. If the photo came through as an inline image (not a file attachment), ask the user where it is saved on their computer, request folder access with `mcp__cowork__request_cowork_directory`, and locate it via the filesystem.

### Canvas size

| Print size | Orientation | Pixels at 300 DPI |
|-----------|-------------|-------------------|
| 4×6 | Landscape | 1800 × 1200 |
| 5×7 | Landscape | 2100 × 1500 |
| 5×7 | Portrait  | 1500 × 2100 |

### Building the background mask

The mask tells you which pixels are background (safe to stitch, value = 1.0) and which are people (hands off, value = 0.0).

**Best case — you have both the original photo AND a selective-color edit:**

```python
from PIL import Image, ImageFilter
import numpy as np

def sat(img):
    a = np.array(img).astype(float)
    r, g, b = a[:,:,0], a[:,:,1], a[:,:,2]
    mx = np.maximum(np.maximum(r,g),b)
    mn = np.minimum(np.minimum(r,g),b)
    return np.where(mx > 0, (mx-mn)/mx, 0)

drop = np.clip(sat(orig) - sat(edit), 0, 1)   # large value = background
raw  = np.clip(drop / 0.08, 0, 1)
```

**Fallback — edited photo only:**

```python
# Low-saturation pixels = background (breaks down for white or neutral clothing)
bg_raw = np.clip(1.0 - (sat(edit) - 0.10) / 0.18, 0, 1)
```

**Always erode inward then feather — this is what keeps stitches off people:**

```python
m = Image.fromarray((raw*255).astype(np.uint8), 'L')
m = m.filter(ImageFilter.GaussianBlur(4))
m = m.point(lambda p: 255 if p > 140 else 0)   # threshold
for _ in range(3):
    m = m.filter(ImageFilter.MinFilter(7))       # erode: pulls edge away from subjects
m = m.filter(ImageFilter.GaussianBlur(22))      # soft feather at boundary
mask = np.array(m).astype(float) / 255.0        # 1=background, 0=people
```

### Fast overlay approach

Draw ALL pattern elements freely onto a transparent RGBA overlay, then apply the mask to the alpha channel in one numpy operation. This is far faster than checking the mask on every individual stitch point:

```python
ov_arr = np.array(overlay)
ov_arr[:,:,3] = (ov_arr[:,:,3].astype(float) * mask).astype(np.uint8)
result = Image.alpha_composite(photo.convert('RGBA'), Image.fromarray(ov_arr))
```

### Exclusion zones (prevent motif overlap)

For each accent motif, define a circular no-go zone. When drawing waves, skip any stitch whose midpoint falls inside:

```python
def in_any_zone(x, y, zones):
    # zones = list of (cx, cy, radius)
    return any((x-cx)**2 + (y-cy)**2 < r**2 for cx,cy,r in zones)
```

Make each zone radius = motif_outer_radius + 15–20px padding.

### Wave pattern (core building block)

```python
# Scale these from 1800x1200 base by multiplying by (W/1800)
ROW_GAP = 85   # px between rows
AMP     = 18   # wave amplitude
WLEN    = 210  # wavelength
STITCH  = 38   # visible stitch length
GAP     = 13   # gap length (under-thread)

for row_i, by in enumerate(range(0, H + ROW_GAP, ROW_GAP)):
    phase = (row_i % 2) * (WLEN / 2) + row_i * 9
    x = 0; on = True; seg = STITCH
    while x < W:
        xe = min(x + seg, W)
        if on:
            mid_x = (x + xe) / 2
            mid_y = by + AMP * math.sin(2*math.pi*(mid_x+phase)/WLEN)
            if not in_any_zone(mid_x, mid_y, exclusion_zones):
                # draw stitch line segments from x to xe along the wave curve
                steps = max(2, int(seg // 5))
                pts = [(x+(xe-x)*i/steps,
                        by+AMP*math.sin(2*math.pi*((x+(xe-x)*i/steps)+phase)/WLEN))
                       for i in range(steps+1)]
                for i in range(len(pts)-1):
                    draw.line([pts[i], pts[i+1]], fill=color, width=3)
        x = xe; seg = GAP if on else STITCH; on = not on
```

### Ripple pattern

```python
for k in range(n_rings):
    r = 22 + k * spacing   # spacing ~25–30px between rings
    for start in range(0, 360, 16):   # 13-degree stitch, 3-degree gap
        draw.arc([cx-r, cy-r, cx+r, cy+r], start, start+12, fill=color, width=2)
```

### Simple floral

```python
# Small center ring
for s in range(0, 360, 20):
    draw.arc([cx-CR, cy-CR, cx+CR, cy+CR], s, s+14, fill=color, width=2)

# 6 petals: each a running-stitch ellipse rotated outward from center
for p in range(6):
    angle = math.radians(p * 60)
    pcx = cx + PETAL_OFF * math.cos(angle)
    pcy = cy + PETAL_OFF * math.sin(angle)
    pts = []
    for i in range(65):
        t = 2*math.pi*i/64
        lx = PETAL_LEN*math.cos(t); ly = PETAL_WID*math.sin(t)
        rx = lx*math.cos(angle)-ly*math.sin(angle)
        ry = lx*math.sin(angle)+ly*math.cos(angle)
        pts.append((pcx+rx, pcy+ry))
    for i in range(0, len(pts)-1, 2):   # every other segment = running stitch
        draw.line([pts[i], pts[(i+1)%len(pts)]], fill=color, width=2)
```

### Generating the dot pierce guide

Collect pierce point coordinates explicitly (start + end of every stitch), filter by mask, then draw small circles:

```python
pierce_pts = []
# Example for waves — collect both endpoints of each stitch
for frac in [0.0, 1.0]:
    xi = x + (xe-x)*frac
    yi = by + AMP*math.sin(2*math.pi*(xi+phase)/WLEN)
    xi_i = min(max(int(xi),0),W-1)
    yi_i = min(max(int(yi),0),H-1)
    if not in_any_zone(xi,yi,zones) and mask[yi_i,xi_i] > 0.45:
        pierce_pts.append((xi, yi))

DOT_R = 3   # px — small but clearly visible at 300 DPI
for x, y in pierce_pts:
    xi, yi = int(round(x)), int(round(y))
    draw.ellipse([xi-DOT_R, yi-DOT_R, xi+DOT_R, yi+DOT_R],
                 fill=slightly_darker_thread_color)
```

Save both files with `dpi=(300,300)` so photo labs print at the correct physical size.

---

## Step 5 — Iteration Checklist

Show a preview after each round and check:

| Issue | Fix |
|-------|-----|
| Stitches bleeding onto people | Lower mask threshold, increase erosion passes, or add a geometric ellipse exclusion as backup |
| Pattern too dense or complex | Increase ROW_GAP or remove accent motifs |
| Motifs overlapping each other | Enlarge exclusion zone radii |
| Stitches appearing on heads | Widen erosion or add explicit padding in the head region |
| Result looks flat | Decrease ROW_GAP, increase AMP, or add one accent motif |

---

## Thread Color Guidance

When discussing thread color with the user:

- **Indigo/navy** `(55, 75, 170)` — most traditional sashiko; timeless on any background
- **Gold/amber** `(190, 145, 18)` — warm; beautiful with autumn or Indian textile themes
- **Crimson** `(185, 32, 40)` — bold; strong reference to South Asian textile tradition
- **Cream/off-white** `(245, 240, 215)` — classic; airy and readable on dark or B&W backgrounds

The user can mix colors between wave rows for a gradient effect — mention this option. For the dot guide, use a slightly darker shade of the thread color so dots stay visible while stitching.

---

## Practical Notes to Share with the User

- Print at **exactly** the specified size — ask the lab for "no scaling / actual size / print at 100%"
- **Matte or semi-matte** finish is easier to pierce cleanly than glossy
- **Sharp embroidery needle** size 7–8 works well through photo paper
- Suggested **stitching order**: accent motifs first (ripples, florals) to anchor the thread, then fill in the waves
- Keep the **stitched preview** handy while working as a reference for how the finished piece should look


---

## Photo Reading — Deriving Patterns from the Image

Before proposing any pattern, **look at the photo carefully** and note what is
actually in the background. The sashiko design should feel like it was made for
*this specific image*, not chosen from a generic menu.

### What to observe

**Background texture and content:**

| If the background contains… | Consider… |
|-----------------------------|-----------|
| Water, lake, river, rain | Ripples (concentric arcs), wave rows |
| Fallen leaves, autumn foliage | Maple leaf scatter, wave rows at leaf scale |
| Trees, branches, tall grass | Flowing grass blades, vertical curved lines |
| Stone steps, brick, architecture | Geometric grid, diamond / hishi |
| Open sky, clouds | Wide slow waves, seigaiha (overlapping arcs) |
| Garden, flowers | Simple floral accent, wave background |
| Plain wall / neutral interior | Any pattern — let clothing colors guide thread |
| Mixed / busy background | Waves only (dominant); avoid adding too many accents |

**Dominant lines in the photo:**

- Horizontal elements (horizon, steps, benches) → horizontal waves complement naturally
- Diagonal or converging lines (paths, hallways) → diamond / hishi echoes the angle
- Circular or curved elements (arches, water ripples in the bg) → ripple accents feel inevitable

**Season and mood:**

- Autumn / warm tones → maple leaf accents; warm wave rows; gold thread
- Spring / fresh greens → grass blade motifs; ripples; teal or indigo thread
- Indoor / festive → simple grid or geometric; bold thread color
- Timeless / portrait-focused → waves only; understated thread (indigo or cream)

**Clothing and colors of the subjects:**

The thread color should complement OR contrast intentionally with what the
subjects are wearing — not clash accidentally. Note the dominant clothing color
before suggesting thread colors.

### How to use this analysis

After observing the photo, write a 2–3 sentence rationale before showing
any preview, e.g.:

> "The background has scattered autumn leaves and stone steps with a strong
> horizontal rhythm. I'd suggest **wave rows** as the dominant pattern (echoes
> the horizontal lines of the steps) with a small **maple leaf scatter** in
> the lower corners where the actual leaves pool — this creates a thematic
> connection between the photograph and the stitching. The woman's teal saree
> suggests **gold or indigo thread** would complement without competing."

This rationale helps the user understand *why* you're suggesting what you're
suggesting, and gives them something concrete to agree or push back on.

### Every design should be different

The goal is that two different photos produce two genuinely different design
recommendations. A portrait in a garden should not look like a portrait on
stone steps. Read first, design second.
