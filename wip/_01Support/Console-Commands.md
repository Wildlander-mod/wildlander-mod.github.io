---
layout: default
title: Console Commands
nav_order: 8
description: Console commands added by Wildlander's mods
---

# Console Commands

Several mods in Wildlander add console commands, make the console easier to use, or are set up through it. This page lists the ones worth knowing.

Open the console with the `~` key (the key under Escape). Click an object, NPC or door in the world while the console is open to select it, and its ID shows at the top of the screen.

Console commands change your game directly and can leave a save in a broken state. Make a save before you try one.

***

## Finding things

### Skyrim Search SE

Searches NPCs, cells and quests from inside the game. It also finds NPCs added by mods, and it is the quickest way to get a follower's RefID.

| Command | What it does |
|---------|--------------|
| `ss npc name` | Finds an NPC by name, form ID, editor ID or ref ID. Lists the form ID, editor ID and **ref ID**. |
| `ss cell name` | Finds a cell, for use with `coc`. |
| `ss quest name` | Finds a quest by name, form ID or editor ID. |
| `ss quest_stage name` or `ss qs name` | Lists the stages of a quest with their journal text, for use with `setstage`. |
| `ss --help` | Lists everything the command can do. |

`ss` can also be typed as `skyrimsearch`. Results are also written to `My Games\Skyrim Special Edition\SKSE\skyrim-search-se.log`.

Example: `ss npc lydia` returns Lydia's ref ID. A word such as `housecarl` lists every housecarl.

**Bringing a lost follower back.** Find their ref ID with `ss npc`, then type

```
prid RefID
moveto player
```

See also the [Followers and Mercenaries](https://wiki.wildlandermod.com/04WildlanderWorld/7-Available-Followers/) FAQ.

### More Informative Console

Open the console and click an object to see which mod added it, which plugins changed it and its base information. It is useful for finding which mod is responsible for something in the world. For an NPC it also shows details such as the current facial expression. A final display mode hides the extra window so long console results, such as `help`, take up the whole screen.

### Easy Console Commands

- Use `help` to search for a record, then **click the result** and the right command is placed in the prompt for you. Clicking a weapon adds `player.additem`, clicking a cell adds `coc`, and clicking the same line again offers another command for that record, such as `addperk`, `removeperk` and `hasperk` for a perk.
- Adds the `sqs` (Show Quest Stages) command for advancing quests.
- Press **F11** (changeable in MCM) to open a cheat sheet of useful console commands, sorted by category and with examples.

### Console Commands Extender

| Command | What it does |
|---------|--------------|
| `clear` (or `cls`) | Clears the console output. |
| `SetPerkPoints 10` (or `SPP 10`) | Sets your current number of perk points. |
| `betacomment "note"` | Prints information about the selected ref and writes your note to a file. |
| `help > "out.txt"` | The pipe sends any console output to a file in the game's root folder. |

Selected refs are also highlighted. The colour can be changed in the mod's `CCExtender.json`.

### HelpExtender

Improves the `help` command with form type filtering, exterior cell lookup, and searching settings by name. With po3's Tweaks' Load EditorIDs patch on, you can search by EditorID too, and results show EditorIDs.

```
help "whiterun" 4 cell
help "steel" 4 weap
help "sTestFile" 2
```

The first lists interior and exterior cells with "whiterun" in their name, the second lists weapons with "steel" in their name, and the third shows the `sTestFile` ini settings.

***

## A better console

### Console++

- **Ctrl+C / Ctrl+V** copy and paste text in the console.
- The last 50 commands you typed are saved between sessions in `Documents\My Games\Skyrim Special Edition\SkyrimConsoleHistory.txt`.

***

## Commands for particular mods

| Mod | Command | What it does |
|-----|---------|--------------|
| Photo Mode | `photomode` | Opens Photo Mode. |
| Photo Mode | `photogallery` | Opens the photo gallery. |
| Andrealletius' Jobs Overhaul | `set AJO_NoNeedChance to X` | Sets the chance (default 20) that an employer does not need help. The mod's page lists the other settings you can change this way. |
| Campfire Animations | `set CFAnim_EnableNoCamera to 1` | Turns off the camera change during the animations, if they give you camera problems. The MCM has the same option. |
| CS Light | `reloadlp` | Reloads the Light Placer configuration after you edit it. |
| Really Simple Blackjack | `set rsbjnumberofdecks to X` | Sets the number of decks (default 6). |
| Really Simple Blackjack | `stopquest rsbjstartquest` | Turns Blackjack off without the MCM. Do not use it in an inn. |
| In-Game Patcher | Open the console | Offers to enter Patching mode, where you can move, rotate, scale or remove the object you look at. |
