# Moe Magic Material Format

Materials are reusable UTF-8 JSON assets under `assets/materials/` with the complete
case-insensitive suffix `.material.json`. The writer emits **format 5**; strict formats
1–4 remain readable. The 262,144-byte limit, canonical project confinement and
case-collision checks still apply. Reject duplicate, missing, extra, malformed,
non-finite, out-of-range or unknown fields/versions before publishing a replacement.

## Authoring a surface

In **Materials**, start a new draft and try a roughness of 0.3 on the sphere, then
switch to the plane to judge scale. For relief, choose a normal map, not a grayscale
height image. Flip green if the bumps look like dents. Add a packed ORM image and
check each channel; start with roughness and metallic factors at 1 to see its full
range. White in a mask keeps the corresponding factor. Compare studio and scene
lighting, then assign the saved asset to a mesh. Check the final Game view: a
preview is not a screenshot through your Camera, post-processing or local lights.

A saved Material is shared. Use **Save As** and assign a different path to change
just one object. New/Open/Save/Save As/Reload and Save/Discard/Cancel switching
are explicit; Play is read-only. Resolve a dirty draft before Play, Build Game or
exit. Assignment is an undoable Scene edit. Saving an asset changes its bytes
independently of Scene history. Explicit reload or save prepares all textures and
an immutable replacement before updating open stopped-Scene references. Terrain
requires opaque Materials.

### Inspect and reuse a draft

- **Live preview → Shape**: orbit the Sphere to follow a highlight. Use Plane
  for repeats, or Selected mesh for the model at rest without its renderer
  tint. **Framing** adjusts elevation and zoom; **Fit** restores the default
  camera. The underside of a one-sided plane may disappear.
- **Light**: Neutral is a gray studio. Golden hour casts a grazing key across
  relief. Backlight helps judge leaf transmission. Scene sun and sky uses the
  open Scene's directional light and sky, not local lights or the Camera's
  weather, bloom, shadows or grade. The swatch is a 256×256 view, not a
  replacement for Game. **Animate** or scrub the preview time for water or
  wind, without running scripts or advancing the project.
- **Channel** shows the source proportions, dimensions, RGB/RGBA layout and
  sampling interpretation. **Inspect** on a populated map selects it here.
  Test Occlusion R, Roughness G and Metallic B individually. Base alpha shows
  cutout coverage; RGB files have full coverage. Single-channel byte ranges
  summarize the reduced preview samples, not the whole image. No color
  conversion, authored scale or strength is applied to these raw pixels.
- **Copy settings** and **Paste / reset** operate on draft values. Take
  all settings, just the finish controls (including UVs), or only the map
  paths. The material name and destination stay put. They do not copy
  image files. To undo an unwanted draft change use Reload and discard the
  draft, not Scene Undo. **Save As** first if you need a second variant.

### Create a water surface

1. Select **Starter → Shallow water (90% opacity)**. This starter sets
   AlphaBlend and opacity 0.90 as well as the Water finish. Picking Water
   directly in **Finish** preserves the current mode and opacity instead.
2. Choose a **Water** recipe: Still lake, Whitewater, Open sea or Night harbor.
   These set shallow and deep tints, roughness, pattern frequency, wave
   rate and foam while preserving texture paths, opacity and orientation.
   In Live preview choose Plane, Animate, then lower Elevation to inspect
   glints. The preview has no surrounding shoreline.
3. **Finish controls → Direction (deg)** is the existing UV rotation. The
   wave heading turns from world +X towards +Z as positive angles increase;
   90° points along +Z. It also rotates texture UVs. Negative wave rate
   reverses motion. Reset UVs and direction together under Paste / reset.
4. Use **Base Color** for shallow water and **Deep water** for deeper tint.
   Place a sloping bank through the surface in Game. AlphaBlend can sample
   an opaque color/depth copy for that view when available. Opaque keeps the
   cheaper sky-only response. Neither changes the collider or player motion.

