# Publish your first game

**Play** runs the open Scene. **Build Game** packages the saved startup Scene,
the other Scenes in Build Settings, and the files they need. It does not send
your project anywhere. You can build and preview both versions offline with the
installed editor.

New to Moe Magic? First try the [Simple 2D room](USER_MANUAL.md#plane-2d-and-your-first-room)
or [Third Person camera and controls](STARTERS.md#third-person-3d). To make the
pause button your own, follow [UI Designer](UI_DESIGNER.md). Then skip to
[Build both targets](#build-both-targets).

## Try one change in a complete game

Make a new project for each exercise. Choose **New Project... > Complete games**
and a writable parent folder outside the installation. Give the copy a unique
name. For a reference, make another copy with **New Project...**. Do not edit the
installation or borrow another project's saved progress.

To change a value, stop Play, open the named Scene under `assets/scenes` and
select the object in Hierarchy. For a **Script Behaviour > Properties** entry,
find its **Name** but edit **Value**. Do not rename it, change its type or replace
the script. Try Undo, Redo and Save, then reopen and check the same value. Press
Play to compare the two versions. Finish each exercise with both builds below.

### Windwake Courier: open a longer crossing

- Open `clockwork_foundry.json`. There are three **Hot press** objects. Select the
  one at Transform Z = −43. Under **Script Behaviour**, confirm
  `assets/scripts/hazard_patrol.lua`.
- Change the Number property `period` from 3.72 to 6. This increases the time
  for the full cycle. The nearby signal responds to the moving press. Compare
  the wait at the blue light and the time available to cross.
- Keep **startup** on `main_menu.json`. In the exported game choose
  **Level Select > Clockwork Foundry**. Use [the campaign guide](ULTIMATE_PLATFORMER.md#ten-chapters)
  for chapter names and controls.

### Cinder Relay: give the player time to move

- Open Outpost, `default_scene.json`. Select **Scout - Approach**, not its
  Soldier mesh, muzzle or effects objects. Find **Ranged Combat > Aim settle (s)**.
- Change 0.32 to 0.65. Give the scout a clear view of you on the opening approach.
  Break sight and try the same approach again. This changes base aim time, not
  ammunition, health or range. Compare on **Standard**; the other difficulties
  modify the interval. An enemy still needs a clear, legal shot.
- Leave **startup** on `entry.json`. Start **Begin Campaign** on the new copy.
  Click Game to capture the mouse. See [Edit a mission](CINDER_RELAY.md#edit-a-mission)
  if you later move scenery; the timing adjustment needs no navigation rebake.

### Little Tug, Long Night: change the first medal target

- Open `run_1.json`, select **Stop watch** and check the script is `watch.lua`.
  Change `par` from 22 to 30. Use a whole number of seconds.
- The HUD should now show **Par 30**. The clock still runs normally. Rescue
  both boats without damage by the new deadline for a three-star delivery.
  A single rescue can still finish the route.
- Keep **startup** on `default_scene.json`. Choose **Answer the call** and
  check the HUD on the first route. See [First rescue](LITTLE_TUG_LONG_NIGHT.md#first-rescue)
  for steering and towing.

## Build both targets

### Check the saved project

1. Stop Play and save your Scene. Reopen it and confirm the edit. In **Window >
   Build Settings** select the intended entry Scene and use **Set Startup** if necessary.
   Include the other Scenes reachable from it. In the supplied complete games,
   keep the existing declaration, including the Results Scene where present.
   Opening a mission to edit it does not change startup.
2. Choose **Save** for Build Settings and any changed Input Actions or Save Settings.
   Save edited Materials, terrain and script files separately. Resolve any outstanding
   recovery or conflict prompts. A Scene needs one active primary Camera.
3. Check the Asset Browser for missing references. Keep spelling and case exact.
   A 2D sheet must contain all frames the saved sprites and tiles use. Keep the
   project copies of models, linked textures, scripts, audio, notices and provenance.
   A name in a text note isn't a runtime asset reference.
4. Choose a fresh export parent outside both the project and the installation.
   Use a separate parent for each attempt. The game folder uses the startup
   Scene's display name, which need not be the project folder name. Two copies
   of one game can therefore compete for the same output name.

### Windows

Choose **File > Build Game... > Target: Windows > Build Windows**. Select
the existing parent. After success, click **Open Output Folder**. Keep
the executable, DLL, configuration, manifests, assets and notices together.

Move the **whole new game folder** to a separate location. Launch its executable,
not the editor. Enter the changed room or mission, pause and return, then quit
and reopen. To distribute a Windows download, ZIP that folder. Test a separate
extraction before sharing. Players need the complete folder and a compatible
Windows x64 graphics driver, not a project or the editor.

### Browser

1. Select **Target: Web > Build Web**. Success normally gives you two siblings:
   `<game>-Web` and `<game>-Web-itch.zip`. The first is for testing or serving
   over HTTP. The second is ready for an HTML game upload.
2. Choose **Preview**. Use a current desktop browser with accelerated WebGL 2
   and floating-point render targets. Click **Start Game** after loading. Test
   sound, focus, pause and return. If you request fullscreen or mouse capture,
   the browser may require another genuine click. Escape can release the pointer.
3. Check the same room or mission, especially narrow UI and any changed controls.
   Test at the intended embed size and in fullscreen. For touch controls, test
   simultaneous actions on the intended device. A desktop viewport is not a
   guarantee of mobile browser support.
4. Choose **Stop Preview** when done. Double-clicking the HTML file will not
   reproduce a served build. If only the ZIP failed, the verified Web folder can
   still be previewed. Fix the collision or storage problem and use **Retry ZIP**.
   If you changed files, make a fresh build instead.

### Prepare a private itch.io test

Choose **Show itch.io ZIP** and use that archive unchanged as the browser-playable
HTML game. `index.html` is already at the archive root. Do not wrap the ZIP in
another folder or mix in the Windows game. If you offer the Windows version too,
mark its separate ZIP as a Windows download. Keep your project sources private
unless you intend to share them and have permission to do so.

Start with a restricted or draft page. Enable click-to-play and allow fullscreen.
Try a landscape frame such as 960 × 540, then check that prompts and buttons still
fit at smaller sizes. Play from the hosted page, not just Preview. Test audio after
the start gesture, pointer recapture, controller availability, return from another
tab and a saved run after reloading. A host may limit input, storage or embedding.
Only promise support you have verified on the target device and host.

## Keep your update compatible

Use the **same project and save identity** when updating your published game.
New Project makes an independent identity; copying a project folder manually also
copies its identity. Neither exports player saves. Windows saves, Editor Play and
browser storage are separate. Browser progress is tied to the site origin; a new
Preview port or private session may not see the previous save.

Back up an older project before saving in this edition. Older supported perspective
Scenes stay perspective. The current editor writes Scene 59 and ordinary prefab 52.
Use the matching Player templates; changing version fields by hand cannot make an
older Player support new features. A project's Lua API and the game's own save schema
have separate compatibility rules. See [Scenes and recovery](USER_MANUAL.md#scene-files)
and [persistent progress](USER_MANUAL.md#persistent-progress-and-prefab-variants-v111).

## When a build fails

| Symptom | First thing to check |
| --- | --- |
| The game starts in the wrong place | Inspect **Set Startup** and the saved Build Settings, not the open Scene. |
| A transition is rejected | Include its destination Scene. Check exact saved spelling and case. |
| An atlas or tile no longer fits | Restore the last good image. Fix cell size, margin, gap, clip range and every painted index before replacing it again. |
| Windows works but Web refuses a path | Use project-relative identifiers, exact case and short filenames. Remove wireframe rendering before a Web export. |
| A menu looks right but won't respond | Enter Play; check the parent Button's rectangle and action, then the Lua handler or built-in launcher. |
| Output already exists | Keep your last known-good folder. Select a different parent. Build Game does not overwrite a prior export. |

Keep the supplied Player branding and required notices. Check permission to distribute
each imported asset; loading it in the editor is not proof of permission. Read the
[license](../../LICENSE.txt) and [full packaging reference](USER_MANUAL.md#17-build-and-distribute-a-game)
before sharing.
