# Cinder Relay — Solo campaign and Local Versus

In **New Project...**, choose **Cinder Relay**, give the copy a name and click **Create**.
Open `assets/scenes/entry.json`, press **Play** and click the Game image. **Begin Campaign**
starts Outpost. **Mission Select** lets you visit any mission. Choose **Local Versus** to
play a two-player match on one screen. The project is by Mohammadreza Abolhassani / Moe Magic Games.

The graphics examples below refer to the v2.3 project. Opening an older working
copy does not add new art to it. Make a separate project to compare versions;
don't overwrite a campaign you want to keep.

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

These are the defaults. **Controls and Audio** and **Graphics** open the normal settings
panels. After rebinding, use the live HUD legends for your current controls. In
**Mission Select**, cycle **Difficulty** or switch **Hit flash** off to keep directional
damage text without the solo red wash. Preferences carry forward into the next mission.
The engine's reduced-effects option takes priority in both solo and Concourse.
The capture click engages look without firing. Escape releases mouse look. After changing
focus, release buttons, center the sticks and click Game or press Start again. In a browser
you must also click **Start Game** after loading. If mouse look won't engage in an embedded
frame, use a standalone supported browser with pointer lock. This is a desktop FPS;
there is no supported two-thumb touch scheme.

## Choose your approach

**Standard** is the default. **Assist** limits opponents to single shots with a longer
reaction window, less accurate aim and no squad radio. **Tactical** shortens that
window and tightens aim and burst spacing. Changing difficulty doesn't add health:
the operator has six points and a guard takes three hits. Directional damage text
refers to the direction from which the shot arrived, not the enemy's current position.
Read the opening briefing and acquire look at insertion. Moving, jumping, interacting
or firing deploys you and activates the patrols. This peace lasts only until your
first action; it does not reset when you stop or recover.

Look for two tall cyan aerials beside a lever. Using the optional cutoff breaks radio
coordination for the rest of that run and reduces incoming pressure. Every guard can
still see you and investigate nearby gunfire. Extract after a cutoff to earn the
**Signal** ribbon for that mission. Enemy reloads are a chance to change lanes.
If you lose sight behind solid cover, move quietly instead of firing at the wall:
patrols can search your last known position, but cannot track your new hiding place.

## Restore the valley

Follow the amber road and the radio messages from Ives and Mara. The upper-right display
gives direction and distance to the next objective. Use **E / Face North** when a prompt
appears. The nearest eligible switch needs a clear line and sufficient proximity, not
a perfectly centered reticle. Complete the switches in order, then reach the cyan exit.
Outpost has three guards. Ridge and Core each add a fourth flanking guard. Eliminations
are never a switch or extraction prerequisite.

1. **Outpost** (`default_scene.json`). Follow the cut through the hill to the canopy.
   Restore the pump. The service road and shallow ditch meet before the flag behind the
   shelter. Pass it to secure the checkpoint, start the transmitter beside the tower,
   then reach the cyan pad. The twin aerials in the ditch mark the optional radio.
   The checkpoint cannot substitute for a switch.
2. **Ridge Assault** (`ridge_assault.json`). Restore the lower line by the twin ducts.
   Climb the painted switchback past the checkpoint. The low service track and upper
   shelf meet near the receiver. The upper shelf is exposed to long-range fire; the
   lower track crosses the reserve patrol. The cutoff is west of the flag. Restore
   the high relay and descend to the cyan gate.
3. **Relay Core** (`relay_core.json`). Charge the bus, follow the transfer ramp and open
   the coolant valve. The radio lies on a side loop behind the fuse wall. Cross the
   gallery and synchronize the core. Escort the pulse from the vault through the two
   lift arches in sequence. Each bar turns cyan when linked. Finish on the glowing
   pad beyond the second arch. Waiting on the pad cannot replace that crossing.

