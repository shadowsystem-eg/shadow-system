# Shadow System

> [!CAUTION]
> Shadow System is my own work. Cracking, hacking, modifying or re-uploading it without my permission will have serious consequences. If you want to do anything with it, ask me first.

## Screenshots

![Home screen](docs/screenshots/01-home.png)

![Music player](docs/screenshots/03-music.png)

![Settings](docs/screenshots/04-settings.png)

## What works in this build

- The home screen, the games shelf, music, apps, the browser, settings and wallpapers all work.
- The chat and the store are screens in the build, but they need a server, and no server ships with it yet.
- Anything that persists - settings, profiles, music, wallpapers, the store list - needs a USB drive attached. Without one it runs and forgets everything when it exits.
- Starting a game from the shelf has never been run on a console.

## Download

- **[Shadow-v15.xex](https://github.com/shadowsystem-eg/shadow-system/releases/download/v0.15/Shadow-v15.xex)** - 2,523,136 bytes (2.41 MB) - the system, as one Xbox 360 title
- SHA-256: `ad036fbc86dabc17dfda3b2a2f2396a10b4c2495a80c7ac18d8ea3d0544a6c49`

One more file is needed for the chat: `cacert.pem`, which has to sit in the
same folder as the program. It is not in the download above yet; the section
"The `.xex` build and its chat" says what it is for.

Built by one 20-year-old, on his own.

Everything is on the [build 15 release page](https://github.com/shadowsystem-eg/shadow-system/releases/tag/v0.15). The older builds are on the [releases page](https://github.com/shadowsystem-eg/shadow-system/releases).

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
- **Profiles.** In the `Shadow-v15.xex` build each person on the console keeps
 their own profile: a name, a picture and an optional local pass, stored on
 the stick. Nothing about a profile is sent anywhere. The `xenon.elf` build
 has no profiles; its first run asks for a character and a device instead.
- **Store.** A store screen for browsing and installing content from the
 Shadow System server. Without the server it says so on screen.
- **Music player.** Plays audio from the stick while the dashboard stays
 usable.
- **Chat.** A chat screen for talking to the server. Without the server it says
 so in plain words instead of pretending to have sent anything.
- **Update check.** Asks the server whether a newer build exists; without the
 server it says so on screen. Do not use it in this build yet.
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
- The system file, `Shadow-v15.xex`, on the stick or on the console's own drive.

Nothing else is needed to start it: no disc, no network, no computer attached.
The chat is the one exception - it needs a network and the second file,
`cacert.pem`, described below.

## How to install it

1. Download `Shadow-v15.xex`.
2. Put it on the USB stick the console loads from, or in a folder on the
 console's own drive.
3. If that place already holds a `Shadow.xex` or `Shadow-v15.xex` that is not
 this one, keep a copy of it somewhere first. Copying replaces a file with the
 same name, and that is the only way anything of yours could be lost.
4. Start it from the loader or dashboard you normally use.

It installs nothing, changes no config, and writes only its own files: a
`shadow-shots` folder beside the program for screenshots, and the settings and
profile files it keeps.

## Build

- Build number: 15
- Built: 24 December 2026, 15:19 UTC
- Source: this repository
- Toolchain: xsdk
- Target: `Shadow-v15.xex`, one Xbox 360 title

## What changed in this build

Since the first title build (v0.3):

- **Profiles.** A picker at start-up when more than one person is on the
 console, a profile editor with a name, a picture and an optional pass, a chip
 on the home screen, and Settings > Account opening the roster. Each profile is
 a file on the stick.
- **See-through panels.** Settings, Music and Store draw their panels as a dark
 wash with a soft edge instead of a solid card, so the background picture shows
 through on every screen.
- **The canvas is the screen.** The title now draws 1280x720 instead of a
 quarter-size picture in the top-left corner.
- **The frame path.** The frame is tiled into the front buffer by the SDK's own
 uploader, and its range is invalidated before the swap.
- **Build 13** fixed a freeze when leaving the title back to the dashboard: the
 title never closed the display before handing the console back, and left a
 registration in place that the SDK freezes on when the next title starts.
- **Build 12** fixed a freeze where the title drew one frame and never
 presented another, made the on-screen keyboard fully clickable, made the music
 player play, made the home cards start the game instead of restarting the
 console, and fixed two colour bugs.

## Known limitations

- **Nothing here has been run on a real Xbox 360 by me.** Every screen is rendered from the same drawing code the console build compiles, and the files are built for the console, but the hardware runs are done by volunteers and I say what they reported rather than what I hope.
- It does not start games. Use FreeStyle Dash or Aurora for that.
- The `xenon.elf` build does not start a browser, a Linux install or `.xex` programs.
- The `xenon.elf` build's chat, store and update check need the phone app on the same network. On their own they say they are not connected.
- The first run of `xenon.elf` asks for the phone-app code and has no skip: it goes on when the phone app answers.

## The `.xex` build and its chat

`Shadow-v15.xex` is a separate build. It runs from Aurora, FreeStyle Dash or directly, and it does not need the phone app.

- It reaches the Shadow System server itself, over HTTPS, from the console. No phone, no PC, no relay in the path.
- An account can be created on the console, and signed in to, with a handle and a password. The field labelled Username is the handle.
- It lists your conversations, opens one, sends a message, and shows a message arriving while the conversation is open.
- It needs two files in the same folder: `Shadow-v15.xex` and `cacert.pem`. Without `cacert.pem` it cannot check a certificate and the chat says so in those words.
- It needs a USB keyboard to type a handle, a password or a message. There is no on-screen keyboard in this build.
- It writes `shadow.log` beside itself: every request, the answer, and the error in the server's own words.
- It does not play video, show a picture sent in a chat, or record or play voice notes. None of that is in it yet.
- It has not been run on a console yet either. What is proven is that the requests it builds are the ones the server documents: the same code, built for a PC, sent them to the live server and the server answered in its own words.

## FAQ

**Do I need to install anything on the console first?**
You need a modified console and a stick it reads. If your console boots into
FreeStyle Dash or Aurora, the loader is behind whatever you normally do to
reach it.

**Will this replace my dashboard?**
No. It is one file on the stick. Nothing is installed, nothing is overwritten,
and taking the file off the stick puts everything back as it was.

**Which file do I put on the stick?**
`Shadow-v15.xex`. It is the only file in the release.

**Is it finished?**
It runs, it draws, and the screens are all there. It is build 15, and it has
not been tested on real hardware yet.

**Can I share it?**
Share the link to this page. Do not re-upload the files somewhere else, and do
not modify and republish them - ask me first.

**Where do I report a problem?**
Open an issue here, or say it in the Discord server linked from the Community
page.

## Licence

Free to use. Not free to re-upload, modify and republish: ask first.
