<img align="right" src="media/icon.png" alt="Moe Magic Engine" width="96">

# Moe Magic Engine

Build a small 3D game on Windows, inspect how a complete game works, then publish a
Windows folder or browser build. The editor is lightweight: edit GameObjects in a Scene,
configure Components in the Inspector and write gameplay in Lua. No C++ toolchain,
account or AI service is required. If you know Unity's Hierarchy and Inspector, the workflow
will feel familiar. This is an independent engine, not a Unity project importer.

[Download for Windows x64](https://github.com/mra1991/MoeMagicEngine/releases/latest) ·
[User manual](docs/user-guide/USER_MANUAL.md) · [Support Moe Magic](https://patreon.com/MoeMagicEngine)

**Stable: [v2.1.0](https://github.com/mra1991/MoeMagicEngine/releases/tag/v2.1.0)** · Workspaces and Campaigns

![Installed editor showing four views of one Scene](docs/screenshots/v2.1.0/editor-split.jpg)

[Getting started](GETTING_STARTED.md) · [Layouts](docs/WORKSPACE_LAYOUTS.md) · [Reference index](docs/README.md)

## From a template to your first build

1. Install the editor. Select **New Project...** in the launcher or **File > New Project...**.
   Choose **Basic 3D** for a small starting point, or one of the games below. Choose a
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

## Two games you can take apart

**[Windwake Courier](docs/user-guide/ULTIMATE_PLATFORMER.md)** follows a courier rebuilding
the machinery that protects a chain of sky islands. Use Level Select to jump into a chapter.

| Chapters | Try it | Inspect it |
| --- | --- | --- |
| Sky Orchard, Lantern Marsh, Clockwork Foundry, Stormspire | Move with WASD, jump with Space and interact with E. | Character Controller, moving platforms, enemies, collectibles and progress. |
| Workshop Rally, Reedwater Rally, Ashrail Rally | W drives, A/D steers, S brakes into reverse, R recovers. | Rival routes, shortcuts, ordered checkpoints and race results. |
| Quarry Escape, Floodgate Escape, Ironjaw Pursuit | Running is automatic. Steer with A/D, jump with Space and avoid getting trapped. | Route cameras, real gaps and checkpoint restarts. |

**[Cinder Relay](docs/user-guide/CINDER_RELAY.md)** sends you from Outpost through Ridge
Assault to Relay Core. Restore each link and extract. Move with WASD, look with the mouse,
interact with E and pause with P. Inspect terrain, baked navigation, animated opponents,
objective scripts and persistent mission progress.

**Local Versus** is a two-player match in Concourse. Connect a gamepad and choose
Local Versus on the Cinder menu. The left player uses keyboard and mouse or a second
gamepad; the right uses the first gamepad. Capture controls with a click or Start.
Hold the central disc alone for five seconds or eliminate your opponent. First to two
wins. Both views share one simulation and audio mix. No networking.

## Inside the editor and games

Click a frame to see the full-size image. These are actual Windows captures from
the installed editor and exported games. Gameplay inputs for these frames were
simulated at normal speed.

| Scene and Game, side by side | AI Designer: start with a prompt |
| --- | --- |
| ![Scene and Game](docs/screenshots/v2.1.0/scene-and-game.jpg) | ![The Designer prompt and examples](docs/screenshots/v2.1.0/designer.jpg) |
| **Sky Orchard** | **Quarry Escape** |
| ![Sky Orchard](docs/screenshots/v2.1.0/sky-orchard.png) | ![The cave pursuit](docs/screenshots/v2.1.0/quarry.png) |
| **Lantern Marsh** | **Reedwater Rally** |
| ![Crossing the marsh](docs/screenshots/v2.1.0/marsh.png) | ![Racing on the causeway](docs/screenshots/v2.1.0/rally.png) |
| **Clockwork Foundry** | **Outpost** |
| ![Foundry route](docs/screenshots/v2.1.0/foundry.png) | ![Cinder Relay solo](docs/screenshots/v2.1.0/outpost.png) |
| **Local Versus** | |
| ![Two players in one arena](docs/screenshots/v2.1.0/versus.png) | Both players share the arena. Each has a camera and a separate HUD. |

## Optional AI Designer

**Window > AI Designer** starts with a prompt. Try “Create one empty object called Lantern.”
Check the model and project, grant only the access you intend and press **Send**. Read
the plan, request a proposal and check the actual operands before approving it. Use
the native result to confirm what changed. **Stop** cancels pending work. Use Undo for
a committed Scene edit; stopping a task does not undo it.

Local Designer uses a separately installed, cloud-disabled **Ollama** service and local
model. The installer does not contain model weights or silently download them. Local
generation uses your machine, without a metered API. Advanced also exposes an optional
**OpenAI Preview** with a narrower set of tools and separately billed API usage. The
editor doesn't switch to it if Local is unavailable. [Setup and permissions](docs/user-guide/USER_MANUAL.md#local-designer-ollama).

## Current browser support and limits

Use local HTTP or a suitable host, not a double-clicked HTML file. Target desktop
Chrome or Edge with hardware acceleration, WebGL 2 and floating-point render targets.
Audio, pointer lock, gamepads and fullscreen depend on browser permissions, device
support and the embedding page. Mobile browsers and Safari are not guaranteed. Browser
saves are local to the site's origin, not your Windows saves.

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

[Release notes through v2.1.0](docs/history/PUBLIC_RELEASE_NOTES.md) preserve the
earlier milestones, including static asset publishing, structured authoring, the
AI Designer Preview and local authoring. [Release downloads](https://github.com/mra1991/MoeMagicEngine/releases)
include selected historical builds.
