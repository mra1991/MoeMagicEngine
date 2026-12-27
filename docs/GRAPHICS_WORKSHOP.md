# Graphics workshop

**Moe Magic Engine 2.3.0** · Nine exercises for the Windows editor. Start with the shape,
light and camera. Add texture and effects only where they explain something: a weathered
surface, a window at night, wind in a tree. Keep a path, a player and a danger readable
even with bloom and shadows off.

[Guide home](user-guide/README.md) · [Manual](user-guide/USER_MANUAL.md) ·
[Starters](user-guide/STARTERS.md) · [Publishing](user-guide/PUBLISHING.md)

## Read the waterline

![Before: two plain blocks, blue alpha-blended water and a staircase with two dry treads](user-guide/publication/workshop-before-v230.png)

![After: brighter daylight, ribbed metal, foam at the waterline and curved light patterns on the submerged steps](user-guide/publication/workshop-after-v230.png)

Two Editor Game captures from the same camera. These are hand-authored teaching
scenes, not an AI result or a one-button filter. The second changes materials,
water **and** light. Look for the two dry treads in both images: bright patterns
belong below them. Start with this kind of simple landmark before trying the
water exercise on a coast full of rocks.

## Set up a safe comparison

Use **New Project** for a writable copy, never an installed sample or your only copy of
a game. **Basic** below means **Blank / Basic 3D**, with the original template look.
Use a fresh copy for each scene, or carry the specified lesson forward. Switch the
Viewport to **Game**, leave the camera still and note the window size. Stop Play to
edit. The numbers are starting points, not measurements of your machine.

- **A style** is the camera's artistic starting point. Under **Main Camera > Camera >
  Look and post**, check **Apply look** and choose a **Style**. A change of style keeps
  adjustments. **Pin A** before a change; hold **Hold A** and **Hold B** to compare
  settings on the current view, not frozen images. Hold **Classic** for the baseline.
- **A quality preset** is a rendering cost choice. Start in **Window > Renderer
  Diagnostics** with **Balanced**, then **Apply**. It requests 2 samples per pixel,
  sun shadows and bloom. Actual features depend on your device and the Scene.
  **Restore final image** after using a diagnostic view.
- **To assign a Material**, use **Window > Materials > New**, set a unique **Name**,
  **Save As** under `assets/materials`, then select it under the object's **Mesh
  Renderer** and click **Assign Material**. A saved Material affects *all* its users
  and covers every mesh section. Check **Shared use**; to change just one object,
  save a new file and assign the copy. Set **Tint** to white when matching a swatch:
  Basic's Cube is blue and Ground is green before any Material.
