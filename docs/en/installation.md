[Home](../../README.md) · [Español](../es/installation.md)

# Installation

> This guide is for Utmark 0.1.0, the first public version. It is **experimental**.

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

1. Download the file that ends in `macOS-arm64.zip`.
2. Double-click it to unpack it.
3. Move Utmark to a folder of your choice, for example Applications.
4. Open it. The first time macOS will refuse, and you have to allow it as explained below.

### The first time on macOS

Apple has not checked this version (it is not *notarised*), so macOS stops it. If you downloaded it from
our Releases page and want to open it:

1. Open Utmark once and close the warning. If it offers to move it to the Trash, do not accept.
2. Open **System Settings → Privacy & Security** and go down to **Security**.
3. Beside the line about Utmark, choose **Open Anyway**. The button is there for about an hour after step 1.
4. Confirm with your password and choose to open it.

macOS remembers it, and from then on it opens like any other application. Holding Control while you click, the
way to do this in older systems, no longer works. Apple explains it on
[its support page](https://support.apple.com/en-us/102445).

You are allowing this one application. There is no need to turn off any protection of your system, and we advise
against it.

## Windows

1. Download the file that ends in `Windows-x64.zip`.
2. Right-click it and choose **Extract all**. Do not run the game from inside the compressed file.
3. Open the new folder and start `utmark.exe`. Do not separate it from the files beside it.

Windows may show a blue notice saying that it protected your PC, because the program is not signed. If you
downloaded it from our Releases page, choose **More info** and then **Run anyway**.

This version for Windows is for playing alone, and we have not yet been able to try it on a Windows computer. If you do,
[tell us how it went](https://github.com/richardogcc/Utmark/issues/new/choose).

If the game does not start, update your graphics card's driver first. More ideas in
[Troubleshooting](troubleshooting.md).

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

1. Close the game and make a copy of your worlds.
2. Download the new version and replace the old one. Your worlds are kept in a separate folder and are not touched.
3. When you open a world from an earlier version, the game tells you if it has to be updated, asks you, and
   makes a backup first.

A world saved with a newer version does not open in an older one. The notes of each release will say whether
it is compatible with earlier worlds.

## Uninstalling

Delete the game. Your worlds stay on your computer until you delete their folder.
