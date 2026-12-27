# Moe Magic Engine — public download and upgrade

Use the [official stable release](https://github.com/mra1991/MoeMagicEngine/releases/latest).
Download the Windows x64 Setup executable and its matching .sha256 file from the
same release. The filename includes the version. For an older release, see the
[release history](history/PUBLIC_RELEASE_NOTES.md); not every installer is retained.

Compare the EXE's SHA-256 against the adjacent text file before installation. A matching checksum
establishes unchanged bytes, not publisher identity or safety.

The current installer is **unsigned**. Windows may report Unknown Publisher/unrecognized app,
or Smart App Control/enterprise policy may prevent execution. Do not disable security protections.
No code-signing certificate, trust bypass, updater or automatic download is supplied.

## Requirements and first steps

Use 64-bit Windows with an OpenGL 3.3-capable graphics driver. No source checkout, Visual Studio,
C++ toolchain, Pandoc or Inno Setup is needed to use the installed product.

Run setup, read the free proprietary license, then launch the normal Start Menu/optional Desktop
shortcut. For upgrades, keep the existing normal destination; setup replaces application files,
updates Installed apps and shortcuts, and preserves external projects/settings/saves. About and
installed-app metadata should match the version on the release page. Create a writable
project from Blank / Basic 3D, one of the five starters or a complete game outside
the installation. Use Help > User Manual for the offline reference and tutorials.
Asset Browser > Shared Library searches the selected library; Plan Add to Project > Add to Project
copies the selected dependency/notices closure without overwriting existing bundles. SourceAudio OGGs require WAV
export in an external tool; only supported project WAVs can be AudioClips.

## Rights

The full approved license governs use. The supplied binaries may be used without
fees, royalties or a revenue threshold for personal, educational, free or commercial games.
Your original game content/code remains yours. Build Game's runtime/dependencies may be distributed
with games, including via commercial storefronts; keep notices and mandatory Moe Magic splash/
branding. Moe-owned sample/template gameplay scripts and content may be adapted into your games.
Redistribution of the Editor or engine source requires separate written permission.
Third-party assets retain their own licenses; CC0 remains CC0.

## Current scope and limits

The v2.3.0 package (distribution format 10) includes the compiled Web template, native preview,
license, manuals, Blank / Basic 3D, [five starters](user-guide/STARTERS.md), Windwake Courier,
Cinder Relay, Little Tug, Long Night and the curated Shared Library.
It writes Scene 60 and prefab 53 and supports Lua APIs 1–31. No AI service is needed.
Ollama and model weights are optional external installations. All template projects are independent, with no shared-library lookup or implicit project fallback.
About includes **Support Moe Magic on Patreon**, opening the owner-confirmed
https://patreon.com/MoeMagicEngine through the same safe handler as GitHub.

Web requires accelerated desktop WebGL2 and floating-point target support. Open
**File > Build Game...**, select **Web**,
then **Build Web**. Preview the folder;
upload the generated `-itch.zip` unchanged to an itch.io HTML Game page. Do not ZIP the parent
folder or manually edit/repack output. If only ZIP creation fails, the folder remains usable and
**Retry ZIP** revalidates that output. See the [Web workflow and limits](WEB_BUILD_FORMAT.md).
The owner confirmed actual hosted acceptance in Chrome and Incognito for the v1.0.1 publication at
https://mra1991.itch.io/ultimate-platformer-coin-run; local archive checks were not substituted.
That upload is historical evidence, not a test of any current ZIP.
Create fresh installed samples for current content. Local checks do not establish hosted
behavior or compatibility on an independent clean machine.
For installation and first steps, see [Getting Started](../GETTING_STARTED.md).
