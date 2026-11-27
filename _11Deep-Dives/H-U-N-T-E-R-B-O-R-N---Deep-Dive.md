---
layout: default
title: Hunterborn Deep Dive
nav_order: 2
has_children: false
description: Hunterborn mod mechanics, hunting, and crafting.
---

## What Is Hunterborn?

Hunterborn transforms hunting from a simple "kill and loot" mechanic into a meaningful and immersive system of field dressing, skinning, harvesting, and butchering your kills. Instead of automatically looting animals when they die, you must actively process the carcass if you want to extract useful materials. This creates a true hunter experience where patience and skill matter—and where the weight of your harvest forces you to make real decisions about what to carry.

The mod's core philosophy is that hunting should take time, effort, and require learning. Your first attempts at field dressing an elk are clumsy and time-consuming, but with practice, you become faster and more efficient, developing real skill as a hunter.

## Getting Started with Hunting

When you kill an animal in Wildlander with Hunterborn enabled, the carcass remains in the world. Walk up to it and interact with it to see your options: you can dress the carcass where it lies, or pick it up and carry it elsewhere (to camp, to a vendor, or wherever you prefer).

**Why would you move a carcass?** Because field dressing a carcass is heavy work. If you're on an expedition deep in the wilderness, you might want to pick it up and haul it back to your camp where you have a campfire to keep warm, time, space, and access to tools like tanning racks. The weight consideration is real—a small rabbit carcass is manageable, but an elk carcass can be impossible to carry if you're already laden with gear. A bear or a cow may be too heavy to lift at all, and monster carcasses such as trolls and dragons can never be picked up. This weight mechanic naturally limits what you can realistically hunt and process in one outing, encouraging thoughtful hunting decisions.

## The Harvesting Process

Once you decide to dress the carcass (either in the field or at your destination), you begin processing it. Field dressing removes the organs and prepares the meat for preservation. This first step is always required before you can access the other materials.

### Field Dressing

Every action on a carcass takes game time, made up of two parts:

- **An inexperience penalty** of 3 minutes for every dressing you are short of 20. A brand-new hunter pays 60 minutes on top of everything, and the penalty is gone once you have dressed 20 carcasses. It applies to dressing, skinning, harvesting and butchering alike.
- **The work itself**, which depends on the size of the animal. Dressing takes 5 minutes × size.

Sizes run from 1 (chicken, hare, skeever, mudcrab, slaughterfish) through 2 (deer, wolf, fox, goat, dog, female elk), 3 (bear, male elk, horse, sabre cat, chaurus), 4 (cow), 5 (cave and snow bears, horker, troll, werewolf) up to 7 (mammoth, dragon). So your very first rabbit takes about 65 minutes (60 + 5), your first elk 70 to 75, and after 20 dressings the same animals take 5 and 10 to 15 minutes. Your character is learning the work through repetition, and the improvement is quick and obvious.

To work efficiently you'll want a hunting knife. These specialized tools—distinct from combat daggers—add bonuses and, for some, special effects (see [Hunting Knives](#hunting-knives-tools-of-the-trade)). In Wildlander you craft them: bone and stone knives at Player Crafting and the metal ones at a forge. Hunterborn's optional merchant stocking is switched off in Wildlander, so don't count on buying them. In a pinch, a sharp rock found while foraging works as a crude knife, though it costs extra time.

### Skinning and Quality

After dressing, you can choose to skin the carcass to harvest a pelt. Skinning takes (11 − your skinning level) × the animal's size in minutes, plus the inexperience penalty, so it gets quicker with every skinning level. Quality improves too: each skin is a d100 roll plus your skinning level bonus plus your hunting knife's skinning bonus (a roll of 0 is always a critical failure). Early on, you'll harvest "poor" pelts, but with experience and a good knife, you can achieve fine or flawless pelts—trophies valuable enough to sell for serious coin. The very top grades (flawless and perfect) also need skinning level 9 or 10 and a knife with a skinning bonus above +20 (Ebony, Daedric, Dragonbone, or a Bound Expert or Master knife); Elven's +20 is not enough.

