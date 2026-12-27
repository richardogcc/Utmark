[Home](../../README.md) · [Español](../es/troubleshooting.md)

# Troubleshooting

This guide grows with the cases that players tell us about.

## The game does not start

- Check that your computer meets the [requirements](installation.md#what-we-know-about-requirements).
- On macOS, the first time you have to [allow it](installation.md#the-first-time-on-macos).
- In the launcher, choose **Settings → Tools → Check the installation** and, if something is missing, **Repair files**.
- On Windows, update the graphics card's driver.
- Restart the computer and try again.

## It runs slowly

In **Settings → Display**, try these in order:

1. Lower the **resolution scale**. It is what helps most.
2. Set shadows to low.
3. Turn off sun shafts, bloom and contact shading.
4. Set a **frame rate limit** if what bothers you is the heat or the fan.

Close other heavy programs. The first moments in a new world can be slower while the land is prepared.

## It is too dark

Raise **night brightness** in Settings. Within the game, a torch helps a good deal.

## There is no sound

Check the volumes in Settings: there is a general one and separate ones for ambience, effects, interface and music. If
the sound goes off when you change window, turn off **Mute when unfocused**.

## The keys do not respond

- Click inside the game's window to give it back the mouse.
- Look in **Settings → Key bindings** to see whether something changed. **Reset all to defaults** puts it right.

## I cannot find what I was carrying

If you fell, it is under a cairn, marked on the map. In multiplayer, only you can open yours.

## My world does not open

Do not delete anything. First copy the folder of that world somewhere else.

- If it was saved with a newer version of the game, you need that version.
- If it was updated recently, use the **Backups** button in the list of worlds to go back to the earlier copy.
- Worlds deleted from the menu go to a folder called `.trash`, inside `worlds`, which you can recover by hand.

Where the folders are is explained in [Installation](installation.md#where-your-worlds-are-kept).

## I cannot join a game

See the table in [Multiplayer](multiplayer.md#when-something-does-not-work).

## The game closed by itself

1. Open it again. Worlds are saved every few minutes, so what you lose should be little.
2. In the `logs` folder you will find `game.log`, `game.previous.log` and, if the game was cut short, a file that begins
   with `cut-short`.
3. [Open a crash report](https://github.com/richardogcc/Utmark/issues/new/choose) and tell what you were doing.

**Read the records before you share them.** Remove names, addresses, folder paths that include your user name and
anything else you would not want to be public.
