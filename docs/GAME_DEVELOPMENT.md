# Project-scoped sample-game development

## Current graphics workflow · v2.3.0

Start with a writable **New Project** copy. Blank / Basic 3D and the five
starters offer **Choose a starting look**. **Target** suggests an **Art
budget** for the initial Scene: Balanced for Windows desktop, Performance
for integrated graphics or Web / mobile. You can change the suggestion,
select lighting and Camera independently or choose **Use original template
look**. The swatches and values preview settings, not a rendered frame.
They do not choose the build platform or write player preferences. The
three complete games keep their authored looks.

For a small edit, use **Game** while stopped and select the rendering
Camera. In **Look and post**, **Pin A**, then change one control. Compare
the same view before and after; check Play for movement, timed lighting and
zones. The Camera owns a copy of the settings; a saved look in the project
library is not a live dependency. In contrast, saving a shared Material
affects all its users. Use **Save As** and assign the new Material before
changing just one object. See [Graphics workshop](GRAPHICS_WORKSHOP.md),
[Camera looks and post](POST_AND_LOOKS.md) and [Material format](MATERIAL_FORMAT.md).

### Three game studies

- [Windwake Courier](user-guide/ULTIMATE_PLATFORMER.md): compare a dry
  platform and a moving water surface from the follow Camera. Separate a
  visual wave or spray from the collision or script that makes water a
  hazard. Check the route, gates and landing cues with bloom off.
- [Cinder Relay](user-guide/CINDER_RELAY.md): compare weapon highlights and
  enemy silhouettes against a bright opening and a dark interior. In local
  versus, edit one Camera at a time. Compare each side's exposure and HUD
  independently; a shared Material change is not a per-view grade.
- [Little Tug, Long Night](user-guide/LITTLE_TUG_LONG_NIGHT.md): compare
  the lit harbor and the unlit indicators. Edit water appearance independently
  of the breakwater's solid cells. Check the 1.04 m follower through the bend,
  not just the tug. Keep the rope, berth and distress signal readable with
  glow disabled and motion reduced.

Save, reopen and try the **same** section in the Windows and Web builds.
Check effective targets in Renderer Diagnostics and use the game's Graphics
panel where provided. Preset changes retain player overrides; **Fine Tune >
Reset**, then **Apply**, restores the preset values. See [input and graphics
preferences](INPUT_PREFERENCES_FORMAT.md). Test authored visibility and cost
at normal speed; accelerated progression is not frame-rate or audio evidence.

The versioned entries below describe earlier development rounds. In
particular, the v2.0.1 Local Designer-only production rule is historical,
not a requirement to use a model for ordinary project edits.

## v2.2.0 • 2D, Starters and Three Games

[Start small](user-guide/STARTERS.md), [edit a HUD](user-guide/UI_DESIGNER.md)
and [publish a copy](user-guide/PUBLISHING.md). For a larger study, change a rescue
in [Little Tug](user-guide/LITTLE_TUG_LONG_NIGHT.md). Its atlas, Lua and maps are
project resources. Edit the writable project copy, as with the two 3D games.

## Workspaces and Campaigns • v2.1.0

This round uses direct project authoring, not autonomous generation by Designer.
The campaign recipes and their checks live in scripts/windwake
and scripts/cinder. Make changes in the maintained project data
or its appropriate recipe, keep stable IDs and linked resources together, and check
the resulting project through actual Editor/Player loading and Build Game. After changing
terrain or static navigation obstacles rebake the corresponding surface in the Editor.
Do not substitute a geometry census for runtime traversal. Independent players and
automated tests share the same runtime: only disposable sessions accept simulated input.
See the plan, [Windwake guide](user-guide/ULTIMATE_PLATFORMER.md)
and [Cinder guide](user-guide/CINDER_RELAY.md). The old sample folder name
UltimatePlatformer is intentional; display names do not rekey old saves.

## Earlier baseline

The previous stable release was **v2.0.1 — Local Designer and refreshed games**;
final acceptance records the installed minimal gate.
Basic3D, Ultimate Platformer and optional Cinder Relay were its templates. Pot Pursuit's
v1.13 retirement did not remove compatibility, owner projects/saves or historical evidence.
Unversioned game-development commits remain possible under their explicit owner scope.