Quality pelts can be tanned into leather straps at a tanning rack for crafting, or sold to merchants. A skilled hunter with flawless pelts becomes a valuable supplier of trade goods.

### Harvesting Materials

Beyond the pelt, every animal holds materials: bones, antlers, eyes, teeth, hearts, and organs. Hunterborn adds unique alchemy ingredients from animal harvesting that have effects specifically useful for hunters and outdoorsmen—toxins, stamina recovery compounds, and survival aids. These materials help support a nomadic, self-sufficient playstyle.

Harvesting works like skinning: it takes (11 − your harvesting level) × the animal's size in minutes plus the inexperience penalty, and the quality and quantity of what you get come from a d100 roll plus your harvesting level and your knife's harvesting bonus. With practice, you extract more and better ingredients from the same kills.

### Butchering for Meat

The final step is butchering for meat. Hunterborn provides realistic meat quantities—an elk yields a substantial amount of venison, a wolf produces wolf meat, and even unusual sources like mudcrabs and slaughterfish become viable food sources. The amount you receive depends on your configuration, but the "realistic" setting yields approximately 50% of the animal's weight in meat.

Butchering is paced at 1 pound of meat per game minute, in sections of up to 100 minutes (your inexperience penalty comes off that allowance, so a new hunter gets smaller sections). You can choose to harvest just the first section and leave the rest (feeding "the wolves"), or continue butchering everything. The first pass always gives you the extra animal parts (goat legs, mudcrab legs, mammoth snout and so on) for no extra time. Orcish and Dragonbone knives, and the higher Bound knives, double your section size, and your harvesting level shortens the time each section takes.

Managing this meat—storing it, selling it, preserving it for long journeys—becomes a real resource management challenge and part of the hunter's experience.

## Proficiency and Skill Growth

Hunterborn tracks three distinct hunting skills: **Skinning**, **Harvesting**, and **Foraging**. These improve through use, and higher proficiency directly translates to better results and faster processing times.

Your proficiency level is shown in the MCM. You gain experience by completing actions: every carcass dressed increases your overall experience, skinning improves specifically from skinning, harvesting from harvesting, and so on. These aren't tied to Skyrim's normal skill system—they're independent, immersive advancement that reflects hands-on experience.

## Foraging: Hunting Support and Survival

When you're not hunting game, you can use the Forage ability to search surrounding terrain for useful materials. This can yield edible plants, local alchemy ingredients, firewood, animal bones, and miscellaneous survival items. What you find depends on the biome—the lush south yields abundant herbs and plants, while frozen tundra and high mountains offer slim pickings.

Foraging takes one hour of game time, and you don't get faster at it—you get better at using that hour. You succeed on a d100 roll of 76 or more, with a bonus of +5 per foraging level (+50 at level 10) and a modifier for the hold you're in (Falkreath, the Rift and Whiterun are generous; the Pale, Winterhold and Haafingar are poor, and most mountain areas count as Winterhold). Early on, you'll find little of value, but as your proficiency grows (maximum level 10), your chances improve.

Selective foraging unlocks as you advance. At level 1, you can search specifically for firewood. Level 2 adds edibles. Level 3 adds bones. Level 4 adds alchemy ingredients and a 50% chance of one extra roll on the result. Level 5 grants the Bounty perk, level 6 makes the extra roll certain and adds the Botany perk, level 8 gives two extra rolls every time, and Botany and Bounty rank up at levels 6 to 10. Firewood is the exception: you get one extra roll per foraging level. A sharp rock turns up with a flat 45% chance per forage, but only while you carry no hunting knife and no sharp rock.

## Monster Hunting

With Hunterborn's Monster Hunter extension, you can apply the same process to creature corpses—trolls, dragons, werewolves, and other supernatural beings. Monsters can yield blood, venom, and treasure in addition to flesh and materials. Dragons, with the "Corporeal Dragons" option enabled, leave physical remains you can harvest, including dragon's blood, a valuable alchemical component.

This transforms dangerous encounters into meaningful opportunities. Slaying a dragon is no longer just about the fight—harvesting its remains becomes a reward in itself.

