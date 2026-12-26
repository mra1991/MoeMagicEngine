# Persistent Progress and typed prefab authoring

The engine's **save envelope** and a game's **application schema** are separate.
Save settings 1, envelope 1 and Player configuration 4 date from v1.11.0.
Loading an older slot does not by itself rewrite the slot. Lua interprets the
fields for each game; the native host owns storage, revisions and receipts.
See the [sample policies](#sample-policies-in-v220) below.

## Game identity and authoring

Build Settings exposes a separate Save Settings document. Enable progress, save the document and
keep its generated game UUID stable across game rebuilds/relocation. New Project and installed
sample creation generate fresh UUIDs; Basic 3D starts disabled. A manual project copy retains its
identity. Explicit New Identity is a deliberate fork, not an automatic response to load failure.
Missing settings leave older projects disabled and playable. Invalid settings reject Play/Build.
Resolve Save/Discard/Cancel for dirty settings or prefab assets before Play, Build or project/exit
actions. These documents do not create Scene Undo entries.

## Explicit durable state

API22 offers Load, Save, Reset, copied Status and transient run-result clearing. Values are flat
Boolean/finite Number/UTF-8 String records, not objects, world snapshots or arbitrary files. Three
slots, 128 keys, 64-byte ASCII keys, 256-byte strings and 64-KiB envelopes bound each operation.
Load before mutation; await the matching receipt. Accepted means admitted, not saved. One request
is outstanding and mutations are rate limited to one per second. Failed frames publish no I/O.

Writes compare the exact loaded observation. Conflict requires a new Load and project-level
reconciliation; never blindly overwrite. Corrupt/future data is not Missing. Only explicit Reset
can replace such a bounded observation, and Reset writes an empty schema1 revision tombstone.
Project schema migration is Lua policy. Unknown newer schema must be left intact. Reset durable
data first, await success, then clear transient results if that is the game's New Game policy.
See [API22](SCRIPTING_API.md#api-22--explicit-persistent-progress) for exact fields and phases.

Windows uses Known-Folder LocalAppData with separate game and editor-test namespaces. Player
identity survives whole-folder relocation. Editor tests also include the project-root digest,
so Play cannot overwrite Player progress. No actual save enters Build Game or installer payloads.
Per-slot locking, flushed temporary files and atomic replacement preserve prior data on failure;
this is not a power-loss guarantee.

Browser storage is IndexedDB, origin/partition scoped, with success only on transaction completion.
Same-origin path/iframe reload can retain saves. A new random-port Preview may be a different
origin. Guest/private mode, denial, quota, eviction and clearing site data can remove/prevent saves.
There is no cloud sync, cross-origin transfer or memory-only Saved fallback. Normal gameplay may
continue in an explicitly labeled session-only mode.

## One-base prefab variants

In Asset Browser, right-click an ordinary prefab to Create Variant, or Edit Prefab Properties /
Inspect Base. The separate asset panel offers copied typed properties, inherited/effective values,
and override removal. Only the documented scalar/model/material/property whitelist is editable;
hierarchy, Component structure and references remain read-only. Save writes the asset, not existing
Scene instances; instantiated copies retain ordinary Undo/Redo semantics.

A variant names one project-owned ordinary base and its exact SHA-256. It cannot inherit another
variant. Changing base bytes makes the variant stale. Preview Refresh, inspect the effective values,
explicitly accept that digest, then Save. Nothing silently accepts a changed base. Stale/missing/
invalid assets block use before partial publication. Build Game captures the wrapper, base and
only effective used resources. Bases count toward the 32-document runtime closure limit, not an
extra spawn level. See [Prefab format](PREFAB_FORMAT.md) for descriptors, limits and encoding.

## Sample policies in v2.2.0

- [Windwake Courier](user-guide/ULTIMATE_PLATFORMER.md#saved-progress-and-compatibility)
  keeps campaign progress in slot 1, schema 4. Pace has a separate slot 2, schema 1.
  Confirming New Game resets the campaign, not the pace preference.
- [Cinder Relay](user-guide/CINDER_RELAY.md#what-survives-defeat-or-reload)
  uses slot 1, schema 2. It reads the earlier schema 1 and upgrades on the next save.
  Continue restores saved switches, not position or ammunition. Local Versus scores
  are separate from solo progress and last only for that match.
- [Little Tug, Long Night](user-guide/LITTLE_TUG_LONG_NIGHT.md#first-rescue)
  uses slot 1, schema 1. Completing a rescue records the route, score, time and stars.
  Wait for the save confirmation. A guest session cannot guarantee records after relaunch.

## Sample policies in v2.1.0

### Windwake Courier

Slot 1 uses application schema 4. It records the next chapter, ten completion
flags, twelve Gem awards, three rally wins and best places. Results keeps earlier
awards and improves rather than replaces a better finish. Finishing Stormspire
sets Continue to the first skipped chapter, or Stormspire if all ten are complete.
Level Select remains available independently. A checkpoint is attempt-local.

The original three level keys survive the rename. Schema 1 had Green/Pink; 2
added Blue; 3 added the Workshop Rally win. The reader fills later fields in
memory and maps an existing Workshop win to first place. The next recognized
completion writes schema 4. Unknown keys, fields ahead of their declared version,
invalid values and future schemas are not silently treated as fresh progress.
New Game requires confirmation and a successful reset to clear a durable slot.

### Cinder Relay

Slot 1 uses application schema 1, in a **different game identity**. The menu and
mission coordinator share a resume index, ordered goal counts (limits 2, 2, 3)
and completion flags. Continue restores saved goals at insertion, not a snapshot
of player position. Confirmed extraction clears only that mission's partial count
for Replay. A future or malformed slot is left intact; the UI reports unsaved
play. Local Versus never reads or writes this slot.
