[Home](../../README.md) · [Español](../es/mods.md)

# Mods

A mod adds something to Utmark: a creature, a tool, a place, a story. From Launcher 1.6.0 you find, install and update
them without leaving the Launcher. You need Utmark 0.2.0-alpha.27 or later, in the Alpha channel.

## Installing one

1. Open **Mods → Explore**. Search by name, or narrow the list by category and by what fits your game.

   <img src="../../assets/screenshots/mods/explore-en.webp" width="100%" alt="Three official sky mods in the catalogue">

2. To follow this example, search for **Odin Among the Mist**. Press **See more** to read what it does, what it needs and what changed in each version. Select a picture to enlarge it.

   <img src="../../assets/screenshots/mods/page-en.webp" width="100%" alt="The page of Odin Among the Mist">

3. Press **Install**. Before anything is downloaded you see its size, the profile it goes into and what its script may do.

   <img src="../../assets/screenshots/mods/ask-en.webp" width="100%" alt="Permissions requested by Odin Among the Mist with the switch off">

4. Review the permissions. If you leave **Allow its script** off, the mod installs and Odin does not appear. You can grant permission later on the mod’s page.
5. Press **Play** and start a new world. Worlds you already have stay as they are.

## Interface themes

A theme changes how the interface looks while you play, and its menus and full screens, only on your screen and without a new world. Turn it on in the
Launcher, then choose it in the game: **Settings → Interface → Interface theme**. There are five official ones, and
**Nordic Calendar**, which draws the year in three other ways. Their present versions need Launcher 1.11.0 and Utmark
0.2.0-alpha.34.

**Customise the interface**, on the same page, lets you move, resize, recolour or hide each part, with or without a theme.
**Ctrl + Shift + U** shows the game's own interface at any time.

**Edit the wheels**, there too, makes radial wheels with the actions you use most. Mods can bring wheels from Utmark 0.2.0-alpha.35.

**Gesture viewer** shows your own character making any gesture. Mods can bring gestures from Utmark 0.2.0-alpha.36, with Launcher 1.13.0:
**Viking Gestures** adds twelve. Whoever plays with you without the mod sees one of the game's that is like it.

<img src="../../assets/screenshots/interface/editor-en.webp" width="100%" alt="The interface editor with the Runic Interface theme">

More: [your interface](https://utmark-wiki.vercel.app/en/players/interface/).

## Updating, turning off and removing

- **Mods → Updates** lists what is new and what changes. Updating by itself is off until you turn it on. It never covers
  new permissions or a mod that one of your worlds uses.
- The page of an installed mod lets you turn it off, go back to an earlier version, check its files or uninstall it.
- A world always opens with the mods it was saved with. The Launcher tells you when a change affects one.

## Profiles

A profile is a list of mods. New worlds start with the one in use. Make a test copy to try something without touching yours.

<img src="../../assets/screenshots/mods/profile-en.webp" width="100%" alt="A profile with Minimal and Odin Among the Mist, marked Script not allowed">

## With friends

Everybody needs the same version of the mods that change the world. When you join, the game shows what is missing, what
its scripts may do, and asks before it downloads anything. It goes into a profile made for that game. You can also share a
profile: **Profiles → Export**, and **Import one** on the other computer.

## Is it safe?

The catalogue is signed by Utmark, and each package is compared with it before it is installed. A mod carries data, texts,
pictures, models and sounds, and at most a script in Lua that runs apart, with the permissions you read and with limits.
It cannot carry programs. If a version turns out to be unsafe, the Launcher tells you. Mods in **Install by hand** have not
been through the catalogue: use files from people you trust.

## Without a connection

What you have installed keeps working. Explore shows the last catalogue you saw, with its date.

The [player's guide](https://utmark-wiki.vercel.app/en/players/mods/) tells all of this with pictures.

## Making one

The [**creators' portal**](https://utmark-wiki.vercel.app/en/creators/) of Utmark Wiki explains how to do it from scratch:

- [Your first hour](https://utmark-wiki.vercel.app/en/creators/getting-started/), from nothing to a mod in your game
- [Tutorials](https://utmark-wiki.vercel.app/en/creators/tutorials/) with files to download
- [Everything the game has](https://utmark-wiki.vercel.app/en/creators/reference/) and its [mechanics](https://utmark-wiki.vercel.app/en/creators/mechanics/)
- [Lua](https://utmark-wiki.vercel.app/en/creators/lua/): functions, events and permissions
- [Tools](https://utmark-wiki.vercel.app/en/creators/tools/) that check your mod in the browser

The examples, the SDK and how to submit yours are in [Utmark-Mods](https://github.com/richardogcc/Utmark-Mods).
