# Asset library and project provenance

## v2.1.0 sample audio

Windwake Courier's three pursuit loops are original procedural PCM audio,
not an additional third-party pack. The recipe, fixed seeds, format and output
fingerprints are identified in `assets/audio/windwake/SOURCE.txt` in the project.
Other sample content retains its respective attribution and notice requirements.
The title change does not rename the Quaternius Ultimate Platformer Pack.

## v2.0.1 Cinder menu music intake

The Shared catalog carries [SpacyLoop by ElectronicFreaker](https://opengameart.org/content/spacyloop)
under CC0-1.0. The creator's exact OGG remains SourceOnly. The supported AudioClip is the stereo
22,050 Hz PCM16 WAV, prepared with a fixed periodic low-pass and two-to-one downsample by
`scripts/prepare-cinder-music.py`. `SOURCE.txt` records the original and converted fingerprints
and accompanies the official CC0 text. Native intake copies only the selected WAV, two notices
and project provenance; the source OGG does not enter game closure. File validation and prepared
volume do not establish audible mix or listening acceptance.

## v1.22 owner-correction FPS selection

The owner-authorized presentation correction adds only Kenney Blaster Kit2.1 `blaster-f`
(OBJ, matching MTL and colormap), Sci-fi Sounds `laserSmall_000`, Impact Sounds
`impactSoft_medium_000` / `impactSoft_heavy_000`, and BMacZero `clipload2.wav`. Each source is
CC0; original notices and creator URLs accompany the exact selection. Project/Shared discovery
found no suitable standalone gun/shot/reload closure. Existing Kenney UI `click1.wav` supplies
the dry click. No unrelated pack or unknown-license local model is admitted.

`scripts/prepare-fps-feedback-assets.py` pins the downloaded archive/file hashes, extracts only
the selected files and converts the three OGG sources to mono PCM16 at their original rate and
duration (arithmetic channel mean, no normalization or trimming). Per-bundle `DERIVATIVES.md`,
`SELECTION.md` and notices record the tool versions, sources and hashes. Original OGGs are
source-only; runtime AudioClips use WAV. Shared metadata identifies weapon, fire, reload and
damage art/sounds, not native behavior; the existing curated count and catalog schema are unchanged.

Public plan/commit intake created Cinder's `relay-blaster`, `relay-shot`, `relay-impact`,
`relay-damage`, `relay-reload` and `relay-dry-click` bundles with asset-source receipts. Scene
settings own gain/pitch/alignment; the cosmetic gun does not own the logical muzzle or damage.
The old prototype assets remain local/project history but are no longer the encounter's selected
presentation. Asset provenance is established; owner audible/visual acceptance is a separate gate.

## v1.18 Rally pickups

The source project contains only the Shared Library selections `Thunder.gltf` and `Star.gltf`
from Quaternius' Ultimate Platformer Pack. Each is a one-mesh glTF with an embedded buffer.
The separate `rally-thunder` and `rally-star` project bundles each contain the unmodified model,
the CC0 notice (SHA-256 `de990ef6fc68cffd7fd1ae342c4d0c823b541b8848d8f76bca5d3339f4de6f6e`),
and the public intake receipt with source identity, author, license and hashes. Model SHA-256:
Thunder `132503375a337dc7d4e902247525a9cc2b527825059e1b4b963d528b0f4d0d5b`;
Star `f67636d352ed594dba8c0bc8e6c31ef96b373d79b0bbc8b75c45e8e3c2535f05`.
There is no additional pack, external texture, new rig, or runtime Shared Library dependency.

## v1.17 candidate Rally selection

Only Shared `platformer:Level and Mechanics/glTF/Fence_Middle.gltf` was added through the public
plan/commit intake into `assets/models/rally-fence`. The embedded-buffer model is14,570 bytes,
SHA-256 `2d771c3c1292c92421470a080b20d4df4c2a2917b3b9adddd0b3bbc144b1117a`.
The374-byte Quaternius CC0 notice has SHA-256
`de990ef6fc68cffd7fd1ae342c4d0c823b541b8848d8f76bca5d3339f4de6f6e`.
Model, notice and asset-source receipt total16,433 bytes; no other fence variant or archive is added.
The existing Worker four-influence derivative and Kenney kart/wheel/texture remain byte-identical.
Fence collision is authored explicitly; the glTF itself does not supply collision.

## v1.16 candidate texture provenance

Provenance1 also accepts first-level `assets/textures/<bundle>/asset-source.json`. Material
dependencies close their present declarations and exact notice hashes into both native and Web
packages. Malformed present declarations fail; historical undeclared textures remain compatible.
This does not expand the Shared catalog to images or introduce an arbitrary download/file API.

The approved Rock030 intake is only ambientCG's unchanged 1024x1024 1K JPG colour, 1,483,352 bytes,
SHA-256 `1dca8a336518ce0adca4b5cbe2ab30819c8769388f1c15278082a99f022c615a`.
Its local notice/declaration identifies the [official source](https://ambientcg.com/view?id=Rock030)
and [CC0 permission](https://docs.ambientcg.com/license/). No normal/roughness/displacement map or
archive is shipped. Rock_2 remains ordinary selected Quaternius Shared intake with dependencies.
The implementation report distinguishes copied/intake evidence from final publication acceptance.

## v1.15 released intake and image provenance

The approved plan selects
only used Platformer Cloud_1 and RockPlatform_Tall bundles, the verified Kenney Skyboxes day panorama
and OwlishMedia Happy Clappy Loop, all CC0. Originals are unchanged. Owner approved the music's fit
and confirmed native/browser audibility. Reproducible2048x1024 sky/PCM16 music derivatives and exact
source/notice hashes are in their project-owned declarations and the v1.15 implementation report.
The existing HUD recipe adds a Blue icon from the retained Quaternius Gem mesh.

Provenance1 now accepts a first-level bundle beneath `assets/images/`, with the same closed schema,
containment, exact notice hashes and atomic editor declaration authority as models/audio. Every
stored sky reference closes through Windows/Web, even in Gradient. Invalid declarations fail
actionably; undeclared authored images remain compatible. Original derivation inputs are not
automatically bundled. Shared catalog1 is not expanded to images; no generic agent file writer.

## v1.14 selected sample intake

Sky Orchard adds only the existing CC0 Kenney Food Kit2.0 carrot OBJ/MTL/colormap and notices,
Quaternius Ultimate Platformer Question Cube glTF and Bouncer glTF with their notices.
The three project folders `orchard-carrot`, `orchard-reward-box`, `orchard-bouncer` contain
public plan/add `asset-source.json` receipts with original hashes and dependencies. Original
Shared sources are unchanged. Metadata tags identify healing/reward/bounce **art**, not behavior.
Only the exact approved project carrot OBJ is newly excepted from Git ignore; unaudited local
models remain ignored and are neither deleted nor included in distribution.

Current v1.14.0 supports OBJ, bounded JSON glTF, static FBX and the bounded skeletal FBX/TRS
path introduced in v1.7. Project-owned selected Lever/Door/Cannon and Worker_Male_Moe4 copies retain
their provenance/dependencies. Catalog/provenance remain version 1; current distribution is8,
candidate Scene49/prefab43/API24. Earlier version-specific paragraphs below describe their introduction.

## v1.7.0 selected skeletal FBX derivative

The reviewed Quaternius Worker_Male_Moe4 entry is Skinned / Animation Present, with 23 joints,
17 clips and six material sections. Add to Project copies its FBX, CC0 License, conversion README
and full JSON receipt; schema-1 `asset-source.json` records the original/derivative relationship.
The original over-four-influence FBX is retained in the repository, excluded from installed and
game closure. Exact inventory hashes and deterministic conversion are documented alongside it.
UltimatePlatformer uses its independent `assets/models/workshop-worker-moe4` copy. Catalog 1,
provenance 1 and distribution 6 are unchanged; no runtime library mount or automatic weight trim.

## v1.6.0 selected kart addition

v1.6.0 added the reviewed **Kenney Car Kit 3.1 — Rally selection**, not the full upstream
archive. The existing catalog receives three static art descriptors for extracted chassis, static
driver and one wheel reused four times; exact seven-file size/hash inventory remains authoritative.
`assets/models/kenney_car-kit-rally/DERIVATIVES.md` records the official archive URL/hash, selected
source hash, group extraction and ordinary art-node alignment. The catalog carries these derivation
facts and both retained notices into schema-1 project provenance. UltimatePlatformer owns its copy;
Players retain no shared-root dependency. Catalog/provenance 1 and distribution 6 are unchanged.

The following is the v1.1.0 accepted implementation reference. The completed
execution plan owns scope; completed
historical checkpoints are in the implementation report.

## Project-owned source records (schema 1)

Each new first-level bundle under `assets/models` or `assets/audio` owns `asset-source.json`.
The exact marker is `MoeMagicAssetSource`, version 1. Required fields are `origin`
(`kind`, `libraryId`, `assetId`, `revision`), `creator`, `package`, `sourceUrl`, `license`
(`identifier`, `url`, `attributionRequired`, `attributionText`), `notices`, `files`,
`derivations`, and `declaration` (`redistributionConfirmed`, `note`).

`SharedLibrary` records an origin, not a signature or legal certification. `UserDeclared`
has empty origin IDs/revision and requires the user's explicit redistribution confirmation.
Source/license URLs are informational HTTPS links, never fetched during import/build; an empty
source URL requires the declaration's explanation of original/local work. Attribution text is
required when its flag is true. At least one bundle-local notice is required.

Notice entries contain `path` and `sha256`; file entries contain `path`, `originalIdentity`,
and `originalSha256`. Original file hashes describe intake history, not a lock on project edits.
Notice hashes remain strict: changing a notice requires explicitly updating the declaration.
Derivations contain `description`, informational `inputs`, and bundle-relative `outputs`.
An input can describe an original not included in the runtime bundle.

The strict UTF-8 codec rejects unknown/duplicate fields, unsupported versions, wrong types and
escaping paths. Limits: 1 MiB record, 4,096 files, 64 notices/derivations, 4 KiB ordinary text,
1 KiB identities/paths. Serialization is deterministic, with sorted unordered record arrays and
no timestamps or machine paths. Required notice resolution checks exact case and rejects links/
reparse paths. Runtime model loading does not depend on this metadata.

## External declarations and publishing

Right-click a project model or WAV in the Asset Browser's folder listing and choose
**Asset Source / Provenance**. Supply creator, source, license/attribution, bundle-relative
notice paths (one per line), explanation and confirmation, then explicitly save. This writes
only the declaration; failure retains the prior record. It does not dirty a Scene or create a
Scene Undo entry. Editing is unavailable during Play.

Unknown model roots remain local-only until a valid declaration and notices permit publishing.
Legacy approved-root notice checks still apply and cannot be bypassed by a declaration. Existing
unrelated WAV policy is unchanged; newly declared WAV bundles contribute their notices.

Windows and Web share the saved-content closure. Only used models/audio, importer-discovered
dependencies, their provenance and notices are included—not every original file listed in a
record. Both linked runtimes carry the unmodified ufbx license even when no FBX is used. Web
retains declared notice identities beside provenance and its legacy Licenses presentation copies.
Scene 37, prefab 31, Project 1 and Lua API 12 are unchanged.

## Static FBX boundary

Pinned unmodified ufbx 0.23.0 feeds the existing CPU model-import result. ASCII/binary static
polygon meshes, instances, transforms, axes/units, material sections, normals, RGB/UV0 and
contained or embedded PNG/JPEG are supported. The later v1.7 path also supports bounded linear
skeletal deformation and baked TRS clips; morphs, constraints and over-limit skin weights remain rejected.
FBX does not construct a Scene hierarchy or introduce a separate gameplay/rendering path.
The adapter converts FBX UV V once for top-first decoded image rows. Web uploads RGB sRGB
textures as opaque RGBA so WebGL 2 can generate the existing mipmap chain; native uploads are
unchanged. The early native/Chrome checkpoint is recorded separately from package acceptance.

## Shared catalog and Add to Project

The editor owns one immutable `MoeMagicSharedAssetCatalog` version-1 snapshot. The explicit
shipping inventory and `installer/shared-library-metadata.json` generate it; no geometry corpus
import or ambient directory discovery populates search. Repository builds prepare
`build/SharedLibrary/catalog.json`; installed builds use `StarterLibrary/catalog.json`.
Missing/invalid catalogs disable only Shared Library and explain build/repair.

The catalog contains `libraryId`, `revision`, `packs`, `files` and `assets`. Packs carry factual
creator/source/license/notices/derivations. Files record source/shelf identities, exact size/hash
and role. Assets record a stable origin ID, revision, entry and dependency IDs, type/format,
category/tags, support reason and static/skinned/animation capability facts. Stable IDs do not
depend on installation path or byte hash. Descriptor/closure revisions are deterministic SHA-256;
the process generation advances independently on catalog publication. Names and art tags do not
claim gameplay mechanics. Source-only OGG remains inspectable, not an AudioClip or conversion action.

Limits: 8 MiB text, 1,800 files/assets, 64 packs, 32 tags of 64 bytes and 4,096 dependency references.
Queries accept up to 256 bytes and pages of 1–100 copied descriptors. Unknown references, escaping
or case-colliding paths and duplicate fields are rejected before snapshot publication.

Asset Browser defaults to **Project**. **Shared Library** offers keyword, type and pack filters,
details/provenance, known origin copies and **Plan Add to Project**. The plan displays the bundle,
count/bytes and notices before **Add to Project**. An optional explicit new-copy name resolves a
conflict without overwriting the existing copy. Adding reveals the new project asset; assignment
or instantiation remains a separate ordinary editor action.

`EditorAssetIntakeOperations` holds at most one opaque plan. New plans, Refresh, catalog/index
generation changes and consumption invalidate it; Add is blocked during Play. Selected files are
streamed/hash-verified into an invocation-owned `Library/AssetIntake` stage. The production CPU
model/audio importer validates that temporary project layout before a non-overwriting atomic
bundle rename. There is no GPU allocation, Scene dirtying, history operation or shared runtime mount.

AlreadyPresent requires current exact file, notice and declaration bytes—not a matching filename
or historical original hash. Edited/missing origin copies return Conflict. Failure before rename
cleans only the owned stage. Failure to refresh the index after publication returns
PublishedIndexRefreshFailed and preserves the complete bundle; use Project Refresh, not recopy.
Crash-left stages are ignored; there is no broad startup cleanup. Players load project content only.

Distribution format 6 introduced the catalog, static FBX, sample provenance and linked ufbx notice.
Current format 7 retains those records and includes the later navigation closure/notices.
