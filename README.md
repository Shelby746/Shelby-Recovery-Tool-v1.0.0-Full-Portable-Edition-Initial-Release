<h1 align="center">Shelby Recovery Tool v1.0.0</h1>

<p align="center">
  Portable Windows toolkit for Android device servicing and MediaTek flashing.<br />
  Initial source and portable-build release.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D4?style=flat-square" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/version-1.0.0-0A84FF?style=flat-square" alt="Version 1.0.0" />
  <img src="https://img.shields.io/badge/runtime-Electron-47848F?style=flat-square" alt="Electron" />
  <img src="https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square" alt="MIT license" />
</p>

<p align="center">
  <a href="../../releases">Releases</a> &nbsp;·&nbsp;
  <a href="#capabilities">Capabilities</a> &nbsp;·&nbsp;
  <a href="#download">Download</a> &nbsp;·&nbsp;
  <a href="#run">Run</a> &nbsp;·&nbsp;
  <a href="#source-tree">Source</a> &nbsp;·&nbsp;
  <a href="#faq">FAQ</a>
</p>

---

## Overview

Shelby Recovery Tool is a Windows application for Android device servicing:
MediaTek firmware flashing, ADB and Fastboot operations, partition management and
driver deployment. It is distributed as a portable build, so it runs without an
installer.

This repository is the initial v1.0.0 source release. It contains the application
source, the portable build, supporting tools and drivers.

## Capabilities

- **MediaTek flash** — scatter-based firmware flashing.
- **ADB tools** — device detection and command execution over Android Debug
  Bridge.
- **Fastboot tools** — device detection and `getvar` information.
- **Partition management** — partition-level operations on supported devices.
- **Driver support** — MediaTek, Transsion and Penumbra USB drivers, with batch
  installers under `Tool/resources/drivers/`.
- **Bundled tools** — `adb`, `fastboot`, `antumbra` and `shelby-run` under
  `Tool/resources/bin/`.
- **Portable application** — self-contained Electron build.

## Download