Press **P / Face East** to pause and choose Resume or Main Menu. At Results, **Next**
advances to the following mission where available; **Replay** starts this mission again.
Opening Results directly, without a matching completion, does not award a victory.

## What survives defeat or reload?

- **Defeat during a mission:** you recover at the current checkpoint with six Health.
  Resolved switches and defeated guards stay resolved for this attempt.
- **Returning later:** wait for **Saved** after a switch or debrief. **Continue** opens
  the saved chapter. **Mission Select** shows partial progress, completion or the best
  completed difficulty and Signal ribbon. Both enter at
  the mission entrance with saved switches restored. Reload respawns guards; the save
  contains no position, checkpoint pose, health or ammunition snapshot. A saved
  radio cutoff stays cut. The lift transfer itself is an in-world sequence, not a
  persistent switch; after a cold Continue, carry the pulse through both arches.
- **Extraction:** the debrief records completion and clears only that mission's partial
  switch count and current radio cutoff. Other missions retain their progress. After all three, the start button
  can read **Play Again**.

Solo progress uses slot 1, project schema 2. Schema 1 saves retain their original
campaign flags and partial switch counts with Standard difficulty and the default
hit flash. Conversion happens only on the next save. Older copies with saving disabled are not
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
The direct lane gives both players an immediate view of each other. Sidestep behind
the striped screen to break sight, or take the stairs for an elevated angle. Each
half shows its own fire/reload, resume or rematch prompts.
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

## Tune the industrial look

Follow the power line across the campaign. In Outpost, overhead cables connect the
sunlit cut gate to the pump. In Ridge Assault, two pressure lines climb toward the
receiver. In Relay Core, overhead louvers break up the skylight; lit panels and
red work lamps mark the machinery. These details help you read the route. They
are not extra switches or guaranteed cover. Follow **amber** for work still to
do and **cyan** for the exit.

Try one change on a copy:

1. Open `assets/scenes/relay_core.json` in Edit. Select **Main Camera**, open
   **Camera > Look and post** and pin the original look with **Pin A**.
   Compare in **Game**, not the free Scene camera.
2. On the **Industrial** look, lower **Exposure** slightly, then lift **Shadows**
   to keep dark uniforms distinct from the machinery. Press **Hold A** to compare.
   If using an already attached Local Designer instead, ask: “Make only this
   Camera a little darker. Keep the guards readable. Leave my HUD and
   controls alone.” Check the proposed target and fields before approval.
3. Inspect **West bus status** and its shared `cinder-console.material.json`.
   To adjust just this panel, **Save As** a separate Material and assign it in
   **Mesh Renderer**. Emission brightens its surface; it does not light a nearby
   wall. For spill, inspect **Emergency lamp 1**. Compare with bloom off so the
   route doesn't depend on a halo.
4. Save and reopen the copy. In Play, approach the bus and turn toward the
   gallery. Check for readable prompts, a distinct enemy outline and a clear
   reticle when firing. Repeat at your target quality in Windows and Web.
   Undo a Scene edit if it obscures the route; this doesn't delete a saved
   Material file. See the [graphics workshop](../GRAPHICS_WORKSHOP.md).

In Concourse compare **Ember camera** and **Ice camera**. Their separate Daylight
looks give opposite warmth cues. Adjust just one Camera and compare both halves
at the same positions. Its grade should not tint the other HUD or view. A spark
on a shared wall, by contrast, belongs in every view that can see the impact.

### Follow a shot

In Outpost, compare the timber **Switchback shield**, an exposed metal section
of the shelter and a stone end wall. Look for short-lived chips or sparks, dust
and a contact mark. Listen for the corresponding impact. Fire again and reload:
`assets/scripts/receiver.lua` drives decorative bolt, magazine and support-hand
motion from accepted shots and remaining reload time. Keep the native weapon
and muzzle fixed when editing these children. **Reduced Effects** suppresses
this extra movement and the scripted impact bursts. Reload timing doesn't change.

