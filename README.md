# Waterfall shader — layered breakdown

A single‑file WebGL reproduction of the cartoon waterfall demoed by
[@ushadersbible](https://x.com/ushadersbible/status/2063113355221487773).
The whole thing is one fragment shader that builds up the picture in
**10 independent layers**, mixed onto a base color one after another with
`mix()` (the GLSL name for `lerp`):

```glsl
col = baseColor;
col = mix(col, layerColor, layerMask);   // repeat for each layer
```

Every layer follows the same recipe:

1. **Vertical streak noise** — 2D value noise stretched along Y, then
   *scrolled* downward by subtracting `u_time * speed`. This is what
   makes the water fall.
2. **`smoothstep` threshold** — turns the soft noise into a hard, cartoon
   shape (this is the "Smoothstep" half of the panels in the original tweet).
3. **Y‑axis mask** — restricts the layer to a vertical range (top, middle,
   bottom), so each layer occupies its role in the composition.
4. **`mix(col, color, mask)`** — composite onto the running color.

Open `index.html` for the live animation. Pass `?layer=N` to isolate one
layer over the base — that's how every screenshot below was captured.

## Final result

`?layer=0`

![final composite](docs/layers/00_final.png)

## The 10 layers

### 1 · Base color

`?layer=1` — a vertical gradient from light yellow‑green at the top to a
deeper green at the bottom. Everything else is drawn on top of this.

![base](docs/layers/01_base.png)

### 2 · Light shadow

`?layer=2` — broad, slow vertical streaks in a slightly darker green. They
fade in toward the top half and break into shapes via `smoothstep(0.52, 0.58, …)`.

![light shadow](docs/layers/02_light_shadow.png)

### 3 · Mid shadow

`?layer=3` — narrower and darker columns, masked toward the middle‑bottom.
Together with layer 2 they give the water its volumetric "shadow stripes".

![mid shadow](docs/layers/03_mid_shadow.png)

### 4 · Dark shadow

`?layer=4` — tall, thin, very dark "teeth" living only in the bottom strip,
just above where the splash will sit. These read as rocks/depth poking
through the foam.

![dark shadow](docs/layers/04_dark_shadow.png)

### 5 · Foam speed

`?layer=5` — fast, thin white highlights (high `xFreq`, low `yStretch`,
high `speed`). They live in the top half and sell the *velocity* of the water.

![foam speed](docs/layers/05_foam_speed.png)

### 6 · Foam

`?layer=6` — slow, broad white strands (low `xFreq`, low `speed`) that span
the full height. These are the big, lazy "trails" of foam.

![foam](docs/layers/06_foam.png)

### 7 · Mid reflection

`?layer=7` — a wavy horizontal band at the water's "midline". Combines a
`sin(x) + noise(x)` line equation with a fine vertical‑streak noise, so the
band breaks into a row of crisp little droplets that wobbles over time.

![mid reflection](docs/layers/07_mid_reflection.png)

### 8 · Top reflection

`?layer=8` — a few tiny bright droplets along the very top edge, masked to
the upper ~10 %. Sells the "water entering" the frame.

![top reflection](docs/layers/08_top_reflection.png)

### 9 · Splash

`?layer=9` — the foam at the bottom. Just one `noise(x) + noise(x)`
line equation, then `smoothstep(edge, y)` to fill everything below it with
a near‑white color. The wavy edge is what gives the cartoon "splash" feel.

![splash](docs/layers/09_splash.png)

### 10 · Sparkles

`?layer=10` — small bright dots, animated by sampling a hash grid that
re‑randomises a few times per second. Restricted to the middle band so
they read as water droplets, not stars.

![sparkles](docs/layers/10_sparkles.png)

## How the stack reads as a whole

| # | Layer | Role | Mask region | Speed | `smoothstep` |
|---|---|---|---|---|---|
| 1 | Base | tinted background | full | – | – |
| 2 | Light shadow | wide depth columns | top 0–45 % | 0.85 | (0.52, 0.58) |
| 3 | Mid shadow | mid‑tone columns | 30–82 % | 0.70 | (0.55, 0.61) |
| 4 | Dark shadow | thin dark teeth | 65–84 % | 0.55 | (0.58, 0.62) |
| 5 | Foam speed | fast thin highlights | top 30–90 % | 1.80 | (0.66, 0.72) |
| 6 | Foam | slow broad strands | full | 0.30 | (0.60, 0.66) |
| 7 | Mid reflection | wavy water‑line | band at y≈0.40 | 1.00 | (0.58, 0.66) |
| 8 | Top reflection | rim droplets | top 0–10 % | 0.25 | (0.70, 0.76) |
| 9 | Splash | foam edge | bottom ~12 % | – | – |
| 10 | Sparkles | tiny dots | mid 28–78 % | – | – |

Each parameter is a single number in `index.html` — tweak them and
reload `?layer=N` to see what changes.

## Files

- `index.html` — the whole demo (vanilla WebGL, no deps).
- `docs/layers/*.png` — the screenshots above.
- `reference.png`, `frame_*.jpg` — frames captured from the original
  tweet's video while figuring out what each layer was doing.
