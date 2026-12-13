# Doctrines — playtest builds

Playtest builds of **Doctrines**, a single-player grand strategy game on a decaying Ringworld, in development.
This repository holds only the builds. The source is private.

Each build is a release on the [Releases](../../releases) page, with one archive for each of Windows, Linux and
macOS, all made from the same version of the game. No install is needed. `PLAYTEST.txt` inside has the controls and
things worth trying.

| System | Archive | How to start it |
| --- | --- | --- |
| Windows 10/11, 64-bit | `Doctrines-playtest-<date>-windows.zip` | Unzip anywhere and run `Doctrines/Doctrines.exe`. SmartScreen may warn about an unknown publisher: choose *More info* → *Run anyway*. |
| Linux, x86-64 | `Doctrines-playtest-<date>-linux.tar.gz` | `tar xzf` the archive and run `./Doctrines/Doctrines.x86_64`. Needs a Vulkan driver. |
| macOS 11 or later, Intel and Apple silicon | `Doctrines-playtest-<date>-mac.zip` | Unzip and open `Doctrines/Doctrines.app`. The app is not notarized, so macOS stops it the first time: choose *Open Anyway* in System Settings → Privacy & Security, or run `xattr -dr com.apple.quarantine Doctrines.app`. |

The game is made with Godot. The Linux and macOS builds are new and have had little testing, so reports from those
systems are especially welcome.

## What is in a build

- **A skirmish** you set up yourself. Build an army on points, design each unit's kit and formation, write its
  doctrine (what it does on its own), pick its drill and captain, deploy, and fight an AI army on a hexagonal field
  with hills, woods, rivers, roads and a camp. Scenarios include pitched battles, encounters, assaults on a camp or
  a fort, and ambushes of a marching column.
- **Sieges and ships.** Forts and castles to storm and hold, ladders and siege works, walls broken stone by stone;
  ships, fleet battles and boarding, and a ship designer.
- **Orders that travel.** Your orders go by courier, drum and flag, or a paired speaking-stone, so units act on
  their doctrine until the order reaches them. Captains read orders through their own temper and perks, and may
  refuse a stale one.
- **Every soldier simulated and drawn.** Pikes, muskets, bows, crossbows, lances and shields handled as the
  drill books have it; volleys on the officer's word and firing drills; men who fall, run, rally, make last stands
  or surrender.
- **The campaign** is work in progress: it shows on the main menu but is not playable in every build.
- **Moddable.** Every weapon, people, unit, doctrine, army, rule and pose is a plain-text file in the `data/Data`
  folder beside the game (inside the app, under `Contents/Resources/data`, on macOS). Your own mods go in the `Mods`
  folder of the game's user folder (below), laid out like `Data`, and override or add records. The `data/Modding`
  folder is the reference. The content editor is on the main menu.

## Your files

The game keeps your settings, designs, saved battles and mods in its user folder, never beside the game, so a new
build can be unzipped anywhere without losing them:

- Windows: `%APPDATA%\Doctrines`
- Linux: `~/.local/share/Doctrines`
- macOS: `~/Library/Application Support/Doctrines`

## Feedback

What confused you, what felt wrong, where it slowed down, and your system and graphics card.
