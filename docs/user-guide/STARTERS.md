# Your first playable project

**Want to run something immediately?** Choose **New Project...**, select **Simple 2D**,
give it a short name and browse to a writable parent folder outside the installation.
Leave **Customize interface** closed, then click **Create**. Once the new editor
opens, press **Play** and click the Game view. Run right with D and jump with Space.

Each starter is one normal Scene, `assets/scenes/default_scene.json`. Its models, images,
scripts, inputs and build settings live in your new project. You can make another copy
without changing the first. Look in your project's **README.md** for a short lesson.

| Start with | Try in Play | First object to edit |
| --- | --- | --- |
| [Simple 2D](#simple-2d) | Jump to the star | Course: paint a bridge |
| [Simple 3D](#simple-3d) | Walk up a ramp and switch on the light | Player: tune speed |
| [Third Person 3D](#third-person-3d) | Reach the gold stripe | Follow Camera: adjust height |
| [First Person 3D](#first-person-3d) | Jump the sill, enter the second room and find the switch | Eyes: adjust sensitivity |
| [Karting 3D](#karting-3d) | Steer around a short loop | Player kart: tune acceleration |

Prefer to assemble everything yourself? **Blank / Basic 3D** gives you only a camera,
a light, a ground mesh and a cube. For a longer project, the complete games are
[Little Tug, Long Night](LITTLE_TUG_LONG_NIGHT.md), [Windwake Courier](ULTIMATE_PLATFORMER.md)
and [Cinder Relay](CINDER_RELAY.md). None of these choices needs AI or an online account.

## Simple 2D

**Play first.** Try A/D or the left stick. Use Space or the south face button to jump.
The floating ledges let you rise through them and land from above. Take the second jump
near the lip of the gap to reach the star's ledge. Falling restarts this room. Use R or
the west face button to reset deliberately.

![Simple 2D: the runner jumping across the second gap to the star on the elevated one-way ledge](publication/simple2d-jump-v220.png)

### Paint a bridge

1. Stop Play. Select **Course** in the Hierarchy. Choose **Window > 2D Studio** and
   **Frame selected**. Pan with the middle mouse button and scroll to zoom. The course
   runs left to right, with positive Y up. The first gap is a single tile wide.
2. Select **Paint** and the first grass tile. The brush is now set to **Art**. Click
   the missing cell level with the grass on either side. Optionally paint rock underneath.
3. Select **Solid** instead of **Art** and click the grass cell again. Enable
   **Collision** to see the support. The visual tile and the surface that carries the
   runner are separate: changing only one can make an invisible floor or a false bridge.
4. Use Undo once to check the difference, then Redo. Save, Play and hold D. Walk across
   the new bridge without jumping. The second gap still needs a jump.
5. Try **One-way** on a raised row of tiles. A **Sensor** can report contact without
   blocking movement. **Erase** affects the selected art or collision channel; removing
   art does not automatically remove a solid cell. Lock background layers to avoid
   accidental brush strokes.

**Try another brush.** Use **Sample** on a grass cell. On release it switches back
to painting that tile; sampling empty space selects the eraser. Drag **Rectangle**
to paint an area on release. **Fill** replaces the connected patch of the same tile
or collision mark, so check the active channel first. A stroke is a single Undo.
The 24 × 9 Course starts at the lower left. In Inspector, **Tile grid** resizes from
that corner. Shrinking crops cells from the top and right, including their collision.

**Work in layers.** The picker above the tool list shows sprites and tile layers,
frontmost first. Higher **Layer** wins, then higher **Order**. Hiding art with
**Visible** does not turn off collision. **Lock** protects this layer and descendants
in 2D Studio; unlock the parent first. It does not disable general Hierarchy operations.
Choose **Move** and Alt+click to cycle overlaps. Select a parent in Hierarchy and drag
its pivot to move decorative sprites together. Keep bodies and tile grids at the root;
grids need zero rotation. **Snap** uses the spacing for Move and Scale and 15-degree
increments for Rotate.

### Swap a sprite and adjust the camera

In Inspector, select **Runner** and find **Plane 2D: Sprite / Tile Layer**. The **Sheet** is a
224 × 32 PNG with seven 32 × 32 cells. Keep **Cell px** at 32 × 32, **Margin / gap**
at 0 and **Pixels / unit** at 32 for one world unit per cell. For an immediate variation,
change **Tint**. For your own character, add a compatible PNG under `assets/images`,
refresh project assets, and select it from **Sheet**. Leave the old file in place.
**First frame** counts from zero at the upper left, across each row. **Frames**
sets the clip length. Turn **Loop** off for a one-shot and use **Replay clip** in
2D Studio to see it again.

The first two cells are idle, the next four are running and the last is airborne.
`assets/scripts/runner.lua` switches clips, flips direction and handles the pickup.
The **Tap controls** object hosts that script even when the on-screen pad is hidden.
Changing the preview's first frame alone does not change which clip the script requests.
**Gravity Y** on Runner changes the arc; the collision box stays separate from the image.

The **Camera** is **Orthographic**. Try changing **View height** from 10 to 12 for a
wider view. The runner script follows horizontally without rotating the world. Save and
check both the framing and your new jump arc in Game.

## Simple 3D

Walk forward with W or the left stick. Stay near the middle of the blue ramp. At the
orange switch, press E or the north face button, then back away to see the lamp status.
Come back to toggle it again.

Stop and select **Player**. Under **Character Motor**, raise **Move Speed** from 4 to
4.5. Play the climb again. To change the width of the ramp, adjust **Ramp**'s X scale;
leave its slope and endpoints aligned with the floor and deck. The **Orange switch**
handles interaction, **Lamp** supplies the light, and `assets/scripts/lamp.lua` links them.
The script responds to an accepted activation rather than a hard-coded position.

## Third Person 3D

Move with WASD or the left stick. Orbit with the left/right arrow keys or right stick.
Jump from the gold takeoff mark to the first slab with Space or the south face button.
Let the character land before the next jump. Follow the steps to the stripe.

Stop and select **Follow Camera**. Increase its height a little. Compare the view near
spawn with the view on the steps: **Jump framing** raises the view across this approach
so the slabs don't hide the character. This is a placed framing zone, not automatic
avoidance for every wall you add. The visible **Animated Character** is a child of
**Player**. See `assets/scripts/stride.lua` for the change from idle to walk, run and jump.

To change the project's controls, open **Window > Input Actions**. Select **Jump**,
keep its type as Button and change the existing keyboard binding from Space to J. Leave
the gamepad binding alone. Use the input panel's **Save** as well as saving the Scene.
Play again. J now jumps, and the hint shows the active binding. Set it back to Space and
save if you prefer. The in-game Rebind button changes a personal preference instead.

**Try both edits together.** On the **Follow Camera** object, set **Height**
to 3.5 instead of 3.4. Leave **Target** on Player. Save and reopen the Scene.
Away from the framing zone the new offset should be visible. In **Window > Input
Actions** confirm the **Jump** row still shows Keyboard J and the south face button.
If a personal rebind overrides the new default, compare on a fresh game copy or
reset that one preference. [Publish both versions](PUBLISHING.md#build-both-targets)
and check the jump and camera in the exported room.

## First Person 3D

Click Game or press Start to engage look. Use the mouse or right stick to turn. Walk
with WASD or the left stick. Jump over the yellow sill, pass through the door and press
E or the north face button near the switch. Escape releases capture. Click to regain it.
In a browser, click inside the game and allow pointer lock when prompted.

Stop and choose **Eyes**. Change **Sensitivity** to tune mouse response or **Stick Rate**
to tune the gamepad. **Eye Offset** adjusts eye height relative to the capsule's center;
it does not shorten the capsule or move the floor. The Camera and **Player**'s movement
basis are paired. Keep both references when changing the rig. There is no weapon or mission
logic to remove.

## Karting 3D

Use W or the right trigger to accelerate, A/D or the left stick to steer, and Space or
the south face button to brake. Hold S or the left trigger to brake into reverse. Follow
the dashed line around the island. Press R or the west face button to recover.

Try **Player kart > Arcade Vehicle Controller > Acceleration** at 8 instead of 7. The
speed label reads the actual forward speed in `assets/scripts/speed.lua`. To replace
the kart art, change the renderer on **Kart chassis** or the art under the wheel pivots.
Keep the four pivots as direct children of **Player kart** in their original order.
To ease the turn, resize the **Infield** or move a barrier, then test the changed corner.

## Customize the interface

Before creation, **Customize interface** lets you start directly in **Play**, begin
at a **Title**, or choose **Minimal HUD** to hide the hint strip. All three keep the
pause menu. Try a 960 × 720 reference canvas for 4:3, amber buttons, larger labels or
extra edge padding. The default is 1280 × 720. The color swatch and summary reflect
your draft; creating another copy never regenerates your edited UI in place.

- **Simple 2D** also offers on-screen controls. In the Web game, hold a direction
  with one finger and tap Jump with another. Use the keyboard or controller on
  desktop. In native Play with the pad enabled, a mouse click on a direction
  is sticky; click Stop to brake. Web touch pads don't double as mouse controls.
- **Change it later:** select **Menu** and adjust the Script Behaviour properties
  `show_title`, `show_hint` or, in Simple 2D, `touch`. The Canvas, Panels, labels
  and Buttons are ordinary editable objects. The menu script sets visibility in Play.
- **Move a HUD item:** stop Play, open **Window > UI Designer**, and select
  **Status backdrop** in the Hierarchy. Drag it inward rather than moving just its
  label. Try **Snap**, the safe inset and the tablet preview. Check its anchored
  position in Inspector, Undo and Redo the move, then save. The safe inset is a
  guide, not an automatic constraint. The separate **AI Designer** is unnecessary.

### Lay out your menu

For a complete [pause button exercise](UI_DESIGNER.md), move the panel, style
the caption and connect the revised Action Name to the existing script.

In **UI Designer**, start with **All active** or choose a single **Canvas**. For
example, choose **Tap controls** in Simple 2D to inspect the normally hidden touch
pad. **Reveal children** also shows inactive or disabled descendants in that preview.
These choices don't change the Scene's visibility flags. Return to **All active**
before judging how the layers overlap. Scripts may change visibility again in Play.

Use **Item** for an exact target, including a caption. Clicking a button's caption
normally selects the button so the caption moves with its hit area. Alt+click cycles
overlapping items. Drag any corner to resize from its opposite corner. **Snap** uses
four reference units and catches nearby edges, center and inset guides. Hold Shift
to bypass it. The preview's Y axis points down, unlike the world in 2D Studio.

Try a title in **Simple 3D**. On **Menu**, turn on `show_title`. Leave the Menu
object and its Canvas enabled. Both built-in settings launchers need this at startup.
In **UI Designer**, choose the **Menu heading**, use **Pin to parent > Top**, then drag
it down toward the backdrop. Compare **HD** and **Tablet**. A top pin follows the parent
edge; a centered pin follows the center. Try a centered pin instead if your heading drifts
off the backdrop. Use the Inspector for precise offsets. Select the **Controls** panel,
move it slightly, and change the text on **Controls label** to `Settings`. Moving the
parent keeps the visual, hit area and child label together. Leave the action and launcher
intact; they open the controls screen independently of its caption.

Save and reopen. The menu stays visible in Edit for layout work. In Play,
use the arrows to reach Settings and Enter to open it. Close it, choose Graphics with the
D-pad and use the south button. Try Back and click Play. Make sure the active area is
where you placed the **panel**, not its previous position. Use P to repeat the test while
paused. `assets/scripts/lesson.lua` handles title and pause behavior; **UI Designer**
changes the visual layout. **AI Designer** is a separate opt-in assistant. Neither a model
nor an account is needed for these edits.

### Pause and settings

Press P or the east face button to pause. Press Tab or a D-pad direction to focus
the first button. Use arrows or the D-pad and Enter or the
south button, or click. **Input and Audio** opens rebinding and **Mix and feel**.
Make a change and choose **Apply** to save, or **Back** to abandon a tuning draft.
**Graphics** changes the preset. In the Windows Player, **Mode** and **Test** preview a
display change. Choose **Keep** before the countdown expires. Back out to the pause menu
and choose **Resume**. See [input and rebinding](USER_MANUAL.md#11-input-and-rebinding)
for the effect of each setting. Personal preferences are not your project's defaults.

![The Simple 2D pause menu with Resume, Input and Audio, Graphics and the keyboard and D-pad hint](publication/starter-menu-v220.png)

## Save, reopen and share

1. Stop Play, save the Scene and reopen it. Check that the edit is still there.
2. In **Window > Build Settings**, check that `assets/scenes/default_scene.json` is
   the startup Scene. Creating a second Scene does not automatically change startup.
3. Choose **File > Build Game...** and a fresh destination outside the project.
   For Windows, move and test the **whole folder**, not just the executable.
4. For Web, use **Preview** and click **Start Game**. Opening the HTML directly from
   disk won't serve the game. Upload the generated ZIP as an HTML game on itch.io;
   keep `index.html` at its root. For details, see
   [Publish your first game](PUBLISHING.md).
