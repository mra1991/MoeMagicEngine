<img align="right" src="media/icon.png" alt="Moe Magic Engine" width="96">

# Moe Magic Engine

Build a 2D or 3D game on Windows, inspect how a complete game works, then publish a
Windows folder or browser build. The editor is lightweight: edit GameObjects in a Scene,
configure Components in the Inspector and write gameplay in Lua. No C++ toolchain,
account or AI service is required. If you know Unity's Hierarchy and Inspector, the workflow
will feel familiar. This is an independent engine, not a Unity project importer.

[Download for Windows x64](https://github.com/mra1991/MoeMagicEngine/releases/latest) ·
[User manual](docs/user-guide/USER_MANUAL.md) · [Support Moe Magic](https://patreon.com/MoeMagicEngine)

**Stable: [v2.3.0](https://github.com/mra1991/MoeMagicEngine/releases/tag/v2.3.0)** · Creator Graphics

![Sunlight on the shallow steps and above the waterline](docs/user-guide/publication/workshop-after-v230.png)

## Try a different light

Create a **Simple 3D** project. Select the Camera, switch to **Game** while
stopped and open **Look and post**. Click **Pin A**, try **Golden**, then
hold A and B in turn to compare the same shot. Try switching off glow.
Does the light still read without it?

The [graphics workshop](docs/GRAPHICS_WORKSHOP.md) starts with plain shapes.
Try worn metal, sun through leaves, shallow water or a harbor at night.
Styles change the picture; the player's quality setting controls its cost.
[See what each effect does](docs/POST_AND_LOOKS.md) and how to bypass it.

[Getting started](GETTING_STARTED.md) · [Install or upgrade](docs/PUBLIC_DOWNLOAD.md) · [Game guides](docs/user-guide/README.md#complete-games) · [Layouts](docs/WORKSPACE_LAYOUTS.md) · [Reference index](docs/README.md)

## From a template to your first build

1. Install the editor. Select **New Project...** in the launcher or **File > New Project...**.
   Pick a [starter](docs/user-guide/STARTERS.md): **Simple 2D**, **Simple 3D**,
   **Third Person 3D**, **First Person 3D** or **Karting 3D**. You can also choose
   **Blank / Basic 3D** or one of the three complete games below. Choose a
   writable folder outside the installation. The editor makes a separate project, so
   an engine upgrade doesn't replace your work.
2. Select an object in Hierarchy, press **F** in Scene to frame it and move it.
   Try **Layout > 2 by 3** to see Scene and Game together. **4 Split** adds independently
   navigable Top, Front and Side views to Perspective. **Tall**, **Wide** and **Default**
   rearrange the panels. Drag tabs, then use **Save Layout As...** for your own workspace.
3. Inspect the object's Components or make a [reviewed AI edit](#optional-ai-designer).
   Press **Play** and click Game to take control. **Stop** returns to the edit Scene.
   Save your edits and check the startup Scene and destinations in **Window > Build Settings**.
4. Choose **File > Build Game...**, Windows or Web, and an output parent outside the project.
   Distribute the **whole** Windows folder. For Web, use **Preview**, then click **Start Game**.
   Upload the generated itch.io ZIP unchanged as an HTML game; `index.html` is at the root.

## From tiles to a playable room

![Simple 2D: jump the second gap to reach the star](docs/user-guide/publication/simple2d-jump-v220.png)

Play **Simple 2D** and try to reach the star. Stop, select **Course** and open
**Window > 2D Studio**. Paint a grass tile across the first gap, then add a
**Solid** cell there. Run it again: can you walk across without jumping?

![The Simple 2D pause menu with Resume, Input and Audio and Graphics](docs/user-guide/publication/starter-menu-v220.png)

The [UI Designer lesson](docs/user-guide/UI_DESIGNER.md) shows how to move the
pause button and check its hit area at two aspect ratios. You can edit Lua
behavior separately. [Publish the edited game](docs/user-guide/PUBLISHING.md)
for Windows or the Web. None of these steps requires an AI model.

## Three games you can take apart

On a fresh copy, follow the moonlight on the water in Little Tug, watch
the light change from the orchard to the foundry in Windwake, or compare
painted metal with rough concrete in Cinder Relay.

Each complete game is an editable example in the installer. Create a fresh copy
to try the latest content. Upgrades leave existing project copies alone.

**[Little Tug, Long Night](docs/user-guide/LITTLE_TUG_LONG_NIGHT.md)** opens with
a blackout in Beacon Bay. Use WASD to steer, Space to answer the first call and
E to shorten your tow. Your boats follow your wake: leave room for the last one
to clear the pier. Try nine routes, then inspect the animated sprites, tile maps
and rescue logic.

**[Windwake Courier](docs/user-guide/ULTIMATE_PLATFORMER.md)** follows a courier rebuilding
the machinery that protects a chain of sky islands. Use Level Select to jump into a chapter.
Try breaking a blue-banded crate, racing for the Star shortcut or changing the pace
in Settings before the next pursuit.

| Chapters | Try it | Inspect it |
| --- | --- | --- |
| Sky Orchard, Lantern Marsh, Clockwork Foundry, Stormspire | Move with WASD, jump with Space and interact with E. | Character Controller, moving platforms, enemies, collectibles and progress. |
| Workshop Rally, Reedwater Rally, Ashrail Rally | W drives, A/D steers, S brakes into reverse, R recovers. | Rival routes, shortcuts, ordered checkpoints and race results. |
| Quarry Escape, Floodgate Escape, Ironjaw Pursuit | Running is automatic. Steer with A/D, jump with Space and avoid getting trapped. | Route cameras, real gaps and checkpoint restarts. |

**[Cinder Relay](docs/user-guide/CINDER_RELAY.md)** sends you from Outpost through Ridge
Assault to Relay Core. Restore each link and extract. Move with WASD, look with the mouse,
interact with E and pause with P. Inspect terrain, baked navigation, animated opponents,
objective scripts and persistent mission progress. A shot can draw patrols toward
your position. Cut the squad radio and extract to earn a Signal ribbon.

**Local Versus** is a two-player match in Concourse. Connect a gamepad and choose
Local Versus on the Cinder menu. The left player uses keyboard and mouse or a second
gamepad; the right uses the first gamepad. Capture controls with a click or Start.
Hold the central disc alone for five seconds or eliminate your opponent. First to two
wins. Both views share one simulation and audio mix. No networking.

## Inside the editor and games

The [four-view workspace](docs/screenshots/v2.1.0/editor-split.jpg) and editor
pair below are from v2.1.0. The Simple 2D lesson images are from v2.2.0. The workshop and
game images show v2.3.0 with simulated input. These are actual rendered
frames, not artist reconstructions.

| Scene and Game, side by side | AI Designer: start with a prompt |
| --- | --- |
| ![Scene and Game](docs/screenshots/v2.1.0/scene-and-game.jpg) | ![The Designer prompt and examples](docs/screenshots/v2.1.0/designer.jpg) |
| **Little Tug, Long Night · The turn** | **Storm rescue** |
| ![Guiding the tow past a pier](docs/screenshots/v2.3.0/turn.png) | ![Rescue in rough weather](docs/screenshots/v2.3.0/storm.png) |
| **Windwake Courier · Sky Orchard** | **Workshop Rally** |
| ![The orchard crossing](docs/screenshots/v2.3.0/orchard.png) | ![Racing rival karts](docs/screenshots/v2.3.0/rally.png) |
| **Cinder Relay · Patrol** | **Concourse · Local split screen** |
| ![An alert patrol](docs/screenshots/v2.3.0/react.png) | ![Two views of one arena](docs/screenshots/v2.3.0/disc.png) |

## Optional AI Designer

**Window > AI Designer** starts with a prompt. Try “Create one empty object called Lantern.”
Check the model and project, grant only the access you intend and press **Send**. Read
the plan, request a proposal and check the actual operands before approving it. Use
the native result to confirm what changed. **Stop** cancels pending work. Use Undo for
a committed Scene edit; stopping a task does not undo it.

For graphics, start small: “Make only the selected object deep red
metal. Leave the other one alone.” Inspect the selected object, the
proposed file and its other users. Check the result in Game and adjust
the roughness yourself. Text alone cannot judge the rendered frame.

Local Designer uses a separately installed, cloud-disabled **Ollama** service and local
model. The installer does not contain model weights or silently download them. Local
generation uses your machine, without a metered API. Advanced also exposes an optional
**OpenAI Preview** with a narrower set of tools and separately billed API usage. The
editor doesn't switch to it if Local is unavailable. [Setup and permissions](docs/user-guide/USER_MANUAL.md#local-designer-ollama).

## Current browser support and limits

Web export is experimental. Use local HTTP or a suitable host, not a double-clicked HTML file. Target desktop
Chrome or Edge with hardware acceleration, WebGL 2 and floating-point render targets.
Audio, pointer lock, gamepads and fullscreen depend on browser permissions, device
support and the embedding page. Mobile browsers and Safari are not guaranteed. Browser
saves are local to the site's origin, not your Windows saves. Try the landscape
touch controls in Little Tug and Windwake. Cinder Relay is designed for desktop;
mouse look requires pointer lock and local split screen needs a mapped controller.

## Assets and license

Open **Asset Browser > Shared Library** to find assets and review dependencies,
licenses and notices before copying them. Build Game follows the declared Scenes and
their dependencies; it doesn't ship the entire shelf. Check the rights to anything you add.

Moe Magic Engine is **free to use, proprietary software**, not open source. You retain
your original game content. No royalties or revenue threshold apply. Preserve the
runtime branding, splash and required notices. See the [license](LICENSE.txt) and
individual third-party terms.

Created by **Mohammadreza Abolhassani · Moe Magic Games**.

## History

[Release notes through v2.3.0](docs/history/PUBLIC_RELEASE_NOTES.md) preserve the
earlier milestones, including static asset publishing, structured authoring, the
AI Designer Preview and local authoring. [Release downloads](https://github.com/mra1991/MoeMagicEngine/releases)
include selected historical builds.
