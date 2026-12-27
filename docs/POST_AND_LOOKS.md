# Camera looks and post effects

Select a Camera, open **Look and post** in the Inspector and switch the
viewport to Game while stopped. Start with **Pin A**. Change **Style** to
Golden, expand **Tonal ranges** and click the Shadow tint swatch. Try a
light blue, near white. Leave Midtone tint white so the main subject stays
natural. If sunset reflections disappear, lower Highlights a little or try
Neutral under **Tone mapping**. Hold A and B in turn. Keep the same camera,
time, resolution and exposure when judging color or sharpness.

## Compare without committing an edit

- **Pin A** stores the current settings locally in this Editor session.
  **Hold A** and **Hold B** render the pinned and current settings on the
  current frame. This is not a frozen screenshot, a second grade applied to
  a preview texture, or a permanent switch. Releasing returns to the ordinary
  viewport. **Classic** auditions the compatibility profile.
- **Solo** inside a block temporarily isolates it from the other post
  effects, retaining the scene lighting, geometry style, atmosphere, current
  display curve, individual value bypasses and reduced-effects policy.
  **Without** temporarily removes just that block from the complete image.
  For example, compare a neon sign against its surroundings with and without
  bloom; Solo still shows the underlying scene, not the blur buffer.
- **Solo grade** instead shows manual exposure, white balance, ranges, color
  and mapping on Classic, without preset offsets or glow. A tone map set to
  Inherit then means Reinhard.
- Auditions use the selected Camera's settings from the Scene view or a
  Camera actually rendering in stopped Game. They never reassign a primary
  Camera, move a Camera, change Play, write files or enter the Undo stack.
  A spare Camera is not an additional Game view.

## Save just the changes you want

The block checkbox bypasses the effect, including inherited contributions.
Turning it back on restores its settings. The **...** button next to a
value offers **Bypass**, **Reset value** and **Paste this value**. **Off**
reopens the same menu. A bypassed value remains editable; the tooltip shows
its base result. **Edit** inside a block offers **Paste effect** and
**Reset effect**. Reset restores neutral authored settings and removes
the relevant bypasses; a base style may still contribute. Bypassing tone
mapping means Reinhard, never sending unbounded HDR directly to the screen.
Uncheck **Apply look** for Classic without losing the whole profile.

**Copy** takes one full typed snapshot. **Paste** applies all of it, or use
the menus above to take only one matching block or field and its bypass
state. This also works between Cameras. The ordinary Inspector owns each
edit: Undo/Redo changes Scene values and Save persists them in the Scene.
One slider drag is one edit. Preview holds and copying alone are not edits.

For an independent reusable asset, choose **Project looks**, enter a new
name (1–48 letters, digits, dash or underscore) and **Save new copy**.
Select a name to load it into the clipboard, then paste all or part.
Duplicate by saving with a new name. Existing files are not overwritten.
The snapshot is a versioned profile in
`ProjectSettings/Looks/look-<name>.look.json`, not a live dependency;
Scene Undo does not delete this file. Save the Scene after applying the
look. Windows and Web export the Camera values, not the Editor library.

## What contributes to the result

The global fallback is Classic. A project starter can set initial Camera
values. Neither subsequently changing the starter nor editing a project
snapshot changes a saved Camera. Camera settings are by value. Style adds
its base response to the manual values once; an explicit tone map replaces
the style's choice. Daylight favors neutral light, Golden warm sunlight,
Fantasy rich saturation, Industrial cool contrast, Harbor night glow and
Noir selective monochrome. With **Tone map > Inherit**, Classic uses
Reinhard, Fantasy and Industrial use Filmic, and the other styles use
Neutral. **Reset all** returns to Classic, clearing the Camera's adjustments,
weather, zones and bypasses, not the player's graphics options.

In Noir, **Keep in color** 0 desaturates participating surfaces; 1–7 keeps
the matching group in color. Assign that number to the Material or lit
Plane2D surface you want to stand out. This happens before transparency
compositing, not by finding a hue in the final image. Unlit dry sprites
and Canvas are not selected by this mask. A subsequent grade still affects
world color: Saturation 0 also removes the accent, and a warm tint can color
the remaining gray.

Under **Sky, weather and local zones**, enable **Solar atmosphere** to use
the Camera's clock, weather and boxes. Under **Timed change**, **Match
start** copies the initial hour, cloud, rain and snow values to the targets.
Set a positive **Crossfade** and change a target. Time follows the Scene
visual clock, not the number of submitted frames. The hour takes the short
path across midnight; clock speed takes over after the blend. Zero duration
skips the authored blend.

Atmosphere zones sample the eye position. Each box has full weight inside
and a smooth falloff to zero over Edge distance outside. A blends first;
B blends over A toward its own target relative to the same base, not an
extra accumulated exposure. The Inspector's base values omit local zones.
Post bypasses apply after the style and zones, then Reduced effects turns
off glow, vignette, grain, wind and precipitation. It is not a general
suppression of every scripted flash or gameplay camera movement. A live
audition substitutes only the selected profile for that draw.

## Style, quality and motion

