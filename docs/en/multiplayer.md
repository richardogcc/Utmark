[Home](../../README.md) · [Español](../es/multiplayer.md)

# Multiplayer

> **Experimental.** It is there on macOS and, since 0.2.0-alpha.2, on Windows, and the two can play together. It has
> been tried with several players connected on one Mac. It has not been checked yet with a Windows computer, nor
> thoroughly between separate computers or over the Internet.

## How it works

One person opens their world and the rest join. Everybody plays in the world of the **host**, on whose computer it is
saved. When the host closes the game, the session ends for all.

By default there is room for **eight players**, counting the host.

## Opening your world

1. In the main menu choose **Play together** and write your name.
2. Choose **Host a game** and pick the world.
3. Pause with **Esc**. You will see the address your friends need, something like `192.168.1.20:27015`.
4. Give it to them.

The first time, the system may ask whether to allow connections. On Windows, allow them on **private networks**.

## Joining

1. Choose **Play together** and write your name.
2. Select a local game or double-click to join. You can also save favourites.
3. If it is missing, enter the address you were given in **Join at address** and connect. The name of the computer works too, and `:27015` may be left out.

The host's island loads by itself: you do not need a world with the same seed.

You need the **same version of the game** as the host and the same content. If they do not match, the game tells you.

Your character is tied to your installation's identity. Use `/nick Name` to rename it.
Choose **New character** only to start another. Keep your identity key private.

Alpha.46 uses protocol 124 and generator 23. The plant content has changed. All players and the server need this same version. If the host uses mods, the game shows which you need and what their scripts may do,
and asks before it downloads anything. They go into a separate profile, so your own selection stays as it was. More in the [mod guide](mods.md).

### Dedicated server and local network

Discovery uses UDP 47778 on the local network. Hide your game or use `--no-lan-announce` to opt out.
The list shows active sessions. Saved worlds stay on the hosting computer.

The game includes the server. In the Windows game folder open PowerShell and run
`.\utmark_server.exe --content content --port 27015 --user-dir "$env:LOCALAPPDATA\Utmark-Trial"`.
On Mac, from the folder containing Utmark.app, use
`./Utmark.app/Contents/MacOS/utmark_server --content Utmark.app/Contents/Resources/content --port 27015 --user-dir "$HOME/Utmark-Trial"`.
Use a separate writable user directory and stop the server before updating.

## Playing from different homes

On the same network the address in the pause menu is enough. From outside, the host has to allow the connection
through their router: port **27015, UDP**, directed to the computer that hosts. Every router does it differently; look
in its manual for "port forwarding". Your friends will need the host's public address instead of the local one.

Some Internet providers do not allow this kind of connection. Utmark does not offer servers of its own to get
around it.

## Playing safely

- Share your address only with people you trust, and never in a public place such as an issue or a discussion.
- Close the port on the router when you stop using it.
- The game remembers the identity of each world you join. If one day it warns you that **it has changed**, do not go
  in until the host confirms it, by another route, that it is right. The key in their pause menu serves to compare it.

## What is shared

The land, the buildings, the chests, the time of day and the weather are the same for all. Each player has their own
pack, their own skills and their own needs. If you fall, only you can collect what your cairn holds.

The host decides some rules, for example whether assisted fishing may be used.

## When something does not work

| Message | What to do |
|---|---|
| No answer from that address | Check the address, that the game is open, and the firewall of the host's computer |
| The host runs another version of the game | Both of you need the same version |
| The host plays with other content packs | Use the same packs as the host |
| The game is full | Wait for somebody to leave |
| That name belongs to another player on this server | Choose another name |
| Someone with that name is already playing | Choose another name, or wait a moment if you have just been cut off |
| Connection unstable | Stay as close to the router as you can, or use a cable |

If there is no answer at all, check the address, the port and the firewall on the host's computer. More in
[Troubleshooting](troubleshooting.md).
