# Moe Magic Engine user documentation

**v2.3.0 • Windows x64 editor • Windows and Web games**

Try **New Project... > Simple 2D** in the launcher or the File menu. Give it a new
folder outside the installation. Press Play, click Game and use A, D and Space to
reach the star. Then [paint a bridge over the first gap](STARTERS.md#simple-2d).
The editor, games and exports work offline without an AI service.

| Guide | Try this first |
| --- | --- |
| [Getting started](../../GETTING_STARTED.md) | Install, create a copy and learn how to move between Play and Edit. |
| [Five playable starters](STARTERS.md) | Pick a first lesson: sprite platformer, 3D switch, third-person jumps, first-person room or kart. Blank / Basic 3D is also available. |
| [Graphics workshop](../GRAPHICS_WORKSHOP.md) | Turn a flat panel into worn metal, stage a sunset, light a harbor or tune a Web build. Nine short lessons, no shader code. |
| [UI Designer](UI_DESIGNER.md) | Resize, recolor and rebind a pause button. Compare two aspect ratios and test the hit area. |
| [Publishing](PUBLISHING.md) | Change a complete game, build Windows and Web versions and prepare a private itch.io test. |
| [Complete User Manual](USER_MANUAL.md) | Install, make a project, edit a Scene, learn Lua, then publish a Windows folder or Web ZIP. |

## Complete games

| Editable project | Try this first |
| --- | --- |
| [Little Tug, Long Night](LITTLE_TUG_LONG_NIGHT.md) | Learn to navigate the harbor, then edit a 2D rescue game. |
| [Windwake Courier](ULTIMATE_PLATFORMER.md) | Choose Level Select for ten chapters. Inspect a platforming route, auto-running cave escape or three-kart rally. |
| [Cinder Relay](CINDER_RELAY.md) | Restore the valley across three missions or play a local two-player match in Concourse. |

## Your first session

1. **Choose a view.** Try **Layout > 2 by 3** for side-by-side Scene and Game, or **4 Split**
   for Perspective, Top, Front and Side. Click a Scene image to work there. Keep a personal
   arrangement with **Layout > Save Layout As...**. See [Editor layouts](USER_MANUAL.md#editor-layouts).
2. **Make one change.** Select an object, frame it with F and move it. Try Undo and Redo.
   Use **Window > 2D Studio** for sprites and tiles, **Window > UI Designer** for
   screen layouts and the project's Lua files for scripted behavior.
3. **Play.** Click the Game image to focus it. Stop returns to the edit Scene. Save what
   you want to keep, then check your startup Scene and destinations in **Window > Build Settings**.
4. **Publish.** Use **File > Build Game...**. Keep the entire Windows folder together.
   For Web, choose **Preview**, click **Start Game** in the browser and use the generated
   itch.io ZIP for upload. See [Build and distribute a game](USER_MANUAL.md#17-build-and-distribute-a-game).

**Window > AI Designer** is separate and optional. For [Local Designer](USER_MANUAL.md#local-designer-ollama)
review the exact project and permissions first. **Send** requests a plan. Choose a step
and review the proposed change before approving. Local inference needs a separately
installed Ollama service and model. The editor does not
download them or switch to a paid service if they are missing. [OpenAI Preview](USER_MANUAL.md#ai-designer-preview)
is an optional, narrower integration using a separately billed API account.

## Starter Asset Library

Open **Asset Browser > Shared Library**, search a name/tag such as Gem, and filter by type/pack.
Select an entry to inspect support, creator/source/license, dependencies and existing origin copies.
Choose **Plan Add to Project**, review the new bundle and notices, then **Add to Project**.
The revealed project copy can be assigned/instantiated separately. Add is blocked during Play.

An exact existing copy reports AlreadyPresent. Edited or incomplete copies report Conflict;
enter a different explicit new-copy name to keep both. Add never overwrites or merges folders,
changes a Scene or creates a Scene Undo entry. If indexing fails after publication, the complete
bundle remains: use Project Refresh rather than recopy. Missing catalogs explain build/repair;
the editor never searches CWD or another project. **Help > Starter Asset Library** retains shelf
guidance. Save your Scene and Build Game from your own project; only used dependencies and their
notices/provenance are packaged. Uninstall removes the shelf, not external project copies.

Right-click an external model/WAV in the Project folder listing for **Asset Source / Provenance**.
Declare creator/source, license, local notice paths and redistribution confirmation explicitly.
This is your declaration, not a legal certification by Moe Magic. Unknown model rights remain a
publishing block. `asset-source.json` original hashes record history; your project copy is editable.

Five selected CC0 model packs are supplied: KayKit Adventurers 2.0 FREE, Kenney Blocky Characters
2.0, Kenney Food Kit, Quaternius Ultimate Animated Character Pack (Nov 2019), and Ultimate Platformer
Pack (Dec 2021). Supported OBJ/MTL, JSON glTF and two official Kenney static FBX examples include complete dependencies.
FBX supports contained/embedded PNG/JPEG and material sections, plus bounded linear skeletal
skinning and baked TRS animation. Four nonzero influences per vertex are allowed; unsupported
morphs, constraints and over-limit assets are rejected, not silently discarded. The selected
Worker_Male_Moe4 derivative and its conversion receipt are supplied separately from its unsupported
original. Existing bounded animated glTF support remains available.
Unsupported GLB and the morph-bearing bow variant are excluded from this shelf, not silently converted.

The nine audio packs supply 75 decoder-validated WAVs. Spatial3D still requires mono.
`StarterLibrary/SourceAudio` separately retains the original Kenney OGGs with provenance.
They are **not AudioClips**: export selected sounds to a supported WAV using an external tool,
then copy the WAV and notices into project-owned `assets/audio`. Renaming the extension is not
conversion. Existing WAV derivative recipes are documented in the shelf README and adjacent
`WAV/DERIVATIVES.md` files.

## License and Windows security

Read the Moe Magic Engine Free Proprietary License, also shown by setup.
There are no engine license fees, royalties or revenue thresholds for the supplied version.
You own your original game. Free/commercial games may distribute the supplied Player/runtime
and required dependencies through Build Game; keep required notices and the built-in Moe Magic
splash/branding. Moe-owned sample/template scripts and content may be adapted into your games.
Editor redistribution, engine-source redistribution or modified-engine redistribution requires
separate permission. Third-party assets retain their independent terms; CC0 remains CC0.

This release is unsigned. Windows may show Unknown Publisher, an unrecognized-app warning,
or block it under Smart App Control/enterprise policy. Do not disable security protections.
Obtain the installer and checksum from the [official GitHub releases](https://github.com/mra1991/MoeMagicEngine/releases).
The adjacent SHA-256 checksum detects changed download bytes, not publisher identity or safety.
A 64-bit Windows computer with an OpenGL 3.3-capable GPU/driver is required; end users do not need
Visual Studio, source code, Pandoc or Inno Setup.

## About these guides

**Help > User Manual** opens the installed offline guide. Installer updates do not replace
external projects. Create a fresh sample to follow these walkthroughs: the former Ultimate
Platformer is now **Windwake Courier**, with its original folder name and compatible progress
keys. Pot Pursuit is no longer a template. Older screenshots are labeled by their original
edition and illustrate specific controls, not current game content or acceptance testing.

Use **Edit > Preferences > Editor Text Size** to choose Compact, Comfortable or Large in
the editor. The offline guide uses your browser's zoom controls.
