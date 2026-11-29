<div align="center">

# Dohaeris

Desktop invoicing for small businesses.

[![Latest release](https://img.shields.io/github/v/release/pskshksh/deptpaid-releases?label=release&sort=date)](https://github.com/pskshksh/deptpaid-releases/releases/latest)
[![Release date](https://img.shields.io/github/release-date/pskshksh/deptpaid-releases?label=released)](https://github.com/pskshksh/deptpaid-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/pskshksh/deptpaid-releases/total)](https://github.com/pskshksh/deptpaid-releases/releases)
![Platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Windows%20%7C%20Linux-blue)
![Languages](https://img.shields.io/badge/languages-FR%20%7C%20EN-blue)

</div>

This repository distributes the official installers and automatic updates of Dohaeris.
The source code is private.

## Download

Get the [latest release](https://github.com/pskshksh/deptpaid-releases/releases/latest):

| Platform | Package | Requirements |
| --- | --- | --- |
| macOS (Apple Silicon and Intel) | `Dohaeris_<version>_universal.dmg` | macOS 10.15 or later |
| Windows | `Dohaeris_<version>_x64-setup.exe` | Windows 10 or later |
| Linux | `.AppImage` or `.deb` | Ubuntu 22.04, Debian 12 or equivalent |

## Updates

Dohaeris checks for a new version at startup and asks before installing it. Every update is
signed, and the app rejects any package whose signature does not match.

## Versioning

Releases use calendar versioning, `YYYY.M.N`: the year, the month, and the release number
within that month. For example, `2026.12.0` is the first release of December 2026.
Each release lists its changes in its notes.

## First launch

Installers are not yet notarized by Apple or signed for Microsoft SmartScreen:

- **macOS:** right-click the app, choose **Open**, then confirm.
- **Windows:** in the SmartScreen dialog, choose **More info**, then **Run anyway**.
