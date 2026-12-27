# Windwake Courier — Campaign and game tutorial

A storm has broken the mechanisms that protect the sky islands. As the courier, carry
Mira's wind vane to the workshop, follow the Ironjaw crew into the quarry and help Ivo
and Nia restore the weather engine. This sample is by Mohammadreza Abolhassani / Moe Magic Games.

Choose **New Project > Windwake Courier** and make a writable copy outside the installation.
Open `assets/scenes/main_menu.json`, press **Play** and click **Game**. Use **Level Select**
to try any chapter without resetting progress. **New Game** asks to erase saved progress
before starting Sky Orchard. Prefer **Continue** for a saved run.

The former **Ultimate Platformer** template retains its `UltimatePlatformer` directory
and existing game identity in the source project. Older personal projects are not replaced
by an editor upgrade. Use the current template to follow this tutorial.

## Ten chapters

The table follows **Next** on Results. Each file is under `assets/scenes/`. The four
climbs each offer three optional Gems. The other chapters have their own goals.

| Chapter | Route and objective | Scene |
| --- | --- | --- |
| 1. Sky Orchard | Cross the terraces and ferries, pass the machinery and climb to the wind vane. | `gameplay.json` |
| 2. Workshop Rally | Deliver the vane via Orchard Road, Service Yard and Ridge Return. | `workshop_rally.json` |
| 3. Quarry Escape | Carry the core out of the mine. Follow the cave lamps, dodge the boulder and jump the cut spans. | `boulder_run.json` |
| 4. Lantern Marsh | Take Ivo's ferry and the canal shuttle through the stilt village to the lock house. | `lantern_marsh.json` |
| 5. Reedwater Rally | Carry the glass valves from Quayside over the Canal Bridges to High Lock. | `reedwater_rally.json` |
| 6. Floodgate Escape | Outrun the advancing flood and jump the sluice cuts with the turbine plans. | `floodgate_escape.json` |
| 7. Clockwork Foundry | Time the freight conveyors and forge lift to recover the regulator. | `clockwork_foundry.json` |
| 8. Ashrail Rally | Race from Railhead through Transfer Yard to Smelter Row with the regulator. | `ashrail_rally.json` |
| 9. Ironjaw Pursuit | Escape the runaway drill on the service rails. Watch for loose ore and broken spans. | `ironjaw_pursuit.json` |
| 10. Stormspire | Ride the sails, stomp the Ironjaw Foreman and enter the weather engine. | `stormspire.json` |

## Explore the graphics

In a v2.3 graphics copy, compare these examples in **Game**. Stop Play
before editing. Use **Save As** in Materials and assign the copy to one
object to avoid changing every use of a shared surface.

- **Sky Orchard:** compare the Camera's Fantasy look with the Harbor look
  in **Lantern Marsh**. Adjust Breeze on the Orchard Camera and watch the
  marigolds. The distant packet ferry moves independently of the breeze.
- **Lantern Marsh:** select `Flooded reedbed` and inspect
  `assets/materials/windwake/mirror.material.json`. Try changing the wave
  heading. The horizontal water uses AlphaBlend; the name does not imply
  a second Camera rendering the town.
- **Workshop Rally:** inspect `Grounded wheel trail` under a kart.
  `assets/scripts/windwake/spray.lua` waits for at least two grounded
  wheels and 5 m/s of forward or reverse speed before emitting dust.
- **Stormspire:** `Stomp gauges` uses `assets/scripts/windwake/pressure.lua`
  to tint three indicators from the Foreman's actual Health. Reduced
  effects skips the spark burst, not the indicators.

See [Materials](../MATERIAL_FORMAT.md) and [Camera looks](../POST_AND_LOOKS.md)
to reuse these techniques without changing the course scripts.

## Default controls

| Where | Keyboard | Standard gamepad |
| --- | --- | --- |
| Navigate / confirm / Back | Arrows / Enter / Escape | D-pad / Face South / Face West |
| Climb: move / turn camera | W A S D / left and right arrows | Left stick / right stick X |
| Climb: interact | E | Face West |
| Pursuit: steer | A / D | Left stick X |
| Climb or pursuit: jump | Space | Face South |
| Rally: accelerate / brake into reverse | W / S | Right / left trigger |
| Rally: steer / service brake | A and D / Space | Left stick X / Face South |
| Rally: recover | R | Face North |

Use **Settings > Controls and Audio** to inspect or rebind gameplay actions. The Guide
shows defaults. Jump and rally prompts follow the active action bindings. Closing
Controls and Audio or Graphics returns to Settings first. **Guide** has
six pages. **Quit** stops preview in the editor or closes the standalone Windows Player.
In Web, reload the page to play again after Quit.

### Touch-capable Web browsers

Use landscape orientation. Tap menu buttons, then use two thumbs in a stage:

- **Climb:** slide from the centre of MOVE. Slide TURN sideways to orbit.
  Tap JUMP to leap, or USE near the Orchard gate lever or Heart cache.
- **Pursuit:** slide DODGE sideways and tap JUMP. The courier runs automatically.
- **Rally:** slide STEER and hold GO. Let go of GO before holding REV to
  brake into reverse. BRAKE stops without reversing. Tap RECOVER to return
  to the last checkpoint.

This is experimental browser input, not a native mobile release. The 3D
campaign is intended primarily for desktop. In a writable copy, inspect
**Touch deck** and **Portrait hint**. Their Canvas Components start disabled;
`hud_presentation.lua` checks for browser touch capability and enables the
appropriate visuals only during ordinary play. The pads bind to the existing
gameplay actions, not separate touch-only movement. The blocked-recovery
card keeps its ordinary menu buttons.

### Pace

Cycle **Pace** in Settings. **Standard** is the reference for values below.
**Assist** slows the patrol crabs, buys a longer pursuit start, improves healing
and adds a boost opportunity after gates 2 and 5. **Expert** accelerates patrols,
reduces healing, gives rivals those boost opportunities and makes pursuit grates
cost two hearts. This preference uses its own slot 2, schema 1. New Game resets
campaign slot 1 only. Unknown preference data is not overwritten.
After quick changes, **Saving pace** may stay visible briefly. Press Back once:
the menu finishes the pending save before returning home.

## Climbing and Gems

