# Input and graphics preference formats

Input preferences store optional player-local rebinding deltas as strict UTF-8 JSON. The
authored `MoeMagicInputActions` format-3 asset remains the immutable base and is never rewritten by
runtime controls. A preferences file is at most 262,144 bytes, has no BOM, uses two-space JSON
indentation, and ends with one newline.

## Current input format: 2

The existing four fields are retained, with version 2 and one additional required
`tuning` object. Use integer `lookPercent` (25–250), `deadZonePercent` (−1 to
preserve the authored values, or 0–50), and `masterPercent`, `musicPercent`,
`effectsPercent` (0–100 each). `invertLook` and `reducedEffects` are Booleans.
The music bus applies to looping nonspatial tracks; one-shots use effects.
Unknown fields and invalid ranges fail loading. A format-1 profile reads with
default tuning, and writes format 2 on a successful commit. Display modes are
a separate graphics preference, not fields in this file.

The tuning defaults are 100 percent for look and all three mix levels,
−1 for dead zone and false for both flags. The dead zone applies to the
effective gamepad axes and sticks **after** matching the authored binding
fingerprints. It does not change the base map. **Reduce FX** suppresses
first-person view kick, reduces ambient particle emission and moderates
impact effects. Lua can respond via `c:reduced_effects()`. It does not set
the [Camera look](POST_AND_LOOKS.md) or the Graphics motion override.

## Format 1

The root has exactly four fields:

```json
{
  "format": "MoeMagicInputPreferences",
  "version": 1,
  "baseMapSha256": "64 lowercase hexadecimal characters",
  "overrides": []
}
```

There are at most 2,048 overrides. Each override has exactly `action`, `type`,
`bindingFingerprint`, `slot`, and `replacement`. `type` is `Button`, `Axis1D`, or `Axis2D`.
`bindingFingerprint` is SHA-256 over the centralized canonical semantic representation of the
original authored binding, including action type, binding shape, ordered logical sources, and the
exact finite dead zone. The closed slot vocabulary is `Key`, `Negative`, `Positive`, `Left`,
`Right`, `Down`, `Up`, `Axis`, and `Stick`, as allowed by the original binding shape.

`replacement` has exactly `device` and `code`. Digital slots accept every released Keyboard key
except Escape, all eight Mouse buttons, and all released standard-Gamepad buttons. `Axis` accepts
only a complete standard-Gamepad scalar axis; `Stick` accepts only a complete standard-Gamepad
stick. Binding overrides cannot add/delete/reorder actions or bindings, edit
processors, or change a binding's authored dead zone or inversion. The separate
format-2 tuning values apply across the effective controls.

Canonical output orders overrides by authored action order, binding order, then slot order. A
generated document is reparsed before storage. Matching base digests require every override to
resolve uniquely and the complete effective map to pass `InputActionMapSerializer::Build`. When
the base digest changed, only uniquely compatible action/type/fingerprint/slot matches are retained
and the retained set is validated as one candidate. Invalid candidates leave the authored base
active. Loading never rewrites the preferences file.

## Profile identity and location

The Player profile digest hashes these UTF-8 fields, each prefixed by an unsigned fixed-width
eight-byte big-endian byte length:

1. `MoeMagicInputPreferencesProfileV1`;
2. validated game name;
3. normalized project-relative startup Scene identity; and
4. normalized project-relative Input Action identity.

Editor preview uses the distinct `MoeMagicInputPreferencesEditorPreviewProfileV1` domain with the
canonical project root identity and fixed project Input Action identity. Only the lowercase
64-character digest enters a filesystem path. Windows resolves `FOLDERID_LocalAppData` through the
Known Folder API:

```text
%LOCALAPPDATA%/MoeMagicEngine/InputPreferences/Player/<digest>/input-preferences.json
%LOCALAPPDATA%/MoeMagicEngine/InputPreferences/EditorPreview/<digest>/input-preferences.json
```