**Style is not hardware quality.** In **Window > Renderer Diagnostics**,
compare effective targets, not just the name of the requested preset.
Performance requests 1× (no MSAA), no directional shadow map and no bloom.
Balanced requests 2× and Quality 4×, both with 2048² directional shadows
and bloom. Shadows still require an eligible light and caster. Increasing a
Camera's Glow cannot enable a missing bloom pass.

In a game with a Graphics launcher, **Fine Tune** cycles individual player
overrides. **Auto** follows the preset. **Reset** there clears all eight
pending overrides; **Restore Quality** on the main page changes only the
pending preset. Use **Apply**, then check **Active**. Overrides survive
preset changes. Smaller shadow maps trade detail for cost; lower MSAA
reduces edge sampling, not texture resolution or Canvas size. The browser
can omit unsupported choices. See [preference storage and fallbacks](INPUT_PREFERENCES_FORMAT.md#graphics-preferences).

- **Weather: Simple** omits procedural clouds, stars, rain, snow and dust,
  not fog, sunlight or separate game-authored weather sprites. **Particles:
  Half** draws alternating particles, keeping the first mark of a burst;
  simulation and gameplay are unchanged.
- **Flashes: Dim** disables bloom even when explicitly requested and caps
  bright particle color. **Film grain: Off** removes camera grain.
  **Motion: Reduced** stops renderer-driven sway and water phase animation
  and hides procedural precipitation and dust. It does not switch off
  gameplay cameras, animation clips or all scripted motion.
- These player controls are applied after resolving each Camera. They do
  not edit **Reduced effects** on the Camera or the separate **Reduce FX**
  input tuning used for first-person kick, particles and participating
  scripts. No setting guarantees a flash-free game. Check every required
  cue without glow or movement before relying on either.

## Working color and cost

World color uses linear RGB with sRGB/Rec.709 primaries. Base and emissive
colors and data maps have different sampling rules; see
[Material format](MATERIAL_FORMAT.md). Lighting, transparency and
atmosphere precede the final resolve. The post stack has a fixed order:

1. Resolve world MSAA before post. If quality permits, extract bright
   linear pixels around luminance 1 with a soft knee, then blur at reduced
   size. This responds to **all** bright lighting, not just emissive maps.
2. Ink and sharpening share four axial neighbors, clamped to this view.
   Ink darkens color discontinuities; it is not a geometric outline.
   Sharpen scales RGB together using local luminance, bounded to the
   neighboring extrema and ±28% gain at maximum. Try 0.15 first. Flat
   areas and isolated extrema should not grow halos. Both off skip these
   extra taps. The blurred contribution is added at 0.08 × Glow before EV.
   Muting one Camera's glow does not free shared bloom resources.
3. Exposure uses powers of two. Warmth and Tint adjust RGB gain. One linear
   luminance drives the three smooth tonal masks. The stop offsets blend in
   EV, then RGB tints blend as linear multipliers. White is neutral. Contrast
   pivots at 0.18; Saturation zero is grayscale.
4. Reinhard is component-wise `x / (1 + x)`. Neutral retains the diffuse
   range below peak 0.55, then rolls off by peak with mild desaturation.
   Filmic is the fitted RGB curve
   `(x * (2.51x + 0.03)) / (x * (2.43x + 0.59) + 0.14)` clamped to display
   range, **not** a complete ACES color-management transform.
   Vignette and static grain follow display mapping in linear light.
5. One explicit sRGB transfer writes display color. Automatic framebuffer
   conversion is off. Canvas/HUD comes afterward. A split draws a separate
   scissored resolve for each view, with its own uniforms and center;
   neither side is passed through the other side's grade.

Tints and blend points cost arithmetic in the existing resolve, not a LUT,
extra target, history or additional pass. The stack has no motion vectors,
temporal reprojection or depth-aware compositing here. It does not claim
motion blur, depth of field, screen-space reflections, chromatic aberration
or arbitrary user shaders. These controls need no external image editor.

## Persistence notes

Camera profile version 1 retains the original scalar names and bounds.
An absent `tonalGrade` means white tints, knots 0 / 0.3 / 1.8 and no
bypasses. A non-default extension is a closed object containing:

- `version`: 1; `disabled`: unique case-sensitive block or field names.
  Blocks are Outline, Sharpness, Bloom, Exposure, Balance, Ranges, Color,
  Mapping, Vignette and Grain. Scalar names are the original profile keys;
  e.g. `Balance` bypasses the block, `tint` just one value.
- `shadowStart` (0–0.125), `midAnchor` (0.25–1),
  `highlightEnd` (1.125–8). Full shadow below the first, full midtone at
  the second, full highlight above the third. Independent bounds keep the
  knots ordered even when restoring just one field.
- `shadowTint`, `midtoneTint`, `highlightTint`: three linear RGB triples,
  each channel 0–1. Knot and tint names also work as individual bypasses.

This optional record is omitted when neutral. Unknown keys, duplicate
bypasses, bad ranges and unsupported versions fail validation. Older tools
that do not recognize the extension cannot be assumed to open an upgraded
copy. Keep the original project before saving with newer graphics features.