- Finish each exercise with [the same export check](#prove-the-result). The last
  line of each lesson says what to look for in the exported game.

## 1. Turn a flat panel into worn metal

1. In **Basic**, select **Cube**. Set Transform **Scale** to `(2, 1, 0.2)`. Leave its
   position alone. Set the renderer tint to white. Note the plain face and sharp edges.
2. Make a Material named **Hatch**. Choose **Starter > Painted metal** and a muted
   steel blue **Base Color**. Under **Bake seamless texture** choose **Riveted steel**,
   **Seed** 27. Click **Bake and assign** once for each **Output**: **Detail (sRGB)**,
   **Normal (Y up)** and **Packed ORM**. Keep the same seed and recipe for all three.
   Each bake writes a 256 × 256 PNG immediately; discarding the draft isn't file deletion.
3. Set **Metallic** and **Roughness** to 1 so the packed masks have full range.
   In **Live preview**, choose **Shape > Sphere** and drag **Orbit**. Save and assign
   Hatch to Cube. Compare **Style > Golden** against **Classic** in Game.

**Checkpoint:** small rivets interrupt the highlight; the shape still reads at a distance.
A flat blue slab? Check **Textures and relief > Use generated primitive UVs**, then
**Renderer Diagnostics > Mesh view > Normal map**. Pink means no normal map. Verify
the saved assignment, not just the preview. A dark black metal also needs something to
reflect: try the sky in lesson 3 before adding more gloss.

**Export proof:** examine the rivet pattern on the panel, not a loose texture file.

## 2. Add ground relief without changing collision

1. In **Basic**, make **Courtyard** using **Starter > Sandstone**. Bake **Layered
   stone** twice with seed 11, first **Detail (sRGB)** and then **Normal (Y up)**.
   Use **Metallic** 0 and **Roughness** 0.75. Set **UV repeat** to `(5, 5)`.
2. Assign it to **Ground**, with white renderer tint. Compare **Finish controls >
   Relief** 0 and 1.2, saving the Material to see each change in Game. Look across
   the ground towards the Cube. Check **Mesh view > Vertex normals**, then **Surface
   normals**, then **Restore final image**.
3. To use art from elsewhere, match its channels: base, detail and emissive images
   are sRGB colors. Normals and ORM are linear data. ORM holds **O**cclusion in red,
   **R**oughness in green and **M**etallic in blue. **Cavity shade** reduces indirect
   light, not direct light or emission. This isn't a scene-wide occlusion pass.

**Checkpoint:** shallow ridges catch the light, but the silhouette and collision stay
flat. For dents that look like bumps on an imported map, test **Flip normal Y (green)**.
For shimmering gravel reduce **UV repeat** or **Relief**. Don't flip the built-in Y-up
bake by default.

**Export proof:** look for the same number and orientation of repeats in the foreground.

## 3. Light an outdoor space

1. In **Basic**, select **Directional Light**. Check **Lighting Enabled** and **Cast
   Shadows**. Change its Transform rotation, not its position. Try `(-35, -55, 0)`.
   Watch the Cube's shadow. Adjust **Ambient Strength** gently, around 0.2.
2. Add **Sky Environment** to that object. Keep **Gradient**. Pick a blue **Zenith**,
   pale **Horizon** and darker, warm **Ground**. Compare **PBR Lighting Intensity** 0
   and 1 with **Background Intensity** fixed. Keep only one Sky Environment.
3. Apply **Daylight** on Main Camera. In **Sky, weather and local zones** turn on
   **Solar atmosphere**, set **Hour** 15, **Clock speed** 0. Under **Timed change**
   use **Match start**, then **Begin at** 2, **Crossfade** 6 and **Target hour** 17.5.
   Start Play and watch for eight seconds. Solar time now steers the existing sun.

**Checkpoint:** a warmer, lower light changes the shadow direction while the shaded
face stays visible. Missing shadow? **Mesh view > Shadow bounds** is green inside
the map, orange outside, pink when no pass is active. Check the preset and caster;
Point and Spot do not cast this shadow. To aim the light manually again, switch off
**Solar atmosphere**.

**Export proof:** observe the change after launch and check that the Cube still meets
the ground. A stopped frame doesn't show the full transition.

## 4. Make a tiny fantasy forest

1. In **Basic** with lesson 3's sky, stop the **Timed change** by setting **Crossfade**
   to 0. Keep **Hour** 16. Give Cube a brown tint, scale `(0.3, 1.4, 0.3)` and
   position `(-1, 0.7, 0)`. Duplicate it as a crown at `(-1, 1.8, 0)`, scale
   `(1.4, 1.1, 1.4)`. Give the crown a white renderer tint and assign a new **Thin leaves**
   Material with a green base color. Duplicate both shapes for two more trees at
   `(X, Z) = (1, -1)` and `(0, -3)`, keeping each height.
2. On Main Camera choose **Fantasy**. Try **World > Aerial haze** 0.3, **Breeze** 0.7
   and **Fog start** 3 in the sky controls. Put a new empty object between the near
   trees at `(0, 0.5, 0)`, add **Particle Burst** and pick **Effect > Magic**. Play.
3. For a sheltered view, try **Zone A > Use box**, **Center (m)** `(4, 3, 6)`,
   **Half size (m)** `(1, 1, 1)` and **Local haze** 0. Toggle the box off and on.
   This samples Basic's camera, not the trees or player. **Edge distance** blends
   outside the box. **Shelter** suppresses atmospheric rain, snow and dust, not magic.

**Checkpoint:** the farther silhouette recedes; the near tree stays legible and
particles draw attention to the gap. If the air looks opaque, lower haze, not contrast.
If nothing sparkles, check Play and use **Magic**, not the event-only **Pickup**.

**Export proof:** verify the animated particles and near/far separation in motion.

## 5. Light an industrial room at night

1. In **Basic**, make two copies of Cube. Give them charcoal tints. Put the rear wall
   at `(0, 1.5, -2)`, scale `(6, 3, 0.2)`, and the side wall at `(-3, 1.5, 0)`, scale
   `(0.2, 3, 4)`. Use the original Cube as a sign at `(0, 1.8, -1.82)`, scale
   `(2, 0.5, 0.1)`. Keep its tint white.
2. Set the Directional's **Intensity** to 0.25. Apply **Industrial** and try **Solar
   atmosphere > Hour** 22. Assign a dark new Material to the sign with turquoise
   **Emissive Color** and **Emissive Intensity** 3.
3. Add a **Point** light on an empty object at `(0, 1.8, -1.1)`. Match its color,
   set **Range** 3, **Intensity** 2. Compare with this light disabled. Under Main
   Camera's **Emissive glow** hold **Without**, then release.

**Checkpoint:** emission keeps the sign bright. The Point light, not bloom, lights
the wall. If the sign washes out, reduce its intensity before reducing **Exposure**.
If the halo is absent check bloom, **Reduced effects** and player overrides.

**Export proof:** with bloom off you should still be able to see the sign and its spill.

## 6. Make reflective water

1. In **Basic** with lesson 3's sky, use **Ground** as the water surface. Leave Cube
   as a reference and set the Ground tint white. Make a **Shallow water** Material
   with a pale blue base and darker **Finish controls > Deep water** color.
2. Choose **Surface Mode > AlphaBlend**, **Opacity** 0.7. Assign and start Play.
   Try **Wave rate** 0.5 and **Foam** 0.3. **Rotation (deg)** turns the waves from
   +X at 0° toward +Z at 90°. Compare the same view with **Opaque**.
3. Stop Play. For a floor under the water, duplicate Ground, move the copy to
   Y = -0.6 and **Remove Material** on the copy. Tint the floor a sandy color.
   Return to AlphaBlend on the original water and Play again.

**Checkpoint:** look for sky glints and moving distortion against the floor. Transparent
water uses a copy of the opaque color and depth; opaque water uses the sky. Neither
renders a second camera behind you. Overlapping transparent surfaces can sort poorly.
If the water flickers, check for two coincident planes or accidentally shared water.
If it is still, check Play, wave rate and motion settings.

**Export proof:** watch the crests travel in the same direction and check the floor
remains visible. Test at the intended device quality.

## 7. Bring a 2D harbor to life

1. Make a **Little Tug, Long Night** project. In Edit, open `assets/scenes/run_1.json`.
   Select **Water > Plane 2D > Lighting, water and backdrop**. Set **Moving water**
   on, **Wave spacing** 1.5, **Wave speed** 0.45, **Glints and reflections** 0.65.
   Check the **Point** group. Avoid painting new collision tiles.
2. Add a warm **Point** light on a new object at `(4, 6, 1.5)`, **Range** 4 and
   **Intensity** 2. On **Penny - rescue tug**, try **Receive lights**, **Point** and
   **Paint relief** 0.8. Keep the tow line and direction markers easy to see.
3. In Play steer through the lamp pool. Compare with **Moving water** off. These are
   stylized streaks from lamps, not a reflected boat. **Edge foam** reads blank art
   cells, not physical coastlines.

**Checkpoint:** the lamp picks out the hull as it passes and its streak breaks over
the ripples. Wrong side lit? Put the Point above the XY artwork (+Z), check its range
and enabled groups. **Performance** flattens relief and simplifies waves. **Reset
surface** restores unlit defaults without changing the route.

**Export proof:** keep the title as startup, choose **Answer the call**, and check
the first route. Verify markers, pickup and tow readability.

## 8. Direct Local Designer, then revise the result by hand

1. In **Basic**, follow the [manual's Local setup](user-guide/USER_MANUAL.md#local-designer-ollama).
   Use a separately installed cloud-disabled Ollama service and a compatible local
   model. Check project and model identity before granting context and changes on this
   copy. Use interactive review. No paid provider, script or image grant is needed here.
2. Select **Main Camera**. In **Window > AI Designer > Game image meter**, click
   **Measure and pin A**. Wait for the chart. For your prompt, try: “Inspect the selected
   camera. Propose a warm Golden look with a small positive exposure adjustment.
   Only change this camera. Do not save or build.” Click **Send**, read the plan,
   then **Execute one proposal** for the desired step. A read can finish directly.
3. On a proposed edit check the target, existing values, new style, **Apply look** and
   exposure. Use **Deny** for any other target or scope. If correct choose **Approve
   these exact operations once** and verify **Native receipts** and the Inspector.
   A plan or model reply alone isn't an edit.
4. With the same framing and size, click **Measure B** in the meter. Compare
   display brightness and highlight peaks. Check the actual picture for lost detail.
   This doesn't send the readings or any image to the model.
5. In **Look and post**, **Pin A**, then nudge **White balance > Warmth** cooler.
   Compare the camera looks, Undo and Redo your adjustment, save and reopen. The ordinary
   Inspector can revise the result without the model.

**Checkpoint:** only Main Camera changed and the revision survives reopen. A changed
selection or stale file can invalidate a proposal. Inspect again; don't approve a
different object. For a single mesh ask for a separate Material copy and a separate
assignment. A shared-file patch affects other users and isn't a Scene Undo.

**Export proof:** disconnect Designer and check the saved camera look in the Player.
The service and model weights are not game dependencies.

## 9. Reduce the cost for Web

1. Use the **Basic** forest from lesson 4. In Game at a fixed size open **Window >
   Renderer Diagnostics**. Note sample count, shadow and bloom status, visible draws,
   and the timing graph after it settles. Compare **Quality** against **Performance**
   with **Apply**, allowing a new observation window at each setting.
2. Return to the same preset. Change one authored cost: reduce the Magic emission
   rate, turn down **Cloud cover** to zero, or replace a distant multi-map material
   with its own plain **Standard** copy. Compare again at the original view and size.
3. Check the result at normal speed. Keep a readable point of interest even without
   bloom. If lighting is more important than fine edges, a game with a **Graphics**
   panel can use **Fine Tune** to reduce samples while keeping sun shadows.

**Checkpoint:** look for fewer submitted particles, extra-map draws or lower draw time
as appropriate. A timing graph measures CPU work around the viewport including driver
waits, not GPU time or game FPS. A single faster frame proves little. If changing a
preset alone seems to make no difference, check effective overrides and reset them
before comparing. An editor quality change doesn't rewrite the exported Scene.

**Export proof:** use local Web Preview and judge animation and response in a focused
browser at the target size. Reduce scene cost further if needed; a desktop editor
number is not a browser measurement.

## Prove the result

1. Stop Play. **Save** each Material and the Scene, then reopen the Scene. In
   **Window > Build Settings**, include the tested Scene and **Save**. For Basic
   set it as startup; for a full game retain the title and route to it normally.
2. **File > Build Game... > Windows > Build Windows** to an output parent outside
   the project and installation. Use a fresh destination. Move the *whole* generated
   folder together and run its executable. Check the lesson's export proof.
3. Repeat for **Web > Build Web**, then **Preview**. Use accelerated desktop Chrome
   or Edge with WebGL 2 and floating-point render targets. Click **Start Game**.
   Keep the page focused. Check the same camera, size, quality and motion. **Stop
   Preview** when done. The sibling `-Web-itch.zip` is the upload, not a prerequisite
   for local testing. Do not open `index.html` via `file://`.
4. If the result differs, compare the declared startup, saved paths, user overrides
   and actual graphics support before changing the art. Browser context loss requires
   reload. A launch or simulated input cannot confirm device permissions, controller
   feel, audible output or visual comfort. See [Publishing](user-guide/PUBLISHING.md)
   for packaging and controls.