For a reusable example inspect **Ember - last surface hit** and
`assets/scripts/impact_bank.lua`. Its API 31 script checks
`c:get_firearm_status(weapon)` for a new `shot_revision`. A blocked shot without
a damage target can supply `impact_object`, `impact_point` and `impact_normal`.
Skip placement if the object is invalid or the normal is absent. The real muzzle
hit can differ from the center of the view. The script uses explicit stone and
timber object references; other eligible hits use the metal response. Changing
a Material's color does not change this mapping. Each weapon reuses one world
mark for up to 1.65 seconds, not a permanent bullet-hole texture.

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

## Reuse squad tactics and feedback

With a valid Nav Agent, Perception, Agent State Controller and Ranged Combat rig, call
`c:set_squad_tactics(actor, skill)` from a running Lua API 30 FixedUpdate, Update or
LateUpdate. Pass integer 0 (original controller), 1 (Assist), 2 (Standard) or 3 (Tactical).
It returns the normal navigation result and optional reason. A `queued` change applies
at a fixed boundary, not during the call. Set it once per actor, not every frame.
The choice belongs to this Play session; it doesn't rewrite the authored components.

Give each actor a distinct home, patrol and firing pattern. Supply up to eight
**Ranged Combat > Reposition Points** in world coordinates on the baked surface, some
shielded and some with a useful firing angle. Guards prioritize short reachable
withdrawals, avoid occupied sites and use teammates' personal observations of common
authored targets within 17 metres. Sound reports are approximate positions of accepted
shots within 18 metres or the shorter perception range. Reports expire with the
controller's Lost Sight interval (sooner for sound); they are not permission to fire.
Only current personal sight can start an attack. Firearm spread, range, cadence,
obstructions, ammunition and hit resolution remain in force.

Inspect `c:get_ranged_combat_status(actor)` for the state, last reported navigation point,
observation age and reason (`investigate`, `reinforce`, `search`, `flank`, `withdraw`,
`hold_fire`). Ordinary Perception remains personal. API 30 also supplies the optional
`incoming_direction` vector in `c:get_hit_reaction_status(actor)` for impacts with
known travel direction. During a gameplay update, `c:get_input_device()` reports
`KeyboardMouse` or `Gamepad` from authorized gameplay activity, not controller identity.
`c:get_binding_hint("Interact")` returns the first effective binding label for that
family, falling back to another mapped source or nil for an unknown action. In a
two-view game `P2:` asks only for a gamepad label. These are display hints, not
another path to drive input.

## Reuse split-screen in your project

Open Concourse and inspect its two Camera/Character pairs. Each active **First Person View**
references a distinct Character; each Character Motor uses **FirstPerson** and points back
to that Camera. Only the left Camera is Primary. The HUD uses one Canvas with separate
left/right rectangles. The central Audio Listener and distinct 2D cues serve both views.

`assets/scripts/concourse.lua` uses Lua API 30. It checks `P1:Ready` and `P2:Connected`,
routes player actions through runtime prefixes such as `P2:Jump` and calls
`set_local_controls_enabled(false)` during preparation. The script owns the timer,
center hold and scoring. It reloads the same declared Scene for a fresh round, carrying
the score via a transient level result. See [Local split-screen](USER_MANUAL.md#local-split-screen)
for the authoring rules. Editor **4 Split** is a separate workspace feature.

## Publish

In **Window > Build Settings**, keep all six Scenes: Entry (startup), Outpost, Results,
Ridge Assault, Relay Core and Concourse. Save all changes. Use **File > Build Game...**
outside the project. Move the entire Windows folder or serve the Web output via **Preview**;
upload the generated itch.io ZIP unchanged. Keep required dependencies, attribution and
notices. Quit closes the Windows Player; Web Quit stops play and asks for reload rather
than closing the tab. Check gamepad recognition and pointer lock on the intended host.

See [Build and distribute a game](USER_MANUAL.md#17-build-and-distribute-a-game) and
the [guide index](README.md).
