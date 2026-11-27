---
layout: default
title: Release Notes - R4 Mod Changes
nav_exclude: true
parent: Release Notes - R4
description: Mod changes for Wildlander R4
---

## Wildlander R4 - Mod Changes

### Mods Added

Mods that are in R4 and were not in the last release, grouped by the category they sit in. Updates to mods the release already had are not listed.

#### System & Bugfixing (215)

| Mod Name | Description | Reason |
|----------|-----------|----------|
| Alchemy XP Fix | Fixes a bug where you don't get XP for discovering ingredient effects when creating a potion | Added |
| Alt-Tab Stuck Key Fix NG | Fixes the stuck-keys bug after alt-tabbing. | Added. |
| Alternate Obscuring Names for NPCs Names Distributor | Alternative obscuring names for NPCs Names Distributor. | Added. |
| Andrealphus' Papyrus Functions | This resource is a collection of new native papyrus functions, achieved through the power of SKSE and CommonLibSSE NG. | Added |
| Animation Queue Fix | Fixes the queue getting overloaded when a lot of animations are queued for loading at the same time | Added to fix queue getting overloaded when a lot of animations occur at the same time. |
| Aurora Fix | SKSE plugin which fixes auroras getting stuck when transitioning between worldspaces. | Added so the sky doesnt get stuck when moving from solstheim to skyrim or visa versa |
| Auto Audio Output Switch | Unplug your headset mid-game and the sound moves to your speakers; plug one in and the sound follows, with no restart. Also adds PC volume and media keys in game, a preferred device and a Switch now button. | Added so audio follows your headset or speakers without restarting the game. |
| Backported Extended ESL Support | Adds support for the extended plugin (ESL) range introduced in game version 1.6.1130 to versions 1.5.97, 1.6.659, and anything in between. | Added for WL-1860 - Update Framework & Bugfixes Mods |
| Barter Limit Fix | SKSE plugin that fixes trading with merchants with more than 32,767 gold. | Added for WL-1736 - Barter Limit Fix |
| Bash Bug Fix | This mod attempts to fix the infamous bash bug, where a bash attack causes the current weapon's damage. | Added |
| Behavior Data Injector | SKSE plugin that allows you to add new animation variables & events via config files without nemesis patch. | Added. |
| Behavior Data Injector Universal Support | The latest Behavior Data Injector SKSE plugin with added AE and VR support with a PDB for debugging. SKSE plugin that allows you to add new animation variables & events via config files without nemesis patch. | Added |
| Beneath Bronze Waters Start Fix | Prevents the "Beneath Bronze Waters" quest from never starting in some circumstances. ESP-FE. | Added - Makes sure the quest the "Beneath Bronze Waters" quest always starts. |
| Bloodskal Blade - Tweaks and Enhancements | This mod fixes several issues with the Bloodskal Blade, as well as expands its usage. | Added to fix WL-748 - Bloodskal Blade not working properly, the one that do woosh and send an red magic damage arc fly. |
| Butterflies Land True | A bug fix for fixing bugs. BLT works to correct and fine-tune all Butterfly landing zones in Skyrim. Everywhere in Skyrim. | Added to Butterflies land on top of fences rather than on the side. |
| Butterflies Unchained | Butterflies Unchained makes butterflies and moths behave more like actual animals, rather than basic resource points. They now roam freely to explore the world alongside you. | Butterflies Unchained makes butterflies and moths behave more like actual animals |
| Buy and Sell Torches - Bug Fix | Bethesda wanted people to buy torches from general goods merchants, but it doesn't work. Now it works. | Added |
| Carriage Ferry Travel Overhaul useless dock removal - Base Object Swapper - CFTO - BOS | Removes a useless pier with floating ropes that NPCs get stuck on due to missing navmeshing. | Added - Removes a useless pier with floating ropes that NPCs get stuck on due to missing navmeshing. |
| Choose Your Own Arch-Mage Aftershock Fix | This is a fix for a bug in the mod Choose Your Own Arch-Mage which prevented the quest Aftershock from progressing. | Added |
| College of Winterhold Quest Start Fixes | Fixes bugs where College of Winterhold MG07 "The Staff of Magnus", MG08 "The Eye of Magnus", MG05 "Containment" and MGRArniel03 "Arniel's Endeavor" Part 3 refuses to start due to unfilled reserved quest aliases. | Added |
| Combat Music Fix NG | Simple SKSE plugin to fix the never-ending combat music bug. | Added fix for WL-607 |
| Comprehensive Attack Rate Patch - SKSE | Caps attack speed at a minimum, as an SKSE plugin with no plugin file. | Added. |
| Consistency Fix - Ghostly Bards Play Ghostly Instruments | Sometimes, the ghost shader does not apply to instruments played by ghosts. This is a fallback that makes the instruments played by ghosts blue, so the bug is not obvious. | Added |
| ConsolePlusPlus | Improved in-game console with copy and paste. | Added. |
| ConsoleUtilSSE NG | Conversion of ConsoleUtilSSE to CLib-NG to create one .dll file that works in all Skyrim SE versions, including AE 1.6.629+. | Added. |
| Container Distribution Framework | Port of Container Distribution Framework by SeaSparrow to Skyrim version 1.5.97 SKSE framework that distributes items to container references based on rules such as location, reference, count, item keyword etc. | Added |
| Container Distribution Framework for Skyrim 1.5 | Port of Container Distribution Framework by SeaSparrow to Skyrim version 1.5.97 SKSE framework that distributes items to container references based on rules such as location, reference, count, item keyword etc. | Added |
| Container Item Distributor | Add, remove, and replace items and leveled lists to/from containers at runtime à la SPID | Added framework mod as required by some other R4 Updates |
| Core Impact Framework (CIF) | Modular overhaul of impact effects. | Added for WL-2050 - Replace EBT with Sanguine Symphony |
| Crash Fix Compendium | Fixes many crashes, each with an explanation. | Added. |
| Crash Logger SSE AE VR - PDB support | Generates crash logs when the game Just Works™. This is a SSE/AE/VR port using fudgyduff's MIT source. This can read PDB files that mod authors may distribute. | Added. |
| CritterSpawn Congestion Fix | A fix for the bug spawner, clogging your script engine, causing stacks to be dumped and bugs to be spawned. | CritterSpawn is the script responsible for spawning critters in your game, that's Moths, Butteflies, Torchbugs, Bees, DragonFlies and Fish. This fix prevents it getting stuck in loops and causing script lag |
| Death Drop Overhaul | Reworks how weapons, shields and equipment are dropped when a character dies. | Added. |
| Death Idle Fix | Fixes a bug where dead NPCs may appear standing or tilted in an idle pose instead of ragdolling after a loading screen. Restores proper physics to affected corpses to maintain immersion. Safe to install or uninstall mid-game. No plugin, no scripts. | Fixes a bug where dead NPCs may appear standing or tilted in an idle pose instead of ragdolling after a loading screen. |
| DEEJMASTER's Mini Mods Tweaks and Fixes | A collection of small mods, tweaks, and fixes I've made, all on one page. | Added Assorted fixes from this mod. |
| Delphine Skyhaven Bugfix MQ203 | Fixes delphine stuck when she enters skyhaven temple for the first time. | Added |
| Disable Havok Script Tweak Resource | This is a modified version of the defaultDisableHavokOnLoad script, which makes sure objects stay where they are. | Added. |
| Dismembering Framework | Real-time dismemberment with blood splatters and adaptive sound. | Added. |
| DLC2 March of the Dead Fix | Places Carius' note outside the Ash Spawn so that it's not lost if you don't loot the remains before they disappear. --- ESP-FE | Added |
| DLC2 Miraak BossFightScript Fix | Bugs fixes for Miraak Boss Fight Script. Only two edited scripts, no plugin, no requirements. | Added. |
| Don't Stay in The Water - NPC Water AI Fix | A SKSE64 plug-in, fixes the bug that stupid enemies may stay in the water and look at you angrily but just don't come up. | Added |
| Dragonactorscript infinite loop fix | If a dragon dies and you never get close enough to its corpse to absorb its soul, the script for that dragon will be stuck in your save forever, polling every second. This mod fixes that. | Added so that dragon soul absorb doesn't get stuck in a infinite loop. |
| Dragons Fall Down - Immersive Airborne Death | A simple mod that makes it so that dragons that die while airborne immediately ragdoll and plummet to their deaths instead of first landing. | Added. |
| Driftshade Refuge Unlocked | Unlocks a single door in Driftshade Refuge so werewolves can wipe out the Silver Hand during the "Purity of Revenge" Companions questline. | Added |
| Dual Casting Fix | SKSE plugin that fixes a vanilla bug which causes the game to treat dual cast spells as if they were single cast. | fixes a vanilla bug which causes the game to treat dual cast spells as if they were single cast. |
| dunPOISoldiersRaidOnStart Script Tweak | Deals with the dunPOISoldiersRaidOnStart script and the dunPOIReachForswornRaidQST quest. | Added |
| Dwemer Ballista Crash fix | Ever crash after killing a ballista? I think I fixed it | Added to fix a rare crash |
| Dwemer Gates Don't Reset | Prevents the mysterious, pesky Dwemer Gatekeepers from re-closing what you left opened. Gates, passages, portcullises, bridges, barred doors and whatnots no longer reset when the cell does. Skyrim and DLCs. ---- "Dwemer-only" and "complete" versions. ---- Requires USSEP ---- .esl - ESM - ESP-FE - ESP | Added - Prevents the mysterious, pesky Dwemer Gatekeepers from re-closing what you left opened. |
| Dylbills Papyrus Functions | Script function library for the author's mods. | Added. |
| Dynamic Key Action Framework NG | Framework for binding keys to idle animations or actions. | Added. |
| Dynamic String Distributor (DSD) | Replaces or adds game strings from JSON files. | Added. |
| Edmond's Assassin of Old - Immersive Vanilla Bug Fix | Fixes the Assassin of Old quest bug in an immersive way. | Added. |
| Enchantable Special Item Fix | Fixes player-made enchantments not appearing on descriptions of special items. | Added |
| Enchantable Special Item Fix for Skyrim 1.5 | Port of Enchantable Special Item Fix by Parapets to Skyrim version 1.5.97 | Added to fix player-made enchantments not appearing on descriptions of special items. |
| End Inappropriate Afflicted Encounters SE | Eliminates the constant afflicted random encounters once your character has interacted with an afflicted refugee or started "The Only Cure" quest. ESL-flagged. | Added To fix WL-716. Eliminates the constant afflicted random encounters once your character has interacted with an afflicted refugee or started "The Only Cure" |
| Enemy Load Door Travel Fixes BOS | A Base Object Swapper version of my Enemy Load Door Travel Fixes mod. Covers even more doors, all without conflict. May need patching for dungeon location overhauls, but we will see. You can use this new version, or the old one, pick either. | Added. |
| Enhanced Reanimation | SKSE plugin that improves and fixes bugs with Reanimation effects. | Added to fix Thralls getting lost when taking horses and carts. |
| Esbern Voice Consistency Fix | Replaces Esbern voice lines done by a different actor. | Added. |
| Ethereal Immunity | A bug fix to stop traps from "hitting" ethereal actors and applying diseases to them, among other things. | If you become Etherreal - you should no longer take damage from traps. |
| Exit Sneak On Sprint | Press your Sprint key to auto-leave Sneak mode and start sprinting. | Added - Press your Sprint key to auto-leave Sneak mode and start sprinting. |
| Explosion Collision Fix | This plugin aims to fix interactions between projectiles that have an explosion attached and bounding (trigger) boxes. | Added. |
| FenixFixes | Fenix Fixes, which does these cool features: 1. "Unstack Stolen Items" - stolen items now show up as separate entries in the item menu instead of stacking with non-stolen items. 2. "Health Does Not Kills" - makes it so you don't die when fortify health potion ends 3. "Arrow Bounce Fix" - makes it so your arrows don't unrealistically always bounce back to you. 4. "Description Enters" - allow new lines to exist on descriptions instead of only allowing text wrapping 5. "Smooth Directions" - smoothes out direction changing animation 6. "Nerfed Soulgems" - makes it so small soul gems create lesser enchantments while bigger soul gems create greater enchantments 7. "Don't Sell Garbage" - allow constraints to be placed on barter system, such as minimum cost, cost/weight ratio | Added for WL-935 - Arkay's blessing of health regeneration kills you |
| First Person Animation Teleport Bug Fix | Behavior patch that fixes a vanilla bug where starting certain interaction animations in first person teleports you to the start of the cell you were in. Clean, compatible, and lightweight. | fix for WL-587 - When successful in composing a spell, I teleport to Whiterun gate (external) and linked issues. |
| First Person FOV and Tween Menu Fix SKSE | Lets you adjust hand and camera FOV, with a tween menu fix. | Added. |
| Fish Plaque Fixes and Improvements | Fix issues with Bethesda's fish plaque fixes. | Added - Fix issues with Bethesda's fish plaque. |
| Fix Blank Names | Fixes actors and references that have blank or missing names. When you look at an NPC does their name not show up? Can't talk to them? Try this mod! | Fixes actors and references that have blank or missing names when using a "rename generic NPC mod". |
| Fix Toggle Walk Run (SKSE plugin) | This plugin fixes an issue where the Run key gets stuck in the wrong position after opening menus, crossing loading doors, etc, while the Run key is pressed. Compatible with "Skyrim Souls RE - Updated". | Added |
| FormList Manipulator - FLM | SKSE plugin that allows you to add Forms to FormLists at game startup using configuration files In order to reduce the number of conflicts between mods. Created with CommonLibSSE-NG for Skyrim SE, AE, and VR. | Added Framework mod required for several planned r4 mods. |
| Fugitive Piss Off | Ever been interrupted by a 'Fugitive' guy in the midst of battle, while the bandits keep on bashing you? -- ESP-FE | Added. |
| Grabbed Items Add Weight | Adds the weight of an item to the player's inventory while it is grabbed (hold e). | Fixes the exploit of putting 100 LBS of stuff in a dead npc's inventory and dragging the body around. |
| Grass Mower | Removes grass from where you do not want it. | Added. |
| Green Water Cubemap Fix | Fix bug where water defaults to green cave cubemap after exiting interior location that has water in it. | Added. |
| Harvestable Flora Regrows | Harvestable flora regrows 3 to 5 days after picking, instead of waiting for a cell reset. | Added. |
| Havok Solver Crash Fix - SKSE | Fixes the Havok solver crash. | Added. |
| Hearthfire Creep Cluster FIX | I like to grow creep cluster in my Hearthfire garden, but it is impossible to harvest! This fix will let you harvest the creep cluster if you point your cursor just a little above where you would expect. | Added |
| Hearthfires Houses Building Fix | Restores proper models of some building parts and furniture in crafting menu. | Added |
| High Gate Ruins Puzzle Reset Fix | Fixes High Gate Ruins Puzzle not resetting properly, blocking off half the dungeon on subsequent visits. | Fixes High Gate Ruins Puzzle not resetting properly, blocking off half the dungeon on subsequent visits. |
| Horse Save Load Fix | Fix horse flying into the sky when loading save. | Added to fix horse flying into the sky when loading save while mounted. |
| Immersive Display Overhaul | Say I DO to Vanilla Displays as they always should have been: Select the item you want to display from your inventory instead of needing to equip it beforehand! Light-Plugin | Added. |
| Inertia (Floating Gear Fix) | Fixes dead NPCs' equipment freezing in the air. | Added. |
| Irkngthand's Possible Bugs Fix | I'm told that sometimes Mercer Frey might be missing from Irkngthand Sanctuary, and that the TG08RisingWaterScript might get stuck in infinite loop. These are workarounds. --- ESP-FE | Added to fix script issues which make the thieves guild quest chain uncompletable |
| ISL Helper SKSE | Applies ISL changes per reference for Lux Community Shaders patches. | Added. |
| Item Equip Restrictor | SKSE based framework for restricting item equip/spell cast if requirements are not met, using keywords. | Added for WL-1672 - Horse inventory. Easy to CTD if use it via hotkey (U) |
| Items Stolen Bug Fix | SKSE plugin that fixes a vanilla bug wherein the "Items Stolen" Misc Stat is not incremented for stolen container items and coin purses | Added. |
| Katariah Ship Stairs Fix | Fixes the collision on the Katariah ship stairs | Added. |
| Keyword Item Distributor | SKSE plugin that distributes keywords to weapons/armor/magic effects/ingestibles and other items, using config files. | Framework mod added as required by several R4 mods. |
| Kill Miraak Spell Fix - Fix for Unlootable and Unkillable Miraak | After defeating Miraak, sometimes Hermaeus Mora fails to kill him. Miraak still turns into a skeleton, but keeps floating in the air, and he doesn't actually die. This makes it impossible for the player to take any of his loot. My mod fixes this bug. | Added for WL-1695 - Miraak won't die |
| King Olaf's Fire Festival Not Ending Fix | Retroactively fixes The Burning of King Olaf Fire Festival being stuck | Added - Retroactively fixes The Burning of King Olaf Fire Festival being stuck |
| Labyrinthian Shalidor's Maze Fixes | Tiny fix for some of Shalidor's Maze's issues | Tiny fix for some of Shalidor's Maze's issues |
| Leveled List Object Swapper | Inserts, removes and swaps entries in leveled lists in batches. | Added for WL-2053 - Mod added vendors don't stock backpacks |
| LeveledList Crash Fix | Simple SKSE mod that prevents AddForm from adding forms to leveled lists with 255 items, preventing crashes. | Added. |
| LeveledList Crash Fix for Skyrim 1.5 | Port of LeveledList Crash Fix by SeaSparrow to Skyrim version 1.5.97 | In Skyrim, leveled lists cannot have more than 255 entries. when using scripts to dynamically add things to levelled lists (such as the new container item distributor mods) these can overflow causing a crash. This mod prevents that. Requires original mod, LeveledList Crash Fix with this overwriting. |
| Lightened ImageSpace Modifiers - Base Object Swapper | Removes UNNECESSARY locational imagespace modifications. (Only outside Bleakfalls Barrow right now, but more to come!) | Added. |
| Lightened Skyrim - Base Object Swapper edition | Gain FPS across Skyrim with no visual difference! This is the version for Base Object Swapper. | Added. |
| Lights Out. Solitude Lighthouse Fix | Spoiler. Automatically relights the solitude lighthouse during the quest Lights Out! | During the quest Lights Out!, the player is tasked with turning the solitude lighthouse off. Unfortunately it does not get turned on in vanilla. This mod will automatically relight the lighthouse during the quest. Most importantly, this is retroactive if you have already completed the quest. |
| Load Time Profiler | Measures startup and save-loading time of each plugin. | Added. |
| Loading Screen Truce | SKSE plugin that disable NPC combat AI temporarily during the loading screen moment, to prevent the circumstances of enemies attacking player while the game is still in black screen state and player control disabled. | Added for WL-1749 - Introduce the pause menu when going through cells. |
| Locked Empty Container Activate Text Fix | SKSE plugin that fixes a vanilla bug wherein if a container is both locked and empty, the activation prompt only displays "empty" and not "locked" | Added to fix a vanilla bug wherein if a container is both locked and empty, the activation prompt only displays "empty" and not "locked" |
| LOD Unloading Bug Fix | Fixes the bug where LOD objects don't unload if you load an exterior save and fast Travel. | Fixes the bug where LOD objects don't unload if you load an exterior save and fast Travel (or use a carriage). Added LOD Unloading Bug Fix - Settings Loader as well to save our mcm setting |
| LOD Unloading Bug Fix - Settings Loader | Created from scratch MCM for LOD Unloading Bug Fix by wankingSkeever to support MCM Helper (+hotkey for Fix LOD button). Saves settings as you change them, automatically loads settings on startup or game load, imports settings from an existing save, so you don't have to spend time in MCM again with each game. Localization support. No plugin. | Added. |
| Magic Fixes and Tweaks for Skyrim 1.5 | Port of Magic Fixes and Tweaks for Skyrim 1.5. | Added. |
| Magic Fixes and Tweaks SKSE | Fixes a few engine bugs with Skyrim's magic, and has a few optional tweaks. | Various fixes * ﻿Gain a small amount of conjuration experience whenever you hit a target with a bound weapon. Also gain a small amount of conjuration experience whenever your Summoned or Reanimated minions hit a target. * Extends the duration of certain spells while you are in dialogue. This means that conjuration spells, armor spells, cloak spells, and other reasonable categories will not tick down in dialogue. In order for this to count, the dialogue menu has to be open. If it isn't, you aren't in dialogue. * Spells that you cast on yourself are no longer absorbed. * Beneficial effects are no longer absorb-able. This means spells like Healing Hands, Courage, and Fade Other. While those spells SHOULD be flagged as no absorb, they often aren't (or they are on enchantments, where they cannot be flagged as No Absorb). Original Magic Fixes and Tweaks SKSE added with this overwriting. |
| Magic Leveling Fix | Fix incorrect skill EXP given when using a spell which have its magicka cost manually set instead of auto-calulated. | Added |
| Magic Student (WIChangeLocation04) Quest Fix | Fixes quest objective never disappearing from your quest log | Fixes quest objective never disappearing from your quest log |
| Mannequin Management | System for keeping mannequins in place, pure and simple and does not edit any vanilla assets. | Added |
| Master Occlusion Field | With many new "BOSified" mods, that do not disable references but simply move them down to -30000 Z... A mod is needed to make sure those are not rendered, and guarantee that the claims of performance gains are true. This is it. | Prevents rendering of any objects which have been lowered below the floor, thus increasing FPS |
| MergeMapper | Maps merged plugins so SKSE plugins and scripts can still find their forms. | Added. |
| Mfg Fix | Fixes "mfg" console command and adds some more fixes. | Added for WL-1298 - MFG Fix |
| Mfg Fix NG | Extended Mfg Fix with new functions and animated expression transitions. | Added. |
| Mind of Madness Bald Fix | Stops you getting a fugly hat and bald head equipped in Pelagius's mind. | Added |
| Mini's Micro-Systems Framework (MMSF) | Core systems framework for the author's mods. | Added. |
| Missives - Board Still Updating | Makes the Missives board populate faster. | Added. |
| Mistwatch Trapdoor Fix | This small tweak fixes an inconsistency with Mistwatch's door design. | Added fix so that the certain double door in one of the towers of Mistwatch places you under a trapdoor when you open it. As this made little sense, I replaced the double door with a ladder + trapdoor. |
| Model Swapper | This mod allows you to replace models from the game by a set of other model variations | Added. |
| Modern Clap Bug Fix | Stops friendly NPCs from slow-clapping when you cast a spell nearby. | Added for WL-95 - Modern Clap Bug Fix |
| Motionless Rocks Killing People Fix | Fixes already fallen motionless rocks from falling rock traps killing NPCs bumping into them. | Fixes already fallen motionless rocks from falling rock traps killing NPCs bumping into them. |
| Mount Anthor Dragon Fix | This fixes the "missing dragon" bug at Mount Anthor. ESP-FE | Added |
| Name Those Ash Piles | Configurable SKSE plugin that changes ash pile names to reflect who they belong to. | Added. |
| Native EditorID Fix | SKSE plugin that adds/extends editor ID lookup functionality and makes the engine's string formatting safer | Added. |
| Navigator - Navmesh Fixes | A few navmesh improvements. | Added. |
| Neloth's Experimental Subject Quest (DLC2TTR4a) Fix | Fixes Neloth's Experimental Subject Quest (DLC2TTR4a) getting stuck | Fixes Neloth's Experimental Subject Quest (DLC2TTR4a) getting stuck |
| Next-Gen Decapitations | Fixes crashes related to decapitations. | Added. |
| Nilheim BQ Fix | This fixes the "missing Nilheim bandit" bug in the radiant quest 'Bounty: Bandit Boss' (BQ01). ESP-FE | This fixes the "missing Nilheim bandit" bug in the radiant quest 'Bounty: Bandit Boss' (BQ01). |
| No Auto-Equip Behaviour | Leaves you unarmed after unequipping a two-handed weapon or bow instead of re-equipping. | Added. |
| No Force for Illusion Spells | Removes the explosion and projectile force for illusion spells. | Removes the explosion and projectile force for illusion spells. |
| No Load Door NPC Fade | Stops NPCs from fading in and out at load doors. | Added. |
| No Silly Physics Damage - Carts Pots Bones etc | You will no longer lose HP when walking on dynamic objects such as bones or when walking towards a cart. | Added |
| No Swing Warnings When Wielding Tools | A small mod that prevents NPCs from saying things like "Hey, watch it!" when swinging a pickaxe (or other tools) to mine ores. | Added. |
| Nordic Carved Clipping Fix | This is a simple mod that fixes an issue I had with the Nordic Carved Armor where two handed weapons would clip into the armor. | Added. |
| NPC AI Process Position Fix - NG | Updated NPC AI Process Position Fix adding support for SE, AE, and VR in one DLL. | Added So NPC's move while you are waiting |
| NPC Block Loop Fix | Fixes infinite blocking and over-defensive NPC behavior using only OAR conditions — no scripts, no plugins. | Added |
| NPC Stuck in Bleedout fix | Fixes NPCs stuck in bleedout with full health. | Added. |
| NPCs Ain't Hachikos | When you take a radiant quest from one of the companions, he/she doesn't stand beside the Jorrvaskr main doors 24/7 waiting for you to return. | Added. |
| NPCs don't follow through doors while talking | Sets fAIAwareofPlayerTimer to 0 so NPCs do not follow you through doors while talking. | Added. |
| NPCs Names Distributor | A framework that allows to generate and distribute names to any NPCs using SPID. Highly customizable through configuration files. Supports any NPCs from any mods. | Added. |
| NPCs Names Distributor - Patches for Various Mods | Patches for NPCs Names Distributor so modded NPCs with unique names are flagged. | Added. |
| NPCs Names Distributor - Requiem and Misc NPC patch | NPCs Names Distributor patch for Requiem and miscellaneous NPCs. | Added. |
| Object Categorization Framework | A framework that creates and distributes categories to items and other base objects from hundreds of mods using KID, FLM, and SPID. | Added |
| Object Categorization Framework - Some KID Patches - I4 - OCF | A framework that creates and distributes categories to items and other base objects from hundreds of mods using KID, FLM, and SPID. | Added |
| Object Impact Framework (OIF) | A SKSE plugin that lets you add custom effects to items when they are activated, grabbed, released, thrown, or hit. You can make things happen like spawning items, impact data sets, actors, casting spells, creating explosions, playing sounds, and swapping objects - all controlled with JSON files. | Added. |
| Object Impact Framework (OIF) - Unofficial Update | A SKSE plugin that lets you add custom effects to items when they are activated, grabbed, released, thrown, or hit. You can make things happen like spawning items, impact data sets, actors, casting spells, creating explosions, playing sounds, and swapping objects - all controlled with JSON files. | Added. |
| Obscure's College of Winterhold Arch-mage's Quarters Shadow Fix | Fixes window shadow in Arch-mage's Quarter for Obscure's College of Winterhold | Added to fix the shadow so it matches the window (Round window, Square shadow currently) |
| OnMagicEffectApply Replacer | Frequent call fix of OnMagicEffectApply event in different scripts. | Added to fix script overload (e.g when entering High Hrothgar during The Way of the Voice. |
| Ore Vein Texture Fix | Fixes ore veins so they don't abruptly change textures after being mined. | Added |
| PAPER - PAper Papyrus ExtendeR | SKSE plugin that adds more Papyrus functions. | Added. |
| Papyrus Ini Manipulator | Papyrus functions to read and write ini files. | Added. |
| Papyrus Tweaks NG | Collection of fixes, tweaks and performance improvements for Skyrim's script engine. 100% configurable. Install/Uninstall anytime. | Added |
| Pelagius Wing - Base Object swapper | Base Object Swaps every candle and sconce with their unlit versions, and a optional ESP deletes the embers in the fireplaces. | Added so that palaguis wing no longer has lit torches, candles fires or sconces. |
| Perk Adjuster | SKSE framework for the manipulation of perk descriptions, positions, and even adding new perks in trees without conflicts. | Added. |
| Perk Adjuster for Skyrim 1.5 | Port of Perk Adjuster by SeaSparrow to Skyrim version 1.5.97 | Added. |
| Perk Entry Point Extender | Lets Papyrus use perk entries and reuse entry points. | Added. |
| Persistent Relations - Generic NPCs Amnesia Fix | Stops generic NPCs from forgetting the disposition you earned. | Added. |
| Potema Minion's Fixlet | Fixes a problem with a would-be vampire before Potema's Sanctum. | Added. |
| Project Combat Event Fixes - Fix NPCs Stuck in Combat | Simple mod that identifies NPCs stuck in combat, based on likely indicating factors, and amends the issue. SKSE Implementation. | Added. |
| Proving Honor Companions Quest Progression Fix | Makes sure that Vilkas will greet you when you return with the Fragment of Wuuthrad, even if you didn't enter Whiterun through the main gate, and allows you to continue the Companions questline normally. | Added to fix If you enter Whiterun though sewer Vilkas wont talk to you |
| Quest NPCs Run | Makes slow walking quest NPCs run. | Added to make the slow walking quest NPCs run. |
| Recipe Variants Framework (SKSE) | Lets a crafting recipe accept every version of an item, not just the one it was made with, and hides the duplicate recipes. Wildlander uses it for metal and glass fragments, empty glass bottles and empty skooma vials, so any of them counts as the item a recipe asks for. | Added so recipes accept equivalent items without a copy of every recipe in the menu. |
| Regular Quick Save For System Menu | SKSE Plugin that turns the system menu quickSave option into regular saving. Filled the missing feature in SSE Engine Fix. | Added. |
| RemoveAllItems Freeze Fix | SKSE plugin which attempts to address an issue with corrupted game state which results in random freezes. Important for jail, the quests Diplomatic Immunity and Mind of Madness, and more. | Fix which attempts to address an issue with corrupted game state which results in random freezes. |
| Ricochet - Arrow Physics Framework | Overhauls projectile behaviour with arrows that stick and ricochet. | Added. |
| Ricochet - Arrow Physics Framework - MCM Menu | MCM for the Ricochet arrow physics framework. | Added. |
| Robber's Gorge Fixes | Fixes Robber's Gorge robbers robbing you incorrectly. | This mod fixes the following issues with bandits in Robber's Gorge, which are supposed to demand a toll from you to pass: * When you approach from the south (from the Rorikstead side), the sentry almost never initiates the dialogue correctly: in most cases he only initiates the dialogue at the point when the bandits aggro and trigger the traps. * When you approach from the north (from the Dragon Bridge side) and haven't been on the bridge, the sentry moves to the position from where he's supposed to speak to you but never initiates dialogue. When you approach closer he walks away and then the bandits aggro. * If bandits start combat with someone (for example with the nearby sabrecats), they also aggro to you even if you already paid them. * Bandits are still hostile to your horse. |
| Rock Traps Trigger Fixes | Fixes bandit falling rock traps at Pinewatch and Knifepoint Ridge triggering when they shouldn't. | Fixes the following issues. The bridge near Pinewatch: * The traps are completely autonomous from the bandits and trigger even if they are already dead, far from the trap or not in combat. With this mod there must be a bandit in combat state on the tower to trigger the trap on it (even though they don't intentionally stay there. i could implement that later but i'm not sure when to make them go to the towers and when to release them). * One of the two traps could only be triggered by the player (may be intentional). Knifepoint Ridge: * After the location resets the trap gets triggered as soon as combat starts even if you haven't approached the trigger area yet. * If the bandit wasn't near the lever when you entered the trigger area, the trap triggers once he approaches the lever even if you already left the trigger area. * Not only bandits can trigger the trap by walking near the lever but anyone, including non-humanoid actors and your allies. |
| Roggvir's Execution Scene Fixes | Fixes bugs in Roggvir's execution scene so people disperse faster. | Added. |
| Rogue Master Detector | SKSE plugin that detects and logs rogue masters (plugins which are loaded after plugins which require them as a master) | Added. |
| Rogue's Gallery | A miscellaneous papyrus library for personal and public use. | Added. |
| Sanguine Symphony | Overhauls combat impacts to be more visceral. | Added for WL-2050 - Replace EBT with Sanguine Symphony |
| Save and Load Accelerator for SKSE Cosaves - S.L.A.C.K | Makes heavily-modded games save and load faster. | Added. |
| Saving on Steed - Horse Save Load Fix SKSE | Fixes the uncontrollable horse when loading a save while riding. | Added for WL-1169 - Horse is flying around Solitude |
| Scare my Enemy Bug Fix | This bug fix addresses a longstanding issue with the Scare my Enemy radiant quest. | Added |
| Screenshot Helper NG | SKSE plugin which saves screenshots into separate folders for each character, with information about the location they were taken as well as the time and date. Note: this is a port of Doolum's mod of the same name Screenshot Helper, but with bug fixes. | Added. |
| Scripts Carefully Reworked Optimized and Tactfully Enhanced (SCROTE) | A collection of all my vanilla game script fixes in a single, easy to install package. | Added for WL-1841 - Scripts Carefully Reworked Optimized and Tactfully Enhanced (SCROTE) - Simply Optimized Scripts AIO |
| Sensible Oculory Solution - Logical Mzark Puzzle - Discerning The Transmundane - Main Quest | Make the Mzark buttons make sense. | Added to fix the Mzark buttons |
| Sensible Sleepwalking - Wake up at nearest All-Maker Stone | Sleep on Solstheim, secure in knowing that you won't get sent to some random other part of the island when you wake up.0 | Added. |
| Serana's Hood Fix | Fixes Serana's infamous hood. | Added |
| Shadow Scene Node Crash Fix | Fixes a cell-change crash caused by lights the game already deleted. | Added. |
| SKSE Menu Framework | This mod adds a new dynamic menu to the game that allows SKSE mods to add their own custom pages using the original Dear ImGui api | Added. |
| SkyPatcher | SkyPatcher(also known as RobCo Patcher from Fallout 4), is a patcher based on SKSE and CommonLibSSE, which allows mod authors and users to modify game data without the use of plugins. You can modify ammos, npcs, races, weapons, modify leveled lists, formlists, containers and more. Easy and fast. | Added. |
| Skyrim Reversed-Z | Fixes distant landscape flicker with better depth precision. | Added. |
| Skyrim Skill Uncapper for SE and AE | Update of Skyrim Uncapper: configurable maximum level and experience for each skill. | Added. |
| Slaughterfish Fast Travel And Submersion Fix | Fixes the frustrating issue where Slaughterfish block fast travel and won't stay submerged. They now stay underwater and won't bother you on land. Download now for smoother, more immersive adventures! | Fixes the frustrating issue where Slaughterfish block fast travel and won't stay submerged. |
| Smart No More Stupid Dog Comments | Stops friendly NPC's from saying "Stupid Dog!" towards your follower dogs, adopted pet dogs, and dogs friendly towards the Player. | Added. |
| Sound Fix for Large Sector Drives | Skyrim's engine has a bug that causes audio to not play most of the time when the game is installed to a drive with a sector size other than 512 (usually referred to as Advanced Format). This is an SKSE plugin that fixes the bug. Compatible with all versions of SE/AE. | Added for WL-1756 - Sound Fix for Large Sector Drives |
| Source of Stalhrim Quest Fix | Allows to seamlessly start the quest "A New Source of Stalhrim" if it gets stuck. For those who don't like using the console and find it unimmersive. ESP-FE | Allows to seamlessly start the quest "A New Source of Stalhrim" if it gets stuck. |
| Sprint Sneak Movement Speed Fix | Fixes the game applying wrong movement speed if the character draws, sheathes or shouts while sprinting or sneaking. SKSE64 plugin. | fixes WL-502 - Drawing weapon when stealthed increases speed |
| Stagger Effect Fix | SKSE plugin that fixes an engine bug with magic effects that caused targets to stagger in the wrong direction. Supports SE, AE and VR. | Added. |
| Stamina of Steeds | A simple fix for an annoying horse sprint bug. For SSE, AE, VR and Enderal. ESP-FE | Added. |
| Standalone Recall Minions | Adds the recall minions spell from ftweaks. No more losing thralls to bad navmeshes and ai. Works on summons too. | Added to fix WL-1921 - Recall Minions |
| Standing Ambusher Fix | About the "ambushing-actors-who-wait-out-of-their-sarcophagi" glitch. | When a cell resets, Ambushes no longer occur. This fixes that. |
| Staves On Self Fix | This mod fixes incorrect idle animations when using a staff that contains a spell that targets the caster. | Added. |
| STB No save and load in combat | Lets you disable saving and loading in combat. | Added. |
| Stealth Detection Fixes | Fixes the player instantly being detected after a stealth kill. Bug is most prominent in heavily modded load orders. | Added - Fixes the player instantly being detected after a stealth kill. |
| Stealth Fixes - SKSE | Fixes stealth bugs. | Added. |
| Stuck on Screen Load Door Prompt Fix | Fixes auto load door prompt getting stuck | Added to fix load door prompt getting stuck |
| Stuck Underwater Visuals and Sounds Fix SKSE | Fixes the visuals and sounds when the camera is stuck in small water activators. | Added. |
| Tamrielic Names | Names all generic NPCs such as guards, merchants and thieves. | Added. |
| Toggleable Combat Music | With this mod, you can turn the battle music on and off. This allows you to have a relaxed fight, why should a mud crab cause such a commotion? | Added. |
| TrapSwingingWall Script Fix | Sometimes the scripts attached to the spike wall traps stay active forever after leaving the dungeons. This tries to fix the issue... | Added to fix the script for swinging wall trap from getting stuck in your save. |
| Trespass | The fort soldiers were displaying erratic behavior about trespassing, attacking my followers even though I'm an ally (and usually when they're mounted, don't ask me why), so I made this to circumvent the issue. ESP-FE | Added |
| True Directional Movement Lock-On Fixes | Fixes cases where True Directional Movement lock-on points the wrong way. | Added. |
| Unaggressive Dragon Priests Fix | This is my attempt at fixing unaggressive dragon priests. | Added to fix WL-1577 |
| Universal Cured Serana Eye Fix | Fixes Serana's eyes reverting back to vampire eyes after installing appearance mods. | Added to fix Serana Eye's from reverting back to vampire after curing her. |
| Use Telekinesis on Traps | Lets you disarm traps with Telekinesis. | Added. |
| Vampire Allies Factions Fix | A tiny patch to allow the vampires' allies to coexist peacefully. --- ESP-FE | Added |
| Vanilla Attack Annotation Fix | Fixes the vanilla attack annotations. | Added. |
| Vanilla Scripting Enhancements | Optimizes cloak spells for less delay in certain script heavy situations | Optimizes cloak spells for less delay in certain script heavy situations |
| Volkihar hostility fix | Prevents vampires from Volkihar Castle from attacking the player when delivering Serana for the first time. ESP-FE. | Added |
| WE05 Script Fix | Cleans up the "Orcs Fighting Forsworn" quest's droppings :) | Added - This mod provides a fix to one of the vanilla scripts. The "Orcs Fighting Forsworn" random encounter does not properly remove its NPCs after their related event has concluded, causing save bloat. |
| WeatherBehaviorNG | NPCs wear clothing that follows the weather and the seasons. | Added. |
| Whiterun Imperial Camp Fixes | Fixes various issues around the Imperial Whiterun camp to eliminate clipping and improve NPC pathing. | Added |
| WI College Student Bug Fix | Fixes the most annoying world interaction with the college student asking the dragon born to cast a ward. | Added |
| World Encounter Hostility Fix (SKSE Version) | Prevent vanilla world encounter NPCs from turning hostile when you cast non-hostile spells | Added to fix WL-1725 |
| World Encounter Noble Riding Horse Fix - WERoad02 | Fixes bug where noble abandons the horse | Added |
| XEMI Utility | Modder's utility that overwrites emittance (XEMI); does nothing on its own. | Added. |
| Zero Bounty Hostility Fix SKSE 0.8.1 new | Clears hostility that remains even after you pay bounty or kill witnesses. Works on vanilla holds only. | Added - WL-827 - 3 NPCs tried to kill me at different times since Whiterun Sewers |

#### UI (118)

| Mod Name | Description | Reason |
|----------|-----------|----------|
| All Keys Descriptions | Description for all keys in the game, 394 keys in total, including all add-ons. Please, don't forget about thumbs up, thank you! | Description for all keys in the game, |
| All Keys Descriptions - Tweaks | Description for all keys in the game, 394 keys in total, including all add-ons. Please, don't forget about thumbs up, thank you! | Description for all keys in the game, |
| Atlas Map Markers - Updated with MCM | Adds map markers for hidden locations such as wilderness camps, shrines and cave exits, with MCM. | Added. |
| Atlas Map Markers SE - Updated with MCM - Settings Loader | MCM Helper integration for Atlas Map Markers SE - Updated with MCM by kryptopyr. Saves settings as you change them, automatically loads settings on startup or game load, imports settings from an existing save, so you don't have to spend time in MCM again with each game. Localization support. No plugin. | Added. |
| Aura's Inventory Tweaks | Aura's Inventory Tweaks (AIT) is a project whose goal is to improve Skyrim's inventory and related menus, with a specific focus on quality of life. AIT improves inventory sorting, types, icons, column information, and more. | Added |
| Auto Name Enchantments | When enchanting items, the crafted item automatically gets the enchantment's name. | Added. |
| Auto Read Notes | Optionally read quest notes as soon as you get them automatically | Added |
| B.O.O.B.I.E.S (aka Immersive Icons) | Introducing Beautifully Overhauled and Objectively Better Icons Enriched for SkyUI, (or BOOBIES for short) the ultimate icon experience enhancer! More item types, more colors, more icons... bring some personality to your inventory | Added |
| B.O.O.B.I.E.S (aka Immersive Icons) - BOOKS | Introducing Beautifully Overhauled and Objectively Better Icons Enriched for SkyUI, (or BOOBIES for short) the ultimate icon experience enhancer! More item types, more colors, more icons... bring some personality to your inventory | Added |
| B.O.O.B.I.E.S and I4 (and T.H.I.C.C and C.O.C.K.S) Icon Mod Patches | I4, B.O.O.B.I.E.S, T.H.I.C.C. and C.O.C.K.S. icons for mods. | Added. |
| B612 - my little asteroid of useful UI components | Collection of reusable UI components used by other mods. | Added. |
| Best In Class - SKSE Remake | Marks your best available gear in menus with a diamond symbol. | Added. |
| Best in Class for Skyrim 1.5 | Port of Best In Class Remake by SeaSparrow to Skyrim version 1.5.97 | Added |
| Better Third Person Selection - BTPS | SKSE DLL to overhaul 3rd person object selection. Rewrites Skyrim's crosshair selection to work more like true 3rd person RPGs - no more spending 5 minutes picking up tiny gold coins from the ground! | Added for WL-1799 - Accidental theft |
| C.O.C.K.S. for Skyrim 1.5 | Port of "Constructible Object Custom Keyword System" by Parapets to Skyrim version 1.5.97 | Added for WL-1339 - CTD when scrolling through a crafting order |
| Campfire Inventory Injector (I4) Icons | I4 icons for Campfire items. | Added. |
| Clean Crafting | An SKSE plugin that hides crafting recipes in the UI unless you possess at least one required ingredient. | Added. |
| CoMAP | CoMAP is an SKSE based framework that allows the adding of custom map/compass marker designs, editing marker discovery music and changing marker assignments without any need for an esp. Ships with a large variety of built in marker types for you to use and premade config files for various mods. | Added to give more map markers, and unique icons for each map marker. |
| CoMAP 4 for Skyrim 1.5 | Port of CoMAP v4 by Parapets and Jelidity to Skyrim version 1.5.97 | Added to give more map markers, and unique icons for each map marker. |
| Console Commands Extender - Anniversary Edition | Adds console commands: BetaComment (notes about the selected ref), Clear and SetPerkPoints, plus a command pipe that writes console output to a file and a highlight for the selected ref. | Added for console tools. |
| Constructible Object Custom Keyword System | Improves the usability of the Constructible Object Menu with SkyUI with an extensible keyword-based category system. | Added to help with WL-1339 - Approaching Eorlund Gray-Mane about placing a crafting order and proceeding to scroll through the items causes a CTD after a random interval of time |
| Constructible Object Custom Keyword System - Light Usability Tweaks | Changes Constructible Object CustomKeyword System's "Weapons & Armor" grouping into several smaller groups. | Added |
| Convenient Reading UI - SE | Quality of life improvements for the book menu: faster pages animation, configurable text size, configurable bottom bar. | Added |
| Cooking Categories Improvement (Constructible Object Custom Keyword System - Fixes) | Adds thoughtful, zero-conflict sub-categories to the cooking and baking stations through the power of COCKS! | Added. |
| Custom Window | SKSE plugin which replaces the game window title and icon. | Added and configured for Wildlander. |
| Debug Menu - In-Game Navmesh Viewer and More | In-game debug menu with a navmesh viewer and more. | Added. |
| Description Framework | Adds ability to have descriptions for misc items. (Since this just came out, you might want to update these mods to get descriptions to show up) - Dirt and Blood (Soap, Hair Scissors) - Update to the latest version of the mod. - Holidays ﻿(Gifts) - Patch available here﻿. - Campfire ﻿(Mortar/Tents/Cooking Pot...) - Patch available here﻿. | Added for WL-861 - Please fill Descriptions on crafted items that are from Frostfall, Campfire, etc |
| Description Framework - All Books and Notes | Description for Books and Notes, 1000+ in total, including all DLC. Please, don't forget about thumbs up, thank you! | Added for WL-861 - Descriptions on crafted items from Frostfall, Campfire and others |
| Description Framework - Campfire | Adds item descriptions to the miscellaneous items from Campfire. | Added for WL-861 - Descriptions on crafted items from Frostfall, Campfire and others |
| Description Framework - Creation Club | Gives immersive descriptions to most of creation club' miscellaneous items in form of flavor text. | Added for WL-861 - Descriptions on crafted items from Frostfall, Campfire and others |
| Description Framework - Food and Drink | Gives description to most food and drink from vanilla skyrim and a few mods. More immersion! | Added for WL-861 - Descriptions on crafted items from Frostfall, Campfire and others |
| Description Framework - Hunterborn | Adds Hunterborn item descriptions to miscellaneous items. | Added for WL-861 - Descriptions on crafted items from Frostfall, Campfire and others |
| Description Framework - Spell Research | Adds Spell Research item descriptions to miscellaneous items. | Added for WL-861 - Descriptions on crafted items from Frostfall, Campfire and others |
| Description Framework - Vanilla | Adds 400+ immersive UI descriptions covering every miscellaneous item in Skyrim and its DLC, powered by Description Framework. | Added for WL-861 - Descriptions on crafted items from Frostfall, Campfire and others |
| Description Framework - Various Mods | Adds descriptions to misc items for over 200+ mods! | Added for WL-861 - Descriptions on crafted items from Frostfall, Campfire and others |
| Description Framework for Holidays | Adds ability to have descriptions for misc items. (Since this just came out, you might want to update these mods to get descriptions to show up) - Dirt and Blood (Soap, Hair Scissors) - Update to the latest version of the mod. - Holidays ﻿(Gifts) - Patch available here﻿. - Campfire ﻿(Mortar/Tents/Cooking Pot...) - Patch available here﻿. | Added for WL-861 - Please fill Descriptions on crafted items that are from Frostfall, Campfire, etc |
| Dirt and Blood Inventory Injector (I4) Icons | I4 icons for Dirt and Blood items. | Added. |
| Discord Rich Presence | SKSE plugin which adds advanced Discord Rich Presence integration. | Added |
| Diseases - I4 icon | Assigns an appropriate icon to the effects of diseases. Compatible with Survival Mode, Canis Hysteria, Sunhelm, Realistic Needs and Diseases, Immersive Diseases, Last Seed and iNeed. ESP-FE. | Added |
| dMenu | Simple in-game menu that replaced AIM, with time and weather changes. | Added. |
| Dragonborns Bestiary - MCM | MCM for The Dragonborn's Bestiary. | Added. |
| Droppable Favorites | Allows favorited items to be dropped from the favorites menu. No esp/scripts. Install/Update/Uninstall whenever. Compatible with everything. | Added |
| Dyn FNIS AA functions | Creates the FNIS scripts for Nemesis and Pandora animation setups. | Added. |
| Dynamic Activation Key | This mod enables different intuitive behaviors when pressing "Shift + Activate" (or the key you define). Also works on controllers. Used as a basis for many of my mods to enable contextual activations. | Added |
| Dynamic Activation Key - MCM | MCM to change the Dynamic Activation Key shortcut without reloading. | Added. |
| Dynamic Spell Description | Adds dynamic descriptions to spells so numbers match perks, such as Respite. | Added. |
| Dynamic Spell Descriptions for Skyrim 1.5 | Port of Dynamic Spell Descriptions by SeaSparrow to Skyrim version 1.5.97. "SKSE plugin that changes what parts of a spell's descriptions are shown based on their own conditions. This is borderline a bugfix." | Added. |
| Easy Console Commands | You can click on the items displayed with "help" console command to automatically insert the console command. | Added |
| Essential Favorites | SKSE plugin that prevents favorited items from being sold, crafted, disarmed, disenchanted, or dropped. | Prevents favourited items from being sold, crafted, disarmed, disenchanted, or dropped. |
| Flat World Map Framework | This mod changes default 3D Skyrim map to a flat one. | Added to restore the flat paper world map that everyone's been missing. |
| HelpExtender | Improves the console Help command with form type filtering, exterior cell lookup and searching settings by name, and lists EditorIDs when po3's Tweaks loads them. | Added for console tools. |
| Hide Quest Items in Menus | Hides quest items in the player inventory and container menus without a plugin or scripts. | Added. |
| Horse Stamina HUD - Script-Free | Displays your horse's stamina in the HUD when riding a horse. | QOL mod - you can now see your Horse's stamina |
| Hotkey Reminder | See all your hotkeys with the press of a button. | Added to replace the existing Image on F11. This will now enable users to update the f11 reminder if they change their own keybinds |
| I4 Armor Icons Overhaul | Adds custom made icons to over 30+ categories of apparel including wings, skirt, horns, backpack, pouch, cloak, masks and more! | Added |
| I4 Shout Icons Overhaul | Adds subtle but immersive shout icons to shouts in vanilla and modded skyrim! Now each shout icon will feel unique and special! (Wheeler Supported!) | Added |
| I4 Weapon Icons Overhaul | Adds custom made icons to over 30+ categories of weapons including katana, gun, scythe, crossbow, lance, quarterstaff and more! (Wheeler icons included!) | Added |
| ImGui Icons | ImGui icon and font library. Required by Photo Mode | Added |
| In-Game Patcher - SKSE plugin | SKSE plugin that lets you modify objects during gameplay. | Added. |
| Infinity UI | Framework for adding or replacing individual elements in any menu or HUD in a compatible way. | Added. |
| Ingredient Magnitudes | In Alchemy menu you'll see the strength of the effects on ingredients. | Added. |
| Instantly Skip Dialogue NG | This SKSE plugin allows the player character to skip dialogue instantly, bypassing the 750 millisecond delay. This includes dialogue that's normally unskippable (Hermaeus Mora, Molag Bal, Augur of Dunlain, etc.). | Added. |
| Inventory Interface Information Injector | Inserts interesting information, including item icons, into inventory interface. Importantly, its innocuous injection implementation intrinsically ignores independently installed interface improvements. | Added |
| Inventory Interface Information Injector for Skyrim 1.5 | Port of Inventory Interface Information Injector by Parapets and Jelidity to Skyrim version 1.5.97 | Added |
| Inventory Interface Information Injector Improved | Improves I4's inventory interface performance and handling of identical items. | Added. |
| Just Knock - Dynamic Activation Key Patch for Knocking Mods | Dynamic Activation Key patch for knocking mods. | Added. |
| Keyword Patch Collection | My collection of patches, fixes, and tweaks for keyword related stuff. Utilizes Keyword Item Distributer and Object Categorization Framework where possible. | Added. |
| Loading Menu Overhaul | A lightweight revamp of Skyrim's Loading Menu that lets you swipe through load screen messages. Compatible with all load screen replacers. SKSE plugin. | Added. |
| Loading Screen Locker | Prevents the loading screen model from rotating and zooming. | Added. |
| Local Map Upgrade SKSE Menu Framework | An SKSE plugin to overhaul the local maps. Placing custom markers in interiors, color keeping the fog of war, and some other fixes and improvements. Customizable. | Added. |
| LoreBox - Item and Spell Tooltips | Adds extra item and spell tooltips beyond the limited description field. | Added. |
| Main Menu Customizer | SKSE Plugin that will let you add buttons, interactive text and lists to MainMenu. Created mainly for modlists. | Added and configured for wildlander with links to our Wiki, Reddit, discord, patreon, kofi, the current list version number (which links to the change log), |
| Main Menu Video | SKSE plugin that replaces your static main menu background with dynamic video and audio. | Added. |
| MCM Helper for Skyrim 1.5 | Port of MCM Helper for Skyrim 1.5. | Added. |
| Media Keys Fix SKSE | Fixes media keys (volume, play/next/mute, windows key, alt+f4, etc...) by removing game's exclusive access to the keyboard. There's an option to fix deadkeys bug, and to enable Windows key. | Added |
| Menu Zoom | SKSE plugin that allows you to zoom and inspect items in crafting and magic menus | Added |
| Navigation Bar for SkyUI | Navigation bar that connects the SkyUI menus. | Added. |
| Needs Widget AIO | Shows your needs as HUD icons: hunger, thirst, cold, wetness, fatigue, disease and more, whatever needs mods you use. | Added. |
| No Compass In Dialogue | Hides the compass and quest markers during dialogue. | Added. |
| No Item Planted pop-up | Changes the "Item Planted" pop-up to a corner notification when planting crops at hearthfire-style planters. It pauses your game until you press ok and it kinda bothered me. | Added. |
| No Legendary Skills | Skills cannot be made legendary. | Added. |
| Notification Filter - Remove unwanted notifications | Lets you choose which notifications never show in the top left corner. | Added. |
| Object Manipulation Overhaul | Improves how you pick up and move objects. | Added. |
| Oxygen Meter 2 | Adds a new oxygen meter to the game for when you are underwater. Using a custom Scaleform menu and SKSE plugin, based off the original Oxygen Meter by PO3. | Added. |
| Patreons Menu | Adds an item under game's main menu to display the Patreon supporters. | Added to give a in game patreon list. |
| Persistent Favorites | You dropped your favorited weapon? You ran out of your favorited potion? This mod will automatically favorite them again, once you have them back in your inventory. No esp/scripts. Install/Update/Uninstall whenever. | Added. |
| Photo Mode | Take snapshots of your adventures in game with Photo Mode! | Added. |
| Race Menu Player Rotation | RaceMenu camera rotation with gamepad support | Added |
| RaceMenu Undress | Adds a RaceMenu slider that toggles between dressed and undressed without leaving RaceMenu. | Added for WL-135 - Re-entering RaceMenu equips clothing and covers tattoos. Also helpful for editing your face without your helmet in the way. |
| Rotols More Icons | More Icons from Handy Icon Collection and Boobies distributed to effects in your effects menu. | Added |
| Rotols More Icons - Sunhelm Patch | More Icons from Handy Icon Collection and Boobies distributed to effects in your effects menu. | Added |
| Rumble | SKSE plugin which thoroughly reworks and fixes controller rumble, bringing with it a new level of interactivity. | Added to give better vibrates and rumbles for controller users. |
| Show Mount Carry Weight | Script replacement for Show Follower Carry Weight, so it works with mounts. | Added. |
| ShowRaceMenu - NG | Fixes stats, attributes, levels and appearance problems when the race menu opens. | Added. |
| Simple Activate SKSE | SKSE plugin that streamlines and offers customizable activation prompts | Added. |
| Simplicity of Seeding - Better Hearthfires and Farming CC Planter Scripts | Make Hearthfire Planters faster, easier to use, and less stupid | Added. |
| SkyInteract | Modder's tool that shows keybindings in the HUD. | Added. |
| SkyLine - Startup Progress for Skyrim | Splash screen with customizable artwork that appears right after you start the game. It shows what the game is loading in real time, with a progress bar that learns from your previous starts. Closing the splash window closes the game process too. | Added. |
| SkyPrompt | Framework for on-screen button prompts used by other mods. | Added. |
| Skyrim Paper Map by Caro Tuts for FWMF | Implements paper-like Skyrim map in Map Menu. Drawn by Caro Tuts. | Added to restore the flat paper world map that everyone's been missing. |
| SkyUI AIO Survival - Equipped Items On Top (SkyUI 6 Fix) | SkyUI 6 fix for Equipped Items on Top in SkyUI AIO Survival. | Added. |
| Smart Talk (Dialogue Menu Enhancer) | Highlights quest-related dialogue lines and lets you reorder them. | Added. |
| Spell Tomes - I4 icons | Assigns appropriate icons to spell tomes based on the school of magic they belong to. Works with every spell pack and mod, no patching necessary. ESP-FE. | Added |
| Starlit Lakes Loading Screens | A collection of 100 new loading screens, accompanied by various snippets of Tamrielic and Skyrim-oriented lore. | Added for WL-1495 - Starlit Lakes loading screens |
| State Your Claw | Always get the name of the Dragon Claw needed to unlock a puzzle door (provided that the claw actually exists and does have a name), even if a mod's author didn't bother to create a specific message. Requires SKSE | Added. |
| STB Active Effects | HUD widget for active effects with custom position, size and opacity. | Added. |
| The Dragonborn's Bestiary | In-game bestiary with entries for creatures. | Added. |
| The Dragonborn's Bestiary - Creature Variants | Adds 10 creature variant entries to The Dragonborn's Bestiary. | Added. |
| The Dragonborn's Bestiary - I4 Consistency Tweaks | I4 icon and consistency tweaks for The Dragonborn's Bestiary. | Added. |
| The Dragonborn's Bestiary - Requiem Patch | Requiem patch for The Dragonborn's Bestiary. | Added. |
| The Dragonborn's Bestiary - Show In UI | Adds an entry for The Dragonborn's Bestiary to the main menu. | Added. |
| The Handy Icon Collection Collective | The Handy Icon Collection Collective (T.H.I.C.C.) for I4 is a resource that provides icons packed into .SWF files so mods utilizing Inventory Interface Information Injector have plentiful new icons to use. | Added |
| Unarmed Hotkey SKSE | Press a key or controller button to toggle unarmed | Added. |
| Weapon Stat Viewer V2 | Display crit, speed, stagger, and reach values for weapon in UI. | Added. |
| Werewolf Transformation Timer - SkyUI Addon | Adds a new widget to werewolf form that shows how long you have left. Compatible with all major werewolf mods. Requires SkyUI and is fully customizable through an MCM. | Added. |
| Which Key NG | Replaces the lock level of a locked door or container with the name of the key if the player has the key in their inventory. | Added. |
| Whose Quest is it Anyway NG | Swaps the "Quest items cannot be removed..." message for a more descriptive message informing you which quest the item belongs to. | Added. |
| Yes Im Sure NG | This mod disables annoying message prompts asking you if you're sure you'd like to craft/improve/exit menus | Added to remove prompts when adding poisons to a weapon |

#### Camera (7)

| Mod Name | Description | Reason |
|----------|-----------|----------|
| Camera Persistence Fixes | Fixes free camera position and other issues caused by the game not serializing certain camera data to save | Fixes bugs with how camera data is stored in the save |
| Improved Camera SE new 1.1.2 | Improved Camera is an SKSE plugin that enables the 1st person body and allows for typically forced 3rd person animations also to be played in 1st person. | Updated to current release version Improved Camera SE v1.1.1 |
| Modern Camera Preset | Camera preset with a modern feel. | Added. |
| No Furniture Camera | Removes furniture camera, leaving the previous camera mode in control. | Removes furniture camera, leaving the previous camera mode in control. |
| Simpler Dragon Targeting - True Directional Movement | Trim down the number of target nodes on a dragon for TDM's lock-on feature, so you only cycle between the head & body. Only contains a toml file. | Added. |
| Sprint Stuttering Fix | SKSE plugin fixes twitching/stuttering when running in first person. | Added. |
| TrueHUD - HUD Additions | HUD additions formerly included in True Directional Movement, completely reworked and improved! Very customizable actor info bars, boss bars, player widget, recent loot log and an API for other plugins to use. Modular and customizable through MCM. | Added to resolve WL-1655 - Lock on bug |

#### Animations & Skeleton (77)

| Mod Name | Description | Reason |
|----------|-----------|----------|
| A-Pose Bug Fix - Universal Behavior Runtime | Fixes the A-pose bug. | Added. |
| Animals Swim (Sort of) | Rabbits (and other animals) won't walk at the bottom of the sea anymore, they will float near the surface instead. | Added |
| Animation Motion Revolution | This SKSE plugin removes the mismatch between displacement and custom animations caused by limitations in the engine. Welcome to next-gen gaming guys. | Added |
| AnimObject Swapper | SKSE plugin and framework for swapping AnimObjects, using config files. | Added - Requirement for WL-2008 - Silver in Vampire Lairs. |
| Assorted Animation Fixes | Fixes minor issues with vanilla animations. | Added. |
| Backpack Repositioner | A simple solution to make it possible to manage backpacks with Immersive Equipment Displays. Change positioning, rotation, scale, make it invisible with conditions and so on. | Added for WL-1922 - Add ability to control backpacks Via IED |
| Casual Dog Animations (DAR-OAR) | New random idle animations for your good boys and also for more diversity. | Added |
| Climbing Costs Stamina - SKSE - For EVG Animated Traversal | SKSE plugin to make climbing (and other actions) in EVG Animated Traversal cost stamina. Supports SkyClimb and "Ascend - Hidden Peaks of Skyrim". | Added |
| Climbing Costs Stamina for EVGAT - 1.21 Hotfix | Climbing costs stamina, for EVGAT-based animation mods. | Added. |
| Conditional Dog Barking (OAR) | Control what dogs are silent and what dogs can bark in your game and when, where and how often with a help of Dynamic Animation Replacer. Customizable alternative to Quiet Dog animation replacer mod. No esp/esl, just conditional DAR folders with silent .hkx animations for dogs | Added |
| Conditional tavern cheering (DAR) | No esp/esl! 4 new applause animations and 3,5 new ways of cheering while bard sings. DAR folders by NPC demographic, voice types, worn armor to add personality to taverns guests. Sam Guevenne included! | Added so that everyone who cheers does it differently rather than the entire tavern using the same one. |
| Conditional Werewolf Howl | Prevents the howling animation for werewolves from triggering outside of transformations | Added |
| Creature Collision Fix | Ever used a mod for realistic weapon reach and this happens? | Added. |
| DAR - Dynamic Swimming | Changes the Swimming-Animation depending on Stamina-Level and Armor-Weight. | Added |
| DAR - Dynamic Swimming - Argonian Mastery | Changes the Swimming-Animation depending on Stamina-Level and Armor-Weight. | Added |
| Don't sheathe bound weapons DAR animations | DAR animation mod that changes the way you and NPCs sheathe bound weapons to look like they dissapear instead of being put inside the sheath. | Added |
| Dual Wield Blocking Animation | Animation files that replace the broken dual wield blocking idle with the torch's animation instead. | Added to fix the broken dual wield blocking idle. |
| Dual Wield Parrying SKSE | An SKSE-based (.dll file) re-write of my old-school "Dual Wield Parrying" mod. C++ instead of Papyrus should give better responsiveness. Also includes a fix for the long-standing "double attack bug". | Added |
| Dynamic Animation Casting - NG | Framework for new spell casting mods. | Added |
| Dynamic Crafting Animations | Adds animations for sharpening, tempering and enchanting. | Added. |
| Dynamic Crafting Animations - Requiem | Requiem patch for Dynamic Crafting Animations. | Added. |
| EVG Animated Traversal | A framework to add new animation prompts for the player to climb ledges, squeeze in tight spaces, jump over walls and more. | Added |
| EVG Animation Variance | Adds variety to existing animations, through NPC personality types, conditions, or just randomly. | Adds variety in currently existing animations based on NPC personality types, conditions, or just randomly, to make Skyrim feel a bit more diverse. |
| EVG Conditional Idles | Handmade animations that only play in specific conditions. Unintrusive, no gameplay changes. | Added to give the player character some visual clues of the magic/stamina status if you play hudless |
| EVG Conditional Idles - Settings Loader | Handmade animations that only play in specific conditions. Unintrusive, no gameplay changes. | Added to give the player character some visual clues of the magic/stamina status if you play hudless |
| EVG Conditionals Extended | This animation mod greatly extends the amount of animation in Everglaid's EVG conditional idles to fully immerse you in the conditions you and the npcs are suffering. | Added |
| First Person Sneak Strafe-Walk Stutter Fix | Fixes the periodic camera stutter that occurs when slow-sneaking diagonally forward and to the right (W+D). | Added |
| Flute Animation Fix | Do your male bards play the flute with their noses? Do your female bards play the flute with their psychic powers? Quick fix for both! | Added |
| Gesture Animation Remix (DAR) | (aka "Dialogue Animation Remix") Adds over 50 dialogue gesture animation variants according to NPCs personality, role in society and by armor type. Works with custom followers and NPC from mods as well as vanilla. Dynamic Animation Replacer folders with .hkx animations - no esp/esl! | Makes NPCs more expressive during dialogue by expanding their body language which depends on their background. |
| Go to bed | Your character lies down on the bed when you activate it. | Added. |
| Go To Bed- Sleep Menu Fix Patch | Fixes the sleep menu for Go To Bed. | Added. |
| Goetia Animations - Magic Spell Casting | Spell casting animations. | Added. |
| Goetia Animations - Sneak Magic | Sneak animations for magic. | Added. |
| Grain Mill Animation Fix | Fixes Grain Mill Animation so it doesn't kick you out after 16 seconds or continue milling when you've left. | Added |
| Horse Jump Fix | Mounted jump distance fix | Added. |
| Horsepower - Modernized Horse Riding | Modern horse riding with directional animations, faster dismount and new mechanics. | Added. |
| HorsePower - Modernized Horse Riding - Pandora Cache | Pandora cache for Horsepower. | Added. |
| Ice skating fixed for real - No more attack sliding movement (NEMESIS compatible) | Fixes the infamous long-standing vanilla issue where attacking while slowly moving will make you slide across the ground giving the impression of an ice-skater.1H and 2H covered, NPC and Player. | Added. |
| Immersive folded hands (DAR) | No esp/esl! Adds 5 short idles with folding hands for NPC and makes standard "folded hands" animation overlay (offsetarmscrossed.hkx) less probable by adding 12 new variants according to NPCs armor type, personality or role in society. Works with NPC from mods as well. Dynamic Animation Replacer folders with .hkx files | Added to give some variety of "folded arms" |
| Improved Table Sit Transition Animations | Plates, drinks and food no longer go flying when a character sits at a table. | Added. |
| Jarl Sitting Animation Replacer | Replace the Jarl sitting animation with the ones used by Arch Curate Vyrthur during the Dawnguard questline. Using OAR, all animations are randomized. | Added. |
| Leviathan Animations - Two-Handed Power Attacks | Two-handed power attack animations. | Added. |
| Leviathan Animations II - Greatsword Sneak Locomotion And Attacks | Greatsword sneak locomotion and attack animations. | Added. |
| Leviathan Animations II - Greatsword Sprint Attacks | Greatsword sprint attack animations. | Added. |
| Lively Children Animations (DAR) | Makes kids childish: adds more than 10 idles and 10 dialogue gestures and other animations variants + secret bonus animation specifically to children. No esp/esl plugin - just Dynamic Animation Replacer folders. Safe to install or delete mid-playthrough - try and see for yourself! | Added to give children's animations some more vareity |
| Look Around - Searching Animations For NPCs | Adds new animations that make you feel like NPCs are actually searching for you. | Added. |
| Missile's IED Preset - Immersive Equipment Displays | Presets for Immersive Equipment Display for a various amount of items and some weapon display and gear positioning tweaks. Potions, Instruments, Headhunter's trophies, and Quest Items. | Added. |
| No More Swimming In Air - Fixed Floating SwimIdle | Fixes the awful swimidle animation which plays well above water instead of below, causing the impression to be flying rather than swimming. | Added. |
| No Opposite Gender Animations NG | SKSE plugin to dynamically remove the opposite gender anims flag from all NPCs. Compatible with any replacer or custom NPC! | Added. |
| NPC Animation Remix (DAR) | Scratching head animation, pulling pants, pondering, checking pockets in Riften... 22 idles for NPCs with appropriate conditions using DAR folders and big amount of less noticable animations to fix inconsistencies: prevents NPCs from standing synchronized, for example. Works with NPCs added by mods as well as vanilla. No esp/esl! | Added more idle animations for NPCs. All are immersive and reflect situations they're in. |
| Open Animation Replacer | A SKSE framework plugin that replaces animations depending on configurable conditions. In-game editor. Backwards compatible with more features. Extensible by other SKSE plugins. Supports SE/AE/VR. Open source. | Removed DAR and replaced with OAR |
| Open Animation Replacer - IED Conditions - OAR 3.x Update | A SKSE framework plugin that replaces animations depending on configurable conditions. In-game editor. Backwards compatible with more features. Extensible by other SKSE plugins. Supports SE/AE/VR. Open source. | Removed DAR and replaced with OAR |
| Pandora Behaviour Engine Plus | Behaviour engine tool for patching Skyrim Nemesis/FNIS behaviour mods, with full creature support. Clean, responsive UI and error-tolerant, verbose patching. Supported on Windows/Linux/MacOS, open source and intended as an alternative to Nemesis. | Added. |
| Playful Dog Animations (DAR-OAR) | New dog animations for Open Animation Replacer. | Added. |
| Pristine Vanilla Movement | Updated run, walk & sprint animations edited from vanilla. Removes jitters, bouncier, smoother, more casual looking. | Updated run, walk & sprint animations edited from vanilla. Removes jitters, bouncier, smoother, more casual looking. |
| Self-targeting Staff Animation Fix - Dynamic Animation Replacer - Open Animation Replacer | Fixes animations for self-targeting concentration, fire and forget, telekinesis, and ward enchantments. | Added. |
| Simplified Reanimation SE | Alternate raise dead animation. NO ESP. | Added. |
| Super Fast Get Up Animation | Tired of getting gutted when you try to stand? New quick standing up animations for when an actor is knocked off their feet. | Added. |
| Swimming Mount Animation Fix | Custom mounts often break when you start swimming with them. This is quite annoying as your character will literally start levitating on top of the mount. This mod aims to fix that with a simple workaround. | Added. |
| Tools not weapons (pickaxe and woodcutter axe) DAR animations | DAR animation mod that changes the way you and NPCs wield and swing pickaxes, woodcutter axes and fishing rods when not in combat. | Added. |
| Vanargand Animations - Archery | Standing archery animations that overhaul third-person archery. | Added. |
| Vanargand Animations - Crossbows | Crossbow animations. | Added. |
| Vanargand Animations - Dual Wield Sneak Thrusts | Hi gamer, welcome to my Nexus profile where I share my collection of mods, feel free to pick and choose any that suit your taste. As none of them require the other, you can mix and match them With different animations from different authors as you see fit. It is completely safe to install/uninstall any of them anytime during your playthrough. "Vanargand" is for light character playstyles e.g. One-Handed, Dual Wield, Archery etc. | Added |
| Vanargand Animations - One Handed Mid Stance | One-handed mid stance animations. | Added. |
| Vanargand Animations - One Handed Normal Attacks | One-handed normal attack animations. | Added. |
| Vanargand Animations - One Handed Power Attacks | One-handed power attack animations. | Added. |
| Vanargand Animations - Sneak Archery | Sneak archery animations. | Added. |
| Vanargand Animations - Sneak Crossbows | Sneak crossbow animations. | Added. |
| Vanargand Animations - Sneak idle walk and run | Sneak idle, walk and run animations. | Added. |
| Vanargand Animations - Sneak Strike Attacks | Sneak strike attack animations for axes and hammers. | Added. |
| Vanargand Animations II - Unarmed Normal and Power Attacks | Unarmed normal and power attack animations. | Added. |
| Walking Stick - Walk with staves or polearms - IED-OAR |  | Added. |
| War Hammer and Battle Axe Movement Fix | A Nemesis mod that fixes the Jank War Hammer and Battle Axe locomotion bug by removing the arm blends | Added. |
| Weapon Styles - DrawSheathe Animations for IED | Utilizing Open Animation Replacer, this mod will provide you with equip/unequip animations to be used with Immersive Equipment Displays. | Added for WL-1331 - xp32 does not need scripts, IED fixes contained inside |
| Weapon switch animation Fix | Fix The Error Vanilla weapon switch movement animation | Added. |
| Weapon Switch Animations Complete | This mod aims to fill the gaps left by the base game and Weapon Styles – Draw-Sheathe animations, by adding complete and functional draw/sheathe animations for a wide variety of weapon and hand combinations. | Added. |
| Werewolf Claws Affect Spider Webs | This Mod Allows the spider web Affect by Werewolf Claws | Added. |

#### Follower Management (13)

| Mod Name | Description | Reason |
|----------|-----------|----------|
| Considerate Followers - Followers are Silent During Dialogue | A mod that prevents followers from talking while you are in dialogue or watching someone else speak. | Added |
| Considerate Followers for Skyrim 1.5 | Port of Considerate Followers for Skyrim 1.5. | Added. |
| Dismiss Steward | You can dismiss your steward. | Added |
| Followers Consistent Class Names | Gives followers consistent class names. | Added. |
| Nether's Follower Framework | Nether's Follower Framework is a multi-follower system that is light on game resources and allows for up to 10 companions at one time. It provides a wealth of additional features, including immersion and quality-of-life functions to allow you to adventure with a small team of characters. | Added for WL-1840 - Add Nether's Follower Framework |
| Nether's Follower Framework - Legacy Settings Loader | Adds the ability to automatically loads saved settings at startup for Nether's Follower Framework by Netherworks, so you don't have to spend time in MCM again with each new game. ESPFE plugin. NO NEW GAME NEEDED. | Added. |
| No More Friendly Fire Complaints | If you think that followers' complaints in the heat of the battle are boring and distracting, try this. Prevents your followers' friendly-fire moaning, but only in combat. ESP-FE | Added. |
| Requiem - Nether's Follower Framework | A patch for Requiem and Nether's Follower Framework, which allows for Requiem's more advanced follower features (basically just lockpicking) to identify followers present in additional follower slots added by NFF. | Added so followers can lockpick |
| Show Follower Carry Weight | Show follower's current carry weight in trading menu. | Added. |
| Simply Order Summons | Tell summons to wait, follow, dismiss, or trade | Added. |
| Skyrim Search SE - Simply find your missing followers | Adds the console command `ss` (or `skyrimsearch`) to search NPCs, cells and quests by form ID, editor ID or name, and returns NPC ref IDs. | Added so you can find a lost follower's ref ID and bring them back with `prid` and `moveto player`. |
| SPID - NFF - Add Ignore Token to CustomAI Followers | Add NFF Ignore Tokens to custom followers that use their own AI (just another Quality of Life minifix) | Added. |
| Swiftly Order Squad (Simply Order Summons Version) | Follower command menu with a single keypress. | Added. |

#### Gameplay & Mechanics (188)

| Mod Name | Description | Reason |
|----------|-----------|----------|
| 360 Ward | 360° degree full sphere ward replacer. | Added. |
| Alchemist's journal | The journal that shows ingredients and their effects and updates automatically as you learn new effects. | Added |
| Alchemy of Time - An Item Transformation Framework | Items transform over time. You decide what/when/how. No esp/scripts. Install/Update/Uninstall whenever. | Added |
| Alchemy Plus | Improves the alchemy system with dynamic models, better item names, and more! | Added. |
| Alchemy Plus for Skyrim 1.5 | Improves the alchemy system with dynamic models, better item names, and more! | Added. |
| Andrealletius Disarming Overhaul | Reworks how disarming works. | Added. |
| Andrealletius' Harder Quests - Thane (Globals Only) | Raises the requirements for several quests, including Mara quests, for harder Thaneships. | Added. |
| AOF Core | Hub for the AOF materials project, giving gear new attributes such as warmth and coverage. | Added. |
| AOF Warmth and Coverage | This mod adds diversity to the warmth and coverage ratings that Frostfall applies to armor. Now every vanilla, and even mod added armor should have its own unique warmth and coverage rating based on the armor's weight, class, material, and even AR. I also have modified accessories and weather. | Added. |
| Arcane Disenchanter - NG | This SKSE plugin adds a new functionality to the Arcane Enchanter, allowing it to remove enchantments from items while preserving their modifiers such as tempering values. | Added |
| Atronach Friendly Fire | Friendly conjured atronachs will now heal if you hit them with a spell of the same element! | Added for WL-916 |
| Better Grabbing | Have you ever wanted to display your items and struggled to place them because the default Skyrim grab feature is too clunky? This mod replaces the grab feature with a better version that also allows you to rotate and translate the item | Added |
| Brewer - An Alcohol Brewing Mod | Adds brewing for the alcohol that could previously only be bought. | Added. |
| Brewer - Skooma Crafting | Lets you brew skooma at Brewer stations. | Added. |
| Campfire - Dynamic Activation Key | Brings Dynamic Activation Key features to Campfire. Allows you to quick light a campfire, upgrade it or access the skills menu while pressing Shift + E and also to pick up items (Cooking pot, Enchanter's Circle, Tanning racks and Tents) with Shift + E. | Added |
| Campfire - Script Optimization | This optimization patch for Campfire addresses multiple script errors that appear in the Papyrus logs during gameplay and improves script handling across multiple components. | Added |
| Campfire Collectable Deadwood and Branches (BOS) | This Campfire addon allows you to collect coastdriftwood and reachbranchpile and use the deadwood and branches obtained to light a campfire. | Added so you can collect usable wooden clutter from beaches. |
| Carriages and Stables Dialogue Bundle | A couple of small mods, bundled up in one. Carriage drivers will randomly comment on the weather, their day, etc. as you walk by. Also, horse armor dialogue is now voiced with generic responses instead of silent lines, which also fixes the (...) bug if you're having it. No CC requirements. | Added |
| Carriages and Stables Dialogue Bundle - CFTO Patch | A couple of small mods, bundled up in one. Carriage drivers will randomly comment on the weather, their day, etc. as you walk by. Also, horse armor dialogue is now voiced with generic responses instead of silent lines, which also fixes the (...) bug if you're having it. No CC requirements. | Added |
| Charity | Changes certain bribes into charity, giving the Gift of Charity buff. | Added. |
| Civil War Patrol Bounty Disabled | Allows you to attack Civil War patrols without getting bounty. | Added for WL-990 - Stormcloacks killing guards in riverwood - I get a whiterun bounty by helping the guards |
| Classic Paralysis | SKSE plugin that makes paralysis spells freeze the target in place. | Added |
| Complete Crafting Overhaul Remastered - Settings Loader | Modified MCM for Complete Crafting Overhaul Remastered by kryptopyr to support MCM Helper. Saves settings as you change them, automatically loads settings on startup or game load, imports settings from an existing save, so you don't have to spend time in MCM again with each game. Localization support. No plugin. | Added for WL-1102 - CCOR 2.3 |
| Cooking Over Fire | Put raw food over fire sources to barbecue. Don't burn them! ;) | Added |
| Cooking with Fire - OIF | Cook raw food in the world using fire spells, shouts, staves or scrolls (Object Item Framework version). | Added. |
| Crafting Remnants | Idea: Player receives remnants as byproducts of the items used for crafting. They don't have to be "remnants", could just be any item(s). You decide on the specifics. | Added to fix WL-1942 - What's a good way to get empty bottles? It's annoying that recipes requiring bottled water don't give me a bottle back, the whole bottle is consumed, and buying alcohol just to empty it for the bottles is expensive. |
| Crafting Remnants - WL Cooking with water bottle gives empty bottle | Idea: Player receives remnants as byproducts of the items used for crafting. They don't have to be "remnants", could just be any item(s). You decide on the specifics. | Added to fix WL-1942 - What's a good way to get empty bottles? It's annoying that recipes requiring bottled water don't give me a bottle back, the whole bottle is consumed, and buying alcohol just to empty it for the bottles is expensive. |
| Daily Eggs - Busy Bees SE | Chicken nests will respawn daily. Hearthfire apiary will respawn daily. | Added so that Chicken nests will respawn daily. Hearthfire apiary will respawn daily. |
| Delphine's Map Reveals Dragon Mounds | This mod adds map markers to all dragon burial mound around Skyrim. When you have Delphine's map in your inventory, you'll have to click it (like you were equipping it.) Then the markers will be enabled and automatically revealed to you as undiscovered map markers. | Added. |
| Delphine's Map Reveals Dragon Mounds - ZX Fixes | This mod adds map markers to all dragon burial mound around Skyrim. When you have Delphine's map in your inventory, you'll have to click it (like you were equipping it.) Then the markers will be enabled and automatically revealed to you as undiscovered map markers. | Added. |
| Dirty Water Carries Diseases | This mod makes swimming in dirty water more dangerous, as it has a change to inflict a disease. | Added. |
| Dynamic Activation Key - Addons Collection | This mod enables different intuitive behaviors when pressing "Shift + Activate" (or the key you define). Also works on controllers. Used as a basis for many of my mods to enable contextual activations. | Added |
| Dynamic Armor Variants | Framework that lets armour take on different appearances by swapping armour addons. | Added. |
| Dynamic Armor Variants for Skyrim 1.5 | Port of Dynamic Armor Variants for Skyrim 1.5. | Added. |
| Dynamic Lowered Hoods | Player and NPCs automatically lower their hoods depending on location. | Added. |
| Dynamic Things Alternative - Base Object Swapper - Settings Loader | Created from scratch MCM for Dynamic Things Alternative - Base Object Swapper by wankingSkeever to support MCM Helper. Saves settings as you change them, automatically loads settings on startup or game load, so you don't have to spend time in MCM again with each game. Localization support. No plugin. | Added. |
| Dynamic Weather and Time Based Detection (SE and AE compatible) | Changes NPC detection by weather and time of day, with MCM. | Added for WL-634 - NPCs from Riverwood keep following me |
| Dynamic Weather and Time Based Detection - Settings Loader | Changes NPC detection depending on the current weather and time of day. During snow, the peripheral and close range vision of NPCs are severely reduced. During rain, NPC hearing is crippled. During pleasant weather, NPC sight and detection range is increased. At night, overall NPC sight is reduced but hearing is slightly increased. MCM included. | Added to help with WL-634 - Npcs from riverwood keep following me. specifically, the guards and a horse. |
| ELAF Actions Make Noise | ELAF Actions Make Noise. Have you ever wondered why NPCs aren't alerted when you open chests or doors or activate levers or chains? | Added. |
| Enchant Expensive Items | Simple mod that makes enchanting more expensive items worth something. Enchantments on expensive items are 20% stronger | Added |
| Enemies Can't Block While Exhausted | NPCs are no longer able to block/bash while they have low stamina. | Added, but still needs testing for Dual Wield compatibility |
| Equipment Durability System NG - New | Weapons and Armor will be degraded when attacking or taking hits. Weapons and Armor will be randomly tempered, and widgets to display equipment health and what you currently have equipped. A great durability system now moved to CommonLib-NG! | Added. |
| Fair Rebalancing Of Transit Tariffs - Active Graph Evaluation | An enhancement to the popular Carriage and Ferry Travel Overhaul mod, with prices based on distance, war, and obstacles to travel. | Added. |
| Fishing - SPID and CID | Vendors have a chance to sell food, Ingredients, weapons, clothing, and rings from the Fishing DLC via SPID | Added and removed rings from distribution in CID ini |
| Fishing Preview | Examine, zoom, rotate your catch. Decide if you want to keep it. | Added. |
| Food For The Thirsty | Get rid of useless food and make a beggar happy... win-win. --- ESP-FE | Added |
| Frostfall - Accessory warmth and coverage fix | Fix a bug in Frostfall, a Chesko mod, where accessory warmth and coverage values were set to 0. | Added |
| Frostfall - Vampire Fix | A workaround to enhance Frostfall vampire support. Please read description. | Added to fix WL-1865 - Vamps not immune to dying of cold exposure |
| Frostfall - Vampire Fix ESL | Fixes the Frostfall state for Sacrosanct vampires. | Added. |
| Frostfall Spell Monitor Optimized | This is a very simple mod to improve Frostfall's spell monitor script to reduce script lag using po3's wonderful Papyrus Extender. | Added |
| Frostfall Tweaks - Warmth 150 | Make warmth more fun, choose to remove armor when using tent in the cold, and make fiery static objects reduce exposure. | Added. |
| Gods And Worship | Adds worship of the many gods of Skyrim. | Added. |
| Gods and Worship - Voiced Dialog Addon | Adds voice files for the unvoiced dialogue in Gods and Worship. | Added. |
| Google's Locked City Gates | Locks the major city gates between 10pm and 6am. | Added. |
| Grab And Throw | SKSE plugin that allows you to grab AND throw objects | Added |
| Grab And Throw - Show in UI | SKSE plugin that allows you to grab AND throw objects | Added |
| Hearthfire Lumber Dialogue Requirements Removed | Makes it so you can buy lumber without owning a hearthfire house. | Added. |
| Hearthfire Multiple Adoptions | Allows adoption of up to 6 kids, instead of just 2 Move your family into suitable custom homes Gives children a last name | Added. |
| Hearthfire multiple adoptions - Increased Behavior Range Patch | Allows adoption of up to 6 kids, instead of just 2 Move your family into suitable custom homes Gives children a last name | Added. |
| Hels Requiem patches and tweaks | Small Requiem patches and tweaks. | Added. |
| Here to Help - Tend to the Sick and Wounded | This mod allows you to immersively help the injured and sick NPCs in the Temple of Kynareth and military camps around Skyrim. | Added. |
| Holidays -x- Light Placer | Adds subtle lights to Holidays decorations using Light Placer. | Added. |
| Honed Metal - Settings Loader new | Modified MCM for Honed Metal -NPC Crafting and Enchanting Services- by SkylineR390 to support MCM Helper. Saves settings as you change them, automatically loads settings on startup or game load, imports settings from an existing save, so you don't have to spend time in MCM again with each game. Localization support. No plugin. | Added. |
| Hunterborn - Scrimshaw Expanded SSE ESPFE | Adds hundreds of new recipes and items to Hunterborn's Scrimshaw feature. | Added for WL-1857 - Survival feedback (starting with nothing) |
| Hunterborn - Scrimshaw Expanded UNP Meshes | Adds hundreds of new recipes and items to Hunterborn's Scrimshaw feature. | Added. |
| Hunters Mark Animal Dens on Map | Hunters and fishermen can point you to an animal den for a mere fee of 10 gold. ESL flagged, header version 1.70. | Added. |
| Hunters Sell Fish And More Animal Parts | Hunters and fishermen buy and sell more animal parts. | Added. |
| I'm Fishing Here | Simple patch to make suspicious city guards not stalk you when you're fishing | Added for WL-634 - NPCs from Riverwood keep following me |
| Immersive Death Cycle | See dead animals decay over time, eventually turning into bones. Super lite and without any vanilla edits. | Added. |
| Immersive Interactions - Animated Actions | See your character perform context-aware animations when interacting with the world. Animated greeting of NPCs, pickpocketing, lockpicking, and more! | Added. |
| Immersive Interactions - Integration Patch | Integration patch for Immersive Interactions, such as looting animals. | Added. |
| Immersive Interactions for Cannibals - Better Ring of Namira | Better interaction with the Ring of Namira so you are not stuck with a single loot prompt. | Added for WL-2055 - Ring of Namira prompt appears too often |
| Immersive Rejections | How comes nobody ever rejects your marriage proposal? Well, no more! Now with immersive, hilarious voiced rejections. From "I'm not drunk enough" to "Sorry, we're better off as friends". | Added. |
| Improved Traps | Fixes several issues with traps and adds detection events to alert enemy NPCs when a trap is triggered. Includes an option to increase the damage done by traps. | Added. |
| Improved Traps - Nether's Follower Framework Bear Trap Fix | Fixes a conflicted script between kryptopyr's Improved Traps and Netherworks' Nether's Follower Framework mod. Requires both! Don't install it if you don't use both! | Added. |
| Informed Mail Delivery | This mod displays the names of delivered items. No required ESPs, no container or quest edits. Works for 1st and 3rd person POV. Compatible with SSE and AE. Versions for vanilla, Provincial Courier Service, and Better Courier. Patch available for Loot and Degradation's tempered item deliveries. Also a version for Your Own Thoughts. | Added. |
| Keep it Clean - OCW Patch | Adds a magical bathhouse to the College of WInterhold. | Added for WL-675 - There isn't anywhere (that I can see) to bathe in the College Of Winterhold. |
| Lock Bashing | Hit locks to bash them open. Powered by SKSE. | Added. |
| Lurker Breath Attack Restored (Requiem Version) | Lurker have a Breath Attack that is unused in vanilla due to some things not being properly set up. This mod reintegrates the ability and fixes some problems with it. | Lurker's now have their breathe shout restored. Sorry, not sorry |
| Markarth Murder Prevention | Moves the attacker's spawn point further away from the victim, giving you more time to prevent a murder. No cells or worldspace records touched, just a single value change to one small record. | Added. |
| Missives - Settings Loader | Created from scratch MCM for Missives by IronDusk33 to support MCM Helper. Saves settings as you change them, automatically loads settings on startup or game load, imports settings from an existing save, so you don't have to spend time in MCM again with each game. Localization support. No plugin. | Added. |
| Missives - Towns and Villages | Adds Missives job boards to towns and villages. | Added. |
| Missives for the Bad Guys | Adds thieves' and criminal jobs (Missives for the Bad Guys). | Added for WL-1456 - Missives for the Bad Guys |
| Missives for the Bad Guys - Town changes | Missives for the Bad Guys adapted to the towns used in Wildlander. | Added. |
| Missives for the Bad Guys - Wildlander Patch | Wildlander patch for Missives for the Bad Guys. | Added. |
| Missives For the Good Guys | Adds lawful jobs and quests (Missives for the Good Guys). | Added for WL-1818 - Missives for the Good Guys |
| Missives For the Good Guys - Side Quests | Side quests for Missives for the Good Guys. | Added. |
| Missives For the Good Guys - Wildlander Skypatch | Wildlander SkyPatcher patch for Missives for the Good Guys. | Added. |
| Missives Quests Raise Disposition - For Harder Thaneships | Missives quests raise disposition, making it easier to find enough people for Thaneship. | Added. |
| More plants and recipes SE | More plants and recipes ported to SE using FormList Manipulator. | Added. |
| More Wells for SunHelm - Vanilla | Adds more wells for SunHelm in vanilla locations. | Added. |
| No BS AI Projectile Dodge (Magic and Arrows) | Have you ever had that moment where you had the perfect assassination lined up, only for the target to sidestep while he wasn't looking at you? This mod makes it so enemies do not have superpower sensing/dodging. No BS Guaranteed! | Added - to prevent matrix NPC's when using a bow |
| Non-Exploitable Torches | A new and lightweight fix for the torches timer reset exploit, with customizable durations for different timescales via MCM. ELFX compatible. | Added to fix WL-1808 - Dropping your torch and picking it up again restores the timer for the torch |
| NPC have spell thesis - for Spell Research(SPID) | NPC mage sometimes have spell thesis(used in "Spell Research"). Most of them are novice theses. This mod is created for newbie mage charactor using the "Altered Spell Tomes" or "No Spell Tomes". | Added. |
| NPCs Learn to Barter | This mod makes bartering with NPCs take into account their Speech skill and perks to counteract player's bartering skill. No longer bartering is a one-way street :) | Added. |
| NPCs React To Frenzy | This mod makes NPCs react to Frenzy/Fury/Mayhem spells. Enemies will be surprised to see their friends turning against them and will say fitting lines. | Added. |
| NPCs React To Invisibility | You become invisible in front of people and no one bats an eye... Well, no more! With almost 300+ custom voiced reactions, NPCs will now react to both someone disappearing and someone materializing in front of them. Immersion! | Added. |
| NPCs React To Necromancy (And More) | Despite what the game and lore says, most often than not NPCs don't really react to necromancy in any way. You can walk into town with a corpse and no one bats an eye. With this mod, NPCs will now react in ways that reflect their bias against those that openly practice the dark arts. | Added. |
| NPCs Take Cover - Smarter Anti-Cheese AI | This mod makes NPCs smarter and capable of dealing with the most cheesy strategy Skyrim has ever seen: shooting NPCs from locations they cannot reach. They will now hide properly and relocate if necessary, while also shaming you for using dirty tactics (with 200+ voiced reactions!) | Added. |
| NPCs Wear Amulets of Mara PLUS | Why is the Dragonborn the only character actively looking for marriage in the entire Skyrim? With this mod, NPCs might now be wearing an amulet of Mara, allowing you to ask them out following the Nord tradition. | Added. |
| Only Dead Lovers Cause Inheritance Letters | This mod increases the required relationship rank, for inheritance letters to occur, from 1 (friend) to 4 (lover). | Added. |
| Outlaw Refuges - Base Object Swapper 1.2.0.0 new | Swaps a lot of the static clutter items inside of the outlaws refuge with stealable containers or lootables. | Added for WL-168. Swaps a lot of the static clutter items inside of the outlaws refuge with stealable containers or lootables. |
| Perfectly Valid Wards |  | Added. |
| Perfectly Valid Wards MCM |  | Added. |
| Pickpocket Reset | This mod resets NPC's inventory 40 hours Skyrim time or 7200 seconds real world time after you pickpocket them (if you change your timescale, the time ratio will be different). | Added. |
| Poisoner's Aid | Changes how poisons are equipped, with more options on use and on poisoned weapons. | Added. |
| Predator Vision Power Fix | Fixes the Thermal Vision power in Gopher's Predator Vision mod. | Added to fix WL-1864 - I cannot use the Thermal Vision ability after becoming a vampire. |
| Press E to Heal Followers | Heal downed companions by simply activating them (provided you have a healing potion with you) and they will react with voiced lines. Immersion! | Added. |
| Press E to Heal Followers - NPC Stuck in Bleedout Patch | Heal downed companions by simply activating them (provided you have a healing potion with you) and they will react with voiced lines. Immersion! | Added. |
| Quest Distribution - More Mine Ore Radiant Quests | Enables the vanilla radiant quest Mine Ore for all blacksmiths and miners, and also some citizens in need of ores. The ore that they asks for depends on the location and their specialization, making it very lore-friendly. | Added. |
| Quick Light SE - Settings Loader | MCM Settings Loader for Quick Light: saves settings automatically and reloads them. | Added. |
| Read the Room - Immersive and Animated Helmet Management | NPCs and the player take their helmets off and put them on depending on location, with animations. | Added. |
| Realistic Camp Storage | Adds a few campfire containers and patches the campfire script so all that weight doesnt disappear on pickup. | Added WL-1936 - Barrels and Chests act like minecraft enderchests. |
| Realistic Camp Storage - Enderchest Patch | Realistic camp storage patch that removes the shared "ender chest" storage of campfire containers. | Added. |
| Realistic Camp Storage - Requiem Patch | Adds a few campfire containers and patches the campfire script so all that weight doesnt disappear on pickup. | Added WL-1936 - Barrels and Chests act like minecraft enderchests. |
| Realistic Camp Storage - Simple Campfire Additions Patch | Realistic camp storage patch for Simple Campfire Additions. | Added. |
| Recipe Auto-Learn | SKSE plugin for Skyrim that makes recipes useful by allowing the player to automatically learn ingredient effects when reading recipes and corrects all recipes to show the correct ingredients. | Added. |
| Rent Room Dialogue Tweak | Makes room rental dialogue clearer for inns. | Added. |
| Repair Kit - Portable Tempering | Temper armor and weapons anywhere. | Fix for WL-895 - field repair kit for weapon? |
| Repair Kit - Portable Tempering Descriptions | Temper armor and weapons anywhere. | Fix for WL-895 - field repair kit for weapon? |
| Requiem - Common Clothes and Armors Patch | Requiem patch for common clothes and armours: leveled lists, stats and keywords. | Added. |
| Requiem - Enchanting tweak | Rebalances basic enchantments so player-made enchantments can match the peerless items in the game (for example +30% Fortify Marksman at 100 Enchanting), buffs lesser enchantments and nerfs Spell Breaking. Special artifacts are untouched. | Added so enchanting is useful without relying on Daedric artifacts. |
| Requiem - Gods and Worship Patch | Requiem patch for Gods and Worship. | Added. |
| Requiem - Improved Spell Learning | An overhaul of Requiem's current spell learning system. | Added. |
| Requiem - Jail Duration Fix | By default in Requiem, the prison sentences you serve are extremely long, resulting in an almost-infinite loading screen. This mod changes the 2 values that Requiem uses to determine the time spent in prison, resulting in a much shorter load. | Added to prevent ILS while serving a jail sentence |
| Requiem - Marksman is a offensive skill MIAOS | A simple mod to make Marksmanship (Archery skill) not so useless when compared to one and two handed, ever wondered why at level 50 two handed your character can Sprint power attack with a 40 pound warhammer on their hands but can't walk and shoot an arrow at the same time at 100 Marksman? well this mod is for you. | Added. |
| Requiem - Noxcrab's Tweaks - Resist and Regen | Requiem tweak for resistances and regeneration. | Added. |
| Requiem - Noxcrab's Tweaks - Stealth Redone | Requiem tweak that reworks stealth. | Added. |
| Requiem - Predator Vision Night Eye Perk Patch | Makes Predator Vision recognise Requiem's Night Vision perk. | Added for WL-1219 - Alchemy night vision does not work with the Predator Vision keybind |
| Requiem - Skooma Fixes Patch | Fixes for skooma in Requiem. | Added. |
| Requiem - small tweaks SE - Alduin Redone | Requiem small tweaks: Alduin redone. | Added. |
| Requiem - small tweaks SE - Better Forgotten Vale | Requiem small tweaks: a better Forgotten Vale. | Added. |
| Requiem - small tweaks SE - Knockdown Tweak | The mods are used to enhance your Requiem experience. Currently here have five mods : knockdown tweak, NPC statefix, VampireCollection, Alduin redone and Better forgotten vale. | Added the following tweaks * Requiem - Alduin Redone * Requiem - Better Forgotten Vale * Requiem - Knockdown tweak |
| Requiem - SPID Apprentice and Novice Perks for All Followers | TL:DR; A SPID .ini that adds novice and apprentice level Requiem combat perks to all followers. | Added. |
| Requiem Dragonborn - Enemy Rebalancing | Rebalances some enemies modified by the Requiem - Dragonborn patch. | '- Horkers (from base game) no longer have additional armor/damage (they still have armor penetration) - Removed additional physical damage reduction on Ebony Warrior/Miraak/Haknir (e.g. Miraak had 45% against two-handed weapons) - Reduced health of Miraak by 600, removed 50% spell absorption (he still has 30%) - Reduced some of the resistances of the Ebony Warrior (elemental resistances and bonus armor) - Reduced the amount of "Potion of Restore Health (Surpassing)" on bosses (removed in some cases) - DB Dragonpriests have less armor and replaced spell absorption with magic resistance (to be in line with base Requiem) - Reduced the regeneration of Seekers and Lurkers - Ash spawns have less physical damage resistances and are no longer susceptible to silver arrows |
| RP Chopping And Mining - MCM SSE | MCM for RP Chopping and Mining. | Added. |
| RP Chopping And Mining - Script Update | Lets you chop and mine with script updates (RP Chopping and Mining). | Added. |
| Sanctified Stolen Goods | You can ask fences around Skyrim to clear the "stolen" flag from stolen items. For a price. | Added. |
| Scared of Shootings - NPCs react to aiming bows | NPCs will react to aiming bows and crossbows by complaining, fleeing, attacking, and reporting you to the guards. | Added. |
| Security Overhaul SKSE - Soul-Cairn Objects Secured | Small tweak to add locks to the Soul Cairn chests, as vanilla does not have any. | Added. |
| Severin Manor Has A price | This mod makes Severin Manor available for purchase, after completing the Served Cold quest on Solstheim, instead of being given for free after the quest. | Added |
| Simple Campfire Additions | Adds a few additional craft-able items under the Create Item option in Campfire such as more furniture and workbench options. | fix for WL-1742 - Missing furnature stations/activators for camping |
| Simple Fishing Overhaul - Animations and Improved Quest Dialogue | Happy Birthday, Skyrim! Fish in third person! Fish in first person! Fish in... second person? Fish in Fish Person! OH, and new lines for the fishing quests and other fishing enhancements! | Added. |
| Simple Night Robes (Sleepwear) | Adds a collection of simple night robes, available in several different colors. Optional Sleep Tight NPC integration. | Added to fix WL-814 - Alessandra be naked. |
| Simple Portable Cooking | A simple mod that lets you cook at a campfire or another heat source by using the cooking pot directly from the inventory. | Added for WL-1888 - Campfire cookpot not working |
| Simplest Horses (and other mounts) | Simple horse mod that fixes the basics for horses and other mounts. | Added for WL-2016 - Immersive Horses is bloated and buggy, consider switching |
| Sink of Scrubbing - Interactive Wash Basins | Enhances immersion & roleplaying by making washbasins useable, giving you the choice of either grooming yourself or refreshing yourself & provides small buffs to Resist Disease & Speechcraft after cleaning for 4 hours. | Added. |
| Skyrim Unlimited Training | You can now train as much was you want without waiting to level up. | You can now train 1800 times without waiting to level up. Note: This *does not* fix the issue that If you are close to a skill up, you still need to earn the XP manually. |
| Sleep Tight SE Fixes | Fixed armor slots in Naked and Robed forms, NPCs now will unequip all armor parts. Added compatibility for Yundao Hair and KS Hairdos HDT. | WL-1712 - Fixes the magic respawning armor when pickpocketed. |
| Sleeping Expanded - Animations and NPC reactions | Ever noticed how NPCs don't react at all to being woken up in the middle of the night? Or how characters stop breathing while they sleep? Or... how it takes them YEARS to get in and out of bed? Well, no more! WAKE UP, JARL BALGRUUF!!!!!!! Sleeping Expanded is here!!!! | Sleeping NPC's get up faster to fight rather than taking their sweet time allowing the player to kill them |
| Some Slightly Modified Mods - Sink of Scrubbing | Small tweaks to other mods' scripts and plugins, including Sink of Scrubbing. | Added. |
| Spell Merchants Sell Spell Research supplies | adds spell research supplies - ink, paper, quills etc - to spell vendors inventory | Added for WL-2000 - Quills, quills, quills |
| Spell Research - Convenience Add-On | Adds a few quality of life improvements and features to the Spell Research mod by IronDusk33 – refining recipes for large amounts of solutions, easier way of dealing with mental exhaustion, a way to transform ruined books to paper, sitting animations, and more. | Added for WL-142 - Spell Research Convenience add-on |
| Spell Research - Experience Book | This is an extension of the Spell Research Mod by IronDusk33 and requires it to function. It displays an in-game book with the experience levels that you gain through Spell Research's methods. For each Archetype, a lore-friendly image is shown in the book once you gain any experience in that Archetype. | Added for WL-142 - Spell Research Convenience add-on |
| Spell Research - Experience Book EG Patch | This is an extension of the Spell Research Mod by IronDusk33 and requires it to function. It displays an in-game book with the experience levels that you gain through Spell Research's methods. For each Archetype, a lore-friendly image is shown in the book once you gain any experience in that Archetype. | Added. |
| Spell Research - Experience Book Enhanced Graphics | Retexture for Spell Research Experience Book mod | Added for WL-2005 - Enhanced Graphics for Spell Research Experience Book not working right |
| Spell Research - Spell Composing | Spell Composing is an extension of the Spell Research Mod and displays an in-game UI menu to allow you to research spells and automatically crafts all required theses for you | Added as part of WL-142 - Spell Research Convenience add-on |
| Spell Research - Spell Composing - Fix | Spell Composing is an extension of the Spell Research Mod and displays an in-game UI menu to allow you to research spells and automatically crafts all required theses for you | Added as part of WL-142 - Spell Research Convenience add-on |
| Spell Research - Ultimate Add-On Patch | Incorporates the following SR improvement/tweak mods into one package: - Experience Book (plus Enhanced Graphics) - Convenience Add-On - Spell Composing - Spell Grimoire Patch - Skyrim Souls RE for SR | Adds this mod, and the following list Experience Book (SpellResearch_Book v1.7.4 - ESP-FE) https://www.nexusmods.com/skyrimspecialedition/mods/28355 Enhanced Graphics for Spell Research Experience Book (to make the above less FUGLY) https://www.nexusmods.com/skyrimspecialedition/mods/39947 Convenience Add-On https://www.nexusmods.com/skyrimspecialedition/mods/28953 Spell Composing https://www.nexusmods.com/skyrimspecialedition/mods/65756 Spell Research Intuition - Thesis Studying and Recycling https://www.nexusmods.com/skyrimspecialedition/mods/105064?tab=description |
| Spell Research Intuition - Thesis Studying and Recycling | Let your intuition guide you in your research. | Added for WL-142 - Spell Research Convenience add-on |
| Spell Research JSON Patch | Import spells, tomes, and scrolls into Spell Research by adding JSON files to the "Data\Spell Research" directory | Added. |
| Spell Research Synthesizer | Synthesis patcher made to resolve incompatibilities between different Spell Research patches, plus minor other features. | Added. |
| Spell Research Synthesizer - More Json's - Wildlander | A bunch of mod patches for Spell Research using Spell Research Synthesizer written for the wildlander modpack. | Added. |
| Spell Research Synthesizer Various Spells Pack Import JSON | A bunch of mod patches for Spell Research using Spell Research Synthesizer. | Added. |
| Swap Consumable | Every time you use a potion, drink wine or eat something, the mod will add the empty bottle associated with the type of drink or the rest of the food. The mod is a SKSE plugin, it doesn't use scripts or esp. | Added. |
| Sweeping Organizes Stuff - Use Broom to Clean Mess | Use broom to clean up physics mess | Added. |
| Take a Nap - Sleep on Chairs | Have you ever wished you could just sleep on a chair? Yeah, me neither. But sometimes there are no beds around and your character needs a nap. Now with animations, back pain and more! | Added. |
| Take a Peek - New Stealth Mechanic | What's going on behind that door? Wondering if there's an angry troll on the other side? Now you get to know without actually going through the door. | Added. |
| Tavern Games - Alt Camera Patch | A quick little fix to tavern games for users of alternate camera mods | Added to fix some camera issues when using tavern games |
| Tavern Games - Mini Games in Skyrim | Mini games to play in taverns. | Added. |
| Thalmor Don't Report Crimes To Stormcloaks | Thalmor no longer report crimes in holds controlled by Stormcloaks. | Added. |
| Throwing Things Makes Noise - OIF | Every wondered why you can grab and throw a metal pot at a NPC while sneaking around and they just ignore it? This fixes that. | Added. |
| Thugs Not Assassins | Hired thugs shouldn't be killing you. That's the Dark Brotherhood's job. | Added. |
| Thugs Not Assassins Confrontation | What's the point in knowing who hired the thugs sent after you if you can do nothing with it? Now you can. | Added. |
| Thugs Not Assassins Extended | Hired thugs are no longer brainless brutes. The player has a chance to parlay with their leader and persuade, intimidate, or bribe them to avoid conflict and/or learn who employed them. | Added. |
| Torch Bash Ignites Traps | This mod allows torch bashing to ignite or trigger environmental traps. It will also trigger ignitable objects (like Goldenglow's beehives or Summerset's banner) or NPC (like Oil Spiders) | Added. |
| Trad Requiem Tweaks | This is a collection of small plugins I made to tweak my Requiem experience. I am publishing them so that others may have the opportunity to use them if they wish. There is a particular focus on improving the archery and sneak attack experience without completely removing sneak attack immunity. | Added Fellglow Sigil Stone, Additional Enchantments and Infusions, Ways to Overcome Sneak Attack Immunity and Enemy Trait Resistance Tweaks |
| Trad Tweaks Enchantments and Infusions - Wildlander Patch | Consistency and balance patch for the Enchantments and Infusions Tweak made by Trads2 | Added |
| Trade and Barter - Settings Loader | Created from scratch MCM for Trade and Barter by kryptopyr to support MCM Helper. Saves settings as you change them, automatically loads settings on startup or game load so you don't have to spend time in MCM again with each game. Localization support. No plugin. | Added for WL-1989 - Trade and Barter - settings keep resetting |
| Trading and NPC reactions for Hunterborn | The new dialogue and trading system of Simple Hunting Overhaul, but made compatible with Hunterborn. | Added. |
| Train and Study - Lost Library Patch | Simple patch to add the Skill books added by Book covers - Lost Library to Train and study's "study book" Skill | Added for WL-1560. Simple patch to add the Skill books added by Book covers - Lost Library to Train and study's "study book" Skill |
| Unpoisoned Blocking | Poison and disease effects are no longer applied when you block an attack. | Added. |
| Vampire Feeding Tweaks | Adds additional options for vampires to feed. | Added. |
| Wait I know You - Forcegreet Tweak | A small tweak that makes guards forcegreet you after they say "Wait... I know you!". | Added |
| Wash That Blood Off 2 | Wash that blood off and clean your armor and weapons in rain or water. SKSE64 plugin. | Added. |
| Wielding Sun Stuff Hurts Vampires | This mod causes wielding any anti-undead items or spells to damage you when you're a vampire. | Added. |
| YASTM - Yet Another Soul Trap Manager | Advanced soul trap manager that fixes most soul trap problems. | Added. |
| YASTM Requiem Patch | Requiem patch for YASTM soul trap changes. | Added. |

#### Quests (27)

| Mod Name | Description | Reason |
|----------|-----------|----------|
| A Good Death - Old Orc's Various Opponents | Makes fallen opponents of Old Orc variable (ESL-flagged) | Added. |
| Alduins Wall - Descriptions (AWD) | Adds descriptions to Alduin's Wall showing which event each part depicts. | Added. |
| Andrealletius' Scene Tweaks | Combines several scene tweaks that fix vanilla quest scenes. | Added. |
| Arniel's Quest Speed-up | If you had already found Keening, you skip the "find the courier" stage when talking to Enthir. ESP-FE | Added |
| burn Burn BURN | Hopefully the included images are self-explanatory. ESP-FE | Added. |
| Customizable Companions Questline Progression Requirements | Increases and allows to customize the number of radiant quests required for advancing in the Companions questline. | Added the "Earn Your Stripes" version (3 - 6 - 3) |
| Dark Brotherhood Abduction Redux | Prevents Astrid from being able to abduct you with impunity when beginning the Dark Brotherhood questline. Conditions configurable via MCM. Light Plugin. | Added |
| Dultus' Gate of Ravenrock | Replaces the gate of Ravenrock and makes it open- and closable fully automatically or via pull chain | Added. |
| Dustman's Cairn Farkas Scene Fix | Fixes an issue that caused the scene with Farkas in Dustman's Cairn during Proving Honor to not play properly. | Added. |
| EMPEROR - Giant Crab Overhaul | This overhauls the encounter with the Ghost Emperor Crab in the Fishing creation. Animations, shaders, and some audio adjustments. | Added. |
| Erandur Dialogue Edits | This mod changes the generic Dark Elf combat lines for Erandur to lines more fitting for him. | Added. |
| Favor Quests Separated | This seperates several favor quests. In Vanilla, only one of each of the favor quests can be active. This mod changes that. | Added. |
| Immersive Dying Nurelion - The White Phial Quest | Replaces "Nurelion is asleep and dying" with more immersive interaction. | Added. |
| Less Ghostly Emperor Crab | Makes opusGlass's cool overhauled Emperor Crab less ghostly: now with reflections and shadows | Added. |
| Mistwatch Ending - More Options | A tweak to Mistwatch ending, that preserves your ability to lie even if you killed Fjola | Added. |
| Quest Fixes | Various quest fixes, mostly minor. Bleak Falls Barrow, Battle for Whiterun, The Blessings of Nature, Cidhna Mine, Served Cold. | Added. |
| Recruit Aventus to the Dark Brotherhood | Allows you to recruit Aventus Aretino into the Dark Brotherhood, after you finished the questline. | Added. |
| Return to Pelagius' mind | Travel back to Pelagius' mind to retrieve items you forgot about. For example, Legacy of the Dragonborn's Jyggalag's Sword | Added. |
| Say No To Calcelmo | Allow you to fail Calcelmo's quest and optionally tell him to stop bothering you about Dwarven items in the future. | Added. |
| Skyrim Sewers - Radiant Quests Enabled | Enables some of the radiant quests to take place in locations added by Skyrim Sewers. | Enables some of the radiant quests to take place in locations added by Skyrim Sewers. |
| Solstheim without Miraak - DLC2PillarBuilderActorScript Replacer | Replaces the Miraak pillar builder script so it only runs when it should. | Added. |
| Solstheim without Miraak - Dragonborn DLC for Non-Dragonborn | Miraak's influence only starts affecting Solstheim after the Main Quest "Dragon Rising", and intensifies in stages as you progress the Main Quest. | Added. |
| Solstheim without Miraak - Sensible Sleepwalking Patch | Stops Miraak's shrine-building sleepwalkers before you are far enough into the questline. | Added. |
| Taarie's Dialogue Fix | Just a small fix for Taarie's dialogue: she stops criticizing your attire after having completed the "Fit for a Jarl" quest. ESP-FE | Added. |
| Thieves Guild Enhancements | Allows you to pay off your bounties at Tonilia. Prevents overwhelming bad luck when it comes to the radiant quests. | Added. |
| Ulfric...Tullius...Give Me a Break | Maybe I'm intolerant, maybe you can't get enough of them, but... this sets a one-week reset time for the never-ending scenes in the Palace of the Kings and Castle Dour, the ones which restart every single time you enter the room. ESP-FE | Added. |
| Vigilants Pursuing Vampire | Tweaks the "Vigilants Pursuing Vampire" WE quest to suit my taste. ESP-FE | Added. |

#### Location Expansions (27)

| Mod Name | Description | Reason |
|----------|-----------|----------|
| A Shrine of Azura at The Shrine of Azura | Adds a Shrine of Azura at the Shrine of Azura where you can get a Blessing of Azura. | Added |
| Baths for Hearthfire Homes Redone | A new and improved version of Baths for Hearthfire Homes for Skyrim Special Edition. | Added bath's to heartfire homes so you can now take a bath (duh) or fill your water bottles with Yummy Bathwater. |
| Catch of the Day - Better Locational Logic Ini | Adds a chance to find salmon hanging on the rings in inns and kitchens. | Added. |
| Catch of the Day - Fish Hang in Inns too - Base Object Swapper | A Base Object Swapper mod that adds a chance to find salmon on the hanging animals rings you find in inns. | Added |
| Cisterns of Skyrim - A Rain Barrel and Blood Barrel Replacer | A 4k model and texture replacer for rain/blood barrels. Now with optional BOS addons that make the barrels functional! | Added. |
| Diverse Catches - Base Object Swapper Fish Racks | A Base Object Swapper mod that adds twelve variants of the fishrack01.nif to the game to provide more variety to fishing catches. | Added |
| Diverse Catches - Base Object Swapper Fish Racks - ALT Salmon | A Base Object Swapper mod that adds twelve variants of the fishrack01.nif to the game to provide more variety to fishing catches. | Added |
| Falkreath Court Wizard | Adds a court wizard to Falkreath, which was one of the few only cities lacking one in the base game. | Added. |
| Gourmet - Cooking Pots and Baking Ovens | Adds cooking pots to every inn that doesn't already have one in the Vanilla game, and adds baking ovens to The Winking Skeever, The Silver-Blood Inn, The Bannered Mare, The Bee and Barb, and The Retching Netch. | Added for WL-569 - All cooking stations are missing from the game |
| Hearthfire Extended - Landscape Fixes For Grass Mods patch | Grass Trim for Lakeview manor (Hearthfire Extended). | Added. |
| Hearthfire Extended - Mead and Churn Base Object Swapper | Mead and churn Base Object Swapper patch for Hearthfire Extended. | Added. |
| Heimskr only preaches on weekends | Heimskr's vocal cords were getting tired and worn out so now.... Heimskr only preaches on Loredas and Sundas! (Saturday and Sunday) | Added. |
| JK's Skyhaven forge | Adds a forge, smelter, alchemy and enchanting stations to Sky Haven Temple. | Added. |
| Juniper's Dawnstar Sanctuary | Lets you rebuild the Dawnstar Sanctuary after the Dark Brotherhood questline. | Added for WL-1940 - Dark Brotherhood Dawnstar Sanctuary |
| Juniper's Dawnstar Sanctuary - HPH Patch | HPH patch for Juniper's Dawnstar Sanctuary. | Added. |
| More Wash Basins for Vanilla Homes and Taverns ESL | Adds a wash basin to every vanilla home and tavern that did not already have one. Made for those who use Interactive Wash Basins mods. | Added. |
| No Nasty Notes - A Wildlander Patch | A patch for Wildlander: Removes the ugliness in the basement of Fort Greenwall. | Added for WL-2011 - Unwanted scene at Fort Greenwall |
| Obscure College of Winterhold and Sunhelm - Water Source Patch | Adds a water source to the Hall of Acumen at the College of Winterhold, for use with Sunhelm. | Added a reusable water keg to the bar in the Hall of Acumen |
| Retrievable Rods - Lootable Fishing Rods | Using Base Object Swapper, turns static fishing rod props into lootable objects. Nice day for fishing, ain't it? | Added. |
| Showing off Stuff - Put random things on plaques - fish paintings doodads | Allow you to put fish, paintings, and some other things on weapon plaques. | Added. |
| Sky Haven Shortcut | "Secret" passage for quicker access to the Temple --- ESP-FE | Added. |
| Skyrim Sewers - Outlaws Refuges - Patch | Adds doors so you can enter Skyrim Sewers directly from Outlaws Refuges. | Added. |
| Staff Crafting in Skyrim - Court Wizards Have Staff Enchanters | Adds staff enchanting stations for the court wizards in every major city. | Added. |
| TNF Skyrim House Remodel | Combines all of goatk's TNF homes together with some fixes | Added fixes for WL-407 & its linked issues |
| TNF Skyrim House Remodel - Fishing Patch | Fishing patch for the merged TNF Skyrim House Remodel. | Added. |
| TNF Skyrim House Remodel - USSEP Patch | Combines all of goatk's TNF homes together with some fixes | Added fixes for WL-407 & its linked issues |
| Volkihar Balcony Shortcut | A shortcut to and from Volkihar balcony, for those who play without map fast travel. ESP-FE | Added. |

#### Item Additions (7)

| Mod Name | Description | Reason |
|----------|-----------|----------|
| Ancient Nord Stalhrim | Distributes new Ancient Stalhrim weapons to high-level draugr in place of the Vanilla ebony. | Distributes new Ancient Stalhrim weapons to high-level draugr in place of the Vanilla ebony. |
| Diverse Foods - Base Object Swapper | Adds more varieties of fruit, vegetables and bread to the world using Base Object Swapper. | Added. |
| Improved Closefaced Helmets Fixes 1.6 | Fixes for Improved Closefaced Helmets, including beards sticking out of helmets. | Added. |
| Nirn Necessities - Generic Distribution Add-on | SPID inis that distribute Nirn Necessities masks, capes, scarves and satchels across the world. | Added. |
| Nirn Necessities - My patches SE by Xtudo - Non-HDT Optimized Textures Backpack Satchel Scarf Cape Cloak Gaiter | Optimized, non-HDT textures for the Nirn Necessities backpack, satchel, scarf, cape, cloak and gaiter. | Added. |
| Nirn Necessities - Requiem Rebalance Patch | Rebalances Nirn Necessities items for Requiem: carry weight buff changed and smithing recipes locked. | Added. |
| Nirn Necessities - SMP Accessories | Physics-enabled low-fantasy accessories for everyday wear (SMP version). | Added. |

#### NPC Additions (9)

| Mod Name | Description | Reason |
|----------|-----------|----------|
| Bandit Lines Expansion | Tired of hearing the same bandit lines over and over again? This mod provides 500 new spliced lines to bandits, giving each bandit prototype their own personality and making each of your encounters with them more unique, personal and unexpected. | Added |
| Bandit Lines Expansion - Dark Elf Voices for Bandits | Almost 500 new bandit lines, with Dark Elf voices for bandits. | Added. |
| Bandit Lines Expansion - Werebeasts Don't Talk | Tired of hearing the same bandit lines over and over again? This mod provides 500 new spliced lines to bandits, giving each bandit prototype their own personality and making each of your encounters with them more unique, personal and unexpected. | Added |
| Civil War Lines Expansion | About 500 new Imperial and Stormcloak lines, not shared between voice types. | Added. |
| Forsworn and Thalmor Lines Expansion | Tired of hearing the same lines over and over again? This mod provides new spliced lines to Thalmor and Forsworn, giving them more personality and making each of your encounters with them more unique, personal and unexpected. | Added |
| Inconsequential NPCs Carriage Guard fix | Allows the Carriage guards to spawn no matter the carriage mod used. | Added to fix WL-1613. Allows the Carriage guards to spawn no matter the carriage mod used. |
| Lucien - Immersive Fully Voiced Male Follower | Lucien is a fully voiced Imperial follower with over 5000 lines of immersive, lore-friendly dialogue. Though he arrives in Skyrim as a cowardly scholar, he'll gradually gain strength and confidence by your side until he grows into a hero in his own right. | Won the patreon poll. Therefore added. In addition added Lucien - Room Markers for Dumzbthar(https://www.nexusmods.com/skyrimspecialedition/mods/49918) and Requiem - Lucien - Immersive Fully Voiced Male Follower patch(https://www.nexusmods.com/skyrimspecialedition/mods/64050). |
| Pandorable's Lucien replacer | Appearance replacer for Lucien. | Added. |
| Requiem - Lucien - Immersive Fully Voiced Male Follower patch | Rework of the Lucien patch with a full set of Requiem perks for heavy armour. | Added. |

#### Core Audiovisual Enhancements (100)

| Mod Name | Description | Reason |
|----------|-----------|----------|
| Acoustic Space Improvement Fixes (Corrected Reverb - Ambience - Interiors - SkyPatcher) | Fixes interior reverb and ambience. | Added. |
| ALT - The Snow Elves Throne | Logically replaces Arch-Curate Vyrthur's throne with a Snow Elves-type throne. | Added |
| Assorted mesh fixes | Fixes mesh flags for shadows and depth buffers. | Added. |
| Assorted Vampire Fixes And Tweaks | Fixes and tweaks certain aspects about NPC vampires to make your experience more immersive. Vampire Scouts Only Attack At Night Description: In vanilla, most vampire encounters are scripted to happen during either the night or an eclipse. Except this, and "Vampire seeking shelter from the sun". This optional plugin changes that encounter to only happen at night time. Requirements: None. Silverware Remover Requirements: Base Object Swapper, AnimObject Swapper. Description Removes silver objects(jugs, plates, candlesticks) from all vampire lairs, and replaces them with copper or gold variants (you choose the color during installation). Additionally, it removes the platter that vampire thralls carry and replaces it with a copper/gold variants. Originally,this was the "No more silver in castlevolkihar" mod. Improvementsovertheoriginal: - Now applies to all vampire lairs, not just castle volkihar. - Better coloring and shading for both gold and copper variants. Vampires Sleep In Coffins Requirements: None. Description Converts some beds to coffins in vampire lairs. Originally, this was the "Consistency Fix - Coffins For Vampires". Improvements over the original: - Replacements are no longer their own records. Instead, the original ref is replaced, as it should have been from the start. - Slight position tweaks. Vampire Viscera Expanded Requirements: Container Distribution Framework Description: Uses Container Distribution Framework to add human flesh and hearts into containers in vampire lairs. Vampires are messy eaters, and opening a drawer should be a scary experience. | Added all Except Silverware Remover as we have a different mod which handles this. |
| Audio Overhaul - Immersive Sounds Integration (AOS - ISC Compatibility Patch) | Compatibility patch between Audio Overhaul and Immersive Sounds. | Added. |
| Banshee - Wisp Mother Sounds Rework | HQ Wisp Mother Sound SFX Rework | Added |
| Battle Ready Candlelight Fixes | Candlelight positioned for tactical combat, Removes the particle cloud, Fixes 1st/3rd person brightness differences. | Added to fix WL-915 - CandleLight spell is brighter/darker in 1st/3rd person, at night |
| Better Atronach Forge Offering Box - No More Dwemer Dresser - High Polygon Summoning Circle | Replaces Dwemer dresser with unique chest | Added |
| Better Dynamic Snow SE | Makes snow settle on objects realistically instead of painting it on. | Added. |
| Cozy Cots - A Cot Replacer | Replaces the cot beds. | Added. |
| Cozy Cots - Use Those Blankets patch | Use Those Blankets patch for Cozy Cots. | Added. |
| Cuyi's Campfire Backpacks | texture and mesh replacer for campfire backpacks | Added. |
| Dead bears of the north | Adds rotten undead bears to Immersive Death Cycle and Worn Undead. | Added. |
| Deep Slumber - BOS Distributed | Replaces Dwemer beds, distributed with Base Object Swapper. | Added. |
| Deep Slumber - BOS Distributed UTB patch | Deep Slumber compatibility patch for Use Those Blankets. | Added. |
| Delete Hawk Nests | Deletes the floating hawk nests caused by forest mods by replacing the mesh. No world edits. | Added |
| Dragon Mound Dirt FIX | It fixes the Dragon mounds so you can't see the void beyond the dirt base (or other objects you are not supposed to see). No .esp :) | Added |
| Dragon Voiced Word Walls | Approved. Nice Immersion touch | Added |
| Dream's Unique Dogs SE | Unique dog models and textures. | Added. |
| Dusty Vampire Dust | An animated mesh and texture replacer for standard ingredient Vampire Dust. | Added. |
| Dynamic Bloodpool Framework | Framework for animated blood pools without scripts or decals. | Added. |
| Edmond's Cinematic Dragon Soul Absorption Remastered ESL | Remastered and now flagged ESL, absorb dragon souls with a valiant shout and epic build music followed by a cinematic explosion of power. Everything is customizable - vocals can be male, female, or just instrumental. This mod is universally compatible, can be easily installed on new or existing saves. | Added. |
| Embers XD - PBR | PBR conversion of Embers XD. | Added. |
| Enhanced Invisibility | SKSE plugin that improves and fixes bugs with Invisibility effects | Added to fix various bugs with invisibility |
| Fishermen Fish | New fishing animations for some fishermen NPCs. | Added. |
| Fixed Nordic Metal Grate | Fixes the Nordic metal grate mesh, which used Markarth door textures. | Added. |
| Fully Harvest Hanging Carcasses and Coin Purses | When you harvest hanging dead animal carcasses they disappear. Harvested coin purses don't have collision. Fixes collision of hanging salmons. | Added. |
| FYX - 3D Dock Ramp - Parallax | Simply replaces the 2D fake plank of the dock ramp in 3D. Parallax version. No ESP | Added |
| FYX - Alpha Blood Blending Bug | Fixes the blood decal issue on alpha blended meshes with a dynamic, standalone SKSE plugin. No ESP or manual patches required. This "NG" version is fully automatic, mod-compatible, and applies the fix at game launch for a seamless experience. | Added. |
| FYX - Alpha Blood Blending Bug - NG | Fixes the blood decal issue on alpha blended meshes with a dynamic, standalone SKSE plugin. No ESP or manual patches required. This "NG" version is fully automatic, mod-compatible, and applies the fix at game launch for a seamless experience. | Added. |
| FYX - Jarl Longhouse - Consistent interior (Lights Version) | Change the central part of the interior of the Jarl Longhouse to be consistent with the exterior. NO ESP | Added. |
| FYX - RavenRock Docks and Fences Round Posts | Smooth the posts of the docks and fences, fix and replace UV's. No ESP | Added. |
| Glow Be Gone SKSE - GhostFX Workaround | Stops glow effects from also applying to ghost effects. | Added. |
| Glow Be Gone SKSE Updated | Updated SKSE plugin for Glow Be Gone mod that removes ugly glowing effects from your character and weapons. | Added. |
| Gods and Worship - Landscape Fixes for Grass Mods | Landscape fixes for grass mods, for Gods and Worship. | Added. |
| Happy Little Trees - Floating Beehive Fixes | Base Object Swapper file to fix floating beehives in Happy Little Trees and Happy Little Shrubs. Happy little beehives. Happy little bees. | Added. |
| High Poly Canticle Tree | A higher polygon Canticle Tree from Dawnguard |  |
| High Poly Soul Husks | Higher polygon Soul Husks | Added. |
| High-Res Dartwing (Dragonfly) Texture | 256x256 and 512x512 dartwing retexture. | Added. |
| Improved Weapon Impact EFFECTS Correct Metal SE | A cleaned with SSEEdit version of an Oldrim mod with the same name by Lordaloa. Just A small mod to change that annoying dust to metal sparkles for all weapons hit, on other it annoyed me that everytime i missed my hit or if i hitted some glass the only impact was dust comming of so i thought to replace the dust with metal sparkles. | Added. |
| JS Dragon Claws AE (Anniversary Edition) | Adds NEW models and textures for vanilla & third party Dragon Claws. Comes in 1k, 2k and 4k Resolutions. For Skyrim Special Edition. | Added. |
| JS Unique Utopia SE - Daggers | New meshes and textures for unique daggers. | Added. |
| Less Visually Obtrusive Cloak Spell Effects | Modified vanilla meshes to be graphically less obtrusive | Added. |
| Lower Sounding Thieves Guild Door | Lowers the sound of the Thieve\'s Guild tomb door. | Added. |
| Majestic Dragons (Beauty) | Larger, better-proportioned dragons with improved textures. | Added. |
| Male Argonian Shouts - Revoiced | Gives male Argonians their own gruff voice for shouts. | Added. |
| Markarth - City of Stone | Overhauls Markarth with more grand architecture. | Added. |
| Mehrunes Dagon Unique Shrine - Shrine Objects Swapped - Base Object Swapper | Swaps objects in Shrine of Mehrunes Dagon with unique ones. | Added. |
| Mine Drawbridge Improved | Higher-poly mesh replacer for the ruins mine drawbridge. | Added. |
| MisterB's Lootable Things | Turns furniture, urns, barrels, sacks and crates into lootable containers. | Added for WL-1896 - The barrels, sacks and crates are so incredibly boring |
| MisterB's Lootable Things Patches | Patches for MisterB's Lootable Things. | Added. |
| Moons and Stars - Sky Overhaul SKSE | DLL plugin to fix moons and stars movement and phases. | Added. |
| MrB Lootable Things X Dynamic Things Alternative | Compatibility patch between MisterB's Lootable Things and Dynamic Things Alternative. | Added. |
| Much More Quiet Draugr Shouts | Shout files from "Quieter Dragon Shouts" by 09jlardinois, with further reduced sound level (-6dB). The original mod is not required but it's recommended, it edits more draugr sounds not included here. No plugin, just audio files. | Added a gag to the grunts and groans from the undead. |
| Night Mother | Replaces Night Mother corpse. | Added. |
| No grass in caves | Simple mod to remove grass in a few caves. | Added. |
| No More Blinding Fog - SSE Port | Makes camera-attached fog particles more subtle to prevent conditions where the fog whites out the screen. SSE port of my 2015 Oldrim mod | Added. |
| No Whiterun Braziers at Castle Volkihar | Replaces the Whiterun braziers at Castle Volkihar, the appearance of the new braziers depends on your mod list. Use Base Object Swapper. | Replaces the Whiterun braziers at Castle Volkihar using Base Object Swapper. |
| Optimized Meshes - SMIM Chains | Lower poly meshes for the SMIM chains - NO ESP. | Added. |
| Player Eyes Blink Fix | Enables blinking eyes for the player excluding helmets, skse plugin. | Added. |
| Practical Female Armors SE | Formerly known as "Less Sexy Armor Redux." A spiritual successor to 747823's "Less sexual female armor" mod. Changes the female vanilla armors' meshes to be more realistic and immersive. | Added. |
| Practical Female Hide Armors | Changes the female Hide, Studded, and Scaled Armor to use a similar style to the male versions. | Added. |
| Quiet and Silent Dead Thrall Groans and Moans | Quiet(er) and Silent Zombie, Reanimated, and Dead Thrall Groans for Conjurers | Makes Thralls much more quieter. |
| Quieter Dead Thralls | Stops NPCs including Dawnguard vampires and reavers from Dragonborn from saying their default lines when dead thralled | Makes Thralls much more quieter. |
| Reclusive Respite - A High Hrothgar Bed Chair and Bench Replacer | Replaces beds, chairs and benches in High Hrothgar. | Added. |
| Reclusive Respite - Use Those Blankets Patch | Use Those Blankets patch for Reclusive Respite. | Added. |
| Refracting Ice Form Debris | Adds a transparent and refracting effect to the Ice Form debris, which is used by the Ice Form Shout. | Added. |
| Reverb Interior Sounds Expansion (SRD - Rain Thunder Ambience - Fixes) | Expands interior reverb and rain and thunder ambience. | Added. |
| Rustic Repose - A Common Bed Replacer | Replaces common beds with rustic ones. | Added for WL-2043 - Skyrim furniture 3D is incomplete |
| Rustic Repose - Use Those Blankets Patch | Use Those Blankets patch for Rustic Repose. | Added. |
| Sconces of Solitude - Unique Solitude Braziers - Base Object Swapper | Replaces Nordics ruins braziers and coal piles missing braziers with unique Solitude braziers. | Added. |
| Shalidor's Maze Puzzle Sound Fix (Labyrinthian) | Adds a sound effect to the otherwise silent stone shutter puzzles in Shalidor's Maze within Labyrinthian. | Added |
| Sharpen Other Swords II - AnimObject Swapper | Distributes different swords and daggers to sharpening wheel and tanning rack animations | Added so that the sharpening wheel weapon matches the weapon being currently worked on. |
| Skyland Offset Shingles Fixed - Aligned Whiterun Roofs | Fix Skyland's misaligned Whiterun roofs | Added. |
| Slow Time Particles FX Restored (Script Fix) - Cut Content Restoration | Restores floating particles for all slow time effects. They were erroneously conditioned out not to apply. It may seem small but the effect is very noticable. | Added. |
| Smoother Skies | New sky mesh that blends the sky bands smoothly. | Added. |
| Sound Record Distributor | SKSE framework that distributes sounds at runtime, simplifying audio mods and patches. | Added. |
| Sovngarde Meshes - FIXES | A huge collection of fixes for all Sovngarde related meshes. | Added. |
| Splashes of Storms | SKSE plugin that adds splashes and ripples when raining | Added. |
| Stairs of Safety - Farmhouses | This mod simply replaces the “ladder” steps with actual steps and a railing for safety. Mesh replacer, no plugin. | Added. |
| Stairs of Skyrim - Windhelm Bridge Stairs | Replaces snow ramp with stairs. Fixes abrupt snow to stone seam. Mesh-only replacer. No ESP | Added. |
| Static Swaps Variety - Festival Flags | Adds new variants of the Festival Flags static items, using the general colour palette of the hold which they represent , and distributes them throughout the world using Base Object Swapper. | Added. |
| Staves Mesh Fix for ENB | Fixes staves being lit like windows by ENB. | Added. |
| Stones of Solitude - Better Blended Rock Piles | Replace Solitude rock piles with better blended versions using Base Object Swapper | Added. |
| Stretched Snow Fix | Fixes stretched snow in Skyrim by implementing a simple UV fix. | Added. |
| Stuff of Shadows - 3D Nightingale Stone - Nightingale and Twilight Sepulcher Improvements and Bug Fixes | Improves objects and fixes bugs for Nightingale Hall and Twilight Sepulcher. | Improves objects and fixes bugs for Nightingale Hall and Twilight Sepulcher. |
| Subliminal Traps SSE | Makes traps blend in more. | Fix for WL-360 - Traps are visible? |
| The Notice Board Redefined - New Meshes and Textures (SSE Port) | Port of The Notice Board Redefined with new meshes and textures. | Added. |
| Thrones of Skyrim | Replaces the generic thrones of the various holds. | Added. |
| Unique Dragon Aspect | Adds unique visuals to the Player's and Miraak's dragon aspect. | Added. |
| Unique Quill of Gemination | Adds a unique model and textures for the Quill of Gemination, found in Lake Honrich during the quest "Vald's Debt." ESP-FE plugin, 2K or 4K textures. | Added. |
| Unique Red Wave | Uses Base Object Swapper to change the Red Wave to have its own design, rather than just being a copy of the Dainty Sload. | Added. |
| Unisex Practical Female Fur Armor with Pants - CBBE | Female fur armour uses the male pants and skirt textures and the fur shawl. | Added. |
| Universal (SKSE) Rim Lighting Fix | SKSE DLL that will fix rim lighting (glow) issues with equipped armor, clothing, and creatures. | Added. |
| Use Those Blankets | Skyrim is cold. Why doesn't anyone use a blanket while sleeping? Or you know, get inside their bedroll?! This mod aims to fix this, with support for both NPCs and the player. | Added. |
| Use Those Blankets Campfire Patch | Skyrim is cold. Why doesn't anyone use a blanket while sleeping? Or you know, get inside their bedroll?! This mod aims to fix this, with support for both NPCs and the player. | Added. |
| Wall mounted dead animals fixes | Fixed meshes for most vanilla wall mounted dead animals. | Fixed meshes for most vanilla wall mounted dead animals. |
| Whiterun Objects SMIMed - Dragonsreach Stairs - and some other stairs too | Improves and fixes meshes, including stairs, in Whiterun's Wind and Cloud Districts. | Added. |
| Windhelm Entrance Offset Fix - Base Object Swapper | Centers the Windhelm Entrance using Base Object Swapper. No ESP | Added. |
| Zombie Thrall Groans Removed | Removes the annoying repeating "Uuuh." zombie/thrall dialogue topic. | Removes the annoying repeating "Uuuh." zombie/thrall dialogue topic. |

#### Core NPC Enhancements (6)

| Mod Name | Description | Reason |
|----------|-----------|----------|
| Community Overlays 1 Bugfix Patch | A set of 30+ overlays made from the ideas of members of the community! This mod took over a month to make and is the highest quality work I have put out so far. Contains many different kinds of overlays from warpaints, bodypaints, tattoos, dragon scales, blood stains, and much more! In total there are around 110 Individual Overlays! | Added |
| Community Overlays 1 UNP | Body overlays (tattoos, scars, warpaints) for UNP bodies. | Added. |
| Lamenthia's Marks of Beauty | 50+ face overlays for freckles, moles, age spots, birthmarks and more. They are for female characters, but some of them look good on men as well. | Added. |
| Less Harsh Elves _ No Bags or Indentations | Softer elves without bags or indentations. | Added. |
| Normal Vampire Face For High Poly Head | Turning into a vampire will no longer change the head mesh that is used. This prevents becoming a vampire from messing up your character's appearance. Made for High Poly Head. | Added for WL-2032 - Vampire face neck seam issue |
| Vampire Headpart fix for High Poly Head and Expressive Facegen Morph | I was tired of not finding a fix that works, so I went ahead and made my own. Just as the title suggests. Requires High Poly Head and Expressive Facegen Morphs. | Added. |

#### Full Version - Objects (1)

| Mod Name | Description | Reason |
|----------|-----------|----------|
| Nirn Necessities PBR | PBR patch for Nirn Necessities. | Added. |

#### Full Version - Locations (46)

| Mod Name | Description | Reason |
|----------|-----------|----------|
| Ancient Ebony Nordic Temple PBR | PBR Nordic temple retexture that feels ancient, mossy and filled with ebony. | Added. |
| DrJacopo's - 3D Landscapes and Grass Library | Grass and landscape library built from photographed plants. | Added. |
| Emissive Alchemy Table | Adds coloured lighting to the alchemy table. | Added. |
| Emissive Atronachs | Adds subtle glowing dynamic lighting to atronachs. | Added. |
| Emissive Enchantment Table | Adds coloured lighting to the green orb, runes and candles on the Arcane Enchanters. | Added. |
| Emissive Smelter | Adds dynamic lighting to smelters, glowing from the hot rubble and fire. | Added. |
| Enhanced Rocks and Mountains - Fix and Addon | Fixes and additions for Enhanced Rocks and Mountains. | Added. |
| Enhanced Rocks and Mountains Meshes | Meshes for Enhanced Rocks and Mountains. | Added. |
| Enhanced Rocks and Mountains PBR Textures | PBR textures for Enhanced Rocks and Mountains. | Added. |
| Exist's Caves - PBR Retexture | PBR retexture of the caves, including ice caves and icebergs. | Added. |
| Fabled Forests | Fills the world with 45,000 tree alterations and placements. | Added. |
| Faultier's PBR Armors and Clothes | PBR textures for all vanilla armour, weapons and clothes. | Added. |
| Faultier's PBR Clutter low res | Low-resolution PBR clutter textures. | Added. |
| Faultier's PBR College of Winterhold 2k | PBR retexture of the College of Winterhold. | Added. |
| Faultier's PBR DLC01 architecture 2k | PBR retexture of the Dawnguard DLC architecture. | Added. |
| Faultier's PBR DLC02 architecture 2k | PBR retexture of the Dragonborn DLC architecture. | Added. |
| Faultier's PBR Dwemer Ruins and Markarth 2k | PBR retexture of the Dwemer ruins and Markarth. | Added. |
| Faultier's PBR Landscape JSON fix | JSON fix for Faultier's PBR landscapes. | Added. |
| Faultier's PBR Landscapes 2k | PBR landscape textures. | Added. |
| Faultier's PBR Orc Architecture 2k | PBR retexture of Orc architecture. | Added. |
| Faultier's PBR ShacksStockadesMines 2k | PBR retexture of shacks, stockades and mines. | Added. |
| Faultier's PBR Ships 2k | PBR retexture of ships. | Added. |
| Faultier's PBR Skyhaven 2k | PBR retexture of Sky Haven Temple. | Added. |
| Faultier's PBR Solitude 2k | PBR retexture of Solitude. | Added. |
| Faultier's PBR Soul Cairn 2k | PBR retexture of the Soul Cairn. | Added. |
| Faultier's PBR Sovngarde 2k | PBR retexture of Sovngarde. | Added. |
| Faultier's PBR Windhelm 2k | PBR retexture of Windhelm. | Added. |
| Freak's Floral Fields - A Cathedral Grass Overhaul | Cathedral Grass overhaul for the Skyrim grasslands. | Added. |
| Freak's Floral Solstheim - A Cathedral Grass Overhaul | Cathedral Grass overhaul for Solstheim. | Added. |
| Freak's Floral Veil - A Cathedral Grass Overhaul | Cathedral Grass overhaul for The Rift and the Reach (Floral Veil). | Added. |
| Happy PBR Trees | PBR textures for the trees from Happy Little Trees. | Added. |
| Happy PBR Trees - Saturated Aspens | Saturated aspen variant of Happy PBR Trees. | Added. |
| Icy Mesh Remaster - IcyFixes | Fixes for Icy Mesh Remaster. | Added. |
| Icy Mesh Remaster - Meshes | Remodelled ice meshes with natural lighting, Complex Parallax and improved environment maps. | Added. |
| PBR Hub - Detailed Rugs | PBR conversion of Detailed Rugs. | Added. |
| Rock Grass for ENB Complex Grass | Rock grass for ENB Complex Grass. | Added. |
| SentientArgyle's Common and Upper Furniture - 2K | Furniture retexture covering common and upper-class furniture. | Added. |
| SentientArgyle's Common Furniture - 2K | Darker, smoother 2K furniture retexture. | Added. |
| Tiny Light Placer Hub (CS Lights) | Lists objects for Community Shaders that previously relied on ENB particle lights. | Added. |
| Tomato's Imperial Forts Remake - PBR | PBR remake of the Imperial forts and dungeons. | Added. |
| Tomato's PBR Farmhouses 2.0 - Brown 4k | PBR farmhouse textures for Community Shaders. | Added. |
| Tomato's PBR Vanilla Ivy | PBR remaster of the vanilla ivy. | Added. |
| Tomato's Riften and Ratway - PBR | PBR overhaul of Riften and the Ratway. | Added. |
| Tomato's Whiterun Remake - PBR | PBR remake of Whiterun. | Added. |
| Vanilla PBR AIO | Complete PBR conversion of vanilla Skyrim that stays true to the vanilla style. | Added. |
| YXZ Snow Reforged 1K 2K 4K - Complex Parallax Material - PBR | Retexture of all snow terrain in Skyrim, 1K to 4K, with Complex Parallax and PBR. | Added. |

#### Community Shaders (24)

| Mod Name | Description | Reason |
|----------|-----------|----------|
| Ambient Templates for Lighting Mods | Neutralizes interior ambient light colours and reduces fog, with 8 brightness options for lighting mods. | Added. |
| Based Lighting Configs | Overhauls lighting: deletes all lights and rebuilds them with modern frameworks, with realistic levels and a cohesive colour palette. | Added. |
| Community Shaders | Free, open-source modular rendering framework that replaces ENB. | Added for WL-948 - Lighting on the ground flickering in the Gray Quarter |
| Community Shaders - Grass Optimizations | Community Shaders feature that replaces vanilla grass rendering with an optimized system. | Added. |
| Community Shaders - HDR | Community Shaders add-on for native HDR output on HDR monitors. | Added. |
| Community Shaders - Screen Space Global Illumination | Community Shaders add-on that simulates ambient occlusion and indirect lighting from screen-space information. | Added. |
| Community Shaders - Skylighting | Community Shaders add-on that simulates large-scale ambient occlusion. | Added. |
| Community Shaders - Terrain Blending | Community Shaders add-on that blends terrain into objects. | Added. |
| Community Shaders - Terrain Variation | Community Shaders add-on that removes repeating tiling patterns from terrain. | Added. |
| Community Shaders - Upscaling | Full upscaling suite for Community Shaders with native game integration. | Added. |
| Community Shaders - Wetness Effects | Community Shaders add-on with realistic wetness and weather effects. | Added. |
| Community Shaders Wetness Effects Fix | One-line fix so skin-shader meshes receive the glossy wetness effect from CS Wetness Effects. | Added. |
| CS Light | Light Placer configurations made for Community Shaders. | Added. |
| Dynamic Candles - NG | Rebuilt dynamic candle and lantern lighting. | Added. |
| Effects 11 | Optional plugin that adds support for almost all ENB presets, with built-in replacements for ENB Helper functions. | Added. |
| Faster NGIO Grass Cache | Generates NGIO grass caches in seconds instead of hours. | Added. |
| Light Placer | SKSE plugin that places lights on objects at runtime. | Added. |
| Luma Utility | SKSE utility that lets mods overwrite lighting templates and cell lighting; does nothing on its own. | Added. |
| Mesh Glow Removal Project | Removes the orb-like glow from meshes by stripping billboard nodes, made for the lighting overhaul. | Added. |
| Real Weathers Remastered | Weather overhaul powered by Community Shaders. | Added. |
| Terrain Helper | Lets landscape use extra texture slots, such as terrain parallax. | Added. |
| True Light | Modern lighting overhaul using Light Placer, attaching real lights to candles and other light sources. | Added. |
| Truly Night Eye | Standalone, customizable night eye that is bright enough to be useful. | Added. |
| Window Shadows Ultimate | Adds window light shadows and beams to interiors. | Added. |

#### Locations (103)

| Mod Name | Description | Reason |
|----------|-----------|----------|
| Anga's Mill - Cities of the North Addon | Cities of the North addon for Anga's Mill. | Added. |
| Better Tel Mithryn | Improves the Telvanni settlement of Tel Mithryn with an emphasis on utility. | Added. |
| Better Tel Mithryn - Prison | Patch for Better Tel Mithryn: prison. | Added. |
| Better Tel Mithryn - Spongeman131 Update | Update for Better Tel Mithryn. | Added. |
| CFTO - Minor Cities Dawnstar Patch | Carriage and Ferry Travel Overhaul patch for Minor Cities Dawnstar. | Added. |
| Cities of the North - Dawnstar | Overhauls Dawnstar with its own architecture tileset. | Added. |
| Cities of the North - Morthal | Overhauls Morthal with its own architecture. | Added. |
| Cities of the North - Morthal Patch Collection | Patch collection for Cities of the North - Morthal. | Added. |
| COTN Morthal - Fortified Morthal Patch | Patch: Cities of the North Morthal and Fortified Morthal. | Added. |
| Dark's Whiterun Market | A new market for Whiterun. | Added. |
| Darkwater Crossing - A Great Towns and Villages of Eastmarch Addon | Overhauls the houses of Darkwater Crossing in the Great Towns and Villages of Eastmarch style. | Added. |
| Dragon Bridge Southside (Haafingar) | Adds the Southside district to Dragon Bridge. | Added. |
| Dragon Bridge Southside - New Architecture Tweaks and Addons | Gives Dragon Bridge Southside matching architecture and some quality-of-life tweaks. | Added. |
| Dragonsreach's Great Porch in Skyrim - Standalone (ESL) | Standalone ESL that removes the SREX dependency from Dragonsreach's Great Porch and moves it into the Skyrim worldspace. | Added. |
| Gods And Worship - Orc Strongholds Patch | Patch: Gods and Worship and Orc Strongholds. | Added. |
| Great Cities Resources - Parallax and Optimized | Parallax and optimized textures for the Great Cities resources. | Added. |
| H.O.A. - Hyperspecific Occlusion Addon | Adds or fixes occlusion in cities, towns and settlements that other mods overhauled, improving performance. | Added. |
| Hamlets Of Winterhold | Adds three hamlets to Winterhold, including Trestead and Hafvstead, with room to play a commoner. | Added. |
| Heartwood Mill Farm | Adds two farmhouses, three farmers and a guard around Heartwood Mill. | Added. |
| Ivy - Riverwood Well Addon | Adds a lore-friendly well to Riverwood. | Added. |
| Ivy - Riverwood Windmill Apothecary | Adds a lore-friendly windmill apothecary shop to Riverwood. | Added. |
| JK's Fort Dawnguard | Lore-friendly overhaul of Fort Dawnguard. | Added. |
| JK's Thieves Guild HQ | Lore-friendly overhaul of the Thieves Guild headquarters. | Added. |
| Meshes Optimization Project | Optimizes meshes to cut draw calls with little loss in visual quality. | Added. |
| Meshes Optimization Project - COTN Dawnstar | Mesh optimization for Cities of the North Dawnstar. | Added. |
| Minor Cities COTN Dawnstar | Unofficial fixes for Minor Cities Dawnstar, including COTN compatibility. | Added. |
| Minor Cities Dawnstar | Overhauls Dawnstar with ruined Imperial walls, palisade walls, expanded docks and NPCs. | Added. |
| Minor Cities Dawnstar ESP Replacer | ESP replacer for Minor Cities Dawnstar fixing a DynDOLOD error and deleted navmeshes. | Added. |
| Morthal Quartermaster | Adds a quartermaster to Morthal with an inn, general store and blacksmith. | Added. |
| Morthal Quartermaster - BAWG | Adds a quartermaster to Morthal (Bawdy Ale and Wine Guild version). | Added. |
| Morthal Where's Wares | Adds a general store and blacksmith to Morthal. | Added. |
| Morthal Where's Wares - Holidays Patch | Holidays patch for Morthal Where's Wares. | Added. |
| Nightgate Inn Revived | Overhauls Nightgate Inn, the small inn between Dawnstar and Windhelm. | Added. |
| Nightgate Inn Revived - Patches and Addons | Patches and addons for Nightgate Inn Revived. | Added. |
| Nightgate Inn Revived Crafting Station | Adds a crafting area with a smelter, forge and grindstone to Nightgate Inn. | Added. |
| Orc Strongholds - AIO - Patches Collection | Patch collection for Orc Strongholds - AIO, with more than 17 patches. | Added. |
| Orc Strongholds - All In One | Merges all four Orc Stronghold mods into one file. | Added. |
| RedBag's Falkreath | Overhauls Falkreath with an arena, a stave church, new houses, guard towers, walls and 10 new NPCs. | Added. |
| Redbag's Falkreath - Dialogue Bug Fix | Fixes Nari's missing merchant dialogue in Redbag's Falkreath. | Added. |
| RedBag's Falkreath - Half-Moon Mill Addon | Visual overhaul of the Half-Moon Mill location. | Added. |
| RedBag's Falkreath - SmallHouse02Interior mesh fix | Mesh fix for a Redbag's Falkreath house interior. | Added. |
| Redbag's Falkreath and Stave Church PBR - Tomato Edit | PBR retexture of Redbag's Falkreath and Stave Church. | Added. |
| Redbag's Falkreath Housecarl Fix | Makes Rayya appear as housecarl after becoming Thane of Falkreath. | Added. |
| Riften Docks Overhaul | Reworks the Riften docks. | Added. |
| Riften Docks Overhaul - SMIM | Riften Docks Overhaul with SMIM compatibility. | Added. |
| Riften Extension - Northshore District | Adds the Northshore District outside Riften: a new inn, farm, cooperage, plant seller and butcher. | Added. |
| Riften Extension - Southwoods District | Adds the Southwoods District outside Riften along the southern road. | Added. |
| Riften Extension Dialog Fixes | Fixes dialogue for Riften Extension, which adds voiced NPCs. | Added. |
| Riften Jail Sewer Escape | Adds a way out of Riften through the sewers. | Added. |
| Riften Northshore - Riften Docks Overhaul patch | Patch: Riften Northshore and Riften Docks Overhaul. | Added. |
| Riften Southwoods - Riften Docks Overhaul Patch | Patch: Riften Southwoods and Riften Docks Overhaul. | Added. |
| Riton's Fortified Morthal Retexture | Retexture of Skyfall's Fortified Morthal. | Added. |
| Rob's Bug Fixes - TGC Kynesgrove | Cleaned plugin, navmeshes and USSEP changes for The Great Village of Kynesgrove. | Added. |
| Rob's Bug Fixes - TGC Mixwater Mill | Cleaned plugin, navmeshes and USSEP changes for The Great Village of Mixwater Mill. | Added. |
| Rob's Bug Fixes - TGC Shor's Stone | Cleaned plugin, improved navmeshes and forwarded USSEP changes for The Great Town of Shor's Stone. | Added. |
| Rob's Bug Fixes - TGC Shor's Stone Enhanced | Cleaned plugin, improved navmeshes and forwarded USSEP changes for The Great Town of Shor's Stone Enhanced. | Added. |
| Rodryk's DB Mesh and Collision Optimization | Reduces face and vertex counts of Rodryk's Dragon Bridge exterior meshes. | Added. |
| Rodryk's Dragon Bridge (Parallax) | Parallax textures for Rodryk's Dragon Bridge. | Added. |
| Rodryk's Dragon Bridge (Patches) | Rebuilds Dragon Bridge as a larger town (patches). | Added. |
| Rodryk's Dragon Bridge - Patch Collection | Patch collection for mods that conflict with Rodryk's Dragon Bridge. | Added. |
| Rorikstead Revitalized | Overhauls Rorikstead, replacing all its buildings. | Added. |
| Ryn's Goldenglow Estate | Adds Goldenglow Estate, a new location. | Added. |
| Simple Children Patch Collection | Patch collection for Simple Children across city and town overhauls. | Added. |
| Simplicity of Settlements - Dragon Bridge - Base Object Swapper | Replaces Dragon Bridge farmhouses with unique versions. | Added. |
| Skyfall's Blue Palace Courtyard | Rebuilds the Blue Palace entrance so it matches the interior cell entrance. | Added. |
| Skyfall's Fort Dawnguard Roofs - JK Patch | Patch: Skyfall's Fort Dawnguard Roofs and JK's Fort Dawnguard. | Added. |
| Skyfall's Fort Dawnguard Roofs - Parallax | Parallax textures for Skyfall's Fort Dawnguard Roofs. | Added. |
| Skyfall's Fortified Morthal | Overhauls Morthal into a fortified town. | Added. |
| Smelters for Falkreath and Riverwood | Adds smelters to Falkreath (at the blacksmith) and Riverwood (behind the sawmill). | Added. |
| Smelters for Riften and Solitude | Adds a smelter to Riften and Solitude, the two major cities that had none. | Added. |
| Solitude Docks Updated | Updated, bug-fixed version of the Solitude docks overhaul. | Added. |
| SREX The Great Porch in Skyrim | Resource mod (SREX) used by The Great Porch in Skyrim. | Added. |
| Symonson's Village of Old Hroldan My Edit | Edit of Village of Old Hroldan: two farmhouses and a few NPCs. | Added. |
| Thanedom Assets | Shared assets required by the author's town mods. | Added. |
| The City of Crossed Daggers - Mesh Hotfix | Mesh hotfix for The City of Crossed Daggers. | Added. |
| The City of Crossed Daggers - Riften Docks Patch | Patch: The City of Crossed Daggers and Riften Docks Overhaul. | Added. |
| The City of Crossed Daggers - Riften Expansion | Expands and decorates Riften with Nordic rooftop details and new buildings. | Added. |
| The Great Cities- Resources | Base files and voice types required by The Great Cities overhauls. | Added. |
| The Great Town of Karthwasten - Parallax and Optimized | Parallax textures for The Great Town of Karthwasten. | Added. |
| The Great Town of Karthwasten SSE | Overhauls Karthwasten, the mining town in the Reach. | Added. |
| The Great Town of Shor's Stone - Parallax and Optimized | Parallax textures for The Great Town of Shor's Stone. | Added. |
| The Great Town of Shor's Stone Enhanced | Enhanced version of the Shor's Stone overhaul with unique house architecture. | Added. |
| The Great Town of Shor's Stone Enhanced - Landscape and Water Fixes (Ownership Fixes) | Patch that forwards harvestable ownership to The Great Town of Shor's Stone Enhanced. | Added. |
| The Great Town of Shor's Stone Patch Collection | Patch collection for The Great Town of Shor's Stone. | Added. |
| The Great Town of Shor's Stone SSE | Overhauls Shor's Stone with unique buildings and Fallowstone Hall. | Added. |
| The Great Village of Kynesgrove | Overhauls Kynesgrove, the small village south of Windhelm. | Added. |
| The Great Village of Mixwater Mill SSE | Overhauls Mixwater Mill, the lumber community in Eastmarch. | Added. |
| The Walls of Dragon Bridge | Turns Dragon Bridge into a fortified stronghold. | Added. |
| The Walls of Dragon Bridge - Rodyrk's Dragon Bridge Patch | Patch: The Walls of Dragon Bridge and Rodryk's Dragon Bridge. | Added. |
| Thuldor's Ivarstead | Overhauls Ivarstead at the base of the Throat of the World. | Added. |
| Thuldor's Ivarstead - Kyne Statue | Adds a Kyne statue to Thuldor's Ivarstead. | Added. |
| Thuldor's Ivarstead - Patch Collection | Patch collection for Thuldor's Ivarstead. | Added. |
| Thuldor's Ivarstead - Sunhelm Well Patch | SunHelm well patch for Thuldor's Ivarstead. | Added. |
| Thuldor's Ivarstead - Tweaks and Addons | Tweaks and addons for Thuldor's Ivarstead. | Added. |
| TS - Great GreenThumb Darkwater Crossing - Expanded | Expands Darkwater Crossing with the Green Thumb layout. | Added. |
| Village of Old Hroldan - Ancient Hroldan | Ancient Hroldan, an edit of Village of Old Hroldan. | Added. |
| Village of the Skaal | Improves the Skaal Village on Solstheim with totem arches, a bedroll and storage for travellers. | Added. |
| Where's Wares - Fortified COTN Morthal | Patch: Where's Wares and the fortified Morthal. | Added. |
| Window Shadows Ultimate - Patches | Compatibility patches that add Window Shadows Ultimate's window light beams to town and interior mods. | Added. |
| Winterhold Restored | Overhauls Winterhold: removes the ruined buildings and adds walls, new buildings and landmarks. | Added. |
| Winterhold Restored - Better Dynamic Snow Patch | Patch for Winterhold Restored: Better Dynamic Snow compatibility. | Added. |
| Winterhold Restored - CFTO Patch | Patch for Winterhold Restored: Carriage and Ferry Travel Overhaul compatibility. | Added. |
| Winterhold Restored - Disabled Carriage Patch | Patch for Winterhold Restored: disables its carriage. | Added. |

**Total Mods Added:** 968

### Mods Removed

Mods that were in the last release and are not in R4. Mods that were replaced by a particular mod are in the next section.

#### System & Bugfixing (8)

| Mod Name | Reason | Impact |
|----------|--------|--------|
| Auto Input Switch | Removed. | - |
| ConsoleUtilSSE | Removed. | - |
| ENB Helper SE | Replaced by Community Shaders (ENB is no longer used) | - |
| ENB Helper SE Shader Bundle | Replaced by Community Shaders (ENB is no longer used) | - |
| Face Discoloration Fix | No longer needed: every High Poly Head NPC now has its face generated | Resolves the neck seam and discoloured faces (WL-540, WL-1911) |
| Player Rotation in ShowRaceMenu | Removed. | - |
| SSE Parallax Shader Fix (BETA) | Removed. | - |
| Unnecessarily Fixed Fixed Dragon Stalking Fix | Removed. | - |

#### UI (8)

| Mod Name | Reason | Impact |
|----------|--------|--------|
| A Quality World Map - Classic with All Roads | Removed. | - |
| Better MessageBox Controls | Built into SkyUI 6 | - |
| Contextual Crosshair | Removed. | - |
| ENB Input Disabler | Replaced by Community Shaders (ENB is no longer used) | - |
| Improvement Names Customized SSE | Removed. | - |
| moreHUD Inventory Edition | Removed. | - |
| SkyUI - Ghost Item Bug Fix | Built into SkyUI 6 | - |
| SkyUI SE - Flashing Savegames Fix | Built into SkyUI 6 | - |

#### Camera (2)

| Mod Name | Reason | Impact |
|----------|--------|--------|
| Alternate Conversation Camera | Removed. | - |
| Customizable Camera | Removed. | - |

#### Animations & Skeleton (4)

| Mod Name | Reason | Impact |
|----------|--------|--------|
| Dirty Skyrim Animation Turn Fix | Removed. | - |
| Turn Animation Fix | Removed. | - |
| XP32 MSE - Fixed Scripts | Removed. | - |
| XPMSSE - Nemesis - Papyrus Stack Fix | Removed. | - |

#### Gameplay & Mechanics (6)

| Mod Name | Reason | Impact |
|----------|--------|--------|
| Cold Region Behavior | Removed. | - |
| Honed Metal Additional Materials | Removed. | - |
| Requiem - Common Clothes and Armors | Removed. | - |
| Simply Rest (or Sleep) Anywhere | Removed. | - |
| Spell Research - Requiem 5 patch | Removed. | - |
| Trade Routes SE | Removed. | - |

#### Quests (1)

| Mod Name | Reason | Impact |
|----------|--------|--------|
| More Radiant Quests for the Companions | Removed. | - |

#### Location Expansions (17)

| Mod Name | Reason | Impact |
|----------|--------|--------|
| Better Docks | Removed. | - |
| Breezehome TNF - Trapdoors of Whiterun SE | Removed. | - |
| Dark Brotherhood Reborn - Dawnstar Sanctuary SSE | Removed. | - |
| Dawn of Skyrim (Director's Cut) SE | Compatibility conflicts; each town now has its own lighter mod | Reduces cell conflicts and performance slowdowns |
| Expanded Towns and Cities SE Version | Cell conflicts and NPC issues | Resolves WL-237, WL-424, WL-1266, WL-1709, WL-1979 |
| Hjerim TNF - SSE Port | Removed. | - |
| Honeyside TNF - By Goatk | Removed. | - |
| Imperial Stone-The Forts of Skyrim Redone | Removed. | - |
| JK's Skyrim | Compatibility conflicts; each town now has its own lighter mod | Reduces cell conflicts and performance slowdowns |
| JK's Skyrim + DoS + ETaC + Holidays Patch | Compatibility conflicts; each town now has its own lighter mod | Reduces cell conflicts and performance slowdowns |
| JK's Skyrim + DoS + Outlaw Refuges + Sewers Patch | Compatibility conflicts; each town now has its own lighter mod | Reduces cell conflicts and performance slowdowns |
| JK's Skyrim - ETaC - CFTO Patch | Compatibility conflicts; each town now has its own lighter mod | Reduces cell conflicts and performance slowdowns |
| JK's Skyrim - ETaC - NSUTR Patch | Compatibility conflicts; each town now has its own lighter mod | Reduces cell conflicts and performance slowdowns |
| JK's Skyrim - ETaC Compatible Replacer | Compatibility conflicts; each town now has its own lighter mod | Reduces cell conflicts and performance slowdowns |
| JK's Skyrim and Dawn of Skyrim DC Patch | Compatibility conflicts; each town now has its own lighter mod | Reduces cell conflicts and performance slowdowns |
| Proudspire Manor TNF SE | Removed. | - |
| Vlindrel Hall TNF SSE Port | Removed. | - |

#### NPC Additions (2)

| Mod Name | Reason | Impact |
|----------|--------|--------|
| Good-folks of Raven Rock | Removed. | - |
| Immersive Patrols SE Simplified (Full) | Removed. | - |

#### Core Audiovisual Enhancements (18)

| Mod Name | Reason | Impact |
|----------|--------|--------|
| Audio Overhaul and Immersive Sounds Patch Redux | Removed. | - |
| ENB Brow Fix | Replaced by Community Shaders (ENB is no longer used) | - |
| Frankly HD Imperial Armor and Weapons 2k | Swapped for a PBR alternative | - |
| Immersive Laundry | Removed. | - |
| Immersive Laundry - Replacer ESP for JK and DoS | Removed. | - |
| Immersive Laundry Improvement ILIM by Pfuscher | Removed. | - |
| Majestic Mountains | Swapped for a PBR alternative | - |
| Majestic Mountains - DynDOLOD 3.0 LOD Pack | Swapped for a PBR alternative | - |
| Majestic Mountains - Mesh Tangent Space Fixes | Swapped for a PBR alternative | - |
| No snow under the roof | Removed. | - |
| R.A.S.S. - Rain Ash And Snow Shaders 3.2.2 | Replaced by Community Shaders (ENB is no longer used) | - |
| Relighting Skyrim - SSE | Replaced by Community Shaders (ENB is no longer used) | - |
| Snazzy Weapon Racks (Noble Texture Version) | Swapped for a PBR alternative | - |
| Spider Webs and Particles for ENB | Replaced by Community Shaders (ENB is no longer used) | - |
| Unofficial High Definition Audio Project - Music | Removed. | - |
| Unofficial High Definition Audio Project - Voices Part 1 | Removed. | - |
| Unofficial High Definition Audio Project - Voices Part 2 | Removed. | - |
| Wet and Cold Breath Texture for ENB (and R.A.S.S) | Replaced by Community Shaders (ENB is no longer used) | - |

#### Core NPC Enhancements (4)

| Mod Name | Reason | Impact |
|----------|--------|--------|
| ApachiiSkyHair SSE - Females | Removed. | - |
| ApachiiSkyHair SSE - Main | Removed. | - |
| ApachiiSkyHair SSE - Males | Removed. | - |
| KS Hairdos SSE | Removed. | - |

#### Full Version - Humanoids (24)

| Mod Name | Reason | Impact |
|----------|--------|--------|
| Argonian Improvements SSE - Horns (1024) | Removed. | - |
| Argonians Enhanced Textures Update - Argonian Mouth Remastered | Swapped for a PBR alternative | - |
| Argonians Enhanced Textures Update - HD Nostril Tint Mask | Swapped for a PBR alternative | - |
| Argonians Enhanced Textures Update - HD Scars (Vanilla) | Swapped for a PBR alternative | - |
| Argonians Enhanced Textures Update - No More Plastic Coating | Swapped for a PBR alternative | - |
| Flawn's Vanilla Argonians Redux Main for UNP | Swapped for a PBR alternative | - |
| Kala's Eyes - Beast Races (Standalone Variants) | Removed. | - |
| Kala's Eyes - Beast Races (Standalone Variants) ESL | Removed. | - |
| Kala's Eyes - Beast Races (Vanilla Replacer) | Removed. | - |
| Kala's Eyes - Elves (Standalone Variants) | Removed. | - |
| Kala's Eyes - Elves (Standalone Variants) 1.1 Update and ESL | Removed. | - |
| Kala's Eyes - Elves (Vanilla Replacer) | Removed. | - |
| Kala's Eyes - Orsimer (Standalone Variants) | Removed. | - |
| Kala's Eyes - Orsimer (Standalone Variants) ESL | Removed. | - |
| Kala's Eyes - Orsimer (Vanilla Replacer) | Removed. | - |
| Kala's Eyes AIO | Removed. | - |
| Kala's Eyes AIO Update 1.2 | Removed. | - |
| Kala's Eyes AIO Update 1.2 ESL | Removed. | - |
| Masculine Khajiit Textures (Vanilla 2k) | Swapped for a PBR alternative | - |
| Northborn Scars | Removed. | - |
| The Eyes Of Beauty Dawnguard Update | Removed. | - |
| The Eyes Of Beauty SSE | Removed. | - |
| The Eyes Of Beauty SSE - Elves | Removed. | - |
| Vanilla Warpaints Absolution | Removed. | - |

#### Full Version - Creatures (6)

| Mod Name | Reason | Impact |
|----------|--------|--------|
| HD Bees and Honeycombs | Swapped for a PBR alternative | - |
| High poly HD Rabbit by Pfuscher | Swapped for a PBR alternative | - |
| Horker by Pfuscher | Swapped for a PBR alternative | - |
| Labrador Replacer | Swapped for a PBR alternative | - |
| Rally's Shaggycows of Skyrim | Swapped for a PBR alternative | - |
| Rudy HQ - More Lights for ENB SE - Moths | Replaced by Community Shaders (ENB is no longer used) | - |

#### Full Version - Environment (23)

| Mod Name | Reason | Impact |
|----------|--------|--------|
| aMidianBorn Buildings and Landscapes SE | Swapped for a PBR alternative | - |
| Deathbell HD - All-New Textures (1K) | Swapped for a PBR alternative | - |
| Dynamic Volumetric Lighting and Sun Shadows | Replaced by Community Shaders (ENB is no longer used) | - |
| ENB Light | Replaced by Community Shaders (ENB is no longer used) | - |
| Folkvangr - Grass and Landscape Overhaul | Swapped for a PBR alternative | - |
| Happy Little Trees | Swapped for a PBR alternative | - |
| Happy Little Trees 3D LOD - Quality | Swapped for a PBR alternative | - |
| HD LODs Textures SE | Swapped for a PBR alternative | - |
| HD Stone Quarry and Clay Deposit for Hearthfire | Swapped for a PBR alternative | - |
| Nordic Snow (aka HQ Snow Texture) | Swapped for a PBR alternative | - |
| Nordic Snow - Blended Roads fix | Swapped for a PBR alternative | - |
| Obsidian Mountain Fogs | Replaced by Community Shaders (ENB is no longer used) | - |
| Origins Of Forest - 3D Forest Grass | Swapped for a PBR alternative | - |
| Pine Shrubs Redone | Swapped for a PBR alternative | - |
| Rally's Lava 2K | Swapped for a PBR alternative | - |
| Rudy HQ - More Lights for ENB SE - Chaurus Eggs and Sacs | Replaced by Community Shaders (ENB is no longer used) | - |
| Rudy HQ - More Lights for ENB SE - Deathbells and Nirnroots | Replaced by Community Shaders (ENB is no longer used) | - |
| Rudy SSE - No Glow effect for Nirnroots | Replaced by Community Shaders (ENB is no longer used) | - |
| Skyland AIO (old) | Swapped for a PBR alternative | - |
| Skyrim 3D Trees and Plants | Swapped for a PBR alternative | - |
| Skyrim Special Edition Upscaled Textures (SSEUT) - Plants | Swapped for a PBR alternative | - |
| Water Effects Brightness and Reflection Fix | Replaced by Community Shaders (ENB is no longer used) | - |
| Windy Grass | Swapped for a PBR alternative | - |

#### Full Version - Objects (55)

| Mod Name | Reason | Impact |
|----------|--------|--------|
| Ancient Pottery | Swapped for a PBR alternative | - |
| Arctic - Frost Effects Redux | Removed. | - |
| Barenziah's Glory SE | Swapped for a PBR alternative | - |
| Bronze Septim | Swapped for a PBR alternative | - |
| Business Ledger HD Retexture | Swapped for a PBR alternative | - |
| Campfire's Axe and Torch by Mathy79 - addon | Removed. | - |
| ElSopa - Campfire HD SE | Swapped for a PBR alternative | - |
| ENB Particle Lights - Dwemer Lanterns | Replaced by Community Shaders (ENB is no longer used) | - |
| Frankly HD Dawnguard Armor and Weapons (2K) | Swapped for a PBR alternative | - |
| Frankly HD Masque of Clavicus Vile 4K | Swapped for a PBR alternative | - |
| Frankly HD Miraak [SSE] | Swapped for a PBR alternative | - |
| Frankly HD Miraak [SSE] - Hotfix | Swapped for a PBR alternative | - |
| Frankly HD Nightingale Armor and Weapons [SSE] | Swapped for a PBR alternative | - |
| Gemling Queen Jewelry SE | Swapped for a PBR alternative | - |
| Glorious Doors of Skyrim (GDOS) SE | Swapped for a PBR alternative | - |
| Glorious Doors of Skyrim (GDOS) SE - 1.04 Update | Swapped for a PBR alternative | - |
| Glorious Dwarven Metal | Swapped for a PBR alternative | - |
| HD Charcoal for Smelter - 2K and 1K texture replacer | Swapped for a PBR alternative | - |
| HD Hay SE | Swapped for a PBR alternative | - |
| HD High Poly Keys II | Swapped for a PBR alternative | - |
| HD Saw dust | Swapped for a PBR alternative | - |
| High Poly Project | Swapped for a PBR alternative | - |
| JS Dragon Claws SE 2k | Swapped for a PBR alternative | - |
| JS Shrines of the Divines SE | Swapped for a PBR alternative | - |
| MD's Farmhouses 2K | Swapped for a PBR alternative | - |
| Medieval Candlehorns and Sconces | Swapped for a PBR alternative | - |
| Medieval Spirits | Swapped for a PBR alternative | - |
| Metallurgy - Ingots and Ore HD 2k | Swapped for a PBR alternative | - |
| NORDIC TENT 2K RETEXTURE | Swapped for a PBR alternative | - |
| Nordic Tent upgrade by Pfuscher | Swapped for a PBR alternative | - |
| Pretty Gemstones SSE | Swapped for a PBR alternative | - |
| Project Clarity - Statue Textures Redone | Swapped for a PBR alternative | - |
| Project Clarity - Vanilla Weapon Textures Redone | Swapped for a PBR alternative | - |
| Rally's All The Things | Swapped for a PBR alternative | - |
| Remiros' Statues HD - All | Swapped for a PBR alternative | - |
| Rudy HQ Miscellaneous SE | Replaced by Community Shaders (ENB is no longer used) | - |
| Ruins Clutter Improved | Swapped for a PBR alternative | - |
| RUSTIC CLOTHING - Special Edition | Swapped for a PBR alternative | - |
| RUSTIC MONUMENTS AND TOMBSTONES | Swapped for a PBR alternative | - |
| Skyrim 3D Blacksmith | Swapped for a PBR alternative | - |
| Skyrim 3D Cooking | Swapped for a PBR alternative | - |
| Skyrim 3D Furniture | Swapped for a PBR alternative | - |
| Skyrim 3D Misc - Buckets | Swapped for a PBR alternative | - |
| Skyrim 3D Misc - Butterchurn | Swapped for a PBR alternative | - |
| Skyrim 3D Misc - Chopping Block and Axe | Swapped for a PBR alternative | - |
| Skyrim 3D Misc - Dining Set | Swapped for a PBR alternative | - |
| Skyrim 3D Misc - Giant Mortar and Pestle | Swapped for a PBR alternative | - |
| Skyrim 3D Misc - Mammoth Cheese | Swapped for a PBR alternative | - |
| Skyrim 3D Misc - Markarth Cage | Swapped for a PBR alternative | - |
| Skyrim 3D Misc - Traps | Swapped for a PBR alternative | - |
| Skyrim 3D Misc - Winterhold Gate | Swapped for a PBR alternative | - |
| Skyrim 3D Misc - Woven Fence | Swapped for a PBR alternative | - |
| Skyrim Remastered - Soul Gems | Swapped for a PBR alternative | - |
| Skyrim Remastered - Soul Gems ENB Light Patch | Replaced by Community Shaders (ENB is no longer used) | - |
| Skyrim Special Edition Upscaled Textures (SSEUT) - Armor | Swapped for a PBR alternative | - |

#### Full Version - Locations (6)

| Mod Name | Reason | Impact |
|----------|--------|--------|
| Arri's Snow Elf Ruins Retexture Special Edition | Swapped for a PBR alternative | - |
| CC's Fort Dawnguard Reborn 2K | Swapped for a PBR alternative | - |
| Rudy HQ - More Lights for ENB SE - Bthardamz | Replaced by Community Shaders (ENB is no longer used) | - |
| Skyland Skyhaven Temple | Swapped for a PBR alternative | - |
| The Halls of the Greybeards - a High Hrothgar Retexuring | Swapped for a PBR alternative | - |
| The Soul Cairn | Swapped for a PBR alternative | - |

**Total Mods Removed:** 184

### Mods Replaced/Changed

| Old Mod | New Mod | Reason |
|---------|---------|--------|
| Cathedral Weathers and Seasons | Real Weathers Remastered | Weather overhaul powered by Community Shaders |
| Cathedral Weathers Snow Patch | Real Weathers Remastered | Weather overhaul powered by Community Shaders |
| Console Commands Extender | Console Commands Extender - Anniversary Edition | Updated build |
| Dual Wield Block | Dual Wield Blocking Animation | Replaces the broken dual wield blocking idle with the torch animation |
| Dynamic Animation Replacer | Open Animation Replacer (OAR) | Better performance and compatibility |
| Enhanced Blood Textures - ENB Alpha Fix | Sanguine Symphony | Replaced by Sanguine Symphony (WL-2050) |
| Enhanced Blood Textures OLD | Sanguine Symphony | Replaced by Sanguine Symphony (WL-2050) |
| GIST - Genuinely Intelligent Soul Trap SE | YASTM - Yet Another Soul Trap Manager | Faster soul trap manager that fixes most soul trap problems |
| Immersive Horses | Simplest Horses and Horsepower | Immersive Horses was bloated and buggy (WL-2016) |
| Immersive Horses 2K Horse Textures | Simplest Horses and Horsepower | Immersive Horses was bloated and buggy (WL-2016) |
| Immersive Horses Script Fixes | Simplest Horses and Horsepower | Immersive Horses was bloated and buggy (WL-2016) |
| Improved Camera | Improved Camera SE | Updated version |
| Item Durability | Equipment Durability System NG | Does not break equipment groups and is set in game (WL-1562, WL-1612) |
| Nemesis | Pandora Behaviour Engine Plus | Replaces Nemesis |
| Requiem - GIST Patch | YASTM Requiem Patch | Faster soul trap manager that fixes most soul trap problems |
| Rudy ENB Cathedral Weathers ADDONS and REQUiRED Files | Real Weathers Remastered | Weather overhaul powered by Community Shaders |

**Total Mods Replaced:** 16

### Mods Updated

| Mod Name | Description | Reason |
|----------|-----------|----------|
|Starsight skins| WL-1821 - Male dunmer look terrible. | Starsight skins needs reinstalling using the "younger" option, Reinstalled using the Younger skin variant. |

**Total Mods Updated:** 1

### Setting Changes

| Issue ID | Category | Description | Resolution |
|----------|----------|-----------|----------|
| WL-1541 - If you take a stone of barenziah it counts as stealing | Gameplay | It says take but it is stealing. You have no way to expect it is stealing when it says take. GO to a public stone of barenziah such as companions and "take" the stone | This is a setting in thieves guild requirements MCM > Misc options. Mark as steal. What it does is makes taking the items set of steal alarms but **doesnt** change the take to a steal on the tooltip. Set Mark as steal for stealing gems to off |
| WL-76 - Allow use of crafting stations while in combat | Mod Setting Change |  | Enabled setting. |

**Total Setting Changes:** 2

**Total Changes:** 1171
**Last Updated:** November 20, 2026
