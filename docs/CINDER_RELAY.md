# Cinder Relay — Solo campaign and Local Versus

In **New Project...**, choose **Cinder Relay**, give the copy a name and click **Create**.
Open `assets/scenes/entry.json`, press **Play** and click the Game image. **Begin Campaign**
starts Outpost. **Mission Select** lets you visit any mission. Choose **Local Versus** to
play a two-player match on one screen. The project is by Mohammadreza Abolhassani / Moe Magic Games.

## Controls

| Action | Keyboard and mouse | Standard gamepad |
| --- | --- | --- |
| Move / look | W A S D / mouse | Left / right stick |
| Acquire or resume look | Click Game | Start |
| Jump | Space | Face South |
| Fire | Left mouse | Right bumper |
| Reload | R | Face West |
| Use a switch | E | Face North |
| Pause | P | Face East |
| Confirm / Back in menus | Enter / Escape | Face South / Face West |

These are the defaults. **Controls** and **Graphics** open the normal settings panels.
The capture click engages look without firing. Escape releases mouse look. After changing
focus, release buttons, center the sticks and click Game or press Start again. In a browser
you must also click **Start Game** after loading. If mouse look won't engage in an embedded
frame, use a standalone supported browser with pointer lock.

## Restore the valley

Follow the amber road and the radio messages from Ives and Mara. The upper-right display
gives direction and distance to the next objective. Use **E / Face North** when a prompt
appears. The nearest eligible switch needs a clear line and sufficient proximity, not
a perfectly centered reticle. Complete the switches in order, then reach the cyan exit.
Each mission has three roaming guards; defeating all three is optional.

1. **Outpost** (`default_scene.json`). Follow the cut through the hill to the canopy.
   Restore the pump. The service road and shallow ditch meet before the flag behind the
   shelter. Pass it to secure the checkpoint, start the transmitter beside the tower,
   then reach the cyan pad. The checkpoint cannot substitute for a switch.
2. **Ridge Assault** (`ridge_assault.json`). Restore the lower line by the twin ducts.
   Climb the painted switchback past the checkpoint. The low service track and upper
   shelf meet near the receiver. Restore the high relay and descend to the cyan gate.
3. **Relay Core** (`relay_core.json`). Charge the bus, follow the transfer ramp and open
   the coolant valve. Cross the gallery, synchronize the core and follow the cyan gate
   down to the lift for the conclusion.

Press **P / Face East** to pause and choose Resume or Main Menu. At Results, **Next**
advances to the following mission where available; **Replay** starts this mission again.
Opening Results directly, without a matching completion, does not award a victory.

## What survives defeat or reload?

- **Defeat during a mission:** you recover at the current checkpoint with six Health.
  Resolved switches and defeated guards stay resolved for this attempt.
- **Returning later:** wait for **Saved** after a switch or debrief. **Continue** opens
  the saved chapter. **Mission Select** shows In progress or Complete. Both enter at
  the mission entrance with saved switches restored. Reload respawns guards; the save
  contains no position, checkpoint pose, health or ammunition snapshot.
- **Extraction:** the debrief records completion and clears only that mission's partial
  switch count. Other missions retain their progress. After all three, the start button
  can read **Play Again**.

Solo progress uses slot 1, project schema 1. Older copies with saving disabled are not
upgraded into this campaign by installing the editor. A missing slot starts fresh.
**Not saved** means durable progress is unavailable; play can continue, but don't rely on a
reload. Unrecognized data is not silently reset. Editor test saves, Windows Player saves
and browser storage are separate. New Project creates a new save identity; manually copying
the folder preserves it. A changed browser origin, including a different Preview port, can
look like a fresh start.

## Local Versus — Concourse

**Local Versus** loads `versus.json`. This is one shared arena, not a network game.
Connect a standard mapped controller. Device order matters:

| View | Player | Devices |
| --- | --- | --- |
| Left | P1 — Ember | Keyboard and mouse, or the second gamepad |
| Right | P2 — Ice | The first gamepad |

Click Game or press Start. When both slots are ready a countdown leads into the round.
If readiness is lost, controls and the round clock wait. Reconnect the controller,
return the controls to neutral and recapture look. Main Menu is available from the lobby.

- Each player starts with four Health and six rounds. Win by eliminating the opponent
  or standing alone on the glowing center disc for **five uninterrupted seconds**.
  Leaving the disc or contesting it resets the hold.
- At **45 seconds**, the higher Health wins. Equal Health is a draw. The next round
  resets the arena, players and equipment. First to **two wins** takes the match.
- Either player can pause with **P / Face East** and press it again to resume. Use
  **Interact** (E / Face North) while paused, between rounds or after the match for
  Main Menu. At match end, **Jump** (Space / Face South) starts a rematch.

The views share one simulation and audio mix. Each displays its own first-person model,
the opposing avatar and its own HUD. Scores are temporary run results. Concourse neither
loads nor writes the campaign slot. Browser play requires a host exposing the gamepad
and pointer-lock features you use. There is no second-keyboard fallback for player 2.

## Edit a mission

1. In Edit, open a mission and inspect the player, switch targets, Objective Counter and
   checkpoint. Keep dynamic actors on independent roots. The terrain is the physical
   ground. After sculpting or moving solid obstacles, save terrain, explicitly rebake
   **that Scene's** Navigation Surface and save the Scene. Paint alone does not change
   collision.
2. Follow `assets/scripts/outpost_mission.lua` for interaction and objective order.
   `outpost_menu.lua` coordinates menu pages, progress and debrief on the Canvas.
   `pause_action.lua` handles the pause buttons while simulation is suspended.
   If you add a switch, keep its counter membership, script references, goal count and
   save decoding in sync.
3. Keep the sentry and first-person prefab drafts disabled until their external bindings
   are complete. The Scene supplies references such as the player, Camera and Navigation
   Surface. Keep actor-specific animation and presentation on the matching instance.
   `sentry_presentation.lua` checks handles before reading a retired actor's state.
4. Use Play from Entry to test a switch, defeat, reload, extraction and Replay. Reopen
   the saved copy before exporting. Check results from a genuine completed attempt.

## Reuse split-screen in your project

Open Concourse and inspect its two Camera/Character pairs. Each active **First Person View**
references a distinct Character; each Character Motor uses **FirstPerson** and points back
to that Camera. Only the left Camera is Primary. The HUD uses one Canvas with separate
left/right rectangles. The central Audio Listener and distinct 2D cues serve both views.

`assets/scripts/concourse.lua` uses Lua API 29. It checks `P1:Ready` and `P2:Connected`,
routes player actions through runtime prefixes such as `P2:Jump` and calls
`set_local_controls_enabled(false)` during preparation. The script owns the timer,
center hold and scoring. It reloads the same declared Scene for a fresh round, carrying
the score via a transient level result. See [Local split-screen](user-guide/USER_MANUAL.md#local-split-screen)
for the authoring rules. Editor **4 Split** is a separate workspace feature.

## Publish

In **Window > Build Settings**, keep all six Scenes: Entry (startup), Outpost, Results,
Ridge Assault, Relay Core and Concourse. Save all changes. Use **File > Build Game...**
outside the project. Move the entire Windows folder or serve the Web output via **Preview**;
upload the generated itch.io ZIP unchanged. Keep required dependencies, attribution and
notices. Quit closes the Windows Player; Web Quit stops play and asks for reload rather
than closing the tab. Check gamepad recognition and pointer lock on the intended host.

See [Build and distribute a game](user-guide/USER_MANUAL.md#17-build-and-distribute-a-game) and
the [guide index](user-guide/README.md).
