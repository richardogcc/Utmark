[Home](../../README.md) · [Español](../es/multiplayer.md)

# Multiplayer

> **Experimental.** It works in the macOS development version and has been tried with several players connected on
> one computer. It has not yet been checked thoroughly between separate computers, nor over the Internet. The
> Windows version cannot play with others for now.

## How it works

One person opens their world and the rest join. Everybody plays in the world of the **host**, on whose computer it is
saved. When the host closes the game, the session ends for all.

By default there is room for **eight players**, counting the host.

## Opening your world

1. In the main menu choose **Play together** and write your name.
2. Choose **Host a game** and pick the world.
3. Pause with **Esc**. You will see the address your friends need, something like `192.168.1.20:27015`.
4. Give it to them.

## Joining

1. Choose **Play together** and write your name.
2. Enter the address you were given in **Join at address** and connect.

You need the **same version of the game** as the host and the same content. If they do not match, the game tells you.

Your name can have up to 32 characters. The host's world remembers you by it, so use the same one next time to find
your things where you left them.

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
| The host runs another version of the game | Both of you need the same version |
| The host plays with other content packs | Use the same packs as the host |
| The game is full | Wait for somebody to leave |
| That name belongs to another player on this server | Choose another name |
| Someone with that name is already playing | Choose another name, or wait a moment if you have just been cut off |
| Connection unstable | Stay as close to the router as you can, or use a cable |

If there is no answer at all, check the address, the port and the firewall on the host's computer. More in
[Troubleshooting](troubleshooting.md).
