# Devices

[← Contents](index.md)

Romstalgia copies your games to your devices and keeps track of what it put there. **Sync a device…** (toolbar) opens the
profiles window: one profile per device, with its folder or network share, the lists to send and its options. The window
only shows the options that kind of device supports.

Devices are **shared by all collections**, and lists are ticked **by name**: ticking "Recalbox" sends the "Recalbox" list
of every collection (TOSEC, Peter Putnik…), even one created later; ticking "Favorites" sends the favorites of all
collections. The tooltip of a name tells which collections have a list with that name. A renamed list is still sent
under its new name. A game present in two collections is copied only once.

The **folder of each machine** on the device is suggested from the machine or DAT name ("Atari ST - Peter Putnik - HD
Adaptations" goes to `atarist`). Type it in its field or pick it with the button next to it, from the known folders
("Atari ST — atarist") and those already on the device. Empty: the machine is not copied.

![Syncing a Recalbox](../../images/sync.en.png)

## Common principles

- **Only complete games** from the chosen lists are copied.
- A **preview** shows what will be copied, replaced or removed, and the space needed.
- Romstalgia **only removes what it put there itself**; removed files go to `_Romstalgia Trash` on the device.
- A **reserve** of space (5% of the disk, between 2 and 10 GB) is left to the device for its cache, saves and
  screenshots.
- **Changes on the device come back**: a favorite added or removed on the device is too in Romstalgia; the side that
  changed since the last sync wins, and the preview shows it. **Play statistics** (sessions, time played, last played)
  are read back and shown in the game details.

## Recalbox

Folder: the SD card, a disk, or the `\\RECALBOX\share` network share.

- Each game goes into its machine's folder; `gamelist.xml` is completed (name, year, publisher, favorites, media,
  summary, manual, genre) without overwriting what Recalbox wrote.
- **Multi-disk or multi-disc games**: an `.m3u` launches them, and the individual disks are hidden.
- **Games with several tracks**: copied unzipped, sheet and tracks side by side; a game owned as `.chd` goes as `.chd`.
- **Readable formats**: games a Recalbox system cannot read (according to its `_readme.txt`) are reported and left out.
- **Emulator per machine and per game**: in the profile, each machine can use one of Recalbox's emulators; in a game's
  details, an emulator for that game. The choice is written to the `.recalbox.conf` files next to the ROMs; a key written
  by hand is kept, and reported.
- Core **options** (machine model: Atari ST, Amiga, Thomson, Atari 8-bit…), per machine or per game, in `.core.cfg`
  files.
