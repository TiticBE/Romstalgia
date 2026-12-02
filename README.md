# Romstalgia

English · **[Français](README.fr.md)**

**A retro game collection manager for Windows.** Romstalgia checks your ROMs against reference catalogs (DAT files from
TOSEC, No-Intro, Redump, MAME, FinalBurn Neo…) or your own catalogs, tells you what is complete, misplaced, missing or
unknown, files everything into the official zips, and copies your games to a Recalbox, a Batocera, a MiSTer or
LaunchBox.

Romstalgia is free. It contains and downloads no games: it manages the copies you own.

<a href="https://alternativeto.net/software/romstalgia/about/?utm_source=badge&utm_medium=referral" target="_blank"><img src="https://alternativeto.net/static/badges/badge-compact-color.svg" alt="Romstalgia | AlternativeTo" width="244" height="79" /></a>

![Romstalgia: a TOSEC collection, its tree and a DAT's games](images/main.en.png)

## What it does

Romstalgia is a ROM manager: it checks your files against reference DATs, shows what you have and what is missing, and
puts your collection in order.

- **Check**: your folders, zips and 7z archives are compared with TOSEC, No-Intro, Redump, MAME and other DATs, or with
  your own catalogs. Each game is complete, to be filed, partial or missing; unknown files and duplicates are listed.
- **File safely**: "Add ROMs…" and "Repair the collection…" rename and sort your files the way the DAT expects, always
  after a preview, and nothing is deleted without going through the recycle bin.
- **Know what is missing**: see how complete each collection and each machine is, and export the missing titles as a
  fixdat.

Also included: game info and covers from ScreenScraper, lists, and copying your games to a Recalbox, Batocera, MiSTer
or LaunchBox. Everything is explained in the [user guide](docs/en/index.md).

| | |
|---|---|
| ![Grid view with ScreenScraper covers](images/grid.en.png) | ![Status of all collections](images/collections.en.png) |
| **Grid view**: covers, or the game's media drawn by Romstalgia | **Status of all collections** at a glance |
| ![Syncing a Recalbox](images/sync.en.png) | |
| **Sync a device**: lists, `gamelist.xml`, `.m3u`, BIOS, emulators | |

## Download and install

1. Download the latest `Romstalgia-<version>-win-x64.zip` from the
   **[releases page](https://github.com/TiticBE/Romstalgia/releases/latest)**.
2. Unzip it anywhere (for example `C:\Romstalgia` or a USB drive) and run **`Romstalgia.exe`**.

Nothing else to install. Romstalgia is portable: its data (database, settings, media) lives in the `Data` folder next to
the executable. New versions are offered at startup and install in one click.
**Requirements**: Windows 10 (version 1809 or later) or Windows 11, 64-bit (x64).

### Windows warning on first launch

Romstalgia is not digitally signed yet. On first launch Windows may show "Windows protected your PC": click **More
info**, then **Run anyway**. The warning comes from the file being new and rarely downloaded, not from anything
detected. Each zip's SHA-256 checksum is published next to it (`.sha256`) if you want to check it.

## Getting started

1. **Create a collection** (welcome screen): a DAT collection or a personal catalog.
2. **Import its DATs**: the zipped pack or a folder of DATs.
3. **Choose its root folder**, where your ROMs are (or will be).
4. **Scan the collection**, then add ROMs or repair what needs filing.

The guide covers every step: **[User guide](docs/en/index.md)**.

## Help and suggestions

- A question, an idea, a word about Romstalgia: write in the
  **[Discussions](https://github.com/TiticBE/Romstalgia/discussions)** (in English or French).
- Something that does not work: open an **[issue](https://github.com/TiticBE/Romstalgia/issues)**. If you can, attach
  the diagnostics ("⋯" menu › "Diagnostics" › "Copy the diagnostics").
- Common questions: **[FAQ](docs/en/faq.md)**.

## License

Romstalgia is freeware: free for personal, non-commercial use, closed source, all rights reserved. See `LICENSE.txt` in
the zip, and `THIRD-PARTY-NOTICES.txt` for third-party components.

Thanks to the projects whose data Romstalgia uses: TOSEC, No-Intro, Redump, MAME, FinalBurn Neo, ScreenScraper and
Recalbox.
