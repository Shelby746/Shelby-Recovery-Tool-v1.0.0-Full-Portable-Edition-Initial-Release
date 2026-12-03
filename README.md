<h1 align="center">Shelby Recovery Tool v1.0.0</h1>

<p align="center">
  Portable Windows toolkit for Android device servicing and MediaTek flashing.<br />
  Initial source release.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D4?style=flat-square" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/version-1.0.0-0A84FF?style=flat-square" alt="Version 1.0.0" />
  <img src="https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square" alt="MIT license" />
</p>

<p align="center">
  <a href="../../releases">Releases</a> &nbsp;·&nbsp;
  <a href="#overview">Overview</a> &nbsp;·&nbsp;
  <a href="#capabilities">Capabilities</a> &nbsp;·&nbsp;
  <a href="#requirements">Requirements</a> &nbsp;·&nbsp;
  <a href="#development">Development</a>
</p>

---

## Overview

Shelby Recovery Tool is a Windows application for Android device servicing:
MediaTek firmware flashing, ADB and Fastboot operations, partition management and
driver deployment. It is distributed as a portable build, so it runs without an
installer.

This repository is the initial v1.0.0 source release. It contains the
application source, the portable build, supporting tools and drivers.

## Capabilities

- **MediaTek flash** — scatter-based firmware flashing.
- **ADB tools** — device detection and command execution over Android Debug
  Bridge.
- **Fastboot tools** — device detection and `getvar` information.
- **Partition management** — partition-level operations on supported devices.
- **Portable application** — self-contained Windows build.
- **Driver support** — MediaTek and Transsion USB drivers.
- **Development resources** — scripts, dependencies and supporting utilities.

## Repository layout

| Path | Contents |
| --- | --- |
| `Tool/` | Portable application: launcher, Electron runtime, resources and locales |
| `Source/` | Application source |
| `tools/` | Supporting utilities and drivers |

The same tree is published as `Shelby-Recovery-Tool-v1.0.0.zip` on
[Releases](../../releases).

## Run

Launch `Tool/Shelby Recovery Tool.exe`. No installer is required; the folder is
self-contained.

## Requirements

- Windows 10 or Windows 11, 64-bit
- Android USB drivers for the target device
- A data cable and a device for testing
- Git and the project dependencies for development work

## Development

1. Clone the repository.
2. Review the committed source under `Source/` and the build resources under
   `Tool/`.
3. Review the project source files.
4. Install the required dependencies.
5. Configure the development environment.
6. Build and test the application.

```bat
git clone https://github.com/Shelby746/Shelby-Recovery-Tool-v1.0.0-Full-Portable-Edition-Initial-Release.git
```

## Supported technologies

- Android Debug Bridge (ADB)
- Fastboot
- MediaTek platform utilities
- Windows application development
- Firmware and partition management

## Warning

- Verify device model and firmware compatibility before flashing.
- Back up important data before any device operation.
- Incorrect flashing or partition operations can cause boot failures or data
  loss.
- The software is provided for device-servicing and educational use, at your own
  risk.

## License

MIT — see [LICENSE.txt](LICENSE.txt). Copyright (c) 2026 Shelby.
