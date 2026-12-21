# Shadow System

> [!CAUTION]
> Shadow System is my own work. Cracking, hacking, modifying or re-uploading it without my permission will have serious consequences. If you want to do anything with it, ask me first.

The binaries are sealed and check themselves at start-up; a modified copy refuses to run.

## Download v0.1

- **[xenon.elf](https://github.com/shadowsystem-eg/shadow-system/releases/download/v0.1/xenon.elf)** 1,499,716 bytes (1.43 MB) - the system itself
- **[xenon-720p.elf](https://github.com/shadowsystem-eg/shadow-system/releases/download/v0.1/xenon-720p.elf)** - 1,499,716 bytes (1.43 MB) - the same build, forced to 720p
- **[shadow-tilebench.elf](https://github.com/shadowsystem-eg/shadow-system/releases/download/v0.1/shadow-tilebench.elf)** - 618,848 bytes (604 KB) - the measurement program, not the system

Built by one 20-year-old, on his own.

Everything is on the [v0.1 release page](https://github.com/shadowsystem-eg/shadow-system/releases/tag/v0.1).

## What Shadow System is

Shadow System is a home screen for a modified Xbox 360. It is one homebrew
program written with libxenon and started by XeLL from a USB stick at
power-on. It draws every screen itself: there is no dashboard underneath it
and no Linux involved.

It is free to use.

## What is in it

- **Dashboard.** The main screen, with a short startup sound, the character
  standing in the corner, and the time and settings around it.
- **APPS, GAMES and WALLS.** The dashboard's three sections. APPS holds the
  programs, GAMES holds the games, WALLS holds the wallpapers.
- **Store.** A store screen for browsing and installing content from the
  Shadow System server.
- **Music player.** Plays audio from the stick while the dashboard stays
  usable.
- **Chat.** A chat screen for talking to the server. It needs the phone app on
  the same network; without it the screen says so in plain words instead of
  pretending to have sent anything.
- **Update check.** Asks the server whether a newer build exists.
- **Community page.** Two QR codes: one for the Discord server, one for the
  Facebook page. Both are also readable from Settings.
- **Settings.** Twenty rows, including the language, the Community codes and
  App Shadow System.

The interface is English, German, Spanish and Portuguese, all from one Latin
font atlas. A fresh stick starts in English; the language is changed in
Settings.

## What the console needs

- A modified Xbox 360 that can run XeLL (the free60 loader) - a JTAG, RGH or
  similar console.
- A USB stick the console already reads, formatted the way it already is.
- The system file, `xenon.elf`, in the main folder of that stick.

Nothing else. No disc, no network, no computer attached.

## How to install it

1. Download `xenon.elf`.
2. Put it in the main folder of the USB stick your console loads from. A
   folder inside it also works, but the main folder is one less step.
3. If the stick already holds a `xenon.elf` that is not this one, keep a copy
   of it somewhere first. Copying replaces a file with the same name, and that
   is the only way anything of yours could be lost.
4. Plug the stick in and switch the console on. The loader finds the file and
   starts it.
5. The first run asks three things: a code to scan with the phone camera, the
   character, and which device you are using. After that it goes straight to
   the main screen.

`START-HERE.txt` in this repository is the same instructions in plain text, for
reading next to the console.

## What xenon-720p.elf is for

It is the same build, forced to 720p. Use it if the picture from `xenon.elf` is
cut off at the edges or looks wrong on your screen. Otherwise ignore it. Do not
put both files on the stick expecting both to run; the loader starts one.

## What shadow-tilebench.elf is

Not the system. A small measurement program that reports what a tiled present
costs the console's CPU: a time in milliseconds per frame and a frames-per-second
figure for two methods, then how many frames were measured. It shows numbers and
nothing else, and writes nothing to the stick. Run it once and tell me the
numbers.

## Build

- Built: 21 December 2026, 16:56 UTC
- Source: this repository, HEAD 43533ed
- Toolchain: free60 libxenon (xenon-gcc 10.2 with libxenon headers and libraries)
- Targets: `xenon.elf`, `xenon-720p.elf`, `shadow-tilebench.elf`, all 32-bit
  big-endian PowerPC ELF, statically linked, stripped.

## What changed in this version

This is the first public release. What it contains that earlier internal builds
did not:

- The Community page, with the Discord invite and the Facebook page as QR codes,
  reachable from Settings.
- The interface moved to English, German, Spanish and Portuguese in one Latin
  font atlas; the Arabic atlas and the mirrored screens are gone. A fresh stick
  starts in English and the language is changed from Settings.
- The tile outline on the dashboard is closed, so it no longer shows a gap at
  high zoom.
- README and START-HERE rewritten to describe this build.

## Known limitations

- **It has not been run on a real Xbox 360 yet.** Every screen is rendered from
  the same drawing code on a PC, and the files are built for the console with
  the free60 toolchain, but nobody has booted this build on the hardware. If
  something looks wrong, switching the console off and on again is safe: the
  only thing the program writes is its own settings file.
- It does not start games. Use FreeStyle Dash or Aurora for that.
- It does not start a browser, a Linux install or `.xex` programs. FreeStyle
  Dash cannot start these files either; XeLL starts them at power-on.
- The chat, store and update check need the phone app on the same network. On
  their own they say they are not connected.
- The first run asks for the phone-app code and has no skip: it goes on when
  the phone app answers on the same network.

## FAQ

**Do I need to install anything on the console first?**
You need a console that already runs XeLL and a stick it reads. If your console
boots into FreeStyle Dash or Aurora, the loader is behind whatever you normally
do to reach it.

**Will this replace my dashboard?**
No. It is one file on the stick. Nothing is installed, nothing is overwritten,
and taking the file off the stick puts everything back as it was.

**Which file do I put on the stick?**
`xenon.elf`. The 720p file only if the picture is cut off. The tilebench is a
separate measurement, not the system.

**Is it finished?**
It runs, it draws, and the screens are all there. It is version 0.1 and it has
not been tested on real hardware yet, so treat it as a first release.

**Can I share it?**
Share the link to this page. Do not re-upload the files somewhere else, and do
not modify and republish them - ask me first.

**Where do I report a problem?**
Open an issue here, or say it in the Discord server linked from the Community
page.

## Licence

Free to use. Not free to re-upload, modify and republish: ask first.

## Checksums (sha256)

```
1017c9ee9140f9e5f0d1576f002d737db2ed2879e3c24c650f12bd6dc3656c27  xenon.elf
1b4999cf1c6e58fd696a61c18a9416d62f503ce5e1cbb9ed5fd6cb485e03383c  xenon-720p.elf
8543ecf90f446cea497631aaba56a3b3908e43d0b504be2d9cf7214e05fbb09d  shadow-tilebench.elf
```
