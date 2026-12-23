# Shadow System

> [!CAUTION]
> Shadow System is my own work. Cracking, hacking, modifying or re-uploading it without my permission will have serious consequences. If you want to do anything with it, ask me first.

## Download

- **[Shadow.xex](https://github.com/shadowsystem-eg/shadow-system/releases/download/v0.3/Shadow.xex)** - 2,465,792 bytes (2.35 MB) - the system, as one Xbox 360 title
- SHA-256: `6f6fe8bf93dcc2d60b1e75ca2e8313363b6c42b9bc04e799fb0609a6a1e5e100`

Built by one 20-year-old, on his own.

Everything is on the [v0.3 release page](https://github.com/shadowsystem-eg/shadow-system/releases/tag/v0.3).

## What Shadow System is

Shadow System is a home screen for a modified Xbox 360. It is one homebrew
title, built with xsdk, that runs from a USB stick or from the console's own
drive. It draws every screen itself: there is no dashboard underneath it and
no Linux involved.

It is free to use.

## What is in it

- **Dashboard.** The main screen, with the time and settings around it.
- **APPS, GAMES and WALLS.** The dashboard's three sections. APPS holds the
 programs, GAMES holds the games, WALLS holds the wallpapers.
- **Store.** A store screen for browsing and installing content from the
 Shadow System server. Without the server it says so on screen.
- **Music player.** Plays audio from the stick while the dashboard stays
 usable.
- **Chat.** A chat screen for talking to the server. Without the server it says
 so in plain words instead of pretending to have sent anything.
- **Update check.** Asks the server whether a newer build exists; without the
 server it says so on screen.
- **Community page.** Two QR codes: one for the Discord server, one for the
 Facebook page. Both are also readable from Settings.
- **Settings.** The language and the other options, including the Community
 codes and App Shadow System.

The interface is English, German, Spanish and Portuguese, all from one Latin
font atlas. A fresh stick starts in English; the language is changed in
Settings.

## What the console needs

- A modified Xbox 360 that can run homebrew - a JTAG, RGH or similar console.
- A USB stick the console already reads, formatted the way it already is.
- The system file, `Shadow.xex`, on the stick or on the console's own drive.

Nothing else. No disc, no network, no computer attached.

## How to install it

1. Download `Shadow.xex`.
2. Put it on the USB stick the console loads from, or in a folder on the
 console's own drive.
3. If that place already holds a `Shadow.xex` that is not this one, keep a copy
 of it somewhere first. Copying replaces a file with the same name, and that
 is the only way anything of yours could be lost.
4. Start it from the loader or dashboard you normally use.

It installs nothing, changes no config, and writes only inside its own folder:
a `shadow-shots` folder beside the program for screenshots.

## Build

- Source: this repository
- Toolchain: xsdk
- Target: `Shadow.xex`, one Xbox 360 title

## What changed in this version

The dashboard is now an Xbox 360 title:

- One file, `Shadow.xex`, which runs from a USB stick or the console's own
 drive.
- It boots and draws, and the pad drives it.
- GAMES scans for games and lists them with the covers already sitting next to
 them; A hands the console to the chosen game.
- X writes a screenshot into a `shadow-shots` folder beside the program.
- No network at all: every screen that would need a server says so on screen.
- No physical keyboard: text is typed on its own on-screen keyboard.

## Known limitations

- **It has not been run on a real console yet.** If it fails, that is on us and
 not on your setup.
- There is no network at all. Every screen that would need a server says so on
 screen.
- There is no physical keyboard; text is typed on its own on-screen keyboard.
- The sound has never been heard on real hardware.
- It installs nothing, changes no config, and writes only inside its own folder.

## FAQ

**Do I need to install anything on the console first?**
You need a modified console and a stick it reads. If your console boots into
FreeStyle Dash or Aurora, the loader is behind whatever you normally do to
reach it.

**Will this replace my dashboard?**
No. It is one file on the stick. Nothing is installed, nothing is overwritten,
and taking the file off the stick puts everything back as it was.

**Which file do I put on the stick?**
`Shadow.xex`. It is the only file in the release.

**Is it finished?**
It runs, it draws, and the screens are all there. It is version 0.3 and it has
not been tested on real hardware yet.

**Can I share it?**
Share the link to this page. Do not re-upload the files somewhere else, and do
not modify and republish them - ask me first.

**Where do I report a problem?**
Open an issue here, or say it in the Discord server linked from the Community
page.

## Licence

Free to use. Not free to re-upload, modify and republish: ask first.