### Make a worn surface from a blank draft

1. Select a **Starter** such as Painted metal or Worn road. This changes shading
   and finish controls, keeping the maps, base tint, UVs and surface mode
   for these two starters.
2. Under **Bake seamless texture** choose Riveted steel or Worn track. Set
   **Seed** to 17, choose Detail and click **Bake and assign**. Repeat with
   Normal and Packed ORM, keeping the seed and recipe unchanged. Inspect the
   raw channels under **Live preview**. For a steel plate, increase metallic
   to 1 and move Orbit to see the bolt highlights.
3. Each click creates one 256×256 RGB PNG, or reuses an exact byte match.
   The generated filename is the regeneration record. For example,
   `assets/textures/moe-v1-plate-17-normal.png` means algorithm 1, Riveted
   steel, seed 17, positive-Y tangent normal. The other style identifiers
   are `strata` (Layered stone) and `aggregate` (Worn track). The output
   suffix is `detail`, `normal` or `orm`. No engine-side generation at Play.
4. The draft assignment replaces one slot only. The PNG is an independent
   asset: discarding the draft doesn't remove it. An occupied filename with
   different bytes blocks the bake. Keep the existing art and choose another
   seed. Re-encoding in a different OS codec may also change PNG bytes.
   Reassign a saved image via the project texture shelf or picker in
   **Textures and relief**, then save the Material.

For a cheaper surface use Standard with fewer maps. The slot count is not a
GPU timing. Stone and Asphalt add world-space procedural shading. On Terrain
they also blend relief by grade, world height and palette weights. A Detail
map then takes three axis projections instead of one; see [Terrain](TERRAIN_FORMAT.md).

## Current record

The shape is fixed, including inactive model fields and empty map slots. This
example shows every required field in writer order. The writer uses two-space
indentation and one trailing newline; numeric decimal text may vary with precision.

```json
{
  "format": "MoeMagicMaterial",
  "version": 5,
  "name": "Example",
  "shadingModel": "MetallicRoughness",
  "baseColor": [1, 1, 1],
  "baseColorTexturePath": "",
  "specularColor": [1, 1, 1],
  "specularStrength": 0.5,
  "shininess": 32,
  "metallicFactor": 0,
  "roughnessFactor": 0.5,
  "emissiveColor": [0, 0, 0],
  "emissiveIntensity": 0,
  "surfaceMode": "Opaque",
  "opacity": 1,
  "normalTexturePath": "",
  "ormTexturePath": "",
  "emissiveTexturePath": "",
  "detailTexturePath": "",
  "finish": "Standard",
  "uvScale": [1, 1],
  "uvOffset": [0, 0],
  "invertNormalY": false,
  "primitiveUV": true,
  "twoSided": false,
  "deepColor": [0.02, 0.12, 0.25],
  "focusGroup": 0,
  "uvRotation": 0,
  "normalStrength": 1,
  "occlusionStrength": 1,
  "detailStrength": 0.5,
  "alphaCutoff": 0,
  "clearCoat": 0,
  "thinTransmission": 0,
  "windStrength": 0,
  "rim": 0,
  "foam": 0,
  "patternScale": 1,
  "waveSpeed": 1
}
```

- `name`: 1–128 UTF-8 bytes, no controls. Exact enums are case-sensitive.
- `shadingModel`: `LegacyBlinnPhong` (specular strength 0–1, shininess 1–256)
  or `MetallicRoughness` (metallic and roughness factors 0–1). Both groups
  persist. PBR uses GGX, Smith masking, Schlick Fresnel, dielectric F0 0.04
  and an internal roughness floor of 0.045.
- All four colors are display-authored sRGB triples in [0,1]. Emissive intensity
  0–16 multiplies linear emissive color and the optional glow image once. It
  adds radiance, not a light source. Use a non-black color and nonzero intensity.
