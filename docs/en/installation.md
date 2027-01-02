[Home](../../README.md) · [Español](../es/installation.md)

# Installation

> Utmark is installed with **Utmark Launcher**. The versions of the game are still **experimental**.

**Official Launcher 1.17.4** · The game remains in [Alpha 0.2.0-alpha.65](https://github.com/richardogcc/Utmark/releases/tag/game-v0.2.0-alpha.65).
Already installed? Open the Launcher and press **Update** if prompted. From 1.2.0 it updates automatically on startup. Choose **Alpha** in Settings to see the game.
Keep a copy of your alpha.2 world before upgrading it to format 18.

Versions 1.0.0, 1.1.0 and 1.2.0-alpha.1 may require a manual check and one press of **Update**. On macOS open the installed app from a writable folder and keep the original name.

The Launcher has one official release line. When online it checks the signature and files, updates itself and restarts. If the replacement exits during startup, the earlier copy returns. You can play an installed game offline. Stable, Beta, Alpha and Experimental apply only to the game.

Experimental requires separate confirmation. This release ran on an M4 Mac. Windows x64 was cross-compiled on Mac and awaits native testing.

**Games → Update** makes a backup before converting. To return to alpha.2, keep the newer world separate and use the format 17 backup.

## Before you download

Utmark is published only on the
[Releases page of this repository](https://github.com/richardogcc/Utmark/releases). Please do not install
copies from other sites.

### What we know about requirements

| | macOS | Windows |
|---|---|---|
| **Confirmed technical requirement** | macOS 26 or later, on a Mac with Apple silicon that supports Metal 4 | Windows 10 or 11, 64-bit, with a graphics card and driver that support Vulkan 1.3 |
| **Tested hardware** | Apple M4 with 24 GB of memory | Windows 11, AMD Ryzen 7 5700X and NVIDIA GeForce RTX 3060 Ti, with an earlier development version |
| **Not verified** | Other Apple silicon Macs | Windows 10, and any other configuration |

Macs with Intel processors are not supported. We do not publish minimum or recommended hardware because we
have not tested enough computers to do so honestly.

Linux and handheld consoles are not supported at present.

### Checking the file

Each release comes with a `SHA256SUMS.txt` file. It lets you check that what you downloaded is exactly
what we published. It is optional, but easy:

- **macOS**, in Terminal: `shasum -a 256 ` followed by the name of the file.
- **Windows**, in PowerShell: `Get-FileHash ` followed by the name of the file.

The long number you get has to match the one in the list.

## macOS

1. Download [Utmark-Launcher-macOS-arm64.dmg](https://github.com/richardogcc/Utmark/releases/download/launcher-v1.17.4/Utmark-Launcher-macOS-arm64.dmg) and open it.
2. Drag Utmark Launcher onto Applications.
3. Open it from Applications. The first time macOS will refuse, and you have to allow it as explained below.
4. Go on with [Installing the game](#installing-the-game).

### The first time on macOS

Apple has not checked this version (it is not *notarised*), so macOS stops it. If you downloaded it from
our Releases page and want to open it:

1. Open Utmark Launcher once and close the warning. If it offers to move it to the Trash, do not accept.
2. Open **System Settings → Privacy & Security** and go down to **Security**.
3. Beside the line about Utmark Launcher, choose **Open Anyway**. The button is there for about an hour after step 1.
4. Confirm with your password and choose to open it.

macOS remembers it, and from then on it opens like any other application. Holding Control while you click, the
way to do this in older systems, no longer works. Apple explains it on
[its support page](https://support.apple.com/en-us/102445).

You are allowing this one application. There is no need to turn off any protection of your system, and we advise
against it.

## Windows

1. Download [Utmark-Launcher-Windows-x64.exe](https://github.com/richardogcc/Utmark/releases/download/launcher-v1.17.4/Utmark-Launcher-Windows-x64.exe) and open it.
2. Choose the language and the folder. It asks for no administrator.
3. Open Utmark Launcher and go on with [Installing the game](#installing-the-game).

Windows may show a blue notice saying that it protected your PC, because the program is not signed. If you
downloaded it from our Releases page, choose **More info** and then **Run anyway**.

We have not yet been able to try the launcher or this version on a Windows computer.
They may not start. If you try them,
[tell us how it went](https://github.com/richardogcc/Utmark/issues/new/choose).

If the game does not start, update your graphics card's driver first. More ideas in
[Troubleshooting](troubleshooting.md).

## Installing the game

1. Press **See the alpha versions**. Utmark has no finished version yet, and the launcher asks before showing those.
2. Look at the folder and the room it needs. You can choose another folder.
3. Press **Install**. The launcher downloads the game, checks it and puts it in place.
4. Press **Play**.

If you unpacked 0.1.0 by hand, you can delete its folder afterwards: your worlds are kept elsewhere and the new version finds them.

## First start

The game opens in your system's language if that is English or Spanish. You can change it at any time in
**Settings**, where you will also find text size, sound captions, softer flashes, volume, graphics quality and
key bindings.

There is no need to create an account.

## Where your worlds are kept

The game keeps your worlds in its own folder, within your user account:

- **macOS:** `~/Library/Application Support/Utmark`. In Finder, choose **Go → Go to Folder** and paste that path.
- **Windows:** `%APPDATA%\Utmark`. Paste that text into the address bar of File Explorer.

Inside you will find `worlds`,
with one folder for each world, and `logs`, with the records that help to understand a failure.

## Backups

1. Close the game completely.
2. Copy the whole `worlds` folder somewhere else, for example an external drive.

To recover a world, close the game and put its folder back in `worlds`. Do not copy worlds while the game is
open: the copy could be incomplete.

The game saves on its own every few minutes (you can choose how often in Settings) and also when you leave.

## Updating

1. Open Utmark Launcher. When there is a new version it says so, with its news.
2. Copy your worlds, if you care for them: in **Settings → Tools**, **Copy your worlds**.
3. Press the update button. Your worlds are kept in a separate folder and are not touched.
4. When you open a world from an earlier version, the game tells you if it has to be updated, asks you, and
   makes a backup first.

The launcher keeps the previous version, so that you can go back, and brings itself up to date too.

A world saved with a newer version does not open in an older one. The notes of each release will say whether
it is compatible with earlier worlds.

## Uninstalling

In the launcher, choose **Settings → Tools → Uninstall the game**. Then remove the launcher as any other program. Your worlds stay on your computer until you delete their folder.
