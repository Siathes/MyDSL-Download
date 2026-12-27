<div align="center">

# MyDSL

**See the realm. Read the story.**

An interface for the text game [Dark & Shattered Lands](https://www.dsl-mud.org/), made for the free game client [Mudlet](https://www.mudlet.org/).

**[Install](#install)** · **[What it shows](#what-it-shows)** · **[What it sends for you](#what-it-sends-for-you)** · **[Report a problem](https://github.com/Siathes/MyDSL-Download/issues)**

![MyDSL: your character, a fight, the chat, the map and your surroundings around the game's own text](images/main.jpg)

*The pictures show made-up characters and fights.*

</div>

> [!WARNING]
> **This is an alpha, version 1.1.0, for testers.** Things will change and some will break. It is played by its maker on Linux with Mudlet 5.1. **Windows and macOS are not tested yet:** if you try it there, please tell us how it went.

## What it shows

The game's text stays in the middle. Around it stands what you would otherwise have to remember or scroll for.

<table>
<tr>
<td width="50%" valign="top">

### Fights
Your opponent's condition, what hits you and what you hit, round by round. Past fights are kept, so you can compare.

<img src="images/combat.jpg" alt="The fight panel: a grizzly bear with big nasty wounds, the rounds and the blows" width="400">

</td>
<td width="50%" valign="top">

### Where you are
Who and what is here, who is near, what your last scan saw, the exits, and a picture of the place.

<img src="images/surroundings.jpg" alt="The surroundings panel: a forest trail, creatures as cards, players near you" width="400">

</td>
</tr>
<tr>
<td valign="top">

### The map
It follows you and learns as you walk. A starter map with the school, the kingdoms and the roads is included. *Where to?* walks you to a healer, a bank or a trainer. Eight looks, flat or in 3D.

<img src="images/map.jpg" alt="The map as a sand table with the card Where to?" width="400">

</td>
<td valign="top">

### A guide for new players
It walks you through the creation of a character and the school, one room at a time. You know the game? One click on *No guide* and it is gone.

<img src="images/guide.jpg" alt="The guide in the school: train and practice" width="400">

</td>
</tr>
</table>

### The Coliseum
Matches of the Gladiator League from the stands: room by room, with the health of both fighters, the talk around you and a report at the end. Matches are kept, so you can watch them again.

<div align="center"><img src="images/coliseum.jpg" alt="The Coliseum view: two fighters, five rooms, the stands" width="820"></div>

**And also:** your spells and how long they last, your group with buttons, chat in tabs, messages that wait until you answer, inventory and equipment, the time and the weather of the realm, creatures and items you have learned about, sounds, themes and colours. The parts can be moved, resized or switched off.

## Install

1. Open Mudlet with your Dark & Shattered Lands profile. If you already use other scripts, make a copy of the profile first (Mudlet's start window, button *Copy*).
2. Copy this line into the input line at the bottom and press Enter:

```
lua installPackage("https://github.com/Siathes/MyDSL-Download/releases/latest/download/MyDSL_Full.mpackage")
```

3. Wait a few seconds until the buttons appear at the top, then log in. In a new profile MyDSL asks how you want to begin: *I am new*, *I know the game* or *Let me choose*.
4. Room pictures and sounds are extra (about 250 MB). When you want them:

```
mydsl assets fetch all
```

## What it sends for you

You should know what a tool does with your character, so here it is openly.

- **At a login** it asks the game for a few things once, such as the time and the weather.
- **While you play** it asks `where` every 20 seconds, more often while an enemy is near, so the map and the panels can show who is around you. `autowhere off` stops it.
- **Commands that act for you** (eat, drink, cast again, loot) are **off** for a new player. You switch on what you want: `mydsl reactions`.
- `mydsl debug sent on` shows the commands MyDSL itself sends.

**Please use it only while you are at the keyboard.** The rules of the game forbid playing or staying online unattended (`help rules`, `help scripting`).

Your settings, notes, logs and map stay on your own computer.

## Update

Two lines. Wait three seconds between them, and do not do it in a fight. Your settings, notes and map stay.

```
lua uninstallPackage("MyDSL_Full")
```
```
lua installPackage("https://github.com/Siathes/MyDSL-Download/releases/latest/download/MyDSL_Full.mpackage")
```

## Remove

```
lua uninstallPackage("MyDSL_Full")
```

Then close the profile and open it again. Your settings and your map stay in the profile's folder, in case you come back.

## Testers: what helps most

[Open an issue](https://github.com/Siathes/MyDSL-Download/issues) and say what you did, what you expected and what happened. A picture helps a lot. Please add your system (Windows, macOS, Linux) and your Mudlet version. **Look at the picture first:** no passwords, no private tells.

## Licence

Free for noncommercial use: [PolyForm Noncommercial 1.0.0](LICENSE.md). Dark & Shattered Lands and its world belong to its makers. MyDSL is made by a player and is not an official part of the game.