## Completed v2.0.1 Designer-led game work

The execution plan now permits
the specific shipped-game improvements, superseding older source-freeze directions for those tasks.
Carried partial E01 and actual Local model work established Platformer's living menu/compact buttons/
FaceWest Back and one substantial Orchard, Boulder and Rally section; Cinder's living menu/
mission selection, improved Outpost and new Ridge Assault. Use current generic mechanics and Lua
policy, with only the plan's narrow Canvas/Perception corrections. Cover means authored geometry/
positions and existing repositioning, not a new tactical framework.

Game changes originate through Designer, native descriptors/operations, project assets and the
maintained skill. Diagnose A–I failures before adding engine code; no manual Scene/Lua rescue.
Use disposable copies for tests and explicitly traced byte-identical source promotion, preserving
source UUIDs/progression/saves/profiles/layout. Search project → Shared → verified free external
gap. Narrow Cinder music intake is permitted; wholesale new art packs and a new sample game are not.

Both games need meaningful visible improvements, a real inspect/change/Play/diagnose/correct loop,
save/reopen and Windows/Web publication. Existing bounds/motion/test capture establish mechanical
evidence; subjective pacing/music/readability remains owner judgment. Exact per-game notes are
updated as content is implemented. Both exact promoted game closures are shipped in v2.0.1;
the owner selected minimal final acceptance without another subjective or model session.

The old v1.24 workshop and2.0 offline proof are completed historical evidence. Do not repeat them
or ask for owner key-holding. v2.0 OpenAI remains Preview, full live E01 incomplete;2.0.1 uses local
inference atUS$0 and does not continue that experiment.

## Historical game-development increments

The paragraphs below describe their release-time scopes, including then-current freezes. The
approved2.0.1 plan, not those old restrictions, governs its named current game work.

Released v1.15–v1.17 deliver six-act Orchard/three Gems/living menu, curved Boulder Run and the
seated/pedal-driven solo Rally, with independent/owner/installed/public acceptance. Released
v1.18 adds a player/two-rival
physical race, Boost/Breaker and project-owned ordered progress/results using reusable native
Route/Driver/Boost. Its intake was limited to Shared Thunder/Star. Application progress migrated
from schema 2 to 3 without resetting earned flags or UUID.

The approved Cinder Relay roadmap starts a second genre. The
current Outpost develops the historical rifle drill into a
released mission. Released v1.20 dressed the service road, bank and ditch with
painted terrain, project Rock_2 and the Shared Bush. The implementation report
records the external client's blocked-lane correction and Web traversal before source integration. Keep shipped Platformer
gameplay intact; use a disposable copy for future Platformer extension exercises. The
released drill uses the existing
lane and outcrops to prove first-person control, cover and recoil. No v1.20.1 Outpost release.
Released v1.21 implements that short repository-only drill: exposed/cover plates,
primitive rifle, six-round readout and two approved mechanical cues. Actual native/Chrome
capture and the external author's obstruction correction/Web publication passed before this
source integration. The final report records completed
installed/owner acceptance. The v1.22 plan
shipped one sentry encounter and minimal entry/replay flow, not the complete Outpost.
Its initial Soldier intake was followed by the explicitly owner-approved blaster/audio correction;
the optional template fixture was not public admission.
The actual native/Web selected-rig checkpoint and public correction/prefab/two-Scene publication
passed before source integration. The v1.22 final report
records completed independent/owner/public acceptance; its frozen handoffs are historical.

## Released v1.13–v1.15 development boundaries

The released v1.13 plan delivered
bounded external authoring/skill, exact Pot retirement and compact normal menu navigation, with
accepted E01/E02 and installed-product evidence. Native mechanics remain reusable; Lua/content
owns game policy. Ordinary authoring uses supported operations instead of C++ or manual Scene JSON.

The owner-approved v1.14 plan
adds reusable boxes/feedback and typed prefab publication, with a small Orchard
opening, narrow Shared carrot/Question-box/Bouncer intake and 300-unit Orchard Health. These are
released changes with independent/owner/installed/public acceptance after early E01/native/browser PASS. The3–5-minute
opening is a pacing target, not a measured playthrough. Fixed authored coins remain objectives; spawned
carrots/Hearts do not require dynamic counters. Preserve other courses/health values, progress,
UUID, rigs/bake, compact menu and layout. Full Orchard/sky/living-menu redevelopment subsequently
shipped in v1.15 below; later courses shipped in v1.16/v1.17. Older preservation/exclusion statements
describe their release period, not a veto of the newly approved bounded changes.