| Artifact | Size | SHA-256 |
| --- | --- | --- |
| [`Shelby-Recovery-Tool-v1.0.0.zip`](https://github.com/Shelby746/Shelby-Recovery-Tool-v1.0.0-Full-Portable-Edition-Initial-Release/releases/download/Source_release/Shelby-Recovery-Tool-v1.0.0.zip) | 403.3 MB | `c697d4c445ada895a82ad63d6226c6be222a1698eef5210f0d2e79f82b4e6f9c` |

The [Source_release](https://github.com/Shelby746/Shelby-Recovery-Tool-v1.0.0-Full-Portable-Edition-Initial-Release/releases/tag/Source_release)
archive contains the application source, the portable build, the drivers and the
supporting tools. The same tree is committed in this repository.

### Verify a download

```powershell
Get-FileHash .\Shelby-Recovery-Tool-v1.0.0.zip -Algorithm SHA256
```

## Run

From the extracted release archive or a clone with Git LFS materialised:

```bat
Tool\Shelby Recovery Tool.exe
```

The folder is self-contained. No installer, no Python runtime and no separate
Electron install are required.

### Two executables in the bundle

| File | Size | Role |
| --- | --- | --- |
| `Tool\Shelby Recovery Tool.exe` | 238.3 MB | Main portable application |
| `Tool\Shelby Portable Tool v3.0.1.0[Fixed Windows].exe` | 210.0 MB | Alternate portable launcher included in the bundle |

Both files are stored through Git LFS. A clone that skipped LFS leaves 134-byte
pointer files behind. Fetch the real binaries with:

```bat
git lfs install
git lfs pull
```

Check the size after pulling:

```powershell
Get-Item "Tool\Shelby Recovery Tool.exe" | Select-Object Length
```

Expected: `249904640`.

## Repository layout

| Path | Contents |
| --- | --- |
| `Tool/` | Portable application: launcher, Electron runtime, `resources/app.asar`, locales |
| `Tool/resources/bin/` | `adb.exe`, `fastboot.exe`, `antumbra.exe`, `shelby-run.exe` and support DLLs |
| `Tool/resources/drivers/` | MediaTek, Transsion and Penumbra driver installers and batch files |
| `Source/Shelby-Tool-Source.js` | Merged source reading copy, 623 KB |
| `Source/README.md` | How the merged source is organised |
| `tools/extract-asar.mjs` | Extracts `app.asar` into its real module tree |
| `tools/split-source.mjs` | Splits the merged source back into its 38 original sections |

## Source tree

`Source/Shelby-Tool-Source.js` is a single reading copy. Every module keeps its
own scope inside a named wrapper and is labelled with the file it came from.
Imports and requires are omitted because the listing has no module system.

```bat
node --check Source\Shelby-Tool-Source.js
```

The file passes the syntax check. It is a reading copy, not a build entry point:
the repository has no `package.json`, dependency lock or build script, so a clean
rebuild from this tree alone is not documented.

Two tools are included for working with the packaged application:

```bat
:: Extract the authoritative module tree from the packaged app
node tools\extract-asar.mjs Tool\resources\app.asar .build\asar

:: Split the merged reading copy into its original files
node tools\split-source.mjs
```

`app.asar` is the packaged module tree with imports intact. `split-source.mjs`
writes the 38 sections to `.build/split/` and never modifies the listing.

## Requirements

- Windows 10 or Windows 11, 64-bit.
- Android USB drivers for the target device; the bundle includes MediaTek,
  Transsion and Penumbra installers.
- A USB data cable and a target device for testing.
- Git and Git LFS only when running from a clone.
- Node.js only for the two scripts in `tools/`; the application itself does not
  need it.

## FAQ

<details>
<summary>Is this the current Windows build?</summary>

No. This is the initial v1.0.0 release. The current desktop application is
<a href="https://github.com/Shelby746/Shelby_Recovery_Tool_V2.2_Source">Shelby Recovery Tool 2.2</a>,
a Python and PySide6 build with a setup guide and self-test.
</details>

<details>
<summary>Why does Windows warn about the executable?</summary>

The build is not code-signed. SmartScreen reputation improves with install count,
and portable Electron applications are common false positives. Verify the
SHA-256 of the ZIP before extracting it.
</details>

<details>
<summary>Why are the executables only 134 bytes after cloning?</summary>

Git LFS pointers. Run `git lfs install` and `git lfs pull` inside the clone, then
check that `Tool\Shelby Recovery Tool.exe` is 249,904,640 bytes.
</details>

<details>
<summary>Can I rebuild the application from Source/?</summary>

The merged JavaScript passes `node --check`, and `tools/extract-asar.mjs` recovers
the authoritative module tree from `app.asar`. There is no package manifest or
build script in this repository, so the original packaging command is not
reproducible from this tree alone.
</details>

<details>
<summary>Does it write to the registry or require admin rights?</summary>

The application runs from its own folder; no installer is involved. The driver
installers under `Tool/resources/drivers/` are separate executables and may
request elevation when they are run.
</details>

## Warning

- Verify device model and firmware compatibility before flashing.
- Back up important data before any device operation.
- Incorrect flashing or partition operations can cause boot failures or data
  loss.
- The software is provided for device-servicing and educational use, at your own
  risk.

## Related builds

| Build | Platform | Where |
| --- | --- | --- |
| Shelby Recovery Tool 2.2 | Windows x64 | [Python and PySide6 desktop application](https://github.com/Shelby746/Shelby_Recovery_Tool_V2.2_Source) |
| Shelby Recovery Tool 2.0 | Android | [Trial APK](https://github.com/Shelby746/shelby-recovery-tool-android) |
| Shelby Recovery ADB Tool 1.9 | Android | [Source and signed APKs](https://github.com/Shelby746/Shelby-Recovery-ADB-Tool-v1.9-Android-ADB-Fastboot-Utility-Full-Source-Code) |
| Shelby Recovery Tool 1.0.0 | Linux x64 | [Electron bundle](https://github.com/Shelby746/shelby-recovery-tool-linux-version) |
| SHELBY VIBECODER 02 | Windows x64 | [Desktop agent console](https://github.com/Shelby746/Shelby-VibeCode-21) |

## License

MIT — see [LICENSE.txt](LICENSE.txt). Copyright (c) 2026 Shelby.
