# SwatchPal — Color Palette & Lookdev Studio for Blender

![SwatchPal Banner](artworks/swatchpal-banner.png)

> **Get SwatchPal v1.1.0 on Gumroad ($5):** [**Download SwatchPal →**](https://pkrisppy.gumroad.com/l/jotkxh)
>
> *Blender `4.2 LTS – 5.3+` Extension · Zero External Dependencies · Built by **KP Labs***

**SwatchPal** turns curated color palettes into instant, editable Blender materials, shader nodes, studio lighting rigs, Grease Pencil palettes, and live scene themes—all from a clean, compact N-panel and **`Alt + Shift + S`** Quick Pie Menu.

---

## Screenshots

| | |
| :---: | :---: |
| ![SwatchPal Screenshot 1](artworks/swatchpal_screenshot_01.png) | ![SwatchPal Screenshot 2](artworks/swatchpal_screenshot_02.png) |

---

## Key Features

### Palette Browser & Library
- **Multi-Provider Browser + Offline Cache:** Switch between **Color Hunt** (curated design palettes), **Lospec** (stylized 4-color pixel/game/NPR ramps), and **Sanzo Wada** (108 classic *Dictionary of Colour Combinations* palettes, 100% offline) with automatic local JSON caching.
- **52 Bundled Starter Palettes + 108 Sanzo Wada Classics:** Works completely offline on first launch.
- **Favorites, Custom & Recent:** Star palettes, save custom palettes, and revisit recent history.
- **Active Swatch Controls:** Edit any swatch, copy individual or all 4 `#RRGGBB` hex codes, **Lock** individual colors while browsing, **Swap** slot order, tweak global **Hue / Saturation / Value**, and inspect luminance/accessibility with **Value (Grayscale) & Colorblind Preview** (*Deuteranopia, Protanopia, Tritanopia*).

### Palette Creation & Import / Export
- **Image-to-Palette Extractor:** Extract a 4-color palette from any loaded Blender Image, Reference Empty, or Render Result using fast k-means clustering.
- **Scene-to-Palette Capture:** Sample dominant colors from your selected objects and save them as a reusable palette.
- **Offline Color Harmony Generator:** Generate *Complementary, Analogous, Triadic, Split-Complementary, Tetradic,* and *Monochromatic* palettes from any base color (or sample the active object).
- **Industry-Standard I/O:** Paste a **Coolors URL** or hex list, and import/export **`.ase`** (Adobe Swatch Exchange), **`.gpl`** (GIMP / Krita), and **`.hex`** files.

### Materials, Live Re-Theming & Shader Nodes
- **5 Per-Finish Material Presets:** Create and assign *Matte Clay, Toy Plastic, Metallic, Emissive Neon,* or *Stylized Toon* materials—each finish keeps its own datablocks so changing one object never alters another.
- **Live Scene Re-Themer:** Toggle **Live** ON (opt-in) or click **Re-Theme Now** to recolor every tagged material, ColorRamp, and Master Node Group across your scene in real time while preserving each material's finish. Use **Map Existing** to bring pre-existing scene materials into SwatchPal in 1 click.
- **Balanced 60-30-10 Randomizer:** Distribute palette colors across selected objects using balanced 60-30-10 design proportions (or uniform) with a deterministic **Seed**—no clumping on small scenes.
- **Single-Material Randomizer:** Assign one shared `Object Info → Random → ColorRamp` material across hundreds of objects.
- **Edit Mode Faces & Islands:** Apply swatches directly to selected faces or connected mesh islands.
- **Smart ColorRamp & Master Node Group:** Build a `Constant` (per-object random) or `Linear` (`Texture Coordinate → Mapping → Gradient → ColorRamp`) shader, or insert the reusable **`SwatchPal_Active`** Master Node Group across Shader, Geometry Nodes, and Compositor trees.

### Scene, Paint & Quick Workflow
- **Native Blender Palette Sync:** Push the active palette straight to `bpy.data.palettes` and active Sculpt / Texture / Vertex Paint brushes.
- **Grease Pencil Materials:** Create/assign 4 palette stroke & fill materials (Blender 4.3+/5.x Grease Pencil v3 & legacy compatible).
- **Gel-Tinted Mood Lighting & World Rig:** 1-click 3-point studio Area light rig (*Key, Fill, Rim*) + subtle World tint with smart light-gel normalization (keeps palette hues while avoiding muddy dark lights).
- **Quick Pie Menu (`Alt + Shift + S`):** Apply swatches, randomize, re-theme, or cycle palettes without leaving the 3D Viewport.

---

## Installation (Blender 4.2 LTS – 5.3+)

1. Download `swatchpal-v1.0.0.zip` from [**Gumroad**](https://pkrisppy.gumroad.com/l/jotkxh).
2. Open Blender → **Edit → Preferences → Get Extensions**.
3. Click the top-right dropdown (`⌄`) → **Install from Disk...**
4. Select `swatchpal-v1.0.0.zip` and enable **SwatchPal**.
5. Press **`N`** in the 3D Viewport and open the **SwatchPal** tab (or press **`Alt + Shift + S`** for the Pie Menu).

---

## Permissions & Privacy

SwatchPal has zero external `pip` dependencies and zero telemetry:
- **`network`:** Used solely to fetch public color palettes from `colorhunt.co` when you click **Fetch from Color Hunt**. Strictly respects Blender's **Edit → Preferences → System → Allow Online Access** setting and works fully offline using local cache + 52 bundled palettes when disabled.
- **`files`:** Used solely to store your local palette cache, favorites, and custom palettes in Blender's extension user directory, and to read/write `.ase`, `.gpl`, and `.hex` files you explicitly select.

---

## Support & Feedback

- **Download / Updates:** [Gumroad — SwatchPal ($5)](https://pkrisppy.gumroad.com/l/jotkxh)
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/krisppy/SwatchPal/issues)

*Built by **KP Labs**.*
