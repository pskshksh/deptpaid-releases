# Dohaeris

**Toute facture finit payée.** — *Every invoice gets paid.*

This repository only hosts the **installers** and **automatic update files** of the Dohaeris
desktop app. It contains no source code.

## Download

Open the [latest release](https://github.com/pskshksh/deptpaid-releases/releases/latest) and pick
the file for your computer:

| System                          | File                       |
| ------------------------------- | -------------------------- |
| macOS (Apple Silicon and Intel) | `Dohaeris_<version>_universal.dmg` |
| Windows                         | `Dohaeris_<version>_x64-setup.exe` |
| Linux                           | `.AppImage` or `.deb`      |

## Updates

Once installed, Dohaeris checks for a new version at every start and offers to install it.
Every update is cryptographically signed; the app refuses any update that is not.

## First install warnings

During the pilot phase the installers are not yet signed with Apple or Microsoft certificates:

- **macOS:** right-click the app → **Open** → **Open** the first time.
- **Windows:** in the SmartScreen window, click **More info** → **Run anyway**.
