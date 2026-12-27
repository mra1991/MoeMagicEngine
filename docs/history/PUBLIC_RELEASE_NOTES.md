# Published release notes through v2.3.0

These entries describe their own versions, not necessarily the current installation.
The [releases page](https://github.com/mra1991/MoeMagicEngine/releases) holds downloads for
selected milestones; older notes do not promise continued availability of their installers.
Markdown inside each entry is preserved as text.

<a name="release-v2-3-0"></a>

## Moe Magic Engine v2.3.0 — Creator Graphics

2026-12-27 · v2.3.0

```text
# Moe Magic Engine v2.3.0 — Creator Graphics

Try **Game** view, select the main Camera and open **Look and post**. Pin
your starting point, compare it to a new style and keep only the changes you
like. Share a saved look between cameras or copy a single effect. The
[graphics workshop](https://github.com/mra1991/MoeMagicEngine/blob/v2.3.0/docs/GRAPHICS_WORKSHOP.md) starts with simple shapes and
shows how to revise an effect, compare the same shot and export it.

## Windows download

Windows x64 · **MoeMagicEngine-2.3.0-Setup.exe** · 99,171,546 bytes
(94.58 MiB) · SHA-256
`b178f958942c86d110b8d4a5a0694491713ef5481a14381f54128fcf2fe6b900`.
Use the matching .exe.sha256. The installer is unsigned. Keep backups and use
the existing installation folder for a normal upgrade.

## What's new

- **Materials.** Give painted metal, bare stone and a lit panel different
  responses to the same light. Normal detail, packed occlusion/roughness/metal,
  a coat, emissive marks and light through leaves share the existing renderer.
  Check who uses a material before editing. Assign a copy for a local change.
- **Air and water.** Shape distance with height haze and local fog, animate
  daylight and weather, and add waves, shoreline foam and light on submerged
  steps. See these in context in Windwake's Lantern Marsh and Reedwater Rally.
- **Camera looks.** Adjust exposure, white balance, shadows, mids, highlights,
  glow, contrast and mapping. Use Noir with a focus group to keep a subject
  in color. Compare, bypass, reset or copy settings. The two halves of a
  split view can use distinct grades; interface colors stay outside the stack.
- **2D.** Add lamp response, moving water streaks and depth layers to an
  illustrated world. Art and collision remain separate. Inspect the fleet,
  pier lights and towing route in Little Tug, Long Night.
- **Three editable games.** New orchard growth, race surfaces and foundry
  machinery in Windwake Courier. New terrain finishes, pipework, vents,
  sights and impact feedback in Cinder Relay. Follow the changing light
  through Little Tug's nine crossings. The five starters and Basic 3D retain
  simple defaults; experiment with a style without starting from a full game.
- **Optional Local Designer.** Ask in ordinary words, review the affected
  object, file and values, then approve a specific operation or reject it.
  Use the Inspector to make the next adjustment. Local inference requires a
  separately installed, cloud-disabled Ollama and compatible local model.
  No weights, service or credentials are included. A proposed plan is not an
  edit. Model behavior and speed vary; inspect the result in Play.

## Compatibility and limits

Windows x64 with an OpenGL 3.3-capable driver. Web remains experimental and
requires WebGL 2 and HTTP(S). Use Preview Web Build locally. Start with
Balanced, then lower the quality budget independently of the style. Make
route cues legible even when bloom and shadows are off. Water uses bounded
surface and background approximations, not a second live mirror camera.
Do not expect accurate nearby character reflections, ray-traced transport
or an arbitrary shader editor. Filmic is an ACES-style fit. GPU timings
are device- and workload-specific.

**Make an unconverted backup before saving.** New saves use Scene 60,
ordinary prefab 53 and Material 5. Lua APIs through 31 are supported.
Older projects retain their original data on disk until you save.
Do not open upgraded files in an older editor. New template content appears
in fresh projects, not in existing copies of a game. Make a new copy to
compare; keep your old saves. To return to 2.2.0, preserve new work separately,
uninstall the newer engine, reinstall the
[previous release](https://github.com/mra1991/MoeMagicEngine/releases/tag/v2.2.0)
and open the unconverted backup, not the upgraded project.
```

<a name="release-v2-2-0"></a>

## Moe Magic Engine v2.2.0 — 2D, Starters and Three Games

2026-12-26 · v2.2.0

```text
# Moe Magic Engine v2.2.0 — 2D, Starters and Three Games

Make a small platformer in **Simple 2D**. Select Course, fill a gap with grass in **Window → 2D Studio**, paint its collision separately and try walking across. In **Window → UI Designer**, move the pause button, change its label and check the hit area at a second aspect ratio. The [starter lessons](https://github.com/mra1991/MoeMagicEngine/blob/main/docs/user-guide/STARTERS.md) walk through the edits.

## What's new

- Five editable starters: Simple 2D, Simple 3D, Third Person 3D, First Person 3D and Karting 3D. Keep **Blank / Basic 3D** for an empty start.
- An orthographic game camera, layered tiles, sprite sheets and animation, and fixed-step 2D bodies, contacts and triggers. Game logic stays in the project.
- **Little Tug, Long Night**: answer distress calls and guide a tow through nine harbor crossings. Your boats follow your wake, so give the last one room on turns.
- **Windwake Courier**: breakable crates throw chips as they break, rivals challenge the racing line and the three pursuits put different pressure on the courier.
- **Cinder Relay**: guards investigate sightings and gunfire, coordinate and change firing positions. Try an alternate approach to each of the three missions or play Concourse in local split screen.

## Install or upgrade

`MoeMagicEngine-2.2.0-Setup.exe` · 96,433,353 bytes (91.97 MiB) · SHA-256
`363049ab40ba6724054f26ffa183f3c94b33aa2b42d7bacd03c89059c245fa21`

Use the Windows x64 installer and matching SHA-256 file below. Close the editor and games and reuse your current installation folder. A driver with OpenGL 3.3 support is required. The installer is unsigned; comparing its checksum identifies the file, not the publisher. Keep your security protections enabled.

Setup retires an unchanged `boulder_visual.lua` left in the installed Ultimate Platformer template by older releases. If an edited copy prevents startup, preserve your changes by moving that file out of the installation, then relaunch. Do not change your personal projects.

Existing projects do not become new sample versions during an upgrade. Use **New Project** to make a separate copy. Back up older projects before saving: this version writes Scene 59 and prefab 52 and supports Lua APIs through 30.

For Windows games keep the whole export folder. For Web, test with Preview and upload the generated HTML5 ZIP unchanged. Web export is experimental. Use landscape for touch controls. Browser storage, audio, gamepads, fullscreen and pointer lock depend on the device, browser and host permissions.

Editing and publishing require no AI account. Local AI Designer uses a separately installed runtime and model. No model or paid service is included.

[User manual](https://github.com/mra1991/MoeMagicEngine/blob/main/docs/user-guide/USER_MANUAL.md) · [License](https://github.com/mra1991/MoeMagicEngine/blob/main/LICENSE.txt)

Mohammadreza Abolhassani · Moe Magic Games
```

<a name="release-v2-1-0"></a>

## Moe Magic Engine v2.1.0 — Workspaces and Campaigns

2026-12-14 · v2.1.0

```text
# Moe Magic Engine v2.1.0 — Workspaces and Campaigns

Arrange the editor for your workflow, build in four views and inspect two complete sample campaigns. Ordinary editing, Play and game exports work without an AI service.

## What to try first

- **Layout → 4 Split:** select the same object from Perspective, Top, Front or Side. Use 2 by 3 for Scene and Game together, or save a custom dock arrangement. Layouts are per user, not project content.
- **New Project → Windwake Courier:** ten connected chapters. Cross Sky Orchard, race through the workshops, then escape the quarry. Running in the three pursuits is automatic. Steer with A/D and jump with Space. Level Select opens any chapter.
- **New Project → Cinder Relay:** restore Outpost and Ridge Assault, then bring Relay Core back online. Local Versus supports two players on one screen. Connect a mapped pad for the right side; the left side uses keyboard/mouse or another pad. First to two wins. No networking.
- **Window → AI Designer:** describe a change, review the proposed operation and apply it through the editor. Local inference requires a separately installed cloud-disabled Ollama service and model. No model is bundled, and there is no automatic cloud fallback. The limited OpenAI Preview uses a separately billed API.

This version adds camera-relative AutoForward movement, linked local player views and controls, and changes to transform evaluation, render culling and idle editing. It writes Scene 58 and prefab 51 and supports Lua APIs through 29. Keep a backup before saving older projects. Upgrading the editor does not overwrite or update your own sample copies.

## Install

`MoeMagicEngine-2.1.0-Setup.exe` · 91,091,628 bytes (86.9 MiB) · SHA-256
`526ff8d3e78304168586eb5afb408e1e9bfb83c2af70b31e35e0d653bbccd268`

Use the Windows x64 installer and matching SHA-256 file below. Requires an OpenGL 3.3-capable driver. Close the editor and games before upgrading and reuse your current installation folder. The installer is unsigned; checksum verification identifies the bytes, not the publisher. Do not disable system security protections.

Web export targets desktop WebGL 2. Test the generated folder with Preview; upload the generated itch.io ZIP unchanged. Gamepads, pointer lock, fullscreen and sound depend on the browser, device and host permissions.

Moe Magic Engine is free to use under its proprietary license. See the [manual](https://github.com/mra1991/MoeMagicEngine/blob/main/docs/user-guide/USER_MANUAL.md) and included third-party notices.

Mohammadreza Abolhassani · Moe Magic Games
```

<a name="release-v2-0-1"></a>

## Moe Magic Engine v2.0.1 — Zero-Cost AI Authoring and Demo Improvements

2026-11-26 · v2.0.1

```text
# Moe Magic Engine v2.0.1 — Zero-Cost AI Authoring and Demo Improvements

Local Qwen3.5 4B Designer was used to improve the actual shipped games through the engine's
reviewed native authoring tools. This release adds optional external Ollama support, scoped
remembered Local authorization, compact context/receipt handling and explicitly bounded autonomous
tasks. No API key or paid allowance is needed for Local; runtime and weights are installed separately.

- Ultimate Platformer: richer living menu, compact buttons/Guide, and focused Ruined Ridge,
  Curved Ravine and Service Yard improvements.
- Cinder Relay: living menu/Mission Select, improved Outpost and the new Ridge Assault mission,
  distinct music, ordered objectives, checkpoint recovery and same-mission Results/Replay.
- Configurable Canvas gamepad Back and bounded ordered Perception samples; native authoring
  protocol1 revision14,61 descriptors/80 Editor commands; Scene57/prefab50.
- Matching Windows and experimental Web publications; existing project/save identities preserved.

Independent minimal acceptance PASS: normal installed upgrade/About2.0.1, preserved projects and
settings, actual installed sample menu→gameplay renders, Local availability and matching artifacts.
Existing actual-model development, builds, focused checks and Windows/browser evidence carry forward.
No additional model requests, full historical harness or full-game replays were performed.

## Download

Install **MoeMagicEngine-2.0.1-Setup.exe** over your normal installation. The installer is
**90,052,191 bytes** (90.05 MB /85.88 MiB).

SHA-256:
`95ddd7495efa9736357942c45a076d8a290b4525fb6151a4505aeac62c8f134c`

The adjacent `.sha256` asset identifies these exact unchanged Final bytes. New Project offers
Basic 3D, Ultimate Platformer and Cinder Relay; work in your own writable project copy.

## Limits retained honestly

Local standalone E01 is partial; independently isolated host egress is deferred, not passed.
The demonstrated pairing is Ollama0.40.18 / Qwen3.5 4B Q4_K_M, not universal model qualification.
OpenAI remains the earlier reduced live Preview; its closed experiment was not resumed.
The two older wider runtime-control assertions remain disclosed, not relabelled fixed or passing.
No new physical-controller/audio-mix acceptance, clean-machine certification or itch.io upload is
claimed. Web remains experimental. The final owner amendment required no additional owner session.

The standalone Windows/Web game outputs remain available to the owner for playtesting and future
itch.io publication; they are not additional public assets in this engine-installer release.
```

<a name="release-v2-0-0"></a>

## Moe Magic Engine v2.0.0 — AI Designer Preview

2026-11-09 · v2.0.0

```text
## AI Designer — Preview

The optional Windows Editor panel introduces a provider-neutral Designer with your own OpenAI API key, explicit project consent, exact native review and finite API allowances.

Live Preview supports inspection, discovery, tool-free planning, Project/Shared asset search and provenance, reviewed intake, consented script reading and reviewed imported-Model assignment.

**Full live multi-step authoring remains incomplete and is not claimed.** Transform/component edits, object creation/removal, script writes, other resource slots/clears, history/save, automated Play/capture and publication are not live-qualified. The complete typed external adapter and deterministic offline workflow remain available. No new paid qualification was performed for final acceptance. The historical E01 allowance is permanently closed; exposure is not confirmed billing.

Independent installed upgrade/About, Preview scope/accounting UI and retained external-adapter edit/history/save/reopen/capture passed. Ordinary editing, Play and Windows/Web Build Game remain offline. Three templates and source projects are preserved. Web remains experimental.

Install normally to upgrade the existing installation. Current scope/privacy guidance and the User Manual are available in this repository and through installed Help.

Final installer: **66,029,913 bytes (66.03 MB / 62.97 MiB)**.

SHA-256: `6838d9d5aa2ddc4ecebbbea8a38ed437abfb6ce726f16bce8fd399a73abb273b`

The attached checksum identifies the unchanged accepted Final installer. Expanded live operations/v2.0.1 require separate approval and spending authorization.
```

<a name="release-v1-24-0"></a>

## Moe Magic Engine v1.24.0 — Structured Mechanisms and Two-Genre Authorability

2026-11-08 · v1.24.0

```text
## Moe Magic Engine v1.24.0

Structured Mechanisms and Two-Genre Authorability adds typed Physics Constraint and Camera Framing Zone authoring, with copied runtime observations through existing native authorities.

- Protocol1 revision13:61 complete descriptors,80 Editor commands and a restricted ten-command Player subset.
- Explicit disposable Editor/native/local-Web test grants support bounded simulated input, stepping and actual Game PNG capture. Normal hosts do not grant test control.
- Independent installed Cinder editing/correction/Windows-Web publication and corrected Platformer workshop motion/traversal passed. Existing three templates and source progress remain unchanged.
- Simulation does not establish audible output, physical controllers or browser focus/permission behavior. Controller T3 remains not reproduced, not fixed, owner-accepted nonblocking.
- This release permits proposing v2, not implementing an unapproved AI Designer.

Install the EXE normally to upgrade the existing installation. Create writable projects through New Project; do not edit installed templates. Windows x64; Web remains experimental.

Installer: **65,889,275 bytes** (65.89 MB / 62.84 MiB).

SHA-256: `17be87dc0889c8242c872006ac78ada922c6f6441e4af76bf10dca57b5d4107c`

The attached checksum identifies the accepted Final installer. No post-acceptance rebuild or artifact replacement was performed.
```

<a name="release-v1-23-0"></a>

## v1.23.0 — Cinder Relay: Outpost Mission and Complete Menu Authoring

2026-11-08 · v1.23.0

```text
# Cinder Relay: Outpost Mission and Complete Menu Authoring

New Project now offers **Basic 3D, Ultimate Platformer and Cinder Relay**. Cinder's Outpost mission combines three sentries, ordered pump/transmitter relays, cover and checkpoint recovery, extraction, Results and fresh Replay.

Structured authoring exposes native Panel, Controls, Graphics and Quit components, plus validated Scene display names through Save As. Protocol1 revision11 has59 complete descriptors/73 commands; Scene56/prefab49/API28/distribution9 remain unchanged.

## Install or upgrade

Use the attached **EmptyRootsFix** installer and matching SHA-256. Install into the normal existing location; projects/settings/saves remain separate. This installer explicitly creates Cinder's required empty image/texture categories. It supersedes the internal Final candidate, which failed installed startup; all1,437 engine/content payload files are unchanged by the installer rewrap.

- Installer: `MoeMagicEngine-1.23.0-Setup.exe`
- Size: **65,625,259 bytes**
- SHA-256: `5cf16c0141dacc03daef2a2bc4c21486e3ece9923337bf3f47926afc801a5c77`
- Source release commit: `e060313` (annotated source tag `v1.23.0`).
- Public documentation synchronization: `8a0b18a`.

Independent normal upgrade/About, installed New Project/authoring/history/save/reopen, actual Windows publication, relocated menu/mission and installed Play/Stop passed. Focused/build/Web evidence carries forward; owner confirmed the prepared native route/recovery/completion, pacing/fairness/cues and input/menu judgments. No numerical pacing measurement is claimed. No full-harness rerun was required.

Web remains experimental; use a browser/frame permitting pointer lock. The prior controller-stall observation remains not reproduced, not fixed and owner-accepted nonblocking. This release does not claim new clean-machine certification.
```

<a name="release-v1-22-0"></a>

## Moe Magic Engine v1.22.0 — Ranged Enemies, Hit Reactions and Mission Authoring

2026-11-07 · v1.22.0

```text
# Moe Magic Engine v1.22.0

Ranged Enemies, Hit Reactions and Mission Authoring.

- Reusable ranged combat combines perception, navigation and firearms with accepted-hit reactions and bounded terrain-supported terminal physics.
- Complete typed rig/mission authoring, copied combat status, Scene56/prefab49/API28 and protocol1 revision10 (55 descriptors/73 commands).
- FPS capture survives automatic recovery; hit audio and particles route independently. Selected CC0 weapon/audio resources include provenance.
- Normal installer retains Basic 3D and Ultimate Platformer. Cinder Relay remains a source-only encounter prototype, not a complete installed FPS game.

Independent targeted acceptance and owner smooth-play/sound/weapon acceptance PASS. Prior passing evidence carries forward. An intermittent controller stall was not reproduced and is owner-accepted as nonblocking; it is not claimed fixed. The final separate window-focus probe was interrupted; no new result is claimed. Web remains experimental.

Install the normal per-user setup to upgrade the existing installation. Preserve your own project copies; create fresh samples for current content.

Final OwnerFix installer: **65,055,732 bytes**.
SHA-256: `b27d376134555bf7af5f53972a31928e8f8c09677a18e77a6611c0f162dccba6`.

The attached installer and checksum are the accepted OwnerFix payload, superseding prerelease HudFix/ManifestFix candidates.
```

<a name="release-v1-21-0"></a>

## Moe Magic Engine v1.21.0 — First-Person Control, Rifle and Recoil

2026-11-07 · v1.21.0

```text
Reusable first-person views and hitscan rifles for Windows and Web: explicit capture/release, physical muzzle cover, reload and independent recoil recovery. Includes matching structured authoring and offline guidance. The Cinder Relay service-road drill remains repository-only; Basic 3D and Ultimate Platformer remain the installed choices. Web FPS requires standalone Chrome or a frame permitting pointer lock; the Codex embedded host is not validated.
```

<a name="release-v1-20-0"></a>

## Moe Magic Engine v1.20.0 — Terrain Surfaces and Deterministic Placement

2026-11-06 · v1.20.0

```text
Paint roads and banks without changing walkable terrain. Preview seeded scenery changes before applying them, protect hand-edited props, and undo placement as a single Scene operation. Basic 3D and Ultimate Platformer remain the installed choices; Cinder Relay remains repository-only.
```

<a name="release-v1-19-0"></a>

## Moe Magic Engine v1.19.0 — Walkable Terrain and Structured Sculpting

2026-11-06 · v1.19.0

```text
Sculpt walkable heightfields in the editor or through structured authoring. Rendering, collision and navigation use the same saved terrain on Windows and Web. Basic 3D and Ultimate Platformer remain the two installed templates; the Cinder Relay basin is repository-only. Download the Windows installer and its adjacent SHA-256 checksum below.
```

<a name="release-v1-18-0"></a>

## Moe Magic Engine v1.18.0 — Rally Rivals and Complete-Game Authorability

2026-11-06 · v1.18.0

```text
Race two physical rivals through six ordered gates with Boost and Breaker pickups. Results record placing, preserve prior completions and Gems, and award Rally Win for first or joint first. The installed authoring client adds typed route and vehicle authoring and copied progress inspection. Create a fresh Ultimate Platformer project for the new course. Install the attached Windows x64 setup to upgrade; the SHA-256 sidecar identifies the accepted installer.
```

<a name="release-v1-17-0"></a>

## Moe Magic Engine v1.17.0 — Rally: Driving, Driver and Course

2026-11-05 · v1.17.0

```text
## Rally: Driving, Driver and Course

- Pedal-aware keyboard/gamepad driving and a seated animated Worker with authored hand constraints.
- Three connected Rally sections, six gates, two checkpoints and grounded fence geometry.
- Typed Input Actions and copied rig/pose/vehicle inspection: 46 complete descriptors, 53 commands, protocol capability revision 5.
- Scene 51/prefab 45; Lua API 25, Input Actions 3, distribution 8 and progress schema 2 remain unchanged.
- Other courses, existing progress identity and owner settings are preserved.

Independent installed upgrade/authoring/Windows publication PASS; all three owner manual checks accepted. Existing focused/native/Web/package evidence carried forward without redundant reruns.

Install the attached Setup executable to upgrade the normal installation. Create a writable Ultimate Platformer copy using New Project for the current Rally course.

Installer: 64,566,499 bytes (64.57 MB / 61.58 MiB).
SHA-256: `5a67160bc0f60001cb460c075f79ec96a3305f10837756e6bf8b5622f9b314d3`.

Windows x64; Web export remains experimental. Browser gamepad availability depends on browser/device. No fresh clean-host certification or new hosted itch.io upload is claimed.
```

<a name="release-v1-16-0"></a>

## Moe Magic Engine v1.16.0 — Boulder Run: Curved Chase Gameplay

2026-11-05 · v1.16.0

```text
## Boulder Run: Curved Chase Gameplay

- Three-act curved chase with a textured rolling hazard and two checkpoint refuges.
- Captured-route queries, PathGuided cameras and committed rolling visuals.
- 43 complete authoring descriptors/47 commands, copied bounds and Play motion inspection.
- Scene50/prefab44/API25; Orchard, Rally, earned progress and layout preserved.
- Selected CC0 Rock_2 and ambientCG Rock030 colour assets include exact provenance/notices.

Independent normal installed upgrade, About1.16.0, sample creation, typed authoring/history/save/reopen/Play and Windows publication passed. Owner separately confirmed controls/camera/gamepad, pacing/recovery fairness and visual feedback. Prior28/28 new groups, five retained contracts, builds and native/browser proof carry forward; no full harness rerun.

### Download

Install `MoeMagicEngine-1.16.0-Setup.exe` into the existing normal location after closing the editor. External projects/settings/saves are preserved. The matching `.sha256` is attached.

Installer: **64,516,301 bytes** (64.52 MB /61.53 MiB).
SHA-256: `000c56cf3292d741d2117808d715c0da9a815cc8d397b3887a32e53b0d313c21`.

Windows x64/OpenGL3.3. Web has its documented browser limitations. No new external clean-host certification or hosted itch.io reupload is claimed. This public repository does not distribute proprietary engine source.
```

<a name="release-v1-15-0"></a>

## Moe Magic Engine v1.15.0 — Sky Orchard Redevelopment and Living Presentation

2026-11-05 · v1.15.0

```text
## Sky Orchard Redevelopment and Living Presentation

- Six-act Sky Orchard with checkpoint recovery, optional routes and three collectible Gem goals.
- Living animated menu, textured sky and quiet Happy Clappy music.
- 38 complete structured-authoring descriptors and 46 commands, including typed Material publication and navigation baking.
- Project-image provenance; preserved earned progress and game identity.
- Corrected installed New Project sky-dependency classification.

Independent installed upgrade, About 1.15.0, writable sample creation and installed authoring/Windows publication passed. The owner separately confirmed pacing/recovery, routes/Gems, presentation/audio balance and physical gamepad feel. Existing focused/build/native/browser evidence carries forward; no complete harness rerun.

### Download

Use `MoeMagicEngine-1.15.0-Setup.exe` and the attached `.sha256`. Close the editor and install into the existing normal location to upgrade; external projects/settings/saves are preserved.

Accepted artifact: **SkyImageFix**, **62,967,065 bytes** (62.97 MB / 60.05 MiB).
SHA-256: `20942edb74cef981757f951302816bf6f06a5879a42a868d2238cb9a38e8205a`.
This is the corrected candidate, not the superseded internal Final installer (`e555c7b48068e267119ccbadc5ca24f5be4b0850ea66fe7ff5bf23893e959e43`).

Windows x64/OpenGL 3.3. Web export remains subject to its documented browser limitations; no new clean-host certification or hosted itch.io reupload is claimed. Included selected CC0 Kenney, OwlishMedia and Quaternius assets retain their provenance/notices. No proprietary engine source is distributed in this public repository.
```

<a name="release-v1-14-0"></a>

## Moe Magic Engine v1.14.0 — Reusable Boxes and Collectible Presentation

2026-11-05 · v1.14.0

```text
# Moe Magic Engine v1.14.0 — Reusable Boxes and Collectible Presentation

- Reusable BounceSurface, bounded TimedExplosive and optional world-to-HUD UIFlightEmitter.
- Typed recipe editing, guarded prefab capture and 24 complete authoring descriptors.
- Refined Sky Orchard opening: independent crate stack, reward/multi-hit recipes, repeatable bounce pad, warned TNT pair and permanent bypass.
- Orchard now uses 300 Health; carrots heal 3 (1%) and Hearts heal 100. Rewards apply immediately, independently of presentation flights.
- Scene48/prefab42/API24; Protocol1/distribution8 and save identities remain unchanged. Other courses, existing progress and user projects are preserved.

## Installation

Close the editor/Players and Preview helpers, run the attached installer, and keep your normal installation folder. Create a fresh writable Ultimate Platformer through New Project for the current sample; existing project copies are not overwritten.

Accepted **NoticeFix** installer: **58,929,142 bytes (58.93 MB / 56.20 MiB)**.
SHA-256: `cd0dfc8d132facf6628b7406b75a85efd19db664522ebd3d600702886997c9c6`.
The earlier pre-release Final artifact is superseded, not the published payload.

## Acceptance

PASS:30/30 new and five/five retained groups; valid Debug/Web/Release, early native/browser mechanics, complete external E01 and package evidence carried forward. Independent normal upgrade, About1.14.0, preserved settings/saves, installed E02 recipe capture/history/persistence and actual Windows publication passed. Owner separately confirmed all four stack/bounce, TNT fairness, pickup/HUD and physical gamepad judgments. No complete harness or repeated gate.

Developer-host acceptance is not clean-machine certification. Existing Windows/browser limits apply. Authoring is bounded and editor-only, not an autonomous AI Designer.

[Current documentation](https://github.com/mra1991/MoeMagicEngine/blob/main/docs/README.md) · [Support Moe Magic on Patreon](https://patreon.com/MoeMagicEngine)
```

<a name="release-v1-13-0"></a>

## Moe Magic Engine v1.13.0 — Structured Game Authoring and Product Focus

2026-11-04 · v1.13.0

```text
# Moe Magic Engine v1.13.0 — Structured Game Authoring and Product Focus

- Optional project-bound editor-only stdio authoring through existing typed editor operations.
- Ten complete descriptors, generated schemas and an installed maintained authoring skill/client.
- Basic 3D and Ultimate Platformer are the New Project choices. Pot Pursuit is retired from shipped product inputs/tutorials; existing user projects and generic compatibility remain supported.
- Compact Platformer Home, Level Select, Settings, Guide and Credits views preserve gameplay and persistent progress.
- Distribution8 includes editor-only authoring support; Windows/Web game packages exclude it.

## Install or upgrade

Close the engine and run the attached installer, keeping the existing normal installation folder.
Projects, preferences and saves remain preserved. Create a fresh writable Ultimate Platformer through New Project to use the current sample; existing project copies are not overwritten.

Accepted installer: **58,797,835 bytes (58.80 MB / 56.07 MiB)**.

SHA-256:
`04d868b2447a621279990bcde370932f8d0161a9a104e4d32dd85d4f2c4ea8ec`

This is the accepted CloseFix payload, not the superseded pre-release Final artifact.
Source release commit: `25495ef`; annotated source tag: `v1.13.0`.
Public current documentation commit: `83515b6`.

## Acceptance

PASS: 28/28 new and five/five retained grouped checks; valid build/publication/external-authoring evidence carried forward. Independent normal installed upgrade/About/shortcuts, installed authoring and actual Windows publication, relocated native and browser menu-to-gameplay observations passed. Owner separately confirmed menu readability/navigation feel, feedback/Back and physical gamepad behavior. No complete harness or repeated gate was required.

The installed authoring protocol is bounded and editor-only, not an autonomous AI Designer or runtime remote-control API. Existing Windows/browser platform limits remain; this developer-host acceptance is not clean-machine certification.

[Current documentation](https://github.com/mra1991/MoeMagicEngine/blob/main/docs/README.md) · [Support Moe Magic on Patreon](https://patreon.com/MoeMagicEngine)
```

<a name="release-v1-12-0"></a>

## Moe Magic Engine v1.12.0 — Composable Action Gameplay and Pre-AI Readiness

2026-10-26 · v1.12.0

```text
## Current installer replacement — 2026-10-26

The attached installer/checksum supersede the original FinalRefresh pair. This corrective publication refreshes the current User Manual, Getting Started and Shared Library help, including supported skeletal FBX and current component/scripting references. The public README and user references now describe v1.12.0.

**MoeMagicEngine-1.12.0-Setup.exe — 62,991,391 bytes (62.99 MB / 60.07 MiB).**

SHA-256: `fe5a7139ac0ab070b1c7f1ce237617a2dad15be744a7b9ff3f2388fbd55edf4c`

Download the matching adjacent `.sha256`. The prior 62,983,800-byte installer, SHA-256 `055e1f52dbcbc7129eb1d7ea916789017622747b24d142ced38da221223c0d53`, is superseded; these are not identical binaries.

Normal in-place upgrade is verified: Installed apps and Help → About report 1.12.0, both shortcuts target the normal installation, the current Platformer sample opens/transitions successfully, and 409 pre-existing project/settings/save files were preserved. Keep your existing normal installation folder when running setup. There is no background auto-updater.

Installer AppId and upgrade configuration were already stable. The owner's stale v1.3.0 normal folder resulted from earlier temporary validation installs redirecting registration/Start Menu, not a changing product identity. The normal folder and Desktop shortcut are now corrected; future releases require this upgrade check.

No runtime C++ behavior, project asset, dependency or game rule changed. All prior technical and physical owner acceptance carries forward; no full harness or gameplay matrix was repeated. The canonical replacement build/installer and current guide checks passed.

Corrective source commit: `2bcb3b1a15a06049b17b3b6f2f8c2e56c15e62fb`. Public documentation commits: `222c1f4` and `70290a9`. The original annotated `v1.12.0` source tag remains at `8234998e3da8fd34fd0332df175f9bf4eb3a2f78`; it has not been moved.

---

## Historical original publication — installer below is superseded

## Composable Action Gameplay and Pre-AI Readiness

- Bounded Interactor and Interactable components with named keyboard/gamepad actions.
- Atomic prepared swept projectiles integrated with existing physics, Health and feedback.
- Camera Framing Zones that preserve camera heading and movement controls.
- Typed authoring, Undo/Redo, persistence and Lua API23; Scene47 / ordinary prefab41.
- Optional Sky Orchard lever, gate, cannon and Heart-cache encounter with licensed project-owned assets.
- Bounded composition-readiness documentation; no AI Designer implementation is included.

Acceptance: PASS. 32/32 new and 6/6 retained grouped checks, passing Windows/Web builds and publication, independent installed authoring checks, and owner-confirmed native interaction, cannon fairness, camera comfort and physical gamepad behavior. Existing passing evidence was reused without a release-gate rerun.

Source release commit: 8234998e3da8fd34fd0332df175f9bf4eb3a2f78 (annotated v1.12.0).

### Windows x64 installer

MoeMagicEngine-1.12.0-Setup.exe — 62,983,800 bytes (62.98 MB / 60.07 MiB).
SHA-256: 055e1f52dbcbc7129eb1d7ea916789017622747b24d142ced38da221223c0d53

The attached installer and checksum are the accepted FinalRefresh payload; earlier candidate installers are superseded. Owner projects, saves and approved layout are preserved.
```

<a name="release-v1-11-0"></a>

## Moe Magic Engine v1.11.0 — Persistent Progress and Prefab Variants

2026-10-25 · v1.11.0

```text
# Moe Magic Engine v1.11.0 — Persistent Progress and Prefab Variants

- Bounded persistent progress on Windows and Web, isolated by stable game identity.
- Typed single-base prefab variants with explicit base refresh and portable dependency closure.
- Ultimate Platformer completion and Gem progress, Continue and confirmed New Game.
- Corrected Canvas-owned menu and Results action routing.

Independent acceptance: PASS. 30 new and six retained grouped contracts, passing builds and
targeted installed/native/browser evidence carried forward. The owner separately confirmed
progress feedback and Green/Pink Gem presentation/pickup feel. No full harness was required.

Windows installer: **MoeMagicEngine-1.11.0-Setup.exe**, **62,873,500 bytes** (62.87 MB / 59.96 MiB).

SHA-256: `11f9ad91fca644ffb71ade0a1c7f5f05463823fb4bd9bf451624bbb7875c74d1`

This is the accepted CanvasFix replacement. Browser persistence is origin/partition-bound and
best-effort, not cloud synchronization. Saves contain bounded project-owned progress, not world
snapshots; prefab variants are single-base rather than nested or live-linked Scene instances.
```

<a name="release-v1-10-0"></a>

## Moe Magic Engine v1.10.0 — IK and Authored Pose Constraints

2026-10-25 · v1.10.0

```text
## Moe Magic Engine v1.10.0 — IK and Authored Pose Constraints

- Add bounded authored LookAt and TwoBoneIK through the shared final-pose pipeline.
- Expose typed Inspector/history controls and Lua API 21 constraint controls/status.
- Support Scene 46 and prefab 40 while preserving terminal ragdoll ownership and existing rigs.
- Demonstrate friendly Workshop attendant head attention and sentinel arm-ready presentation in Ultimate Platformer.

Independent release verdict: PASS. Both owner visual judgments are confirmed. Carried evidence includes 28/28 new groups, 5/5 retained groups, passing Debug/Web/Release builds, publication/relocation, and early native/browser proof. Independent installed authoring and final native/browser encounter observations passed. No full harness or unrelated suite was rerun for finalization.

Installer: MoeMagicEngine-1.10.0-Setup.exe
Size: 62,770,300 bytes (62.77 MB / 59.86 MiB)
SHA-256: 14d06e1990cbc95f27d6250c9e8befe4eed3adf149d02049edbc3e98f20b953b

Accepted source commit: 009ed10555933b750463cabf2740206925107e53

Foot placement and kart-hand IK remain deferred. Physical owner judgments are recorded separately from synthetic interaction. Testing used controlled-start sample copies; no new full-game, gamepad, audio or clean-host certification is claimed for this release.
```

<a name="release-v1-9-0"></a>

## v1.9.0 — Physical Mechanisms and Bounded Ragdolls

2026-10-25 · v1.9.0

```text
## Moe Magic Engine v1.9.0 — Physical Mechanisms and Bounded Ragdolls

- Author hinge and distance-spring connections with bounded limits, motors and break behavior.
- Turn eligible animated actors into short-lived terminal ragdolls through the shared physics and animation pipeline.
- Configure, inspect and persist the new components with editor history and bounded Lua API 20 controls.
- Explore the optional Sky Orchard Workshop section: swinging deck, breakaway deck, permanent bypass and hostile sentinel.

Scene format 45, prefab format 39 and Lua API 20. Navigation asset format 1 and distribution format 7 remain unchanged. Active ragdoll recovery, runtime ragdoll spawning and interactive corpse piles are outside this release's scope.

Validation: 30/30 new and 6/6 retained grouped contracts, Windows/Web builds and publication evidence, independent installed authoring and native/browser encounter checks, and separately confirmed owner timing/bypass and sentinel-presentation acceptance. Existing passing evidence was reused; the complete harness was not required.

## Windows installer

Download `MoeMagicEngine-1.9.0-Setup.exe` and its adjacent `.sha256` asset.

- Size: **62,696,982 bytes** (62.70 MB / 59.79 MiB).
- SHA-256: `d7a2671d9a4684327e485df937b73045d398dc4c143f88fa291252ade30ffa81`

This release includes the accepted replacement installer. Independent clean-machine testing remains deferred to external users; no new clean-host certification is claimed.
```

<a name="release-v1-8-0"></a>

## Moe Magic Engine v1.8.0 — Navigation, Perception and Agent States

2026-10-24 · v1.8.0

```text
# Moe Magic Engine v1.8.0 — Navigation, Perception and Agent States

This release adds bounded project-owned navigation baking through pinned Recast/Detour 1.6.0,
physics-owned Kinematic NavAgents, explicit-target perception, and authored Patrol/Pursue/Return
states. One Ultimate Platformer Citadel guard demonstrates the workflow while preserving the
friendly workshop attendant, existing crab patrols and contact/stomp gameplay.

Typed editor authoring and Lua API 19 accompany Scene 44, prefab 38, navigation asset 1 and
distribution format 7. Windows and Web share the runtime navigation path. Navigation remains
bounded and static: this release does not add crowd avoidance, runtime carving/rebaking, jumping,
moving-platform traversal or runtime navigation-actor spawning.

Acceptance combines the existing 30/30 new and 6/6 retained groups, focused guard correction and
publication checks, passing builds, installed authoring checks and separately confirmed owner
patrol/pursuit/cover/return, animation/ground contact and damage/stomp acceptance. No full-harness
rerun or new clean-host/browser certification is claimed.

## Windows installer

Download `MoeMagicEngine-1.8.0-Setup.exe` and its adjacent `.sha256` file. This is the accepted
corrected replacement, not either superseded test installer.

- Size: **62,295,453 bytes** (62.30 MB / 59.41 MiB)
- SHA-256: `b22b3f3c0c8ce72bd879b302810f069646843fa8f61af0d618c286c1766bf0c7`

The engine's license and bundled third-party notices are included in the installer.
```

<a name="release-v1-1-0"></a>

## Moe Magic Engine v1.1.0

2026-10-23 · v1.1.0

```text
## First-Class Static FBX and Asset Publishing

- Bounded static FBX import through the shared Windows and Web runtime.
- Shared Library discovery and portable project-owned asset copies with provenance.
- Source declarations, required notices, and format-6 distribution with matching native/Web templates.
- Updated public links and Web target wording. Existing browser limitations still apply.

Independent acceptance: PASS. All 29 focused groups and four payload checks passed, with bounded installed-editor, native Player, Web export/preview and iframe interaction. Existing build evidence was carried forward; the complete harness was not required.

### Windows installer
Download MoeMagicEngine-1.1.0-Setup.exe and its SHA-256 sidecar below.

Size: 60,773,402 bytes (60.77 MB / 57.96 MiB).
SHA-256: 4975a950e4274552931452d4dbe2f4091836d05813d05d473b159ec177b4b6ff

The installer is unsigned. External clean-machine verification remains deferred, not claimed as passed. FBX support is the documented static subset, not animated/deforming FBX parity.
```

<a name="release-v1-0-1"></a>

## Moe Magic Engine v1.0.1

2026-10-20 · v1.0.1

```text
## Moe Magic Engine v1.0.1

Moe Magic v1.0.1 expands the stable 1.x release with practical browser publishing and usability improvements.

### 🌐 Web builds and itch.io

- Build games for WebGL2/WebAssembly directly from Moe Magic using **File → Build Game... → Target: Web (Experimental) → Build Web**.
- Generate an itch.io-ready ZIP with `index.html` at the archive root. Upload the ZIP unchanged as an HTML/browser game.
- The compatible Web runtime and local **Preview** helper are included; no separate Web development toolchain is required for normal users.
- Click **Start Game** after loading for browser audio/input. Keyboard and standard gamepads are supported in compatible browsers.

The released editor and manual retain the **Web (Experimental)** label. Use hardware-accelerated desktop Chrome or Edge with WebGL2 and floating-point render-target support; mobile and Safari are not guaranteed. See the [documented browser support and limits](https://github.com/mra1991/MoeMagicEngine#current-browser-support-and-limits).

**[Play the Ultimate Platformer Web build](https://mra1991.itch.io/ultimate-platformer-coin-run)** — an actual Moe Magic Web build of the included sample.

### 🎮 Sample projects are one click away

Choose **New Project** and select:

- **Basic 3D** — the small starter template
- **Ultimate Platformer** — a complete playable project template
- **Pot Pursuit** — a complete playable project template

Enter a project name and click **Create**. Moe Magic creates your own writable project copy; no demo folders need to be located manually. Ultimate Platformer and Pot Pursuit can be played immediately with **Play** in the editor, then built for Windows or Web from the same project.

### 🔎 Improved editor readability

Introduced in response to real user feedback, **Edit → Preferences → Editor Text Size** offers **Compact**, **Comfortable**, and **Large**. Comfortable is the more readable default; Compact retains the previous denser presentation, and Large offers bigger text. The preference persists between sessions; the editor warns if it cannot save a choice.

### Installation

Download `MoeMagicEngine-1.0.1-Setup.exe` and run the installer.

Installer size: **60,185,030 bytes (approximately 60.2 MB)**.

The installer is currently unsigned, so Windows may display an Unknown Publisher / SmartScreen warning.

### Verify download

SHA-256:

`2373b720e329412ffedc97ad71b57827c4b13fd074aba2d19f650eff61d0eaf2`

A matching `.sha256` file is included with the release.

### Support

https://patreon.com/MoeMagicEngine
```

<a name="release-v0-12-8"></a>

## Moe Magic Engine v0.12.8

2026-09-12 · v0.12.8

```text
## Moe Magic Engine v0.12.8

First public distribution release of Moe Magic Engine.

Moe Magic is a lightweight Windows-first 3D game engine and visual editor with component-based authoring, Lua gameplay scripting, physics, animation, audio, UI, particles, and standalone Windows builds.

### Included

- Moe Magic Editor for Windows x64
- standalone Player / Build Game support
- Basic 3D project template
- Ultimate Platformer sample project
- Pot Pursuit sample project
- offline User Manual and game tutorials
- curated CC0 starter asset library

### Installation

Download `MoeMagicEngine-0.12.8-Setup.exe` and run the installer.

The installer is currently unsigned, so Windows may display an Unknown Publisher or SmartScreen warning.

### Verify the download

SHA-256:

`2a3a47f47626dc27e52ed21bac7cf95496f24d9504ac3faa5a9a4d303a50035c`

A matching `.sha256` file is included with the release.

### License

Moe Magic Engine is free proprietary software. It may be used to create personal, educational, free, and commercial games with no royalties or revenue threshold. See [LICENSE.txt](https://github.com/mra1991/MoeMagicEngine/blob/main/LICENSE.txt) in this repository for the complete terms.

### Support development

https://patreon.com/MoeMagicEngine
```