Mutation validates the complete effective map and canonical preference bytes, verifies the exact
previous file bytes or absence, writes and flushes an invocation-owned sibling, then performs an
atomic write-through replacement. The immutable effective map and generation publish only after
storage succeeds. External changes, write/flush/replace failure, unavailable Local App Data, or
invalid persisted data cannot produce an unsaved session-only map. Reset All writes a valid empty
override document; it does not recursively delete a profile directory.

Build Game packages the exact authored Input Action bytes and never copies this file or its profile
directories. Relocating a package does not change its profile identity.

## Graphics preferences

The Windows Player normally stores `graphics-preferences.json` under
`%LOCALAPPDATA%/MoeMagicEngine/GraphicsPreferences/Player/<digest>/`.
This is **not** the input digest. Hash just the length-framed UTF-8 domain
`MoeMagicGraphicsPreferencesProfileV1` and validated game name using the
same eight-byte big-endian length convention and lowercase SHA-256. Moving a
game or changing its startup Scene does not rekey its graphics settings.
Editor viewport choices are not a Player preference file. A separately
selected Windows Player profile uses its own storage root; disposable test
leases are not evidence of the owner's persisted settings.

Graphics data is strict UTF-8 JSON, at most 4,096 bytes, no BOM or duplicate
members. The writer uses two-space indentation and a final newline. The
document is closed; exact keys depend on the chosen representation:

| Version | Fields written |
| --- | --- |
| 1 | `format`, `version`, `preset`. Desktop display, no custom overrides. |
| 2 | Also `display`. Used for a non-desktop window without overrides. |
| 3 | Also `display` and the complete `overrides` object. Used for any non-default override, including on Desktop. |

The format name is `MoeMagicGraphicsPreferences`. Presets are
`Performance`, `Balanced`, `Quality`. Display tokens are `Desktop`
(fullscreen desktop), `Window540`, `Window720`, `Window900`, `Window1080`
(16:9 windows named for their height). Display testing is a Windows Player
operation, independent of applying the quality preset. The writer chooses the
smallest applicable version on each commit, not necessarily the version read.

```json
{
  "format": "MoeMagicGraphicsPreferences",
  "version": 3,
  "preset": "Balanced",
  "display": "Desktop",
  "overrides": {
    "samples": 1,
    "shadows": "1024",
    "bloom": "Preset",
    "simpleWeather": false,
    "lighterParticles": true,
    "reducedFlashes": false,
    "noGrain": false,
    "reducedMotion": false
  }
}
```

All eight keys are required in version 3. `samples` is an unsigned integer
0 (inherit), 1 (no MSAA), 2 or 4. `shadows` is the string `Preset`, `Off`,
`1024` or `2048`; `bloom` is `Preset`, `Off` or `On`. The five switches are
Booleans, initially false. `reducedFlashes` wins over even an explicit bloom
`On`. See [Fine Tune](POST_AND_LOOKS.md#style-quality-and-motion) for effects.

An absent or invalid graphics file selects Quality defaults initially. Invalid
bytes are not overwritten on load; an explicit Apply can replace them after
checking the previous bytes. When custom startup targets cannot be prepared,
the host can retry with 1×, shadows and bloom off while retaining the five
switches. This fallback is not a save. A failed live Apply leaves the prior
active configuration in place.

## Browser storage

The Web Player uses origin-local storage with the URL directory pathname and
the corresponding profile digest. Keys are `MoeMagicWeb1:<directory>:input:<digest>`
and `MoeMagicWeb1:<directory>:graphics:<digest>`. A changed origin, port or
directory can therefore present fresh preferences. Unavailable storage or
an oversized browser value can result in session-only settings. A mismatch
with another tab's write is a conflict, not permission to overwrite it.
Unavailable base graphics presets are skipped; if the selected preset cannot
be offered, the browser starts with Performance. Even that requires the
minimum WebGL 2 floating-point render targets.
