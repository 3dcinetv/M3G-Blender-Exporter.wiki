# Custom Overridable Properties

The M3G Exporter reads the following **custom properties** from your Blender objects at export time. Add them in `Object Properties → Custom Properties → New`. Anything not listed here is exported into the node's `userData` for your own game logic (with integer keys printed as Java constants in the export console).

Color values accept hex strings like `"FFE49E"` (legacy `"r,g,b"` also works).

---

## Sprite3D — add to the object you want exported as a sprite

| Custom Property | Type | Default | Description |
|---|---|---|---|
| `m3g_sprite3d` | int | — | **Required flag.** Set to `1` to export this object as a Sprite3D |
| `m3g_sprite_scaled` | int | `1` | `1` = world-scale, `0` = pixel-size (screen-fixed HUD element) |
| `m3g_crop_x` | int | `0` | Crop rectangle X offset (pixels) |
| `m3g_crop_y` | int | `0` | Crop rectangle Y offset (pixels) |
| `m3g_crop_w` | int | `0` | Crop rectangle width. `0` = full image width |
| `m3g_crop_h` | int | `0` | Crop rectangle height. `0` = full height. Negative = Y-flip |

## Node flags — add to any exportable object

| Custom Property | Type | Default | Description |
|---|---|---|---|
| `m3g_enable_rendering` | int | `1` | `Node.enableRendering` — `0` starts the node invisible (show it later from Java with `setRenderingEnable(true)`) |
| `m3g_enable_picking` | int | `1` | `Node.enablePicking` — `0` disables hit-test / picking (camera passes through) |
| `m3g_alpha_factor` | float | `1.0` | Node-level alpha transparency, `0.0`–`1.0` |

## Appearance / blending — add to the object

| Custom Property | Type | Default | Description |
|---|---|---|---|
| `m3g_blending` | int | auto from material | CompositingMode override: `ALPHA`=64, `ALPHA_ADD`=65, `MODULATE`=66, `MODULATE_X2`=67, `REPLACE`=68 |
| `m3g_layer` | int | `0` | Appearance render layer. Auto-promoted to `1` for ALPHA-blended materials |

## Fog — add to an object named exactly `foglight`

| Custom Property | Type | Default | Description |
|---|---|---|---|
| `m3g_fog_color` | hex string | — | Fog color, e.g. `"9CC7C2"` |
| `m3g_fog_mode` | string | `exponential` | `"linear"` or `"exponential"` |
| `m3g_fog_near` | float | — | Near distance (linear mode) |
| `m3g_fog_far` | float | — | Far distance (linear mode) |
| `m3g_fog_density` | float | — | Density (exponential mode), e.g. `0.2` |
| `m3g_fog_match_bg` | int | `1` | `1` = sync the Background color to the fog color, `0` = keep them independent |

## Ambient light — add to an object named exactly `ambientLight`

| Custom Property | Type | Default | Description |
|---|---|---|---|
| `m3g_ambient_color` | hex string | world color | Ambient light color, e.g. `"EF96FF"` |
| `m3g_ambient_intensity` | float | `1.0` | Ambient light intensity |
| `m3g_ambient_factor` | float | `0.2` | Material ambient contribution: `Material.AMBIENT = diffuse × factor` (`0.0`–`1.0`) |

---

## Naming conventions (not properties, but overridable IDs)

| Where | Rule | Example | Java usage |
|---|---|---|---|
| Object name | FIRST `#` + digits = Node userID | `jCamera#100` | `world.find(100)` |
| Action name | LAST `#` + digits = AnimationController userID | `walk#A200E55#01` → ID 1 | switch animations: `controller.setWeight(1f)` / `0f` |

> **Note:** `m3g_*` properties are consumed by the exporter and never leak into `userData`. Bone scale keyframes are not supported (translation + rotation only). There is no bloom in JSR-184 — Emission exports as `Color × Strength`, clamped per channel.