The released v1.15 plan
delivered deliberate Orchard route/placement/guard-bake redevelopment into six acts, three
physically claimed Gems and a living menu. It preserves health/input/rig mechanics and save UUID/
earned progress, migrates only known project schema1→2, and leaves checkpoints session-local.
It retired the confusing feedback-only Gem dispenser, not reusable reward spawning. Selected
image/music intake and early section-authoring/native/Web/headroom proof passed before expansion.
Its final report records completed independent/owner/installed/public acceptance, not measured
25–35-minute playtime. Later approved course changes supersede its then-current preservation notes.

## Released game-development history

The completed v1.12.0 plan was
approved 2026-10-25 against released `c71f764`, including only narrow Lever/Door/Cannon copies.
One optional Sky Orchard utility-cache detour composes interaction, a Kinematic gate, a
telegraphed projectile cannon, an existing non-objective Heart and framing-only camera zones.
Lua owns activation consequences/cadence/reward; native code supplies reusable mechanics. This is
released with independent PASS and owner acceptance. Keep existing routes/guard/bake/rigs/objectives/progress/Gem variants and
other levels/projects/layout unchanged. No fourth level, new permanent reward key or game rewrite.
The plan owns exact contracts, early Windows/Web projectile proof, budgets and freeze.

The released v1.11.0 plan, approved
2026-10-25 against released `009ed10`, adds project-owned persistent completion/Gems, Continue and
confirmed New Game to Ultimate Platformer. All three levels stay directly playable; checkpoints
stay attempt-local. Two existing objective Gem prefabs share a typed base without new art or
changed claim/feedback rules. Native storage/resolution is generic; keys, migrations and game flow
belong to Lua. Both early actual platform checkpoints, independent checks and owner acceptance
pass; v1.11 is released at `c71f764`. See the final report.
Protect these accepted mechanics/rigs/other projects and layout. Browser origin/Preview limits remain explicit.

The completed v1.10.0 plan was approved
2026-10-25 and has independent PASS and owner acceptance. It adds only two presentation uses of generic pose
constraints: friendly Workshop attendant head attention during the existing greeting, and the
existing sentinel's arm-ready pose with safe terminal handoff. Lua owns when/weight; no native
sample policy, new encounter, damage/objective change, new art or rig modification. Automatic foot
placement and kart-hand IK are deferred because the current foot topology/static driver do not
support those demonstrations cleanly. The plan owns exact fields, proof, budgets and freeze;
the implementation report records the early actual proof and protected-content evidence.

Released v1.0.0/v1.0.1 preserve both games and API-12 project policy, adding readable UI, shared
Web runtime/export and engine-generated itch ZIPs. Hosted acceptance is recorded in the final
v1.0.1 report. Released v1.1.0 adds
static FBX, provenance and minimal shared-library discovery/intake. Its sample change was three
Gem and one modular-bridge bundles with provenance, plus narrow separate FBX proof content.

Released v1.2.0 supplies bounded runtime actors and one small Gem dispenser near the
Platformer safe opening, using existing assets. The Gem is not a coin objective and adds no score
or victory condition; existing content is not rearranged. Native spawning owns mechanics, while
project scripts own timing/contact policy. Pot Pursuit, Basic3D and layout remain unchanged.
Released v1.3.0
adds reusable Stompable/Contact Damage/Breakable mechanics, a small crate arrangement and converts
the three existing patrol enemies to physical Kinematic actors. A project-scripted Heart prefab
demonstrates optional break contents without changing the coin objective. Existing loose/heavy
physics crates, route, Gem dispenser and unrelated game content are preserved. Checkpoints,
objectives and expanded levels were outside that release's bounded proof.

The completed v1.4.0 plan
is released after independent PASS and owner acceptance. Four reusable Components supply
recovery, explicit objective accounting and conditional rewards, with bounded session-only results.
The introductory course has 42 coins, eight designated breakable boxes, three added compact
sections, two checkpoints, optional Green Coin/Pink Box Gems and an exit/results
flow. Death preserves the attempt; Restart resets it; collected coins and accepted breaks count,
not expiry/disappearance. Existing project assets suffice. Scoring, goal membership, reward meaning
and finish policy remain project Lua/data; Pot Pursuit, Basic3D and approved layout are unchanged.

