# ❄️ Interactive Canvas Snowfall

A lightweight, zero-dependency, high-performance JavaScript snowfall engine built with HTML5 `<canvas>`. Snowflakes naturally accumulate into smooth snowbanks on top of specified target elements, can be cleared away with a customizable snowplow sleigh, or shoveled off manually using your mouse cursor.

🔗 **[Live Demo on GitHub Pages](https://eduarddanilov.github.io/snowfall/index.html)**

---

## ✨ Features

- **Natural Snow Accumulation:** Snowflakes detect collisions with target DOM elements and form smooth, organic snowbanks along their top edges.
- **Interactive Cursor Shovel:** Move your mouse across any snowbank to sweep the snow away with cascading falling snow particles.
- **Automated Snowplow (Sleigh):** Periodically dispatches a snowplow across the snowiest target elements with configurable travel direction (`ltr`, `rtl`, or alternating `both`).
- **Organic Wind & Anti-Clustering:** Snowflakes sway realistically with randomized wind shifts and softly repel each other using 2D spatial hashing so they don't clump together.
- **High Performance on Any Hardware:**
  - Pre-rendered offscreen snowflake sprites.
  - Flat-array spatial grids (`SpatialGrid`) for fast collision and neighbor lookups.
  - Viewport-sized canvas bitmap with frustum culling (offscreen flakes and targets are skipped).
  - Pre-allocated particle object pools (zero garbage collection spikes during runtime).
  - Automatic pause when the browser tab is hidden (`visibilitychange`).
- **Zero Dependencies & No Build Step Required:** Works via CDN or a standard `<script>` tag (even when opened directly via `file://`).

---

## 📦 Installation

Choose whichever method fits your project best:

### Option 1: Via CDN (jsDelivr)

Include the script directly from [jsDelivr](https://cdn.jsdelivr.net/gh/EduardDanilov/snowfall@1.0.2/snowfall.js) without downloading any files:

```html
<script src="https://cdn.jsdelivr.net/gh/EduardDanilov/snowfall@1.0.2/snowfall.js"></script>
```

*(Tip: You can also use `snowfall.min.js` for an automatically minified version.)*

### Option 2: Direct Download (Self-Hosted)

1. Download the script directly from the release page:  
   👉 **[Download `snowfall.js` (v1.0.2)](https://github.com/EduardDanilov/snowfall/releases/download/v1.0.2/snowfall.js)**
2. Place `snowfall.js` in your project directory and include it via a standard `<script>` tag:

```html
<script src="./snowfall.js"></script>
```

---

## 🚀 Usage

### 1. Snowfall with Snow Accumulation on Elements

Add any class (for example, `.snowfall-target`) to the elements where snow should pile up, pass them into `new Snowfall(targets)`, and start the animation:

```html
<body>
  <div class="container">
    <div class="snow-container snowfall-target"></div>
  </div>
  <script src="./snowfall.js"></script>
  <script>
    const targets = document.querySelectorAll(".snowfall-target");
    const snowfall = new Snowfall(targets);
  </script>
</body>
```

### 2. Background-Only Snowfall (No Targets)

If you call `new Snowfall()` with no arguments (or pass an empty array `[]`), snowflakes will simply fall across the entire page without accumulating on any elements:

```html
<script src="./snowfall.js"></script>
<script>
  const snowfall = new Snowfall();
</script>
```

---

## ⚙️ Configuration

All visual, physics, and performance settings are located in the `CONFIG` object at the top of `snowfall.js`:

### Snowflake Density & Speed

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `AREA_PER_FLAKE` | `4500` | Screen area (px²) per snowflake. Lower values create denser snow. |
| `MIN_FLAKES` | `40` | Minimum number of snowflakes on small screens. |
| `MAX_FLAKES` | `600` | Maximum number of snowflakes (performance cap). |
| `SPEED_BASE` | `0.05` | Minimum vertical falling speed (px/ms). |
| `SPEED_RANDOM` | `0.1` | Random additional vertical speed (px/ms). |
| `MIN_FLAKE_SIZE` | `6` | Minimum snowflake diameter (px). |
| `MAX_FLAKE_SIZE` | `16` | Maximum snowflake diameter (px). |

### Snowbanks & Accumulation

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `SNOWBANK_STEP_PX` | `4` | Horizontal resolution step of the snowbank heightmap (px). |
| `SNOWBANK_GAIN` | `1.4` | Base snowbank height gained per landed snowflake (px). |
| `SNOWBANK_MAX_HEIGHT` | `22` | Maximum snowbank height above a target element (px). |
| `SNOWBANK_SPREAD` | `3` | Smoothing radius in grid columns on each side of impact. |

### Snowplow (Sleigh)

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `PLOW_INTERVAL_MS` | `15000` | Delay between snowplow runs (ms). |
| `PLOW_SPEED` | `0.25` | Horizontal speed of the plow across a target element (px/ms). |
| `PLOW_WIDTH` | `75` | Width of the snowplow sprite (px). |
| `PLOW_HEIGHT` | `57` | Height of the snowplow sprite (px). |
| `PLOW_IMAGE_URL` | `"https://..."` | External image URL, Data URL, or relative path to a local project file (e.g. `"./assets/sleigh.png"`). |
| `PLOW_DIRECTION` | `"both"` | Travel direction: `"ltr"` (left-to-right), `"rtl"` (right-to-left), or `"both"` (alternating). |

> **Customizing the Snowplow Sprite:**  
> In `CONFIG.PLOW_IMAGE_URL`, you can specify either an **external URL** (such as a CDN link) or a **relative path to a local file** in your project (for example, `"./assets/sleigh.png"`). Adjust `PLOW_WIDTH` and `PLOW_HEIGHT` in `CONFIG` to match the dimensions of your custom image. If the image fails to load, the engine safely falls back to a clean blue rectangle.

### Cursor Shovel Interaction

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `SHOVEL_ENABLED` | `true` | Enables clearing snowbanks with the mouse cursor. |
| `SHOVEL_RADIUS` | `10` | Clearing radius around the cursor (px). |
| `SHOVEL_SPRAY_COUNT` | `115` | Number of falling snow particles spawned per shovel stroke. |
| `SHOVEL_MAX_PARTICLES` | `800` | Maximum active shoveled particles in the object pool. |

---

## 🛠️ Public API

### `new Snowfall(targets)`
Creates and starts a new snowfall overlay instance.
- **`targets`** *(Iterable\<HTMLElement\>, optional)* — A `NodeList`, `Array`, or any iterable of DOM elements on which snow should accumulate. Omit or pass an empty array `[]` for background-only snowfall.

### `snowfall.refresh()`
Manually recalculates canvas dimensions, target element coordinates, and flake counts. Automatically triggered on window resize and DOM mutations, but useful if you programmatically shift layout elements.

### `snowfall.destroy()`
Stops the animation loop, removes the `<canvas>` overlay from the DOM, disconnects `ResizeObserver` / `MutationObserver`, and cleans up all event listeners and memory references.

```javascript
// Clean up when no longer needed
snowfall.destroy();
```

---


## 📄 License

MIT © [EduardDanilov](https://github.com/EduardDanilov)