Sky Orchard takes you through Arrival, Terraced Gardens, Machinery, Ruined Ridge, Cloud Crossing
and Citadel Ascent. Use the checkpoint flags. Side paths lead back to the main route. For
Blue, try the western loop above the gardens. Keep climbing past the old Finish Garden to
the vane tower. In Lantern Marsh, use the side channel to reach the high hut
roof. At the Foundry, a blue strip shows the press has drawn back. Cross then
or weave on the opposite lane. At Stormspire keep the red Foreman underfoot
for three landings to unlock the engine. Stay on the last Results screen to
hear from the crew in three more text dispatches.

| Climb | Counted Coins | Designated boxes | Checkpoints |
| --- | ---: | ---: | ---: |
| Sky Orchard | 60 | 16 | 3 |
| Lantern Marsh | 15 | 7 | 3 |
| Clockwork Foundry | 16 | 7 | 3 |
| Stormspire | 16 | 6 | 3 |

Collect the counted Coins for **Green** and break the designated boxes for **Pink**.
Complete the counter, then reach and collect the Gem. Unlocking it is not a claim.
**Blue** is hidden and available from the start. Icons are dim while locked, brighter
when available and fully lit when claimed. Finishing a climb does not require Gems.

Three graphical hearts represent 300 Health. A partial heart uses the half icon; the
number gives the exact amount. A common hazard costs 50. In Orchard, a carrot restores
3 and a Heart restores 100, up to the cap. A pickup stays available at full Health.
Falling below the course is lethal. Recovery keeps the current attempt's collected
items, broken boxes and claims; Restart or Replay builds the world anew.

![Historical Orchard Arrival with three-Gem HUD and daytime sky](publication/orchard-arrival-v1150.png)

*Historical v1.15 Debug Player capture, 1536×864. It illustrates the Orchard HUD and
daytime sky before the current campaign, not the current course or an installed test.*

## Pursuits

Choose **Level Select > 03 Quarry Escape**. Release W/S: the courier runs automatically.
The camera looks back, so A and D always mean **screen-left** and **screen-right**.
Watch for **Move LEFT**, **Move RIGHT**, **GAP AHEAD** and **JUMP NOW**. Jump off the
last solid surface. Forward demand cannot carry you across a pit or through a crate.
The pursuer closes while you are blocked.

All three pursuits have two checkpoint refuges and **three hearts**. A normal hazard
costs one heart and gives brief protection shown by a warm tint. A shelter Heart restores one,
up to three. A pit or the physical pursuer can defeat you even with hearts left.
Recovery restores all three, resets the threat behind the refuge and gives you a
short head start. If a reset is blocked, use Restart or Main Menu.

| Scene | Runner / threat speed (m/s) | What to inspect |
| --- | ---: | --- |
| Quarry Escape | 7.30 / 7.61 | Watch the braces fall as the boulder passes. Collision and Rolling Visual both use a 5 m radius. |
| Floodgate Escape | 7.60 / 7.94 | Foam rises behind the moving flood front. Time the jumps over the lock cuts. |
| Ironjaw Pursuit | 8.00 / 8.355 | The drill tears up rail sleepers on a route with more frequent lateral warnings. |

