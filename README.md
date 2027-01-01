<div align="center">

<img src="images/realm.png" width="100%" alt="MyDSL — a blue dragon across the valley from a moonlit citadel">
<img src="images/tagline.svg" width="100%" alt="See the realm. Read the story.">

A player-made interface for [Dark & Shattered Lands](https://www.dsl-mud.org/) in [Mudlet](https://www.mudlet.org/).  
Keep the game’s text at the center of your screen.

<a href="#install-mydsl"><img src="images/install.svg" width="28%" alt="Install guide"></a>　<a href="https://github.com/Siathes/MyDSL-Download/releases/latest"><img src="images/download.svg" width="28%" alt="Download"></a>　<a href="https://github.com/Siathes/MyDSL-Download/issues"><img src="images/issues.svg" width="28%" alt="Report an issue"></a>

**Alpha 1.1.4** · Played on Linux with Mudlet 5.1 · Windows and macOS untested  
Made for testers: things will change and some will break.

<a href="images/dsl-text.svg"><img src="images/dsl-text.svg" width="49%" alt="DSL in text only. The room, exits, conversation and attacks scroll by together."></a> <a href="images/main.jpg"><img src="images/with-mydsl.svg" width="49%" alt="The same forest encounter with MyDSL. The game text stays in the middle, surrounded by combat, group, chat and map panels."></a>

**Same encounter. Same game.** When the fight scrolls by, your exits, party health and last round stay in view.

<sub>Fictional encounter · Text view recreated from the demo · Open either image to enlarge</sub>

</div>

<a name="install-mydsl"></a>

<img src="images/begin.svg" width="100%" alt="Install MyDSL">

Open your Dark & Shattered Lands profile in Mudlet. If you already use scripts, make a backup first with **Copy** in Mudlet’s start window.

Paste this line into Mudlet’s input bar and press **Enter**.

```lua
lua installPackage("https://github.com/Siathes/MyDSL-Download/releases/latest/download/MyDSL_Full.mpackage")
```

Wait for the top buttons to appear, then log in. On the welcome screen, choose **I am new here** for a guided start, **I know this realm** to open the main views, or **Let me choose** to pick your own. Type `mydsl start` to revisit that choice.

**The map or the bars stay empty?** Type `mydsl setup apply`, then quit and log in again. **Too much at once?** `mydsl setup` lists every part, so you can switch off what you don't want.

**Optional artwork and sound** · For room pictures, chat and History tab pictures, and sounds, enter `mydsl assets fetch all`. The extra download is about 250 MB.

### What MyDSL sends to the game

At login, MyDSL requests information such as the time and weather. AutoWhere normally sends `where` every 20 seconds, or every 5 seconds near an enemy or a player at war with you. It pauses while you’re fighting, sleeping, blind or AFK.

- `autowhere off` stops it, and it stays off at your next login. Check **Settings → AutoWhere** for timing and alerts.
- `mydsl reactions` lets you review actions such as eating, drinking, recasting and looting. These actions are disabled by default for new players.
- **Chants in the Coliseum** are off until you click **Join in** on another player’s chant or type `mydsl arena chants on`. In a chant you joined, MyDSL yells your answer at the right moment, at most twice. `mydsl arena chants off` switches them off again.
- `mydsl debug sent on` shows the commands MyDSL sends. Use `mydsl debug sent off` to hide them again.

**Stay at the keyboard while playing.** DSL forbids unattended play and using automation to stay online. See `help rules` and `help scripting` in game. MyDSL keeps your settings, notes, logs and map on your computer.

<a name="tour"></a>

<img src="images/tour.svg" width="100%" alt="Take a tour">

<table>
<tr>
<td width="50%" valign="top">
<h3>Find your way</h3>
<p>The map learns as you walk. Open <strong>Where to?</strong> to walk to a trainer, healer, bank, vault or the right armor shop using known routes. The three lines under the map open the <strong>Map tools</strong>: marks for a room, the pace, your routes. Shops, guilds, inns, banks, healers and dangers carry a sign.</p>
<a href="images/map.jpg"><img src="images/map.jpg" width="400" alt="Map of Althainia City with the Where to? destinations open"></a>
</td>
<td width="50%" valign="top">
<h3>Learn the game</h3>
<p>The Guide follows character creation and the Academy, room by room. Open <strong>All lessons</strong> to revisit a step.</p>
<a href="images/guide.jpg"><img src="images/guide.jpg" width="400" alt="The Academy lesson explaining training, practice and improvement"></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>Read the fight</h3>
<p>See who hit whom, roughly how much damage landed and how your opponent is holding up. Compare rounds after the fight.</p>
<a href="images/combat.jpg"><img src="images/combat.jpg" width="400" alt="Round nine against a grizzly bear with damage and hit rate"></a>
</td>
<td width="50%" valign="top">
<h3>Look around</h3>
<p>See exits, creatures and items in the room. Separate lists show nearby players and what your last scan picked up.</p>
<a href="images/surroundings.jpg"><img src="images/surroundings.jpg" width="400" alt="A forest trail with exits, creatures, nearby players and scan results"></a>
</td>
</tr>
</table>

<a name="coliseum"></a>

<img src="images/arena.svg" width="100%" alt="Watch from the Coliseum stands">

Follow a Gladiator League match across five rooms. Track both fighters, read the crowd’s reactions and revisit the match afterward. Cheer or boo from the emote bar while the main window stays quiet.

[![The Coliseum showing two fighters at the South wall, the round timeline and the stands](images/coliseum-frame.svg)](images/coliseum.jpg)

### Make the layout yours

Move, resize or hide panels. Keep an eye on spell timers, follow your group, or give chat more room. Here are four useful commands to try between adventures.

- `mydsl repository open` — Look up items, creatures, players, areas, shops and abilities, with pictures. One leads to the other: an item to the shop that sells it, the shop to its city. Notes on these records are shared across characters in the same profile.
- `mydsl shops` — What the shops sell, where and for how much. It fills itself when you type `list` in a shop, and `mydsl shops walk` reads a whole city. Search for a thing to see who sells it cheapest.
- `mydsl calm on` — Mostly text: the game on black with the map, the room and the chat. `mydsl calm off` brings your windows back.
- `mydsl motd edit` — Leave your current character a reminder for next login.
- `mydsl help` — Browse the controls and commands.

<a name="update"></a>

<img src="images/manage.svg" width="100%" alt="Update or remove">

<details>
<summary><strong>Update to the latest release</strong></summary>

**From version 1.1.2 on,** MyDSL looks for a new version once a day and asks you on a card: update now, later, or skip this one. It reads one small file on this page and sends nothing about you or your character. If the new version doesn’t start, the old one comes back by itself.

- `mydsl update` — Look for a new version now.
- `mydsl update ask`, `mydsl update auto`, `mydsl update off` — Ask, update by itself while you’re not connected, or never look.

**By hand, or from 1.1.1 and older:** Wait until you’re out of combat. Run the first line, wait three seconds, then run the second. Your settings, notes and map stay in the profile.

```lua
lua uninstallPackage("MyDSL_Full")
```

```lua
lua installPackage("https://github.com/Siathes/MyDSL-Download/releases/latest/download/MyDSL_Full.mpackage")
```

</details>

<details>
<summary><strong>Remove MyDSL</strong></summary>

```lua
lua uninstallPackage("MyDSL_Full")
```

Close the profile and reopen it. Your settings and map remain in the profile folder.

</details>

<a name="feedback"></a>

<img src="images/test.svg" width="100%" alt="Help test MyDSL">

[Open an issue](https://github.com/Siathes/MyDSL-Download/issues) with your operating system, Mudlet version, what you tried, what you expected and what happened. If you attach a screenshot, check it for passwords, account details and private conversations first.

---

MyDSL is an unofficial player project. Dark & Shattered Lands and its world belong to their creators. Free for noncommercial use under the [PolyForm Noncommercial 1.0.0 licence](LICENSE.md).