- `surfaceMode`: `Opaque` (depth write, opacity retained but ignored) or
  `AlphaBlend` (straight alpha from `opacity` 0–1, depth tested, no depth write
  or directional shadow casting). Blending is section-sorted, not per triangle.
  `alphaCutoff` 0–1 discards base-image alpha below the threshold in geometry
  and caster passes; 0 disables it. Base alpha is not blended opacity.
- `finish`: `Standard`, `Unlit`, `Toon`, `Foliage`, `Water`, `Glass`, `Paint`,
  `Stone` or `Asphalt`. Finish does not silently change surface mode. For
  transparent glass explicitly choose AlphaBlend. Water uses animated surface
  normals, deep tint, crest foam and reflected sky; not a fluid simulation.
- `twoSided` turns back faces toward the light calculation as appropriate.
  `clearCoat`, `thinTransmission`, `windStrength`, `rim` and `foam` each
  range 0–1. Try two-sided foliage with thin backlight and a camera breeze.
  Wind is visual only. `patternScale` 0.01–256 controls pattern frequency
  in world space or detail repeats relative to UV. `waveSpeed` −8 to 8
  controls water animation rate; negative reverses it. `focusGroup` is an
  integer, 0 off or 1–7 to match a Camera group.
- `uvScale` has two values each 0.001–1024, `uvOffset` two each −1024 to
  1024, `uvRotation` −360 to 360 degrees. `primitiveUV` enables generated
  mapping on procedural faces. It doesn't generate UVs for imported models.

## Image contract

Each path is empty or points to an existing PNG/JPG/JPEG canonically under
`assets/textures/` (RGB/RGBA, at most 4 MiB and 4096 pixels per side). Use
normalized project-relative paths. Material textures repeat and use mipmaps.

| Field | Interpretation |
| --- | --- |
| `baseColorTexturePath` | sRGB color multiplied by base, vertex color and renderer tint; alpha is linear coverage. |
| `normalTexturePath` | Linear tangent-space XYZ, positive Y unless `invertNormalY`. `normalStrength` 0–4; 0 uses the mesh normal. Relief depends on a usable UV basis, never displaces geometry. |
| `ormTexturePath` | Linear red = occlusion, green = roughness multiplier, blue = metallic multiplier. `occlusionStrength` 0–1 shades indirect light, not emission or direct light. |
| `emissiveTexturePath` | sRGB color mask for emission. |
| `detailTexturePath` | sRGB secondary pattern. `detailStrength` 0–2; 0 bypasses it. Mid-gray in linear space is neutral. |

The shared runtime decodes sRGB once. The same file used for color and for data
has distinct cache entries. Both publishers collect every referenced map from
reachable Materials and check the staged closure. Use the project index, not
the preview or the mere presence of a file on disk, to diagnose missing paths.

## Migration and scope

Format 1 requires exactly `format`, `version`, `name`, `diffuseColor`,
`specularColor`, `specularStrength`, `shininess` and `diffuseTexturePath`.
Read diffuse as base color/image, keep Legacy, default metallic/roughness to
0/0.5. Format 2 introduced both shading groups. Format 3 added emission
(previously black/0); format 4 added mode/opacity (previously Opaque/1).
Older documents default to the neutral controls above, except `primitiveUV`
is false for an existing base image. That preserves the former constant-UV
sample on non-spherical primitives for an otherwise unmodified, base-only
surface. Enable primitive UVs or use the new surface controls/maps to opt in.
Opening an old file never rewrites it. Save and Save As explicitly write 5.

MeshRenderer stores a path, not the Material body. Empty preserves each
source section. An override covers **all** static or skinned sections. glTF
import still handles its supported subset, including already-linear base
factors and scalar metallic/roughness; Material 5 does not expand the glTF
importer or mutate importer-owned materials. Procedural and OBJ/MTL defaults
remain Legacy. Tint, lights and the Camera's look still apply. Material changes
do not alter collision, picking, animation or navigation. There is no custom
shader language, graph, per-section override or automatic file watch.
