# Decorate the Room — ELT game assets

Visual kit for a "decorate the room" lesson task (A1–A2 teens):
4 rooms, a teenage elf girl, 3 companions, 8 quiz animals, and ~90 decorations
with a sprite atlas.

Open `index.html` in any browser — it is a working prototype (no build step, no server needed).

---

## Structure

```
decorate-the-room/
├── index.html              working prototype (drag & drop, tabs, floor snap)
├── data.json               sprite atlas: every frame with x/y/w/h + game metadata
├── assets/
│   ├── rooms/
│   │   ├── room-2027.jpg       Trends 2027      (floor line 0.765)
│   │   ├── room-nostalgia.jpg  90s / USSR      (floor line 0.771)
│   │   ├── room-classic.jpg    Classic         (floor line 0.542)
│   │   └── room-elf.jpg        Elf girl's bedroom (floor line 0.527)
│   └── sheets/
│       ├── heroine.png          3 poses   — the teenage elf girl
│       ├── goat.png             3 poses   — key keeper
│       ├── cat.png              6 poses   — mascot, black cat
│       ├── animals.png          8         — quiz characters
│       ├── boxes.png            3         — locked box, open box, tray
│       ├── decor.png            8         — general decorations
│       ├── decor-small.png     12         — baubles, tinsel, sparkler…
│       ├── furniture.png       12         — sofa, lamp, rug, cat…
│       ├── trees.png            3         — bare fir trees (to decorate)
│       ├── decor-classic.png    8         — gold, velvet, brass, plaid
│       ├── decor-trends.png     8         — chrome, neon, holographic
│       ├── decor-nostalgia.png  8         — tinsel, flags, cotton snow
│       ├── sofas.png            4         — blue / green / cream / burgundy
│       └── year-2027.png        4         — baubles with digits 2 0 2 7
└── docs/contact-sheet.jpg  all decorations at a glance
```

All sheets are transparent PNGs. All rooms are 1600×900 JPGs.

---

## data.json

```jsonc
{
  "sheets": { "decor-classic": { "file": "assets/sheets/decor-classic.png", "w": 1600, "h": 900 } },
  "rooms":  { "classic": { "src": "assets/rooms/room-classic.jpg", "floor": 0.542, "label": "Classic" } },
  "items": [
    {
      "id": "classic-velvet-bow",   // unique
      "name": "Velvet bow",         // UI label (English)
      "cat": "decor",               // room | decor | lights | char  (tabs in the panel)
      "layer": "wall",              // floor | wall | small  (z-order + placement rule)
      "wPct": 7,                    // default width, % of the scene width
      "sheet": "decor-classic",     // which PNG
      "x": 545, "y": 88, "w": 320, "h": 307   // frame rect inside that PNG
    }
  ]
}
```

**Rendering a frame as CSS** (what the prototype does):

```js
const s = data.sheets[item.sheet];
el.style.backgroundImage = `url(${s.file})`;
el.style.backgroundSize  = (s.w / item.w * 100) + '% auto';
el.style.backgroundPosition =
  (item.x / (s.w - item.w) * 100) + '% ' + (item.y / (s.h - item.h) * 100) + '%';
```

---

## Placement rules

| layer  | behaviour |
|--------|-----------|
| `floor` | bottom edge snaps to the room's floor line, moves horizontally only |
| `wall`  | free along the wall, never below the floor line |
| `small` | always on top, follows the pointer freely |

Z-order: `wall` behind → `floor` → `small`, and inside a layer the lower the item,
the closer it is to the viewer.

---

## Naming

- `kebab-case`, no spaces, no Russian, no version suffixes.
- `cat` prefix in the id tells the style family:
  - `classic-*` → Classic room
  - `trend-*`   → Trends 2027
  - `nost-*`    → 90s room
  - `year-*`    → the 2027 baubles
  - `animal-*`, `goat-*`, `cat-*`, `heroine-*` → characters
- Sheet names match `data.json` keys.

---

## Room floor lines

`floor` in `rooms` is the fraction of the image height where the wall meets the floor.
It was measured on each background (not guessed), because the four rooms are framed
differently. If you re-generate a background, re-measure and update the number.

---

## Known TODOs

- quiz screens (animals / decorations) are not built yet
- no sound, no persistence (state resets on reload)
- depth scaling (objects grow slightly towards the viewer) is not implemented