## Hunting Knives: Tools of the Trade

Not all knives are created equal. Specialized hunting knives add to your skinning and harvesting rolls, and some offer unique benefits that go beyond faster processing.

### How Hunterborn Picks Your Knife

Hunterborn uses **one knife at a time, for every action** (dressing, skinning, harvesting and butchering). It never combines knives, and it does not pick the knife with the best bonus for the job. It picks the knife that ranks highest in this fixed order, so you don't need to equip anything:

| Rank | Knife | Skinning | Harvesting | Effect |
|---|---|---|---|---|
| 15 | Bound Hunting Knife (Master) | +40 | +40 | Butchers twice as fast, 50% chance of doubled pelts and materials, Curse of Daedra |
| 14 | Dragonbone | +40 | +40 | Butchers twice as fast |
| 13 | Bound (Expert) | +30 | +30 | Butchers twice as fast, Curse of Daedra |
| 12 | Daedric | +30 | +20 | 5% chance to summon the Aspect of Hircine when skinning or harvesting |
| 11 | Ebony | +30 | 0 | 10% chance to summon the Shade of Hircine when skinning |
| 10 | Glass | 0 | 0 | 50% chance of doubled pelts and materials |
| 9 | Bound (Adept) | +20 | +20 | Butchers twice as fast, Curse of Daedra |
| 8 | Orcish | -10 | +20 | Butchers twice as fast |
| 7 | Elven | +20 | -10 | None |
| 6 | Bound (Apprentice) | +10 | +10 | Curse of Daedra |
| 5 | Dwarven | +10 | +10 | None |
| 4 | Bound (Novice) | +10 | 0 | Curse of Daedra |
| 3 | Steel | +10 | 0 | None |
| 2 | Iron | 0 | 0 | None |
| 1 | Bone | 0 | 0 | 25% chance to break each time it is used |
| 0 | Stone | 0 | 0 | None |

What this means in practice:

- **Carrying several knives does not stack their effects.** With Elven and Glass in your bag, Glass is used for everything and Elven's +20 skinning is never applied. With Elven and Orcish, Orcish is used, so you skin at -10.
- **To get a particular knife's bonuses, drop the higher-ranked knives out of your inventory** (a chest at camp works) when you do that job. Swap them back in for butchering or harvesting.
- **The Bound Hunting Knife** is a Conjuration spell. Its quality grows with your Conjuration skill (0-24 is Novice, 25-49 Apprentice, 50-74 Adept, 75-99 Expert, 100 Master) and it only counts while the conjured knife is in your inventory. Bound Master outranks every other knife, including Dragonbone, and is the only knife with both doubling effects.
- **Glass doubling** applies to pelts and harvested materials (including eyes and hearts), not to meat. The chance is a flat 50%.
- **The Curse of Daedra / Curse of Ebony** effects are the Hircine summons listed above; the roll happens on skinning (and, for Daedric, harvesting).

### Without a Knife

The **Require Hunting Knife** setting in the MCM is off by default, and Wildlander ships it off. Hunterborn then treats you as carrying a plain Iron knife, so nothing is lost for having no knife. Knife bonuses still apply when you pick up a knife of a higher rank than Iron, and the choice resets to Iron if you drop, sell or store any hunting knife until you next pick one up. If you turn the requirement **on**, you must have a knife (or a substitute below) in your inventory or the action asks you to find one.

- **Sharp rock**: found while foraging. It works as a crude knife, but adds 30 extra minutes to each dressing, skinning and harvesting, and 15 to each butchering.
- **Claws**: Khajiit and Argonian characters can use their claws (a Wildlander default). Claws give +10 skinning and nothing else, like a steel knife for skinning.
- **No tool at all** (requirement on): an extra 45 minutes for dressing, skinning and harvesting, and 30 for butchering.

### The Knives

**Bone Knives**: Crafted at Player Crafting from 1 large animal bone, needing at least foraging level 1. They are crude but serviceable for a starting character. However, bone knives have a 25% chance to break each time you use them, so they're temporary tools until you can afford better.

