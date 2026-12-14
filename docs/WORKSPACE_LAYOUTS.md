# Editor layouts

Open **Layout** on the main menu bar. The check mark shows the active layout. Drag a
panel tab to move it, or drag a divider to resize the adjoining panels. Use **Window**
to reopen a panel, including **AI Designer**, **Game**, or an **Orthographic View**.

| Layout | Where to work |
| --- | --- |
| Default | Use the central Viewport's Scene and Game buttons, with Hierarchy and Materials on the left, Inspector on the right, and Asset Browser and Console in the lower tabs. |
| 2 by 3 | Scene, Game and Inspector across the top; Hierarchy, Asset Browser and Console below. Use this to edit from one camera while checking the primary game camera. |
| 4 Split | Perspective and Top above Front and Side, plus supporting tabs and Inspector at the right. |
| Tall | A full-height Viewport between two vertical stacks of tools. |
| Wide | A full-width Viewport with compact tools below. |

## Save or restore a workspace

Choose **Layout > Save Layout As...**, enter a name and click **Save**. You can keep up
to 16 custom layouts. Names may contain 1–40 English letters, digits, dashes, underscores
and internal spaces. Names are case-insensitive for uniqueness. Built-in names are reserved.

The editor remembers the last selection, open panels and working arrangement when you
relaunch. Choosing a custom layout from the menu recalls its saved snapshot. To keep
further changes as another snapshot, save under a new name. **Rename Layout** changes
the name only. **Delete Layout** asks for confirmation; deleting the active custom layout
returns to Default.

**Restore Built-in Layout** reapplies the selected built-in, or Default if a custom layout
is selected. **Window > Reset Layout** always returns to Default. Neither action removes
valid custom snapshots. If a saved file is unreadable or malformed, the editor falls back
without overwriting it. Back it up before using **Window > Reset Layout** to authorize
replacement of that file.

Layouts are personal, not part of a Scene, project or game export. The existing per-user
`%LOCALAPPDATA%\MoeMagicEngine\Editor\imgui.ini` stores panel geometry, visibility,
the active name and named snapshots. Old arrangements without visibility flags reopen
with the original default panel set. The installation's default seed stays read-only.
A personal layout such as **Moe** is not a shipped preset.

Switching layouts does not save or reload a Scene, change selection, clear Undo history
or start another simulation. Finish an active Inspector or gizmo edit before switching.
An attached AI Designer stays open even if the chosen layout normally hides it; closing
its panel explicitly still follows the normal detach rules.

## Use the views

Click inside a Scene image to focus it. The views share objects and selection; only
the active Scene image gets the transform gizmo. Click geometry to select it, then use
Move, Rotate or Scale. Local/World and Snap apply to the same selection in every view.

- **Perspective:** right-drag to look, middle-drag to pan, Alt+left-drag to orbit and
  use the wheel to change field of view. In Edit, W/A/S/D move and Q/E move vertically.
- **Top, Front, Side:** look along −Y, −Z and −X respectively. Middle-drag to pan,
  use the wheel to zoom, or pan with W/A/S/D in Edit. **Reset View** recenters that
  view near the perspective camera's look target. Each view keeps its own pan and zoom
  in the session; they are not saved as project cameras.
- **F** frames the selection in the active Scene view. Focus the image first, or use
  Hierarchy or Inspector when not editing a value. Text fields and dialogs keep priority.
- **Game:** requires one active, enabled primary Camera. In Play, click the Game image
  for gameplay input. If the regular Viewport switches to Game on Play, choose Scene
  there to inspect the live world. Runtime objects are read-only. Stop returns to Edit.

The extra Scene images use the Performance preset without directional shadow maps or
bloom. Check final lighting and the HUD in Game. Extra Scene cameras do not create
players, advance physics or play audio a second time.