The completed v1.5.0 plan explicitly
authorizes a bounded Sky Orchard redesign, not merely another extension. Remove obsolete bridge
content, repair the final span/arched collision, improve checkpoint landmarks and put unlocked Gems
on short physical optional routes. Remove sample scoring, the black HUD backing and routine tutorial
text; use compact visual indicators/Gem opacity and a paged Main Menu Guide. Add a separate finishable
Boulder Run with generic paths/cameras, checkpoint rearming and two-level Results/Replay/Menu.
These changes are released after independent PASS and owner confirmation. The plan's one course-purpose audit and limits
control the pass; older release-time object counts/layout preservation do not veto these approved
edits. Keep useful blue Gem/Heart examples, character/coin scale, Pot Pursuit, Basic3D and layout.
Reuse project/shared art with provenance; no new external assets/music or native sample policy.

The completed v1.6.0 plan
adds reusable physical driving, safe recovery and Workshop Rally, with two checkpoints, ordered
course progress and three-level menu/results/Guide. Independent PASS and owner acceptance are complete. The owner
approved one narrow Kenney kart/wheel intake with verified license/provenance; reuse existing
environment/audio first. Current Orchard/Boulder content changes only for necessary shared flow.
Native mechanics remain generic; Lua/data owns gates, falling, finish and presentation. The first
three-level milestone does not end game development. The plan owns scope and selected-asset limits.

The completed v1.7.0 plan is released
after independent PASS and owner confirmation. One workshop attendant in a safe Sky Orchard area proves supported skeletal FBX,
authored idle/walk/greeting states and one committed marker effect. Lua owns its proximity/route
and feedback; it adds no mandatory objective or combat/death policy. Narrow original Worker_Male
FBX reacquisition plus required dependencies/notices is approved, not a full pack restoration.
Reuse current surroundings/audio and preserve the existing player/enemies and three-level flow.
Actual native/Web FBX proof precedes the content addition; the plan owns exact limits and freeze.

The completed v1.8.0 plan, approved
2026-10-24, is released at `9bd65a8` after independent PASS and corrected-guard owner acceptance.
It upgrades only Patrol Enemy 2 on Citadel Island into an
obstacle-aware patrol/pursuit/return guard, using generic Kinematic navigation and perception.
Preserve its stomp/contact mechanics, current objectives, attendant and other levels/projects.
Existing project/shared props and audio suffice; no external art intake or major course expansion.
The engine owns reusable movement/sensing, while Lua/data owns intent and presentation. Early
actual native/browser physical proof precedes substantive encounter edits; exact scope lives in
the plan, not a new GameDev redesign request.

The completed v1.9.0 plan, approved
2026-10-24 and accepted 2026-10-25, adds one optional Sky Orchard physical-mechanism section with
a permanent bypass, one swinging and one breakaway assembly, and one hostile sentinel whose
terminal ragdoll proves the shared runtime. The narrow approved shared-library Zombie_Male copy
includes actual dependencies/provenance; no new external pack is authorized. Both early actual
Windows/Web checkpoints precede substantial sample edits. Preserve the friendly attendant,
corrected Citadel guard/bake, existing objectives, other levels/projects and layout. No full-course
redesign or new completion rule. Exact component, asset, validation and freeze boundaries live in
the plan. Both early proofs, independent checks and owner acceptance pass. See the implementation
report and final test report for exact attributed evidence.

The extended capability roadmap uses Ultimate Platformer as the proving game
through approximately v1.12.x. v1.5 adds chase paths/cameras and v1.6 adds arcade vehicles: the first
three-level milestone, not a finished/frozen sample. Later recommended releases add animated
characters, navigating enemies, physical mechanisms, IK, persistent progression/prefab variants
and selected action/camera primitives. Each release must make a meaningful playable improvement;
the roadmap owns per-release asset candidates, platform proof and scope limits without imposing
an arbitrary level count. Implementation beyond the approved v1.12 plan needs individual approval. Native reusable
mechanics remain appropriate; scoring, goal membership, victory, healing amounts and unlock policy
stay in project Lua/data. This direction does not authorize content reconstruction or edits now.

