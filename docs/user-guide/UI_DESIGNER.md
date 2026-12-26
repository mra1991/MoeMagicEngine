# UI Designer: make a working pause menu

In this lesson you will turn the first pause button into a smaller amber **Keep running**
button. You will move its hit area, compare two aspect ratios and change what the button
sends to Lua. Start in **New Project... > Simple 2D** with the default **Play** opening.
Use your writable copy, not an installed `Samples` folder.

| What you want to change | Where to do it |
| --- | --- |
| Position, anchors, size and order | **Window > UI Designer** and **Inspector > Rect Transform** |
| Text, color and the event a button sends | Inspector on the visual, caption or button |
| The response to that event, such as unpausing | The project's Lua script, or a built-in launcher for a system action |
| A gameplay control, such as the jump key | **Window > Input Actions**, not the Button's Action Name |
| Ask a model for a reviewed proposal | Optional **Window > AI Designer**; no model is used by UI Designer |

The first four workflows work offline. For the optional assistant see
[Local Designer](USER_MANUAL.md#local-designer-ollama). There is no reason to grant
project access for this lesson.

## Meet the working menu

Press **Play**, click the Game image, then press P. In the original menu, use Tab
or a D-pad direction to focus the first button and press Enter or the south face
button to resume. Stop Play.

![Original Simple 2D pause menu with the blue Resume button and two settings buttons](publication/starter-menu-v220.png)

In **Window > UI Designer**, select **Menu** under **Canvas**. **Item** can select
a particular object even when another one overlaps it. The Menu is the root Canvas.
The **Resume** child owns the rectangular background and Button. **Resume label** is
a child of that button. The label is not the hit area.

The starter keeps Menu enabled in Edit. Its script hides it when gameplay begins.
The settings launchers require valid buttons under an active Canvas at startup;
do not disable the root to hide it. **Reveal children** in a single-Canvas preview
lets you see inactive or disabled children without changing them. **All active**
shows the enabled Canvases together. Neither mode runs Lua.

## Move and resize the real target

1. Select **Resume** in the UI Designer. Clicking its caption normally selects
   the button. Alt+click cycles overlaps. Drag the button right, then drag a
   corner inward. The opposite corner stays put. Try Undo and Redo.
2. In Inspector, leave **Anchor Minimum**, **Anchor Maximum** and **Pivot**
   at (0.5, 0.5). Set **Anchored Position** to (58, −40) and **Size Delta**
   to (244, 50). Negative Y moves upward here, unlike the world in 2D Studio.
3. Under **UI Panel > Color**, try RGBA (0.62, 0.21, 0.04, 1). Button-state
   tints multiply this color; inspect focused, pressed and idle states in Play.
4. Choose **Resume label** from **Item** or Hierarchy. Keep its center anchors
   and zero position. Set its size to (232, 32), text to `Keep running`,
   font size to 21 (for breathing room on both sides) and color to near-white. Keep the caption's **Render Order**
   above its panel. Enter letters, digits, spaces, colons, periods or hyphens;
   don't rely on a missing glyph to signal a control.
5. Save the Scene. Try Play and P. If the label reverts to **Resume**, you
   have found the second place that sets it: the running script.

**Snap** uses a four-unit grid and catches nearby centers, edges and the safe
inset. Hold Shift to bypass it. **Safe inset** draws a guide; it doesn't protect
you from a clipped label or rearrange the menu automatically.

## Connect the new action

Keep the simple activation if you only want a visual change. To rename the
button event as well, make these matching changes while stopped:

1. Select **Resume**, not its label. Under **UI Button**, set **Action Name**
   to `ReturnRun`. Keep **Interactable** and **Initially Focused** enabled.
   Leave **Controls** and **Graphics** unchanged. They already have native launchers.
2. Open the copy's `assets/scripts/lesson.lua` in a text editor. In
   `ui_interaction`, change `event.action == "Resume"` to
   `event.action == "ReturnRun"`. Leave the separate Back condition in place.
3. In that same file replace each `c:set_ui_text(self.caption, "Resume")`
   with `c:set_ui_text(self.caption, "Keep running")`. Keep the initial
   title's **Play** caption. Save the file as UTF-8, refresh the project's
   Asset Browser and save the Scene in the editor. A new Play session loads
   the changed script. Scene Undo cannot undo an external file edit.

The Action Name must begin with a letter, followed by letters, digits, underscores,
periods or hyphens. It isn't the caption and shouldn't contain spaces.
The starter's Canvas script receives the action and resumes the simulation.
For a new button, see [Compose screen-space UI](USER_MANUAL.md#compose-screen-space-ui)
and [Make an interactive Button](USER_MANUAL.md#make-an-interactive-button).

## Anchor the layout at two sizes

1. In Hierarchy select **Menu** and change **Canvas > Reference Resolution**
   to (960, 720). This changes the scale of its controls, not the game window.
2. Compare **Tablet 960 × 720** and **HD 1280 × 720**. With center anchors
   the new button center should be (538, 320) on Tablet and (698, 320) on HD.
   The extra space goes to the sides. Check the two other buttons still fit.
3. Select **Menu heading** and try **Pin to parent > Top**. Pinning sets both
   anchors and the pivot, preserves size and resets the offset. Set **Anchored
   Position** to (0, 40). Now compare **Tablet** and **Portrait**: the heading
   follows the top of the Canvas, not the menu card. Restore **Center** and
   (0, −113) to group it with the menu. For an edge HUD, pin its *whole panel*
   to a corner instead and give it an inward margin.
4. Compare **Embed 960 × 540**. The scale is the smaller of width/reference
   width and height/reference height, here 0.75. Anchors still follow the actual
   parent. The button center is now about (524, 240), with a 183 × 37.5 hit area.
   Check the labels, not just the outlines. Return to **All active**.

Save and reopen the Scene. If you don't want the aspect change, restore the old
reference size, 1280 × 720, then test again. Switching the preview alone doesn't
change the saved reference size.

## Test the menu

Press Play and open the menu separately for each check:

- **Keyboard:** press P, then Tab, then Enter. Gameplay should resume.
- **Controller:** press the east face button to pause. Use the D-pad to acquire
  focus, then the south button to confirm. The runner should not jump from the same
  press. Back follows **Canvas > Gamepad Back**, normally Face East in this starter.
- **Pointer:** click the now-empty left part of the old blue strip. Stay paused.
  Press on the new button, drag off and release. Stay paused. Click and release
  on the button itself. Resume once.
- **Settings:** open Input and Audio, return with Back, open Graphics and return.
  Make sure focus is back on the menu, not trapped behind a panel.

Repeat in [both exported games](PUBLISHING.md#build-both-targets). For touch,
see [Web touch pads](USER_MANUAL.md#web-touch-pads). Simulated inputs and a desktop
preview can't prove physical controller mappings, phone ergonomics or browser permissions.