**Stone Knives**: A slight upgrade from bone, crafted at Player Crafting from 1 sharp rock and 1 bone knife (foraging level 1). They have no durability issue but no bonuses either.

**Metal Knives - Iron & Steel**: Standard knives crafted at a forge. Steel hunting knives provide a +10 bonus to skinning, making them noticeably better than iron.

**Dwarvish Knives**: A significant upgrade. Dwarvish knives provide +10 to skinning and +10 to harvesting, making them ideal all-purpose hunting tools for mid-level characters.

**Elven Knives**: These beautiful blades excel at skinning (+20 bonus) but are awkward for harvesting (-10 penalty). Use Elven knives when your priority is high-quality pelts, and leave Glass, Orcish and any Bound knife of Adept or higher out of your bag while you do (see above).

**Orcish Knives**: The opposite of Elven—these brutish tools are poor at skinning (-10 penalty) but excellent for harvesting (+20 bonus). Additionally, Orcish knives butcher meat twice as fast, making them perfect for characters who prioritize material quantity over pelt quality.

**Glass Knives**: Masterwork-quality blades with a unique effect: 50% chance to yield doubled pelts and materials from each animal, including rare organs like eyes and hearts. They carry no skinning or harvesting bonus of their own, and they outrank everything up to Daedric, so they replace any lower knife you also carry.

**Ebony Knives**: The prestige of masterwork hunting. Ebony knives provide +30 to skinning and have a 10% chance to summon the Shade of Hircine when skinning, a spectral hunter that assists in the work. This supernatural aid represents your growing connection to the hunt itself.

**Daedric Knives**: Daedric craftsmanship applied to hunting. These dark blades provide +30 to skinning and +20 to harvesting, with a 5% chance to summon the Aspect of Hircine—a more powerful manifestation—when you skin or harvest. The Daedric prince of the hunt itself takes notice of your skill.

**Dragonbone Knives**: The ultimate crafted hunting tool, reserved for legendary hunters. Dragonbone knives provide +40 to both skinning and harvesting (the highest bonuses available), and butcher meat twice as fast like Orcish knives. A Dragonbone knife in skilled hands is an unstoppable harvesting tool.

By collecting and upgrading your hunting knives as you progress, you gradually shift from desperate improvisation to masterful efficiency. Your character's evolution from using sharp rocks to wielding Daedric or Dragonbone blades mirrors their journey from novice to legendary hunter.

## Tools and Customization

Hunterborn is designed to work out-of-the-box with reasonable defaults, but the MCM (Mod Configuration Menu) offers extensive customization:

- **Time scaling**: Turn off time-passage if you prefer instant processing
- **Material yields**: Adjust meat, pelt, and material quantities
- **Knife requirement**: Toggle whether hunting knives are required (off by default, and off in Wildlander)
- **Animation**: Enable or disable character animations during processing
- **Realism options**: Heavy carcass weight penalties, manual loot prevention, and more

These options let you tailor Hunterborn to match your preferred playstyle, from pure immersion to streamlined gameplay.

## Player Crafting with Bones

Harvested bones unlock a unique crafting system. You can create bone bits (a crafting material), bone arrows, crude bone weapons, bone hunting knives, bone rings and amulets, and even engraved bones (religious offerings for shrine-like benefits in the wilderness).

These aren't top-tier items, but for a starting hunter with few resources, bone arrows and weapons provide practical tools without requiring metal ore. As you level in harvesting, more advanced bone weapon recipes unlock, including masterwork versions suitable for mid-level characters.

You can also roast food over any fire in the wilderness when you have no access to cooking stations, supporting a truly nomadic playstyle.

## The Hunter's Journey

Hunterborn is ultimately about progression. Your first hunts are clumsy, time-consuming, and inefficient. But each carcass dressed teaches your character real skill. Within a few dozen kills, processing becomes quick and rewarding. Within a hundred, you're harvesting pristine materials and discovering rare foraging finds. The system reflects genuine mastery gained through practice—something few mods achieve as effectively.