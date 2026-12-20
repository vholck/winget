# winget

Public installers and [winget](https://learn.microsoft.com/windows/package-manager/) manifests for my tools.
The tools are built elsewhere; each release here holds the files of one tool version
(tag `<tool>-v<version>`, e.g. `screenwatch-v1.2.0`), and `manifests/` holds the matching winget manifests,
laid out like [microsoft/winget-pkgs](https://github.com/microsoft/winget-pkgs) (`manifests/<letter>/<publisher>/<name>/<version>/`).

## Install

Once a tool is in the official winget catalogue:

```powershell
winget install vholck.ScreenWatch
```

Before that, or for a version not yet there, from this repo's manifest (needs local manifests enabled once,
in an admin terminal: `winget settings --enable LocalManifestFiles`):

```powershell
git clone https://github.com/vholck/winget; winget install --manifest winget/manifests/v/vholck/ScreenWatch/<version>
```

Or download the installer from [Releases](https://github.com/vholck/winget/releases) and run it.

Newer releases have a `.sig` file beside the installer (`<installer>.exe.sig`): the installer's signature
(ECDSA P-256 over SHA-256, in base64), made where the tool is built. A tool that updates itself checks it against
the public key built into it before it runs the installer, so a file that did not come from the build is refused.
You do not need the `.sig` to install by hand or with winget.

## Tools

| Tool | winget id | What it does |
| --- | --- | --- |
| ScreenWatch | `vholck.ScreenWatch` | Tray app and dashboard that show what keeps the screen on, live and over time, and can turn screens off. |

This repo is written to by the release workflows of the tools' own repos; do not edit `manifests/` by hand.
