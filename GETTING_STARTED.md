# Moe Magic Engine — Getting started

This guide covers **v2.1.0** on 64-bit Windows with an OpenGL 3.3-capable graphics driver.
Editing, playing and building games require neither a compiler nor an AI service. The engine is
free to use under the included proprietary license (`Licenses/MoeMagicEngine.txt`).

## Install and launch

Download the installer and its matching `.sha256` from the
[official releases](https://github.com/mra1991/MoeMagicEngine/releases). Compare the download's
SHA-256 with the supplied value before running setup. The checksum identifies the bytes, not
the publisher. Windows may warn about the unsigned installer or block it under security policy.
Do not disable security protections.

Accept the per-user Programs location or choose another destination in the wizard. Select
the optional Desktop shortcut if wanted. Launch **Moe Magic Engine** from the Start Menu.
Keep the installation together: it includes the Player templates, starter projects, notices
and offline guide. **Help > About Moe Magic Engine** identifies the running version.

For an upgrade, close the editor and Player, then reuse the existing installation folder.
Setup updates the application, metadata and shortcuts in place. It does not turn an
existing game project into a newer sample. If a shortcut starts an older copy, check its
destination and rerun setup into the original folder with the appropriate shortcut selected.

## Make your first project

Launch opens the exact most recent project if valid, otherwise the Project Launcher. It
does not open another recent game or use the current working directory as a fallback.

1. Choose **New Project...** in the launcher or **File > New Project...** in the editor.
2. Pick a **Template** and enter a project name. The name becomes the new folder name.
3. Accept the suggested Documents parent or browse to another existing writable folder.
4. Check the path and click **Create**. Use a new directory outside the installation.

| Template | First thing to try |
| --- | --- |
| Basic 3D | Select an object in Hierarchy, press **F** to frame it, then use Move and Undo. |
| Windwake Courier | Play the Main Menu. Choose **Level Select > Quarry Escape** for a cave chase: steer with A/D or left stick and jump with Space or Face South. The courier runs automatically. |
| Cinder Relay | Play Entry and choose **Begin Campaign** for Outpost, or **Local Versus** for two players on one screen. The first gamepad is player 2; player 1 uses keyboard/mouse or a second pad. |

The samples are independent writable copies with fresh game identities. Never edit installed
`Samples` originals. The Windwake template uses the existing `UltimatePlatformer` project
directory; an older user copy keeps its own content. Copying a project folder manually also
copies its save identity. Use New Project for an independent test game.

Use **Open Project...** or **Open Recent Project** to launch another project in a separate
process. If creation succeeds but launch fails, open the reported folder rather than creating
it again. Packages without a sample inventory may show that template as unavailable.

## Set up your workspace

Open **Layout**. **Default** has a shared Scene/Game Viewport. Try **2 by 3** to keep both
visible, **4 Split** to align objects in Perspective, Top, Front and Side, or **Tall** and
**Wide** for extra space. Click a Scene image to work there. Views share selection and edits.
Middle-drag to pan; use the wheel to zoom in an orthographic view. Use **Window** to reopen
closed panels.

Drag tabs and dividers, then **Layout > Save Layout As...** to keep a personal snapshot.
The last working arrangement returns on launch. Rename or delete custom snapshots from
Layout. **Restore Built-in Layout** restores the selected preset, or Default for a custom
selection. **Window > Reset Layout** returns to Default.

## Ask AI Designer for a change (optional)

Open **Window > AI Designer**. Check the provider, project and attachment status above
**What would you like to build or change?** Local mode uses a separately installed model and
Ollama running with `OLLAMA_NO_CLOUD=1`. The editor checks local metadata; it never installs
or starts a model service. Use **Check local connection** or set the installed model tag in
**Advanced**. Local mode needs no paid account or key. OpenAI Preview is a separate, limited,
paid API option, never a fallback.

1. In **Project access and attachment**, verify the project, allow context and only necessary
   permissions, and choose an allowed build-output parent. For an edit, allow project changes.
   Keep **Ask before each session**, then **Grant and attach**. This does not run inference.
2. In a Basic 3D copy, choose **Examples > Create a marker**. **Send** requests a plan only.
3. Read the proposed steps. Choose **Execute one proposal** for the step you want. Inspect
   the actual target and values before choosing **Approve these exact operations once** or
   **Deny**. Each further step needs a new action. A read may simply return a receipt.
4. Check the result in Hierarchy and the native receipt. Try **Undo** and **Redo** before
   saving. **Stop** cancels pending work, not committed edits. If you changed the Scene
   while reviewing a proposal, request a fresh one.

## Play and build

A project's valid recent Scene takes precedence over its saved startup Scene. To start at
the sample menu, open `assets/scenes/main_menu.json` (Windwake) or `assets/scenes/entry.json`
(Cinder). Press **Play**, then click the **Game** image. In Cinder the capture click engages
look; Escape releases it. **Stop** discards temporary runtime state, not saved progress.
Save Scene edits in Edit mode. Check startup and all destinations in **Window > Build Settings**.

Use **File > Build Game...** and choose an output location outside the project:

- **Windows > Build Windows** creates a stand-alone folder. Move the whole folder, including
  assets, configuration and notices, then launch its Player.
- **Web > Build Web** creates a browser folder and a `-Web-itch.zip` with a root index.
  Choose **Preview** to serve it on localhost, then click **Start Game** for audio/input.
  Do not use `file://`. Cinder needs pointer lock for mouse look and browser gamepad support
  for local versus. **Stop Preview** or closing the editor stops the server. **Show itch.io
  ZIP** reveals the upload-ready archive. If only packaging failed, keep the folder, fix
  the error and choose **Retry ZIP**.

**Help > User Manual** opens the offline instructions and both game tutorials. You can also
open `Documentation/index.html`. **Support Moe Magic on Patreon** opens
[Patreon](https://patreon.com/MoeMagicEngine) on request.

## Add an asset or edit terrain

In **Asset Browser > Shared Library**, search by name/tag, filter and inspect provenance.
Choose **Plan Add to Project**, review files and notices, then **Add to Project**.
Assign the revealed project asset separately. An exact copy reports AlreadyPresent; edited or
missing files report Conflict. Use a different new-copy name to keep both; Add never merges.

Supported model formats include OBJ, bounded JSON glTF, static FBX and bounded skeletal FBX
with baked TRS clips. Skins allow four nonzero influences per vertex. Unsupported morphs,
constraints and arbitrary exporter features may be rejected. For external models and WAVs,
use **Asset Source / Provenance** in the Project listing. Unknown models stay local-only.
Convert SourceAudio OGGs to supported WAVs externally. See **Help > Starter Asset Library**.

To sculpt a pass, open **Assets > Terrain: create / open / sculpt**. Create a 65-sample
draft, choose a path such as `assets/terrain/basin.terrain.json`, and **Save terrain**. On
an unparented object at unit scale and identity rotation, add **Terrain**, assign the file
and enable it. Translation positions its first corner. Terrain supplies its own static floor.

Choose Raise / Lower and **Scene brush**. Drag on the ground and release to commit a stroke;
Escape cancels. Alternatively, enter numerical XZ and use **Preview edit > Apply preview**.
**Undo terrain** affects the resource; Scene Undo affects objects. Save terrain and its Scene
assignment. If the Scene uses navigation, rebake the Navigation Surface and save the changed
reference before Play or Build Game.

## Preferences and uninstall

The per-user `%LOCALAPPDATA%\MoeMagicEngine\Editor\imgui.ini` stores the workspace, separately
from the installed `EditorDefaults/imgui.ini`. Back up a damaged layout file before explicitly
resetting it. **Edit > Preferences > Editor Text Size** offers Compact (13), Comfortable (16,
default) and Large (18), also in the launcher. `Editor/preferences.json` stores that choice;
layout reset leaves it alone. Unwritable or conflicting settings can apply for this session only.

Close editor and Player windows before reinstalling or uninstalling. Setup asks you to close
hosts with unsaved work. Use Windows Installed apps or the Start Menu uninstall entry to remove
the application, shortcuts and registration. External projects, layout, preferences and recent
history stay separate. Upgrade removes only verified unchanged obsolete files from a trusted
inventory. Older personal copies, including the retired Pot Pursuit sample, are not replaced.

The format-9 distribution manifest identifies application inputs by size and SHA-256. Optional
authoring hosts start with `Authoring/moe-magic-game-authoring/SKILL.md`. Normal editing needs
none of that setup. Keep required branding and notices with distributed games. Third-party CC0
assets retain their own terms; the engine, scripts and branding are not CC0. See the included
license for permitted sample reuse and runtime distribution. Editor redistribution needs
separate permission. Setup adds no updater, file association, machine-wide PATH change or service.