In Edit, inspect **Character Motor Behaviour > Movement Basis > AutoForward** and
the linked **PathGuided** camera at 180°. The motor steers using the camera's heading;
collision and gravity determine actual progress. See [Auto-forward movement](USER_MANUAL.md#auto-forward-movement).

All three use `boulder_run_controller.lua`. The `boulder` reference means the current
physical threat, even in the other two chapters. The script projects the courier onto
the route, uses the achieved position to select warnings and waits for an acknowledged
reset after recovery. Keep each section's reset, refuge, arm and stop markers in order.
Test both normal recovery and a fallback to the start. For the boulder, keep its
centered child model, physical radius and roll radius in agreement.

## Rallies

Race Cobalt and Lime through **six ordered gates and the finish**. Wait for all three
drivers to sit and the three-second countdown to finish. Watch the HUD for place,
remaining distance, bends and missed gates. A missed gate requires turning back or
using Recover. You can finish in any place to advance the story.

- The left stick steers; its vertical axis is not an accelerator. S / left trigger
  first brakes, then reverses. Space / Face South is a brake, not a jump.
- **Thunder** boosts forward travel. **Star** removes the shortcut barrier for everyone.
  A rival can claim either first. Watch for the service cut after gate 2 in Workshop
  and Reedwater, or gate 4 in Ashrail. Rejoin the marked road and keep the gate order.
- **Recover** returns to a safe checkpoint or start position. Gate credit remains, but
  lost distance can cost a place. Restart or Replay starts a new race.

Open the Rally Kart in Edit. A Dynamic body and Box drive the chassis; four direct-child
pivots carry the wheels. Each driver plays SitDown and holds the pose with two hand
constraints. The human kart uses **Vehicle Input** in Pedals mode. The other karts use
**Vehicle Route Driver**. Each car owns its gate counter and recovery bindings.
`rally_race.lua` caps measured route progress at the next legal gate, then compares
finish frames. Joint first still earns a win. The score encodes place: 3, 2, 1 mean
first, second, third. See [vehicle authoring](USER_MANUAL.md#authoring-an-arcade-vehicle-introduced-in-v16).

## Saved progress and compatibility

Wait for **Progress saved** on Results before closing the game. **Replay** starts
the same chapter, **Next** follows the table and **Main Menu** returns home. Finishing
Stormspire shows the ending, not an automatic loop. Continue then selects the first
unfinished chapter if any; after a full run it revisits Stormspire. Directly opening
Results without a matching run does not award a completion.

- **Level Select** always offers ten chapters. It shows completion or best rally place,
  plus totals out of 10 chapters, 12 Gems and 3 wins. A later replay with fewer awards
  or a worse place does not erase your best result.
- **Continue** becomes available with meaningful saved progress. It starts a chapter
  from its entrance, not at a checkpoint. In-chapter positions and pickups are not
  snapshots on disk. Finish to bank awards. **New Game** resets slot 1 only after
  confirmation and a successful reset; **Cancel** preserves it.
- The game reads known project schemas **1–3** into memory and writes **schema 4** on
  recognized completion. Neither opening a save nor renaming the template rewrites it.
  Existing Sky Orchard, Workshop Rally and Boulder Run keys, earned Gems and Rally Win
  are retained. An old Workshop win also counts as best place 1. Quarry Escape still
  uses the `boulder_run` key. Unrecognized versions and fields are not silently reset.
- On a storage error use **Retry** / **Retry Progress**, or **Play Without Saving** /
  **Session Only** to proceed without relying on a save. Editor Play and standalone
  Player use separate saves. Browser saves are origin-specific; a new Preview port,
  private session or cleared site data may leave a save unavailable. New Project creates
  a fresh game identity. Manually copying the folder preserves its existing identity.

## Retained reusable Garden mechanics

The Orchard opening has a carrot trail, one-hit and three-hit crates, a Question crate
and a repeatable blue bounce pad. Try the stack near the Workshop. In Cloud Crossing,
the red crates warn when touched or bounced on. Move clear before the three-second
fuse; the neighboring crate can follow on a shorter delay.

Wood splinters on a terminal impact. A blue band marks reinforced timber;
the band and wood change color before the final hit. Metal shoes on the
road or in a chase instead mark **solid** obstacles. The copper-latched gate
opens as a unit when the Star is collected. The Star and gate have separate cues.
Use **Reduced effects** for less chip motion and brightness.

**Try an edit.** In your own template copy open Clockwork Foundry. Select the
first Hot press at Z -43, set its script's full-cycle `period` from 3.72 to 6,
save and enter Play. The light now stays blue longer because
`rig_response.lua` observes the press itself, not an independent timer.
Try crossing, stop Play and restore the period or keep your variant. Then
publish the copy using the Windows and Web steps below.

Question crates release three independent carrots. Collecting one does not remove its
siblings. The container expires after 30 seconds. Credit happens before the optional
pickup icon flies to the HUD. The blue bounce pad never grants box credit.

To reuse the recipes, instantiate the named `orchard_*.prefab.json` assets in a writable copy.
Keep the required unique collector name Character, configure an optional Canvas emitter by name,
and retain the dependency/provenance files when copying assets. Carrot is Kenney CC0; Question
Cube/Bouncer are Quaternius CC0. Shared Library tags describe art, not automatic game mechanics.

## Optional utility cache

On the east side of Ruined Ridge, approach **Utility lever**. The prompt shows
the default **E / gamepad West** action; use Controls to rebind Interact. Press once to animate
the lever and raise the gate. Holding the button does not repeat the activation.

Inside the side deck the Camera widens without changing orbit controls. The cannon turns orange
and gives a warning sound before a slow shot toward your earlier position. Dodge or jump onto
it to stomp it. Approach **Utility cache** and Interact to receive a Heart. It heals only when
needed and is not a Coin, objective box or saved Gem. The detour is optional; leaving restores
normal framing, and a new attempt resets the lever/cache.

Inspect the Character's Interactor, lever/cache Interactable, cannon Prefab Spawner and
`utility_projectile.prefab.json`, and Utility framing zone. The separate Utility Canvas owns the
prompt and `utility_cache.lua`; `utility_cannon.lua` owns firing cadence/area rules. Engine
Components own selection, physics, damage and camera pose. No C++ edits are needed to compose
these mechanics.

## Shared Gem variants

The existing green/pink objective prefabs now share `objective_gem_base.prefab.json`. Their paths,
claim policy, visual reference, collider, rotation, sound and expiry are preserved. The pink variant
overrides only its root name, model and particle colors. Inspect/edit through Asset Browser; if you
edit the base, explicitly preview and accept Refresh Base before saving affected variants.

## Citadel guard

Sky Orchard's **Citadel guard (green)** patrols around the rock on Citadel Island. Enter its sight to
draw it toward you; move behind **Citadel cover rock**, at `(15.5,3.6,-63.5)` between the patrol
points, until it physically blocks the guard's line of sight. There is no hiding/crouching button.
Stay on the opposite side or leave its leash and watch it return
home. It cannot see through solid cover or track an unseen live position. Side contact still hurts;
a descending stomp still defeats it. Other enemies, objectives, rewards and the workshop attendant
retain their existing behavior. The human-shaped workshop attendant one island back is friendly;
its raised-arm greeting is not pursuit, and it is intentionally neither damaging nor stompable.

In a writable sample, select the guard to inspect its Kinematic body, NavAgent Surface reference,
explicit Character perception target and two world-space patrol points. `citadel_guard.lua` only
fades Idle/Walk from achieved movement. Native navigation owns pose; the controller owns route
intent; existing Components own combat. The Character's origin is above its feet, so the sensor's
target offset `(0,-0.95,0)` records a point near the walking surface for pursuit.

Select **Citadel Navigation Surface** to see its bounds in Scene view and the declared
`assets/navigation/citadel.nav.json`. Moving the solid rock or changing the profile makes that bake
stale: Stop, **Bake Navigation**, Save, then Play or Build. Failed/cancelled bakes preserve the old
file. Undo restores a reference change, not previous external bake bytes. No compiler is required
for normal users. See [navigation authoring](USER_MANUAL.md#navigation-guards-v18).

## Workshop attendant

Sky Orchard has a friendly, nonblocking attendant on the workshop island. It alternates
Idle/Walk along a short safe route and greets a nearby player once, rearming after the player
leaves. The nonlooping greeting's `hello` marker plays a quiet existing chime. It has no collision,
health, objectives, rewards or effect on level completion. Existing player animation remains glTF.

In your writable sample copy, open Sky Orchard and select **Workshop attendant**. Mesh Renderer
uses the project-owned CC0 Worker_Male_Moe4 FBX; Animator and Animation State Controller share the
same object. Inspect Idle, Walk and Greet (the asset's exact `CharacterArmature|Victory` clip),
the moving Bool/speed Number/greet Trigger, ordered transitions and marker at 0.35. Play/Stop
starts a fresh controller; Edit retains authored defaults. `workshop_attendant.lua` owns route,
player proximity and sequence-deduplicated feedback, not the native engine. For an ordinary prefab,
clear its outside-subtree player property before capture, then reassign the player on each instance.
Do not use it as a runtime-spawnable actor. See [controller authoring](USER_MANUAL.md#author-a-small-animation-state-controller).

The source pack's original FBX exceeds four influences on 92 vertices and is not the supported
sample model. The distinctly named derivative has reproducible strongest-four conversion and
preserved CC0/source notices. Add to Project carries those records; do not replace it with the
over-limit original or discard the provenance to make a build pass.

## Build a smaller Orchard

The rest of this tutorial takes apart **Sky Orchard** one system at a time. Keep a
reference project and a second writable learning copy. Start by reproducing one
crossing, a pickup and a checkpoint. Keep the sample's saved declarations for full
campaign tests. The example positions below are local to identity groups and rounded;
use the actual project for complete dependencies, later stages and exact transforms.
See the [User Manual](USER_MANUAL.md) for general editor operations.

![An independently created Ultimate Platformer copy displayed in the editor](publication/installed-sample-help-v0126.png)

*Historical v0.12.6 developer-host capture of the old template. It shows Help over
a stopped Game view, not the current course.*

## Table of contents

1. [Prepare the project and assets](#1-prepare-the-project-and-assets)
2. [Organize the gameplay Scene](#2-organize-the-gameplay-scene)
3. [Build the islands and route](#3-build-the-islands-and-route)
4. [Build the player and follow Camera](#4-build-the-player-and-follow-camera)
5. [Light and color the course](#5-light-and-color-the-course)
6. [Create Coins and healing hearts](#6-create-coins-and-healing-hearts)
7. [Add hazards and patrol enemies](#7-add-hazards-and-patrol-enemies)
8. [Build reversing ferries and physics puzzles](#8-build-reversing-ferries-and-physics-puzzles)
9. [Author the HUD and result screen](#9-author-the-hud-and-result-screen)
10. [Wire the project gameplay controller](#10-wire-the-project-gameplay-controller)
11. [Add sound and repeated sparks](#11-add-sound-and-repeated-sparks)
12. [Create the Main Menu](#12-create-the-main-menu)
13. [Build and play the complete game](#13-build-and-play-the-complete-game)
14. [What to reuse in your next game](#14-what-to-reuse-in-your-next-game)

## 1. Prepare the project and assets

Use **New Project > Windwake Courier** twice. In your reference copy, open
`assets/scenes/gameplay.json`. In your learning copy, create a New Scene and Save As
`assets/scenes/orchard_practice.json`. Keep the startup and campaign Scenes intact.
Use the same project-relative model, image, Material, audio, prefab and Lua paths.
This way the lesson starts with working assets, notices and Input Actions.

### Stompable crates, enemies and Heart contents

Inspect the one-hit, multi-hit and carrot reward crates near the Orchard opening.
Use **Asset Browser** to instantiate `orchard_ordinary`, `orchard_multi` and
`orchard_reward`. Follow [the Component steps](USER_MANUAL.md#reusable-platformer-interactions)
to compare top contact, bounce, final break and optional contents. Test the carrot
bundle only after creating the uniquely named, recovery-capable `Character`.

For an alternative reward, `reward_heart.prefab.json` uses `spawned_heart.lua` with
`amount = 100`. Trigger Stay permits collection after later damage. It does not revive
a depleted character or consume the Heart at full Health. The uncollected Heart
expires after 20 seconds. On collection the visual retires first; feedback lasts another
second. It is not a Coin, a counted box or a Gem.

### Optional runtime Gem dispenser

For a separate exercise, create a trigger pad with **Prefab Spawner** referencing
`assets/prefabs/reward_gem.prefab.json` and a live limit of one. Bind the `player`
reference on `gem_dispenser.lua` to your Character. `spawned_gem.lua` handles
collection; the native Destroy After Time supplies expiry. This older example
remains as project assets, not a current Orchard objective or the Hidden Blue Gem.

### Asset map

All model paths below begin with `assets/models/Ultimate Platformer Pack - Dec 2021/` unless stated otherwise.

| Use | Model/source |
| --- | --- |
| Character | `Character/glTF/Character.gltf` |
| Main Garden | `Modular Platforms/Single Cube/glTF/Cube_Grass_Single.gltf` |
| Other islands | `Cubes/glTF/Cube_Grass_Single.gltf`, `Cube_Dirt_Single.gltf`, `Cube_Bricks.gltf` |
| Bridges | `Level and Mechanics/glTF/Bridge_Small.gltf` |
| Pickups | `Powerups and Pickups/glTF/Coin.gltf`, `Heart.gltf` |
| Animated spike bed | `Level and Mechanics/glTF/Hazard_SpikeTrap.gltf` |
| Saw | `Level and Mechanics/glTF/Hazard_Saw.gltf` |
| Enemy | `Enemies/glTF/Crab.gltf` and `Enemies/glTF/Enemy.gltf` |
| Movable crates | `Cubes/glTF/Cube_Crate.gltf`, `Cube_Bricks.gltf` |
| HUD hearts | `assets/images/health/whole.png`, `half.png`, `empty.png` |

This player uses the supported glTF variant; do not migrate its animation setup for the NPC example.
Other FBX files must independently meet the bounded importer contract; GLB remains unsupported.
Preserve the Quaternius CC0 notice. Audio provenance and selected WAVs are documented in the
project's sound palette.

## 2. Organize the gameplay Scene

Use Hierarchy **+ Create** and Inspector naming to build this logical structure. Group objects stay at zero position/rotation and unit scale.

```text
Environment
├── Islands
├── Bridges
└── Props
Gameplay
├── Coins
├── Hearts
├── Hazards
└── Enemies
Lighting
Character                         root: physics owns its pose
└── Animated Character Visual
Character Follow Camera           root: independent orbit
Moving Platforms - garden ferry   root: Kinematic
└── deck visual
Moving Platforms - workshop ferry root: Kinematic
└── deck visual
Physics props                     individual Dynamic roots, not one parent group
Audio
Project Gameplay HUD              Canvas
Blocked Recovery Canvas           Canvas
```

**Engine requirement:** Character, Dynamic and Kinematic owners remain roots. **Sample
choice:** Coins, Hearts, Hazards and any trigger-only enemies are groups because the
project registers direct children. Keep solid patrolling actors as independent roots.
Do not add intermediate groups under the registered ones without adapting the script.

Use **Layout > 4 Split** for alignment and **2 by 3** to compare Scene and Game. Keep one
primary Camera. Leave `game_controller.lua` disabled in the practice Scene until all
required references exist. For the later campaign wiring exercises, work with the
complete sample Scene in the learning copy.

## 3. Build the islands and route

We will move north (negative Z) from Garden to Orchard, east into Workshop, then north again to Citadel. The ferry gaps make the route more than a flat collection field.

For each island, add Mesh Renderer, assign the model, then add a nontrigger Box Collider and **Static** Rigid Body. [Collider dimensions](USER_MANUAL.md#9-physics-and-character-gameplay) are local; Transform scale multiplies them.

| Island | Position | Scale | Local Box size |
| --- | --- | --- | --- |
| Garden Island | `(0,-0.5,-4)` | `(10,0.5,12)` | `(2.18,2,2.2)` |
| Orchard Island | `(-0.824,-0.5,-37)` | `(6,1,5)` | `(2,2,2.17)` |
| Workshop Island | `(15.56,-0.5,-35.694)` | `(5,1,6.892)` | `(2,2,2)` |
| Citadel Island | `(15,2.6,-63)` | `(6,1,6)` | `(2,2,2)` |

Use zero rotation, centered colliders, friction 0.9, restitution 0. Garden/Orchard use grass, Workshop dirt, and Citadel bricks. Do not assume a glTF cube is a unit cube: the supplied models and collider sizes are why these scales produce the intended course.

Add these route pieces under Environment:

| Piece | Position / rotation / scale | Collision |
| --- | --- | --- |
| Orchard arched bridge | `(8,0.5,-37)` / zero / `(0.85,0.35,1)` | Bridge_Small; five fitted Static deck segments on a separate unit root. |
| Workshop high exit ledge | `(15.705,1.55,-40.542)` / zero / `(2.87,1.55,1.5)` | Bricks, Box `(2,2,2)`, Static. |

Garden retaining walls, a low step, the lower floor segment, trees, bushes, rocks, a chest, a tower, and the final flag complete the supplied composition. Add these after the core route works. Use the reference Scene's named objects to copy the arrangement, not to infer that every decoration needs a collider. For example, a visual-only tree does not become solid automatically.

Checkpoint: in Scene view, select each island and press F. Turn on Colliders and inspect the landing surfaces and gaps. The bridge should connect Orchard and Workshop; do not test the ferry gaps by trying to make the character jump them before adding the ferries.

## 4. Build the player and follow Camera

### Character root

Create `Character` at `(0,1,6)`, rotation zero, scale one. Add Components in dependency order:

| Component | Settings |
| --- | --- |
| Collider | Capsule, radius 0.5, total height 2, center zero, nontrigger, layer 0, mask 65535. |
| Character Controller | Mass 70; Maximum Push Strength 500; Gravity Factor 1; Maximum Slope Angle 50°; Maximum Step Height 0.4; Floor Stick Distance 0.5. |
| Character Motor Behaviour | Move Speed 4; Turn Speed 120°/s; Jump Speed 5.5; Movement Basis FollowCamera; Movement Camera = Character Follow Camera. |
| Health | Maximum 300; Starting 300. |
| Respawnable | Automatic on depletion; delay 0.7 seconds; restored Health 300. |

This is a native capsule character, not a Dynamic rigid body. Its push strength lets the climbing crate move deliberately. Test basic support and movement before adding hazards.

### Visual and animation

Create a direct child `Animated Character Visual`. Assign `Character.gltf`, set local position `(0,-1.031,0)`, scale `(0.72,0.72,0.72)`, and add Animator with `Idle`, Play On Start, Loop, speed 1.

On the root, add **Character Animation Behaviour**:

| Field | Value |
| --- | --- |
| Grounded Idle Clip | `Idle` |
| Grounded Move Clip | `Run` |
| Airborne Clip | `Jump_Idle` |
| Jump Takeoff Clip | `Jump` |
| Landing Clip | `Jump_Land` |
| Movement threshold | 0.1 |
| Transition duration | 0.15 seconds |

The root owns movement; the child owns rendered animation. That split lets the controller retain a stable upright capsule while the model animates. See [Animation](USER_MANUAL.md#10-animation).

### Follow Camera

Create a root with Primary Camera (FOV 66, near 0.1, far 180), Audio Listener and native
**Follow Camera**. Target Character, choose Orbit, Heading 0, Distance 7.55, Height 4.38,
Look At Height 0.71, Turn Speed 120 and Position Half-Life 0.08. Do not attach `orbit_camera.lua`
to this Camera. The Character Motor selects **FollowCamera** basis and this Camera.
One native fixed heading consumes Turn; post-LateUpdate damping affects only presentation.

Select the Camera to inspect its frustum guide, then inspect Game view. Check turning while idle,
movement in the new heading, jump and checkpoint recovery snap. Stop reveals the unchanged Edit pose.

## 5. Light and color the course

Create `Course Light` under Lighting, rotation `(-52,-32,0)`: Directional, color approximately `(1,0.96,0.88)`, intensity 1.5, ambient 0.12, Lighting Enabled and Cast Shadows on.

Add `Course Sky Environment`: zenith `(0.10,0.24,0.55)`, horizon `(0.64,0.76,0.92)`,
ground `(0.08,0.10,0.14)`, background intensity 1 and PBR lighting 0.35. Assign
`assets/images/kenney-skyboxes-day/skybox-day-2048.png` as the equirectangular
background with yaw 20°. Start with the sun and sky before adding local accents.

Use the supplied reusable Materials through [Materials](USER_MANUAL.md#7-materials-and-textures):

| Asset | Sample purpose |
| --- | --- |
| `platformer_coin_metal.material.json` | Metallic 0.086, roughness 0.324, warm emission 0.33; Coins also use gold renderer tint. |
| `platformer_heart_glow.material.json` | Red base `(1,0.025,0.055)`, metallic 0.1, roughness 0.2, red emission intensity 0.65. |
| `platformer_boundary_matte.material.json` | Rough dielectric when a matte boundary surface is wanted. |
| `platformer_far_boundary_glass.material.json` | Available transparent surface; an asset's existence does not mean every current object uses it. |

Do not turn every imported model into the same override Material: empty Material identity preserves the original model's section colors. Evaluate glow using Balanced/Quality, since Performance disables bloom.

## 6. Create Coins and healing hearts

### Build one Coin, then duplicate it

Create `Route Coin 01` directly under Gameplay/Coins at `(0,1,-13)` with uniform scale 0.6. Add Coin.gltf, the coin Material, and tint approximately `(1,0.851,0.2)`.

Add a trigger Box Collider, center zero, size `(1.4,1.4,0.5)`, layer 0/mask 65535. Attach coin_spin.lua with Number properties:

- `degrees_per_second = 45`

The spinner reads rotation speed. The controller resolves explicit Objective Counter membership; Coins have no score or expiry policy. Old unused score metadata may remain in copied Coins without affecting gameplay.

Add Particle Burst: count 8, lifetime 0.7, speed 2.4, spread 80°, gravity 3.5, sizes 0.16→0.02, start RGBA `(1,0.55,0.08,1)`, end `(1,0.15,0.02,0)`, emission 3, seed 9099.

Duplicate the Coin under **Coins**. For a ferry approach, use `(0,1,-13)`, `(0,1,-15)`
and `(0.95,1.5,-33.95)` for the first three route markers. Add counted Coins to
the Script Objective Counter explicitly. Duplicating an object does not decide whether
it belongs to an objective. Test the last pickup and compare the HUD total before and
after a checkpoint recovery.

### Healing hearts

Create two direct children of Hearts at `(4,1.4,-34)` and `(18,4.6,-58)`. Use Heart.gltf, scale 0.8, white tint and the heart glow Material. Add a trigger Sphere radius 0.8, center zero. Attach coin_spin.lua with `degrees_per_second = 55` and `amount = 100` (Number).

Their Particle Burst uses count 12, lifetime 0.65, speed 1.8, spread 80°, gravity 3.5, sizes 0.13→0.025, start `(1,0.08,0.19,1)`, end `(1,0.28,0.12,0)`, emission 2.

Hearts do not award Coin score or reduce the Coin objective. The controller consumes one only when native healing returns `queued`. A full-health player leaves it in place; Trigger Stay lets it become useful after later damage. A depleted player cannot be resurrected.

## 7. Add hazards and patrol enemies

Place trigger hazards directly under Hazards. Each stores Number `amount = 50`.
The player controller applies one consequence on entry. Solid patrol actors instead
use physical contact and native damage, not this trigger recipe.

For a stationary hazard, attach item_data.lua solely to store `amount`. For moving hazards use hazard_patrol.lua, which computes a bounded out-and-back triangle wave.

| Object | Start position | `travel` Vector3 | `period` | `spin_speed` | `face_path` |
| --- | --- | --- | --- | --- | --- |
| Orchard sweeping saw | `(-3.7,1.24,-38.4)` | `(4.6,0,0)` | 8 | 0 | false |
| Workshop gate saw | `(17.55,3.92,-41.54)` | `(2.7,0,0)` | 10 | 0 | false |
| Citadel rolling danger | `(11,4.2,-64)` | `(8,0,0)` | 6 | 90 | false |

`period` is a full out-and-back cycle. For **Patrol Crab 1**, create a separate
Kinematic root with a solid Collider, Health 1, Stompable, Contact Damage 50 and
Breakable. Use `stomp_enemy_patrol.lua` with travel `(2.45,0,0)`, period 8,
`face_path = true`, `spin_speed = 0` and `hop_height = 0.38`. Compare the same
script on Patrol Crab 3 with zero hop. The green Citadel guard uses a Navigation
Surface instead. Avoid a second damage script on any of these actors.

### Spike beds

Of the six named beds, 1, 2, 5 and 6 use the animated spike trap. Start with beds 1
and 2 near `(-5.42,0.5,-36.2)` and `(0.35,0.5,-41.2)`. Add Animator, choose
`SpikeTrap_Activate`, Play On Start and Loop, with playback speeds 0.65 and 0.85.

Use a trigger Box centered `(0,0.4,0)` and size `(1.8,0.8,1.8)`. **The entire bed remains dangerous even when spikes retract.** The animation is visual; no animation event disables its collider. Explain that rule to players through placement/readability rather than claiming timed safe intervals.

### Saw visuals and fall boundary

The saw root carries a trigger Box centered `(0,0.4,0)`, size `(2,1.5,0.4)`, plus patrol logic. Add a child `Spinning blade visual` with Hazard_Saw and spin_visual.lua; use speeds 240 and -210 for the two blades. Root travel and local blade spin remain independent.

Create a nonrendered `Fall boundary - checkpoint recovery` at `(4,-10,-76)`, trigger Box `(144,6,213)`, with item_data.lua `amount = 5000`. Keep it directly in Hazards and later bind its explicit reference on the controller. It depletes Health to request recovery without a repeated ordinary hurt cue.

Do not add native Damage On Trigger/Collectible writers on top of this controller-based setup. The supplied game uses one policy owner.

## 8. Build reversing ferries and physics puzzles

### Ferry root and deck

1. Create an unrotated unit-scale root with solid Box Collider size (3,0.45,3), center zero.
2. Add Kinematic Rigid Body, friction 0.9, restitution zero.
3. Add a deck child at local zero, zero rotation, scale (1.5,0.225,1.5), using Cube_Default.
4. Add **Path Follower**, PingPong, Play On Start. Do not also attach a script target writer or
   Kinematic Motion Behaviour.

| Ferry | Initial root | Inline points | Speed |
| --- | --- | --- | --- |
| Garden | (0,0.25,-17) | (0,0,0), (0,0,-14) | 2.15 |
| Workshop | (15,3.15,-44) | (0,0,0), (0,0,-12.5) | 1.95 |

Points are offsets in the captured starting frame. Native physics supplies motion/carrying; the
Character is not parented to the ferry. Check boarding, reversal and dismounting at both shores.
The optional eastern carousel retains its separate native Kinematic Motion recipe.

### Heavy-crate climb

Create a Dynamic root at approximately `(17.65,1.2,-37.83)` with Cube_Bricks, scale 0.7, Box `(2,2,2)`, Mass 45, Friction 0.65, Restitution 0.1, Gravity Factor 1. The resulting crate is 1.4 units high.

The high Workshop exit is about 2.6 units above the floor. With jump speed 5.5 under ordinary gravity, the crate provides an intermediate height instead of making the ledge a direct jump. Maximum Push Strength 500 allows deliberate pushing; test the actual collision/ledge arrangement rather than relying only on this height estimate.

Compare the light wooden crate at `(13.5,0.95,-31.68)`: scale 0.45, Box `(2,2,2)`,
mass 1.2, friction 0.2, restitution 0.1. Neither loose prop is a counted breakable.

## 9. Author the HUD and result screen

For the rest of the tutorial, open `gameplay.json` in the learning copy. Inspect the
[Canvas layout](USER_MANUAL.md#13-canvas-menus-and-huds) on `Project Gameplay HUD` and
`Blocked Recovery Canvas`, each at 1280×720 reference resolution. Keep their GameObjects
active. UI visibility is separate from object activity.

### Compact objectives and graphical hearts

Do not add a broad HUD backing panel or tutorial paragraph. Add coin/box Images from
`assets/images/hud`, adjacent compact `0 of 0` Text and Green/Pink/Blue images. Bind these plus
the player/counters/rewards to `hud_presentation.lua` on the Canvas. Use 46–52px icons and
24px counters near the bottom-left; reference positions are in the supplied Scene.

Create whole/half/empty groups, each with three direct Image children using the existing heart
PNGs. Bottom-right anchors (1,0), Y 45, X -180/-125/-70, size 48 give three overlapping choices
per slot. The HUD divides maximum Health by three: 100 points per whole heart on a
climb, one per pursuit heart. Any positive partial fill uses the half image. The script
reads projected Health and committed counters/claims; it never awards objectives.

Bind `warning_text`, `result_canvas`, `result_text` and optional `pursuer` too. All required
property names are present in the supplied Canvas; optional counter/reward/path references use
None rather than omitted properties. Gem opacity is 0.20 locked/requested, 0.65 spawned, 1.00
claimed. Failed/lost stays dim with an exceptional warning; ordinary play shows no raw state line.
The offline icon source notes explain CC0 mesh provenance; players need no Python.

### Blocked recovery versus Results

Under Blocked Recovery Canvas add a centered backing Panel sized 800×360, color approximately `(0.025,0.04,0.065,0.96)`, order 0. Place `Project result` Text at `(0,-82)`, size 760×110, Font Size 20, order 1. Add Text-based Buttons `Restart` at `(0,30)` and `Main Menu` at `(0,110)`, each 310×58, Font Size 28, order 2. Use center anchors/pivot, appropriate hover/focus tints, and unique actions `Restart` and `MainMenu`. Set Blocked Recovery Canvas order 20 and initially disable its **Canvas Component**, not its GameObject; the HUD presenter reveals it only when recovery is blocked. Successful completion uses the separate Results Scene described above.

Attach result_action.lua to each Button:

| Button | String `target_scene` | GameObject `feedback_sound` |
| --- | --- | --- |
| Restart | `assets/scenes/gameplay.json` | Coin - pling |
| Main Menu | `assets/scenes/main_menu.json` | Coin - pling |

It requests a declared transition on valid release activation, including while simulation is suspended. The Main Menu target will exist by the final build stage. Do not attempt to preserve runtime health/score by writing back into Edit.

## 10. Wire the project gameplay controller

Inspect the API 24 `game_controller.lua` on Character in Sky Orchard.

1. **Membership.** Set `coin_group`, `heart_group`, `hazard_group`, `enemy_group` and
   `fall_hazard`. The first four register direct children at Start. Hearts and trigger
   hazards need a positive integer `amount`. Assign `coin_sound`, `heart_sound` and
   `damage_sound` to the corresponding Audio Source objects.
2. **Objectives.** Bind `coin_counter` and `box_counter` to the Script and Break counters.
   Bind `green_reward` and `pink_reward` to their Conditional Rewards. Keep the unique
   names `Hidden Blue Objective` and `Hidden Blue Gem` for the third claim.
3. **Recovery.** Check each Checkpoint trigger and the safe offset for its Character.
   `checkpoint_presentation.lua` observes the selected flag, base and light. The native
   Checkpoint owns the activation; the presenter does not replace it. A fall should restore
   300 Health without rebuilding previously collected Coins or broken boxes.
4. **Finish.** Assign `finish_trigger`, `relay_signal`, `relay_lights`, `repair_time`
   and `gatekeeper`. Leave the gatekeeper None except where required by the finale.
   The relay signal carries audio, particles and light. A valid arrival lights the repair
   before completion. Pending defeat cancels the finish; the script waits for committed
   Gem claims before requesting the Results Scene.

Collect a Coin, recover and verify it remains collected. Check full/depleted Heart rejection.
Finish with or without optional Gems; Replay starts a fresh world. Stop preserves Edit.

## 11. Add sound and repeated sparks

Create an `Audio` group with surviving central Audio Source objects. Unless noted, use TwoDimensional, Play On Start off, Loop off.

| Object | Clip beneath `assets/audio/` | Volume / pitch |
| --- | --- | --- |
| Coin - pling | `Fupi/coin-gain6.wav` | 0.48 / 1 |
| Heart - recovery chime | `BMacZero/bing1.wav` | 0.14 / 1.08 |
| Hurt - half-heart damage | `MoxieCat/playerhurt.wav` | 0.75 / 1 |
| Jump | `MoxieCat/jump.wav` | 0.35 / 1 |
| Landing | `MentalSanityOff/jumpland.wav` | 0.12 / 1 |
| Footstep 1–4 | `kenney_rpg-audio/WAV/footstep00.wav`, `02`, `04`, `06` | 0.10/1; 0.12/0.97; 0.17/1.04; 0.12/1.01 |
| Level arrival | `kenney_ui-audio/WAV/switch1.wav` | 0.32 / 1; Play On Start on |

The controller owns pickup/hurt playback. Add the player's same red Particle Burst recipe so accepted nonfall damage can emit it. Do not reattach the obsolete contact_audio adapter as another policy/feedback writer.

Attach player_audio.lua on companion `Player audio`. Bind GameObject properties `character`, `visual`, `jump_sound`, `landing_sound`, and `footstep_1` through `footstep_4`. Set Number `ground_distance = 1.18`, `stride_distance = 1.45`, Boolean `trace = false`.

Jump and landing sounds follow accepted animation transitions, not every Space press.
Footsteps require real displacement, Run and a ground ray hit, with a 0.24-second
minimum gap. Ordinary climbs also require Move intent, so a passive ferry ride stays
quiet. The pursuit version recognizes automatic running from `Pursuit warnings`.

### Saws and spikes

Both saw roots use Spatial3D `BMacZero/mechanical1.wav`, Play On Start and Loop, volume 0.45, minimum/maximum distance 8/30; pitches are 0.92 and 1.06. The Camera's Audio Listener supplies their moving reference.

Animated spike beds use spike_trap_audio.lua, `playback_speed` matched to Animator, `trace = false`, and the already-required `amount = 50`. Bind `extension_sound` to the bed's mechanical2 source (volume 0.3, pitch 1.15) and `retraction_sound` to a child lightclunk2 source (0.6, 0.95). Both are Spatial3D, min/max 4/17. The script approximates the retained clip cycle; it does not read a raw clip playhead.

Under each saw, create `Saw authored sparks` with Particle Burst: count 6, lifetime 0.35, speed 2, spread 80°, gravity 3.5, sizes 0.13→0.025, warm orange fade, emission 2. Attach repeated_sparks.lua, Number `period = 0.3`, `count = 6`. This is repeated finite bursts, not a new continuous emitter.

Listen at near and far distances and while boarding ferries. Check music and effects
again after the Web start gesture. Authored volume is not a perceived-loudness guarantee.

## 12. Create the Main Menu

Open `assets/scenes/main_menu.json` in your learning copy. Follow the **Main Menu Canvas**
and its `main_menu.lua` script. The Home, Level Select, Settings, Credits, confirmation and
error states share this Canvas. Keep a button's label and backing aligned with its hit
area. Check that hidden pages cannot intercept input. Choose **Gamepad Back > Face West**.

### Keep chapter data consistent

Both Main Menu and Results contain a **Courier campaign** group. Each child supplies one
chapter through Script Behaviour properties. The child order defines the story sequence.
The files listed in Build Settings authorize the transitions but do not order the story.

1. Compare the same chapter in both Scenes. Keep `key`, `path`, `kind`, `title`, `heading`,
   `story` and `reply` consistent. Preserve the original keys and first three chapter positions
   for older saves. In Main Menu also verify the button, caption, label and action.
2. In `guide.json`, inspect `guide_page.lua` with `page_1` through `page_6`, `page_label`
   and `feedback_sound`. Check Previous, Next and Main Menu. The Guide uses its own Scene.
3. In `results.json`, `level_results.lua` displays the matching run, place or earned icons
   and the story exchange. `persistent_progress.lua` on Run Results Canvas reconciles slot 1
   and handles Next, Replay and Main Menu after storage settles. For edits, follow these
   attached scripts rather than an older similarly named file in the assets directory.

### Menu feedback without duplicate click sounds

Inspect the Canvas references for selection, activation, cancellation, confirmation and error.
Use the linked Audio Source GameObjects rather than paths. On Results the activated Button's
`feedback_sound` is an object reference. The blocked-recovery Canvas uses `ui_feedback.lua`.
Do not add a second Audio Button to play the same event. Test keyboard, mouse and gamepad
focus, Controls rebind/cancel and Graphics Apply/Close. Closing either overlay should leave
the underlying page usable.

## 13. Build and play the complete game

In [Build Settings](USER_MANUAL.md#17-build-and-distribute-a-game), keep **13 Scenes**:
`main_menu.json` as startup, all ten [chapter Scenes](#ten-chapters) in the table, then
`guide.json` and `results.json`. Do not add the practice Scene to the campaign by accident.
Save every included Scene, Input Actions, Build Settings, Save Settings and edited resources.

Start Play from Main Menu. Check the three types of movement, chapter transitions, recovery,
the active objective, Results and Continue after reopening. Try a replay with a lower placing
and verify the best place still appears in Level Select. Use a separate project identity
for reset testing. Stop before publishing.

Use **File > Build Game...** and an outside-project output parent. **Build Windows**
produces a portable folder. Move the entire folder and try the Player again. **Build Web**
produces a browser folder and a sibling itch.io ZIP. Use **Preview** and click **Start Game**
to enable browser audio and input; do not open the files through `file://`. Upload the
generated ZIP unchanged. Keep the included notices and preserve asset provenance.

These are checks to perform on your own game and target devices, not a claim of hardware,
listening or full-playthrough acceptance.

## Optional Workshop physical loop

Sky Orchard has a short optional loop beside the Workshop, away from the Citadel guard.
Select **Workshop hinge** in the Hierarchy to inspect the World-connected hinge, its +/-12-degree
limits and the selected Scene overlay. The blue deck swings; the adjacent orange deck arms a
2.5-second break delay when the Character enters. The permanent green **Workshop mechanism bypass**
stays solid even after that break. The section adds no counted Coin, Box, Gem or mandatory route.
Checkpoint recovery preserves broken state. Restart reloads both mechanisms and the sentinel.

`workshop_mechanisms.lua` uses API 20 to reverse the hinge at its limits and request the delayed
break; Components/Jolt own all physical motion. Body A/B frames are authored object-local values;
Body B None means a fixed World anchor. Deleting a referenced Body B disables the connection,
so review the Inspector before explicitly choosing World. Undo restores the original binding.

**Workshop sentinel - hostile** is the orange-tinted Zombie on the landing, not the friendly
arm-raising attendant or existing green Citadel guard. Stomp it to deplete Health and trigger
Breakable's **Ragdoll** terminal action. The original glTF remains unchanged in its project-owned
bundle. Its 12-part map is bound to exact bone paths/signature; the physics pose lasts six seconds,
then the actor is destroyed. While terminal it cannot damage, award objectives, heal, navigate or
resume animation. The corpse contacts static ground only and is not a gameplay obstacle.

To reuse this setup, make an ordinary prefab with its actor, visual and helper references; assign
your own valid rig and bind the signature explicitly. Ragdolls and constraints are not runtime
spawnable actor Components. See the manual's physical-mechanism section for dependencies and
limits.

## Workshop head attention and arm posing

Approach the friendly **Workshop attendant** during its greeting. Its Head follows your upper
body gently, then blends back to the original animation as the greeting ends or you leave. The
route and hello sound are unchanged. Select its **Animation Constraint** in the Inspector to
see `greeting_head`: one LookAt entry, an explicit bone-local aim axis, a 30-degree limit and an
ordinary player target with an upper-body offset. Lua controls its weight, not the imported rig.

The orange **Workshop sentinel visual** has `ready_arm`, a TwoBoneIK entry on its left arm.
The ordinary **Sentinel arm goal** and **Sentinel arm pole** children of the hostile actor define
the desired hand location and elbow side. Approach to raise its ready pose; leave to restore its
base animation. Stomping still triggers the same six-second ragdoll, now beginning from the last
constrained pose. The friendly attendant and green Citadel guard are separate characters.

To adapt either example, keep a compatible MeshRenderer/Animator on the visual, bind the rig
signature explicitly, choose qualified joint paths and assign your own ordinary target/pole.
Start with weight zero, inspect selected Scene guides, then raise the weight. The stopped guides
show rest geometry; Play status shows committed Applied/Clamped/MissingTarget results. Save only
authored settings, not runtime overrides. This is bounded presentation IK, not automatic feet,
stretched limbs, gameplay collider motion or a recoverable active ragdoll.

## 14. What to reuse in your next game

The useful pattern is **native mechanics plus project-authored policy**. A stable capsule root and animated child work for many character games. A root Camera avoids accidental double rotation. A bounded Kinematic route produces real carrying surfaces. Group-based typed configuration makes pickup/hazard rules editable without C++.

Separate attempt state from saved achievements. Reuse a camera-relative runner, a three-kart
course or a pickup counter without coupling it to this story or its Health units. Keep your
own campaign's progression and result rules in your project. See the [manual's scripting
chapter](USER_MANUAL.md#15-lua-scripting) when adapting these calls.