- **Atari ST hard-disk games** (Peter Putnik's adaptations…): recognized from their files, they are sent in a form
  hatariB launches directly, the game's folder acting as drive C:. An `.m3u` starts the game by itself when its program
  is certain, otherwise on the desktop; the folder is hidden from EmulationStation and what the game writes there (saves,
  high scores) is kept.
- **BIOS**: the `bios` folder is checked against Recalbox's own list, and missing BIOS found in any collection, the
  device's own first, are copied. When several files fit (the Atari ST TOS comes in several versions and countries),
  Romstalgia skips bad dumps and takes the country of the Windows keyboard (a French AZERTY keyboard gets the French
  TOS), otherwise English. A BIOS already there is never replaced.
- **Disk state…**: read without writing anything, it shows Romstalgia's files, orphans from old syncs, copies made by hand
  (to adopt into a list), unknown, missing or damaged files, and the space per machine. Clean-up is chosen file by file.
  Recalbox's own files (`gamelist.xml`, saves, BIOS…) are never touched.
- Over the network, EmulationStation can be restarted at the end.

## Batocera

Set up like a Recalbox: `roms` folder or `\\BATOCERA\share`, each machine's folder under its Batocera name, `.m3u`,
`gamelist.xml` with favorites and media, missing BIOS copied. Readable formats are taken from each system's `_info.txt`.
Over the network, Romstalgia reloads the game lists at the end, once **Enable public web access** is turned on in
Batocera's developer options.

## MiSTer

Copies into `games\<core>` on the SD card, a USB drive or a share (NES, SNES, MegaDrive, PSX, Amiga…), without game
lists. Missing BIOS are placed in the core's folder under the name it expects (`boot0.rom`…), including the Atari ST
TOS (`games\AtariST\TOS.IMG`, loaded when the core starts), the Amiga Kickstarts (`KICK.ROM`, `a500.rom`,
`a1200.rom`, `CD32.rom`…), the Atari 800 OS and BASIC, the Mega CD, Saturn and Atari 7800 BIOS (the one for the keyboard's
region: Europe for a European keyboard) and the Neo Geo files (`000-lo.lo`, `sfix.sfix`, `neo-epo.sp1`, `sp-s2.sp1`,
`uni-bios.rom`), also taken from a MAME `neogeo` set.

**MAME arcade** games go to `games\mame`, with their parent game and BIOS. The MiSTer does not start them directly: each
arcade game in its menu is a `.mra` file in the `_Arcade` folder (installed by `update_all`), which tells which core to
load and which ROMs to take from these zips. So you need that `.mra`, and a MAME set whose ROMs are the ones it expects.

For the Atari ST, Romstalgia reports formats the MiSTer can't read: it reads `.st`, `.stx`, `.scp` and `.ipf`, but not
`.msa`. `.stx`, `.scp` and `.ipf` files need a MiSTer from December 3, 2026 or later and an Atari ST core from
November 11, 2026 or later (an "unstable" build for now); `.ipf` files also need `libcapsimg.so` in `linux` on the card;
the MiSTer can't read them inside a zip, so Romstalgia copies them unzipped.

**Atari ST hard-disk games** (Peter Putnik's adaptations…) all go into one hard-disk image,
`games\AtariST\Romstalgia.vhd`: one folder per game in `C:\GAMES`, with a free driver to boot. Romstalgia rebuilds it when
the games in the list change, keeping what the games wrote there (saves, high scores); those of a removed game go to the
card's trash. To play:

1. in the Atari ST core, open the menu (F12), then **System**, and mount `Romstalgia.vhd` in **HDD0**;
2. restart the core (**Reset**): the TOS boots from the image and shows its desktop with drive C:;
3. open `C:\GAMES`, the game's folder, and run its program (usually `RUNME.TOS`).

The MiSTer keeps the image mounted from one session to the next. Sync while the core is not running: an image replaced
during a game would lose what the game writes afterwards. The image is 512 MB at most; games that don't fit are
reported.

## LaunchBox

A LaunchBox profile (Windows) copies games into their platform's games folder and registers them in
`Data\Platforms\<platform>.xml`; each list name becomes a playlist (one for all collections), favorites the "Favorite" box, and media go into the image,
video and manual folders. A game already in LaunchBox is reused as is. Romstalgia refuses to write while LaunchBox or Big
Box is running, and backs up each XML file before rewriting it (`Backups\Romstalgia`).

## SD card or USB drive

**Copy to an SD card or USB drive…** (toolbar): a folder's complete games, with the same filters, zipped or unzipped.
Running the copy again updates the card.

## Game saves

At every sync Romstalgia collects game saves from the device, never modifying anything there:

- **Recalbox**: cartridge saves (`.srm`), save states (`.state`…) with their screenshots, save disks, Amiberry states;
- **Batocera** and **MiSTer**: saves and save states;
- **LaunchBox**: saves of the emulator launched for each game (RetroArch, Hatari, Altirra, WinUAE, Amiga Forever).

Each save keeps its last 20 versions (except those marked **Always keep**). The game details show them; **Restore
to…** puts a version back on a device where the game runs with the same core, always keeping the file in place first.
A save can thus move from one Recalbox to another, or from a Recalbox to LaunchBox. Restoring to Batocera and MiSTer is
not possible yet.