The owner has approved v0.12.2
to remove native collection/HUD policy from both samples and expose the demonstrated missing
user-side controls. The owner-approved release now supplies these controls; see
[SCRIPTING_API.md](SCRIPTING_API.md). The migration preserves current owner layout/content;
it is not a new level-design pass. Ordinary rule changes belong in project scripts and their
authored properties, not legacy collection C++. Project notes distinguish current policy from
historical pre-API-12 capability gaps and unperformed physical listening/playtest checks.

The completed v0.12.3 stabilization plan scoped
bounded real-use checks and corrections, not a new game-design pass. Preserve current owner Scene,
collider and Material improvements; release-time snapshots never override them. The plan owns the
version-specific evidence budget and handoff, while ordinary game development continues here.
The v0.12.3 implementation changes no game content or gameplay behavior. Its
final report records carried evidence and explicit current
owner waivers for tooling-limited checks, not an automatic reuse of prior release waivers.

| Project | Current work | Local design / playtest notes |
| --- | --- | --- |
| Ultimate Platformer | Sky Orchard: expanded platforming course, coins, healing hearts/heart HUD, moving platforms and animated hazards | GAMEPLAY_NOTES.md |

Both are ordinary independent projects with their own Main Menu, gameplay Scene, Build Settings,
input, scripts, Materials, and asset/license closure. Open one through the launcher or explicit
`--project`. The current owner-authored gameplay is authoritative, not old default/demo copies
or approval-time hashes. There is no engine-wide canonical game or synchronization obligation.

## Work boundary

Released v0.12.6 bundles
both current samples as immutable installed sources and creates writable copies through New Project.
It preserves their current authored content, not a new level-design pass. Their usable approved
assets/notices form this milestone's initial starter collection; no implicit shared asset mount.

GameDev Coach primarily acts as a game developer: combine existing Scenes, Lua scripts, normal
Components, physics, animation, UI, particles, Materials, images, models, and audio. Use ordinary
project/authoring capabilities; do not modify the engine merely to accomplish a normal content
task. Genuine usability or capability gaps discovered through use should be brought to the
owner/Architect for proportionate engine work, not hidden inside an unrelated content change.

Owner-authorized content and maintenance commits may land on main without an engine version/tag.
Preserve current owner edits and exclude personal editor state unless specifically authorized.
Validation follows the actual change and the shared testing policy;
documentation/provenance maintenance alone does not require an engine release gate.

The September 10 camera-relative Character Motor and healing-pickup changes are part of the later
released baseline without a Scene 37/prefab 31 increment; see [Scene format](SCENE_FORMAT.md).
Project notes and release reports own their respective playtest observations. This planning
amendment adds no new gameplay/build/package acceptance.

## Content ownership and longer-term outcome

Root `assets/` is a source-library/provenance and technical-fixture corpus, never an implicit
fallback for a game. The approved v1.1.0 workflow turns the reviewed selection into a discoverable
source: **reuse project assets → search shared library → Add to Project → only then consider
external content**. The installed library is read-only source storage. Copies carry dependencies
and provenance, remain editable and build without the library. Neither Player gains a mount.
Do not delete assets just because they are currently unreferenced. See the
audio inventory and model policy.
Build Game uses the selected project's saved declaration and current dependency closure, not
historical sample file totals or all root-library content.

Grow both games into complete, independently buildable multi-scene examples. Ultimate Platformer's
introductory, chase and kart levels are the first milestone; continue naturally improving the game
through the extended 1.x capability releases. This document alone does not authorize implementation
or require unrelated Pot Pursuit expansion. The owner approved
retiring the root technical showcases and chair in
v0.12.7. This supersedes the
earlier retention direction. Root retirement is implemented; useful tests use test-owned
fixtures. Neither game must gain new content to authorize this retirement, and both current
projects, Basic3D and downloaded libraries remain protected.

This is practical groundwork for v2 AI-assisted development:
an LLM should increasingly use explicit project context and ordinary authoring/command/query
capabilities, rather than editing engine internals for routine game tasks. It does not authorize
an LLM integration, new API surface, or a new engine milestone.
