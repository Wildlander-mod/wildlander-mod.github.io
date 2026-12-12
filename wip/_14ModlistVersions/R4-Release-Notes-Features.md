---
layout: default
title: Release Notes - R4 Features
nav_exclude: true
parent: Release Notes - R4
description: New and reworked gameplay features in Wildlander R4
---

## Wildlander R4 - Features

R4 is more than a mod update. Several systems were rebuilt so that what you craft, cook, brew and fight with follows the same rules everywhere. This page explains how each one works. For fixes see the [Bugfixes](https://wiki.wildlandermod.com/14ModlistVersions/R4-Release-Notes-Bugfixes/) page, and for added, removed and updated mods see [Mod Changes](https://wiki.wildlandermod.com/14ModlistVersions/R4-Release-Notes-Mod-Changes/).

{: .note}
> Recipes, quantities and exact numbers live on the [Crafting](https://wiki.wildlandermod.com/10-Crafting/1.1-Crafting-System/) pages. This page explains the ideas behind them.

* TOC
{:toc}

---

## Crafting

The R4 crafting rules in one line: **what goes into an item should be what comes back out, and every step should need something real.** Metal is shaped at a forge, raw materials go to the bench that suits them, and everything else is made through Player Crafting. Coloured items include their dye.

### Breakdown

Breaking an item down used to be unpredictable. An Iron Helmet could be made from 3 ingots and still break down into 40 fragments, and some items returned the wrong material altogether. Breakdown now follows one set of rules:

* Items return the **same material** they were made from, in a **fair quantity**. Several hundred breakdown recipes were corrected.
* Items that had **no breakdown** now have one. Every book and journal can be broken down into paper (notes and maps cannot), and so can antlers.
* **Cloth** returns cloth in the item's own colour, so a blue scarf gives blue cloth back.
* Items made from **several materials** hand back more than one kind of material where the crafting recipe uses more than one, such as thread, strips or a second wearable.
* **Artifacts and unobtainable items** cannot be broken down.

{: .tip}
> Because breakdown now mirrors crafting, it is no longer a free source of ingots. Break items down to recycle what you have, not to farm.

### Cooking

Cooking is a proper process in R4, and each step needs the right thing.

* **Heat.** Cooking meat and vegetables from Player Crafting needs a **heat source** close by, such as a campfire or a fire you built. A recipe that needs a cookpot needs a cookpot.
* **Fire-based magic.** If you have no fire to hand, a fire spell or fire staff can stand in.
* **Batch cooking.** Recipes cook several pieces of meat or fish at once, and make stews and soups in bulk, so cooking a mammoth no longer means a hundred trips to the menu.
* **Salt water.** Bottles of salt water can be boiled over an open flame. A waterskin still needs a cookpot, because the leather would burn.
* **Cooking with Fire.** Raw food dropped on the ground and hit by fire turns into its cooked version.
* **Cooking menu.** Meals, drinks and ingredients are sorted into clear categories, so alcohol sits under Drink and dishes under their own headings.

### Brewing

Brewing stations replace the Flora Mead barrel from R3.

* **Brewer.** The Brewer mod adds brewing stations, which you will find in player homes and in inns and shops that you can use freely. You can brew beer, ale, wine, mead and other drinks that you could only buy before, and the recipes use simple ingredients.
* **Skooma.** You can brew skooma at a brewing station too, with Moon Sugar.
* **Bottles.** Each drink needs an empty bottle or a flagon. See [Vessels](#vessels).

### Vessels

Food and drink now come in something.

* **Bowls and plates.** Stews, soups and similar foods need a **Wooden Bowl**, and full meals cooked in a cookpot need a **Wooden Plate**. You get the vessel back when you eat. Raw food never needs one.
* **Bottles and flagons.** Brewed drinks need an **empty bottle**, and teas and flagon drinks need a **Flagon**. Skooma comes in **Glass Skooma Vials**. Drink it and you get the empty back.
* **Made ingredients.** Ingredients that you prepare yourself, like salt, need a bowl too.
* **Milking cows.** Milking a cow needs an empty bottle, which the milk fills. You get one milk, and a cow can be milked again after a day.
* **Collecting eggs.** You can collect an egg from a chicken, once a day per chicken.
* **Prompts.** Looking at a cow or chicken shows what you can do, such as "Milk", "Milk (needs an empty bottle)", "Milked recently", "Collect Egg" or "Laid recently", and both play an animation.
* **Where to get them.** Bowls and plates are made from wood. Flagons and vials are crafted at the forge. Merchants and innkeepers sell flagons, general merchants sell empty bottles, and fences and skooma dealers sell vials.

{: .note}
> The forge makes things *from* ingots and glass, and the smelter makes the ingots. Flagons and vials are forge recipes, and glass bottles are too.

### Alchemy

Potions are no longer free to bottle.

* **Empty Potion Bottles.** Brewing a potion or poison at an alchemy station uses one **Empty Potion Bottle**. This covers the alchemy table and the portable Mortar and Pestle.
* **No bottle, no brew.** Without a bottle the station will not let you brew.
* **Bottles come back.** Drinking a potion or applying a poison gives the bottle back.
* **Getting bottles.** Make them at the forge like Glass Bottles, convert Glass Bottles one for one at the forge, or buy them from any apothecary, who stock five.
* **Hunterborn liquids.** Extracting blood or venom from a carcass fills a bottle, and so do acids. Without a bottle the liquid is lost.
* **Skill progress.** Alchemy experience scales with your Alchemy level, so a seasoned alchemist progresses faster than a beginner. Levelling feels more even across all skill levels, and getting to 100 takes less grinding.
* **Less character level from Alchemy.** Raising Alchemy contributes 60% less to your character level. You can grind it without levelling too fast, and a new character who takes Alchemy from 0 to 100 ends up around level 10 instead of 17.
* **Cheaper mixtures.** The value of Requiem's alchemy effects is halved, so a potion you brew is worth roughly half of a shop-bought potion of the same strength. This stops potion making becoming a source of absurd wealth.
  * **Most effects are worth half.** This covers Fortify, Resist, Weakness, Frenzy, Fear, Invisibility, Paralysis, Lingering Damage, Waterbreathing and the other Requiem alchemy effects. Shop-bought potions keep the price they had, so the gap between brewing and buying opens up.
  * **Some effects are left alone.** Restore and Damage Health, Magicka and Stamina, Cleansing, Cure Disease, Cure Poison and the slow "complete" restore effects keep their value. Brewed Restore and Damage potions were already worth well under half of a bought one, so they needed no cut.
  * **Hunterborn's own effects are not changed.**
* **Impure mixtures.** Impurities in a potion or poison now subtract from its value instead of adding to it, so making them earns little experience or gold.
* **Rounded potency.** For magnitude effects, anything above 25 is rounded to the nearest multiple of 5. For duration effects, anything above 15 seconds is rounded to the nearest multiple of 5. This stops your inventory filling with many near-identical potions as you level.
* **Ingredient effects.** Ingredient effect values are adjusted from vanilla.
* **Perks.** Alchemy perk bonuses are reduced to match Requiem 6.
* **Spell Research solutions and elixirs.** The alchemy side of Spell Research is renamed so the names follow the potion tiers (Diluted, Weak, Mild, Strong, Potent, Concentrated).
  * **Solutions** are called things like *Alchemical Solution of Acid (Diluted)* instead of the old obscure names such as *Rellers ry Molag sa Haelia*.
  * **Elixirs** carry a descriptive word for their effect, such as *Concentrated Glowing Elixir*, so two elixirs of the same tier no longer look identical.
  * **Solution values** are cut at the top four tiers so they can't be used to farm gold:

  | Tier | Was | Now |
  |---|---|---|
  | Mild | 10 | 6 |
  | Strong | 35 | 10 |
  | Potent | 130 | 13 |
  | Concentrated | 500 | 50 |

* **No crafting XP from processed ingredients.** Ingredients made from Scrimshaw Expanded, such as powdered mammoth tusk, give no crafting experience. Salt already did not.

{: .tip}
> Keep a few spare bottles in your pack before a hunting trip.

### Crafting menus

The crafting menus are easier to use in R4.

* **C.O.C.K.S.** The Constructible Object Custom Keyword System sorts recipes into categories, and it works with I4, so recipes carry icons as well. Weapons and armour are split into several smaller groups, and cooking has its own sub-categories, so alcohol sits under Drink and dishes under their own headings.
* **Alchemy workbench.** The alchemy workbench works with I4 too.
* **Clean Crafting.** A recipe is hidden unless you have at least one of the ingredients it needs, so you only see what you can start making.
* **No crafting in combat.** Crafting stations can't be used while you are in combat.

### Crafting extras

* **Building glass.** You can make building glass from raw materials at the forge, from Malachite and Salt, with the Glass perk.
* **Firewood.** Chopping a tree gives four pieces of firewood instead of two.
* **Mining and chopping are unlimited.** There is no cap on how much ore or wood you can gather. You can let time pass while you work, so you could mine or chop for 8 hours a day if you wanted to.
* **Camping.** Simple Campfire Additions adds the camp stations that were missing, such as wood chopping blocks, and Non-Exploitable Torches stops you resetting a torch's burn time by dropping it and picking it up again.

---

## Combat

R4 adds a set of mods to balance combat, especially **sneak** and **archery**, which Requiem leaves behind one-handed and two-handed play, and a number of general fixes that make fights fairer and less buggy. The full list is on the [Mod Changes](https://wiki.wildlandermod.com/14ModlistVersions/R4-Release-Notes-Mod-Changes/) page.

### Sneak and stealth

* **Stealth skills reworked.** Sneak, Lockpicking and Pickpocket give more useful bonuses. Light Steps, for example, raises your movement speed while sneaking. The Assassination perks let you sneak attack targets that are immune to it, so a sneak build stays viable late in the game, and pickpocketing has a generous chance to succeed so you do not need to save-scum.
* **Sneak attack immunity stays, but can be overcome.** Requiem's immunity is not removed. There are now ways to get around it.
* **No superhuman senses.** Enemies no longer sidestep arrows and spells they cannot see coming, so a lined-up assassination is not spoiled by a lucky dodge.
* **Detection that makes sense.** You are no longer spotted at once after a stealth kill. NPCs notice lantern lights like any other light, and anything you drop or throw makes noise.
* **Weather and time of day matter.** In snow, NPCs see much less, in rain their hearing is badly reduced, in clear weather they see further, and at night their sight is reduced while their hearing improves a little. Pick your moment.
* **Put out the lights.** Candles and lanterns can be extinguished and relit, by hand or with magic, so you can make your own darkness. Exposed candles also go out in the rain.
* **Caught pickpocketing.** In vanilla, being caught pickpocketing someone stops you pickpocketing them ever again. That is fixed.
* **Smoother sneaking.** Pressing sprint takes you out of sneak. Drawing a weapon or shouting while sneaking or sprinting no longer gives the wrong movement speed, and the camera stutter when sneaking diagonally is gone.

### Archery

* **Marksman is a real offensive skill.** Archery is no longer an afterthought next to one-handed and two-handed.
* **Archery and sneak balance.** Enemy regeneration and resistances were tuned so that archers and sneak builds can win a fight, and a few enemy resistances were adjusted.
* **Aiming a bow has consequences.** NPCs react to a drawn bow or crossbow. They may complain, flee, attack, or report you to the guards.

### Melee and general combat

* **Exhaustion matters to enemies too.** Enemies cannot block or bash when they are out of stamina, and the endless blocking and over-defensive behaviour some NPCs showed is fixed.
* **Poisons and diseases can be blocked** with a shield, a weapon or a ward spell.
* **Dual wielding.** Parrying works with two weapons, and the double attack bug is fixed.
* **Weapon speed and bashing.** Attack speeds are applied consistently, the bash bug that cost a weapon its damage is fixed, and you no longer slide across the ground when you attack while moving slowly.
* **Equipment wears out.** Weapons and armour degrade as you attack and take hits, and may be randomly tempered. Widgets show the condition of what you carry. Weapons and armour can break, and a broken piece can no longer be used until it is repaired. Tempering your gear in the field counters the wear, and Repair Kit - Portable Tempering lets you temper armour and weapons anywhere. It does not temper as well as a proper station, and each kit has limited uses. This replaces the flawed Item Durability mod, so it no longer breaks your equipment groups, and everything is set in game rather than through an ini file.
* **Bows don't break.** Requiem's Breakable keyword is removed from all weapons, so bows no longer break when they hit.
* **Weapon stats in the menu.** You can see a weapon's critical damage, speed, stagger and reach, and, more importantly, its durability.
* **Fights that end properly.** NPCs stuck in combat are released, the combat music can be switched off, enemies do not attack while the game is still loading, and magic effects stagger targets in the right direction.

### Disarm overhaul

Disarm effects, such as Disarming Bash, shouts, riposte and trick shot, no longer strip you of weapons at random. Every disarm is **one roll**, and **your build decides how often you keep your grip**. It works the same for you and for the enemies you face.

**Your chance to resist**

| Source | Chance to resist |
|--------|-----------------:|
| Everyone | 5% |
| Improved Blocking | +10% |
| Experienced Blocking | +10% |
| Strong Grip | +10% |
| Powerful Bashes | +10% |
| Your Block skill, **only while actually blocking** | +1% per 2 skill, up to 50% |
| Unstoppable Charge | **Cannot be disarmed** |

Without Unstoppable Charge, nobody resists more than 95% of the time.

**What happens when you lose the roll**

* Every weapon, staff and shield in your hands is **unequipped**. Nothing is taken from you or dropped, so it is all still in your pack, ready to equip again.
* You are **staggered**, so a disarm costs you a moment as well as your weapon.
* You **cannot be disarmed again for 5 seconds**, so a single bad moment cannot chain into losing everything.

**Exhaustion.** Out of stamina, creatures such as wolves and mudcrabs can knock your weapon out of your hands. They roll like everything else, and the 5 second pause stops them doing it over and over.

{: .tip}
> Block when a disarm is coming and keep your block perks up. Strong Grip and Powerful Bashes help even when you are not blocking, and Unstoppable Charge ends the worry altogether.

{: .note}
> The perk descriptions for Improved Blocking, Experienced Blocking, Strong Grip and Powerful Bashes now say "+10% increased chance of resisting Disarm". Unstoppable Charge says you can no longer be disarmed.

---

## Magic

R4 adds depth to magic with research, better wards, new spell behaviour and a faster, steadier casting system.

* **Spell Research.** Spells are learned by research, and R4 adds to it. **Spell Composing** gives you a menu to research spells and crafts the theses you need. The **Experience Book** shows how far you have progressed. **Intuition** lets you study a thesis to find out whether it can make a spell you do not have yet, or recycle it into parchment. The **Convenience Add-On** fades the screen to black while time passes during study, writes messages in the first person, and lets the alembic give alchemy experience. A **Synthesizer** brings in spells from many other mods, spell merchants sell research supplies, and some NPCs have a thesis of their own.
* **More scrolls.** Scrolls Expansion adds scrolls for many useful spells that had none, such as summons, bound weapons, Blur, Knock III and the sun spells, and they are part of Spell Research. Mythic Bound Weapons are silver, like bound arrows.
* **Learning spells.** Improved Spell Learning lets you see a tome's strength before you take it, so there is no more saving and reloading, and it removes the cap on how many spells you can take.
* **Wards.** Wards behave like real shields. They block melee attacks, arrows, shouts, diseases and cloak effects, can reflect projectile spells, and show a ward power meter on the HUD. They give Restoration experience for blocking, and they work for NPCs as well as for you.
* **Casting speed.** Spells cast faster as you master each school, so a seasoned mage is quicker than a beginner. NPCs can benefit too.
* **Paralysis and invisibility.** Paralysis spells freeze their target in place instead of toppling it. Invisibility looks as it should, and your blood splatter and arrows turn invisible too.
* **Summons and the dead.** You can tell summons to wait, follow, dismiss or trade, dress reanimated zombies and summons like followers, and they sneak with you. Thralls are no longer lost when you fast travel, decapitated corpses can be reanimated, and the raising animation is quicker.
* **Atronachs.** Hitting an atronach with a spell or enchanted weapon of its own element heals it.
* **Soul trapping.** YASTM replaces GIST with a faster soul trap manager that fixes most soul trap problems.
* **Enchanting.** Enchantments are 20% stronger on gold jewellery set with gems, and the Arcane Disenchanter removes an enchantment while keeping an item's tempering. The court wizards in Whiterun, Solitude, Windhelm, Riften and Markarth, and the College of Winterhold, have a staff enchanter.
* **Stronger basic enchantments.** Enchantments you make yourself can now match the peerless items in the game. At 100 Enchanting you can make a +30% Fortify Marksman enchantment, where vanilla Requiem tops out at +21%. Lesser enchantments, such as Fortify Health Regeneration and the damage Magicka enchantments, have better magnitudes, and special artifacts are untouched. This makes enchanting useful without having to rely on Daedric artifacts. Spell Breaking is weaker: it can only dispel a target with less than 400 Magicka, or has a 35% chance to dispel one.
* **Fixes.** Magic Fixes and Tweaks, the Dual Casting Fix and the Magic Leveling Fix tidy up many small problems.
* **Resistances apply to enemy environmental spells and shouts.** The Mistmen were corrected to match Requiem 6, and the same fix now covers the environmental spells and shouts of draugr, dragons and the afflicted, so none of them ignore your resistances any more.

---

## Hunting and fishing

Hunterborn, the Fishing Creation Club content and fishing anywhere there is water were already part of R3. R4 builds on them.

### Hunting

* **More to craft.** Scrimshaw Expanded adds more to craft from the parts you collect, including armour and weapons in Crude, Good and Superlative qualities.
* **Selling your catch.** You can sell carcasses by talking to people, and NPCs react to what you carry.
* **Hunters know where the dens are.** Pay a hunter or fisherman for the information and they will mark an animal den on your map. The quest ends when you kill its boss.
* **What hunters sell.** Hunters and fishermen sell fish, more animal parts and some Hunterborn meat and parts, so there is somewhere to sell what you gather.
* **Hunterborn balance.** Hunterborn's spells, magic effects, enchantments and NPCs had a balance pass. Carved bone magnitudes are halved, the Amulet of Beaver Moon, Amulet of Buck Moon and Smooth Ring were nerfed, and Lavender Tea and the Julianos carved bone no longer work with an Atronach stone. The NPCs it adds have Requiem perks.
* **Bestiary.** The Dragonborn's Bestiary lists the loot from Hunterborn for each creature, instead of the vanilla loot.
* **Hanging game.** A carcass you harvest from a hook or rack disappears until it respawns, and a taken coin purse no longer leaves something to bump into.

### Fishing

* **Animations.** Fishing has third-person animations, and in first person you can move the camera. Around 200 new lines of dialogue improve the fishing quest, and some fishermen, such as Brutius in Morthal and Klimmek in Ivarstead, fish with new animations of their own.
* **Your catch.** You can examine, zoom and rotate a fish before deciding whether to keep it.
* **Hitting fish.** Hit a fish with a blade, an arrow, a spell or a shout, and it floats up dead.
* **Fishing rods.** The fishing rods that stand around the world can be taken, except those on the Diverse Catches fish racks, which are part of the rack.
* **Guards.** Guards leave you alone while you fish inside a city.
* **Fish on display.** Salmon can hang in inns and kitchens, and the fish racks hold a variety of catches.
* **Shops.** Vendors can sell food, ingredients, clothing, rings and fishing rods from the Fishing content.

---

## Animations

R4 moves animations to **Open Animation Replacer (OAR)** and the **Pandora** behaviour engine, replacing Dynamic Animation Replacer (DAR) and Nemesis. OAR adds features that animators asked for and DAR could not offer, and Pandora is a lighter engine with faster patching.

* **Melee.** New one-handed attacks and stances, two-handed high stances with normal and power attacks, greatsword sneak and sprint attacks, dual wield sneak thrusts, and unarmed attacks.
* **Archery and crossbows.** New animations for drawing, aiming and releasing, and for sneaking with a bow or crossbow, including the walk and run in all eight directions.
* **Magic.** New animations for equipping and swapping spells, for moving and aiming with them, and for casting with either hand or both, including sneak magic.
* **Drawing weapons.** Complete draw and sheathe animations for many weapon and hand combinations, including left-hand weapons and staves.
* **Living NPCs.** NPCs have more idle variants, so followers no longer move in sync, and dialogue gestures that depend on their armour, personality and role. Merchants, tavern workers and your followers gesture in a friendlier way, and NPCs that search for you use search animations that match the weapon they carry. This is the expression work in the highlights.
* **Interactions.** With your hands free, activating things in the world plays a short animation.

---

## Horses and travel

R4 modernises riding and replaces Immersive Horses with **HorsePower** and **Simplest Horses**.

* **Riding.** HorsePower adds directional animations for walking, trotting, running, sprinting, swimming, jumping and landing, and in-place turning. The long-standing horse sliding bug is fixed, jumps are instant with better momentum, and you can swim at a sprint. You can chain follow-up attacks from horseback, including power attacks. Horses ragdoll when hit by a spell or shout, take less fall damage, and have the jump and landing sounds they were missing.
* **Looking after your horse.** You can pet your horse, and it looks at you when you dismount.
* **Managing mounts.** Simplest Horses uses one hotkey, H by default. Aim at your horse and press it to open the saddlebag, or press it while aiming elsewhere to tell your horse to wait or follow. You can see how much your mount is carrying, and a Horse Stamina HUD shows how tired it is.
* **Fixes.** Your horse can sprint again when you are out of stamina, and fixes cover horse jumps and saving and loading while mounted.
* **Fares.** Carriage fares now depend on the distance, on obstacles on the route such as bandit forts near the road, and on how the civil war is going, and they drop when you clear the obstacles. Carriage drivers talk to you as you walk by, and the stable options are voiced.

---

## Weather and clothing

Frostfall, Campfire and the Winter Is Coming cloaks were already part of R3. R4 makes the people around you dress for the weather and gives your gear a believable warmth.

* **NPCs dress for the weather.** Nearby NPCs put on rain gear in wet weather and snow gear during snowfall, and take it off again when they go indoors. Cloth cloaks and hoods are for rain, fur is for snow, and scarves and gaiters are for snow. Cloaks, hoods and scarves each have their own chance, every NPC keeps the same choices, and they change at different moments so a street does not change all at once.
* **Cold regions.** NPCs in Winterhold, The Pale and Eastmarch can wear snow cloaks outdoors even under a clear sky.
* **Warmth and coverage.** Most armour now has its own Frostfall warmth and coverage rating, worked out from its weight, class, armour rating, material and type, and shown on the item card. Insulated armour is warmer, plate gives more coverage, and mail and exposed armour give less. Hoods, scarves and cloaks count too, and layering them gives a small bonus.
* **Warmth that matters.** A warmth tweak makes warm clothes really extend how long you survive in the cold, and a fix stops accessories being counted as zero warmth.
* **Hoods.** You and NPCs lower hoods depending on where you are.

---

## Gear

### Armour and weapon standardisation

Armour and weapons from different mods, and the enchanted and variant versions of a set, did not always agree with each other. In R4 every piece was checked against the Wildlander gear sheets, and anything that did not match was corrected.

* **Armour.** The standard numbers for every set are on the new [Armor by Material](https://wiki.wildlandermod.com/07-GearAnalysis/Armor-By-Material/) page. About 780 pieces, shields included, were brought into line on **armour rating, weight and gold value**. Most were enchanted and variant versions of a set, which did not always match the plain piece they came from.
* **Weapons.** About 85 weapons were corrected on whichever of **damage, critical damage, speed, reach, stagger, weight and value** differed. Weapons that already matched were left alone. Every material has its own table on the new [Weapons by Material](https://wiki.wildlandermod.com/07-GearAnalysis/Weapons-By-Material/) page.
* **Unique and artifact gear is handled separately.** Special sets are not forced onto the standard table automatically.

---

## Character and difficulty

### Difficulty choice

At the start of a new game you choose **Easy** or **Standard**. You can change it later from the Wildlander MCM or its hotkey.

| Setting | Damage taken | Frostfall exposure |
|---------|-------------:|-------------------:|
| Easy | 25% | 0.6x |
| Standard | 100% | 0.9x |

{: .note}
> Requiem's own difficulty slider is not used for this. The setting is applied each time you load a game.

### Character creation

You no longer have to take everything the creation menus offer.

* **Skills.** You don't have to pick all six background skills. You can choose fewer, down to none, and the menu shows how many are left. If you finish with skills left, it asks you to confirm.
* **Birthsign.** The birthsign menu has a **None** option, so you can start without a standing stone and pick one later in the world if you want.

### Training and survival

* **Training has a ceiling.** Train and Study stops at skill level 80, so you can't max every combat skill from books.
* **Ignoring your needs is fatal.** SunHelm deaths are on, so going without food, water or sleep for too long can kill you. Without them, you could research all five schools of magic in one sitting without eating, drinking or sleeping, and be stuck with a research penalty that grows too fast to clear.

### Vampirism

Vampires are less punished in R4. The changes come from the *S.L.A.V.E. (Slightly Less Annoying Vampire Experience)* tweaks, now part of Wildlander, and follow the vampire design of Requiem 6. The full mechanics are on the [Vampirism](https://wiki.wildlandermod.com/08-SkillAnalysis/Vampirism/) page.

* **Longer day.** Sunlight hurts from 6am to 6pm instead of 5am to 7pm. That is two extra safe hours, and an extra evening hour to talk to NPCs and finish quests.
* **Slower hunger.** You move up a hunger stage every 6 hours instead of 4.8, so stages 1 to 4 take a whole day. A night in a friend's house no longer ends with everyone hostile.
* **Gentler start.** A new vampire starts at stage 3, not stage 4, so you have 6 hours to find your first meal.
* **Searing Sun.** No more instant death outdoors. Sunlight now deals continuous damage to Health, Stamina and Magicka that grows with each stage (10, 15, 20 and 25 per second at full sun), is reduced by weather and halved at dawn and dusk.

{: .note}
> The night bonuses of Vampire Strength now follow the new hours, 6pm to 6am.

---

## Graphics

### Community Shaders and PBR

R4 replaces ENB with **Community Shaders**, and moves the world's textures to **PBR**.

* **Community Shaders.** A free, open-source rendering framework that works through SKSE as a modern, modular alternative to ENB. Rather than replacing the whole post-processing pipeline as ENB does, it improves Skyrim's own shaders with bug fixes and modern techniques, often with better performance than vanilla. Its settings are in game, and you can open the menu with the End key.
* **Add-ons.** R4 uses the Community Shaders add-ons for upscaling (DLSS and FSR, with frame generation), Skylighting and screen space global illumination for ambient occlusion and indirect light, HDR output, terrain blending and terrain variation, wetness effects, and grass optimisations that cut the cost of dense grass.
* **Lights.** CS Light and the Tiny Light Placer Hub place real lights on candles, lanterns, fires, windows and many other objects.
* **PBR textures.** PBR is a Community Shaders feature that gives textures physical properties, so light glints off snow, metal and glass, shadows are more detailed and surfaces have real depth. Vanilla PBR AIO covers most of the vanilla world, and landscapes, rocks, trees, armour, architecture, cities and the new town mods use PBR or parallax versions.
* **PGLite.** PGLite is the runtime version of PGPatcher, also known as ParallaxGen. It patches meshes for whichever material each texture uses, so retextures from different mods work together. It does this in game as meshes load, so there is no separate patcher to run, and the first launch is the slowest while it builds its cache.

---

## Interface

### SkyUI 6, I4, Aura's Inventory Tweaks and Needs Widget AIO

R4 moves the interface to **SkyUI 6**, with **Inventory Interface Information Injector (I4)**, **Aura's Inventory Tweaks** and **Needs Widget AIO** on top, so items are easier to tell apart and find, and your needs are easier to read.

* **SkyUI 6.** This is the community update of SkyUI, made with doodlum, that combines years of community fixes while keeping SkyUI's original design. It works with every version of Skyrim Special Edition from 1.5 to the latest, including GOG, and detects the version itself. It stays compatible with mods built for SkyUI 5.2 SE, and supports 32:9, 21:9 and 4:3 screens automatically. Many fixes that used to be separate mods are now built in, such as the ghost item fix, the flashing savegames fix, the 3D item offset fix and the survival mode integration, so R4 no longer needs those separate mods. It also adds improved favourites icons and colours, an Installed Content menu that mods can use for in-game information, search that works with special characters, and wider menu support. Mods that replace SkyUI menus need to support the new aspect ratios, and the survival interface's equipped-items-on-top option was patched for SkyUI 6. [Read the announcement](https://www.nexusmods.com/news/15472) for the full list.
* **Made possible by SkyUI 6.** SkyUI 6 lets R4 use the **Navigation Bar for SkyUI**, which connects the menus so you can move between them without closing them, **The Dragonborn's Bestiary**, an in-game bestiary with entries for the creatures of Skyrim, its DLC and Creation Club content, with add-ons for creatures from mods, and **Photo Mode**, for taking snapshots of your adventures.
* **I4 icons.** Items carry icons for their type, with custom icon sets for weapons, armour and shouts, and icons for diseases and spell tomes by school. Wildlander's own items, such as the Empty Potion Bottle, have icons too.
* **Aura's Inventory Tweaks.** This builds on SkyUI and I4 to make inventories prettier and better organised. Items and spells are sorted into finer categories, with icons, icon colours and types so you can tell them apart at a glance, and over 100 new icons. Spells gain **Type** (such as Fire, Heal or Reanimate) and **Class** (such as Druid, Holy or Necromancy) columns. Inventories use a curated sort that puts the best and most important items first, and equipped items and unread books can be pinned to the top. New columns, which you switch on from the gear button beside the search bar, show details such as weapon speed, reach and stagger, base armour and warmth, and what food restores. [Read the mod page](https://www.nexusmods.com/skyrimspecialedition/mods/68557) for the full list.
* **Item descriptions.** Legible Item Descriptions keeps long descriptions readable instead of shrinking them.
* **Camera.** The Smoothcam preset has had a tuning pass, and swapping shoulders is on Right Ctrl, so alt-tabbing no longer swaps your camera.
* **Shield on your back.** Simple Dual Sheath shows your shield on your back by default.
* **Needs Widget AIO.** Your needs show as icons on the HUD in one widget with one menu, whichever survival mods supply them. Hunger, thirst, cold, wetness, fatigue, disease and encumbrance are all there, along with wounds, injuries, lantern fuel and light level. A need you have no mod for shows no icon and leaves no gap.

---

## NPCs

### Perks and followers

Requiem gives NPCs perks, but many of the characters you meet and recruit had perks that did not fit them: missing prerequisites, perks that ignored the spells and weapons they carry, or none at all. In R4 each character was reviewed, and their skills were adjusted to match their perks.

* **Followers.** Every follower's perks, spells, gear and combat style were reviewed. The specifics for each one are on the [Followers and Mercenaries](https://wiki.wildlandermod.com/04WildlanderWorld/7-Available-Followers/) page. This is the follower overhaul in the highlights.
* **Follower framework.** Follower Live Package is gone, replaced by Nether's Follower Framework. Instead of a flat daily wage, followers now take a percentage of your loot.
* **Leaders and named enemies.** Civil war leaders, Sovngarde heroes and the named enemies you fight carry perks and combat styles that match their reputation.
* **Townsfolk.** Trainers and townspeople hold a weapon of the type they teach, with the perks and combat style to use it.
* **Creatures.** Trolls and hounds gained unarmed damage perks, and armoured trolls resist poison.
* **Everyone else.** Hostile random encounters and the witch, hagraven and Thalmor mage and archer templates were given appropriate perks. NPCs from the added mods that came with no perks at all now get the class perks for their class.

### Lucien

**Lucien** is a new, fully voiced Imperial follower, added because he won the Patreon poll. He has over 5,000 lines of lore-friendly dialogue. He arrives in Skyrim as a cowardly scholar, and gradually gains strength and confidence by your side until he grows into a hero in his own right.

* **Requiem ready.** A Requiem patch gives him perks that fit the way he grows.
* **A place to rest.** Room markers for Dumzbthar give him somewhere to stay when you are not travelling together.

### High Poly Head NPCs

R4 no longer relies on a face discoloration fix. Every High Poly Head NPC now has its face generated for the game, so faces appear correctly without a workaround.

### NPC behaviour

R3 already made NPCs notice more and talk less like robots (AI Overhaul, Realistic AI Detection, Suspicious City Guards, Guard and Relationship Dialogue Overhauls). R4 adds smarter fighting, reactions to what you do, and a few routines of its own.

* **Enemies that take cover.** When you get somewhere they cannot reach, enemies without ranged attacks no longer stand around waiting to be shot. They look for cover to break line of sight, move around while they are in it, and relocate as soon as they notice you could shoot them from where you are. They call out to each other with voiced lines such as "Take cover!", and they start the fight as soon as they see you drawing a bow or spell on them.
* **Dodging takes time.** Enemies still dodge arrows and spells, but no longer sidestep instantly, so a shot you have lined up can still land.
* **Aiming at people.** Aim a bow or crossbow at an NPC and they react. Timid people complain and run, braver ones draw a weapon, and if you keep aiming for 10 seconds without a fight you earn a bounty. Followers, friends, people already fighting you and anyone who cannot see you do not react.
* **Magic gets noticed.** NPCs react when they see you use necromancy, when you turn invisible and when you frenzy someone. The invisibility and frenzy reactions use about 400 voiced lines spliced from the base game. Mages and others who would know about illusion are not surprised, and a frenzied NPC may hallucinate monsters or go berserk.
* **Guards with a long memory.** After a guard says "Wait... I know you", they stop and talk to you. If you try to walk away from that conversation, they attack. Keep clear of guards after a crime.
* **Heal your followers.** Press the activate key on a downed follower to heal them, a patch covers followers stuck in bleedout.
* **Followers use potions.** NPCs use Potions has been upgraded to 4.2.1, so followers and allies drink the potions and eat the food you give them, and NPCs use poisons on their weapons. Horses no longer drink your health and stamina potions.
* **NPCs haggle.** Bartering looks at the merchant's Speech as well as yours. A shopkeeper much better at Speech than you charges more and pays less. If you are far better than them, you get better deals. The usual limits on buying and selling prices are lifted.
* **Amulets of Mara.** Some NPCs you can marry wear an Amulet of Mara. Ask one who likes you whether they are interested, without buying an amulet yourself.

---

## Towns and villages

R4 rebuilds how towns and villages work. Earlier releases relied on the heavy **Dawn of Skyrim** and **JK's** city overhauls and on the **Expanded Cities and Towns (ETaC)** overhauls, whose voice acting was poor. Together they caused cell conflicts, NPC problems and slowdowns. R4 replaces them with a set of lighter mods, one for each town or village, with a patch of Wildlander's own for each.

* **One mod and one patch per place.** Each town or village has its own mod and its own Wildlander patch, so a place can be removed or replaced without breaking the others. Examples are Morthal, Dawnstar, Falkreath, Rorikstead, Ivarstead, Dragon Bridge, Winterhold, Karthwasten, Shor's Stone and Kynesgrove.
* **Smaller places too.** Skaal Village, Tel Mithryn, the orc strongholds, Fort Dawnguard, the outlaw refuges and several farms and mills are covered the same way.
* **Shops that work.** Shopkeepers and their families stay with their shops, shops open when they should, and every shop is stocked for its trade. See [Merchant stock](#merchant-stock).
* **Things belong to someone.** Loose items in homes and shops have owners, so taking them counts as stealing. Farm crops belong to the farm, so picking them without permission counts as stealing. The faction steal setting from earlier releases, which let you take an owner's things for free when the owner was in another cell, is turned off.
* **Wells and water.** Wells have a working bucket, so you can refill your water from them.
* **Thieves Guild work.** Shops in the new towns can be Thieves Guild jobs, with a ledger and a strongbox to find.
* **Tavern games.** You can play mini games in any tavern, with a top-down camera: a lottery whose prizes include spell tomes, potions, gold and a voucher for three free nights at any inn, the card game Battle of Heroes, and the dice games Dice Jack and Prophet's Dice. You and your opponent each need at least ten gold, and children and beggars will not play.

---

## Jobs and religion

### Jobs

Work is now part of the world.

* **Jobs Overhaul.** You can be employed by many businesses to earn gold and rewards. The jobs are acolyte, alchemist, blacksmith, caretaker, court wizard, farm hand, ferryman, fletcher, guard, innkeeper, librarian, lumberjack, miner, pawnbroker, stable hand, stall merchant and tailor. Ask a potential employer at their usual workplace whether they need help. Jobs replace handing in crops, ore and wood, so you can help farmers, miners and lumberjacks without stealing their goods and selling them back.
* **Missives.** Missive boards in towns, cities and villages offer many more quests, and several bugs are fixed, including rewards and bounties that now take the value of the item into account. Missives for the Bad Guys adds boards at the outlaw refuges, with contraband deliveries, dead drops, skooma trafficking, theft, murder, pickpocketing, intelligence gathering, debt collection and corpse robbery.
* **Missives and thaneship.** The people you complete Missives quests for count towards the favours needed for a thaneship, and a board that is still filling tells you so instead of looking broken.
* **Thieves Guild.** You can pay off your bounty from any hold to Tonilia for a small premium, and holds claimed by the Thieves Guild no longer come up too often, so the questline finishes more reliably.

### Religion

**Gods and Worship** gives the Divines and Daedra a real presence. All nine Divines and sixteen Daedra have their own personalities, and praying at shrines, finishing quests, stealing or murdering all change how much they like you. Devout worship brings real rewards. A voiced dialogue add-on gives it voices.

---

## Trade

### Merchant stock

Shops in the new town and village mods carry whatever their author gave them. Some stalls were empty or sold the wrong things, and a few carried far more than any shop should. In R4 each kind of trader is stocked to the same standard as a comparable shop in the base game and Requiem.

* **By trade.** Apothecaries, blacksmiths, booksellers, farmers, fishermen, fletchers, general merchants, hunters, innkeepers, jewellers, lumberjacks, tailors, spell vendors, and pottery and rug sellers each get the stock that suits their trade.
* **Nothing is taken away.** A shop only gains what it is missing, so the wares its own mod gave it stay. Stock refills after a restock like any other trader.
* **General stores** are always stocked with survival equipment: lanterns and Lantern Fuel, torches, soap, salt, a woodcutter's axe and a pickaxe, a bag to carry it all in (a backpack, satchel or pouch), plus empty bottles and flagons.
* **Innkeepers** sell food, drink and flagons, and **apothecaries** sell empty potion bottles. See [Alchemy](#alchemy) and [Vessels](#vessels).
* **Hunters** buy and sell animal parts, fish and the parts of hawks and trolls, so you can sell what you gather with Hunterborn.
* **Fences** no longer carry hundreds of items. Each now holds about fifteen, a mix of jewellery, gems, lockpicks, poisons and ingots, plus skooma vials.
* **No inventory reset.** Vendor stock can no longer be reset by reloading the game after hitting a merchant.
* **Tempering and enchanting cost real money.** Smiths and enchanters charge more than buying the materials and crafting it yourself, so they don't work for free. Honed Metal wasn't loading Wildlander's higher prices, and now it does.
* **Treasure in shops and homes.** Town mods often left far more gold and gear in their containers than Requiem places anywhere else. Those fixed hoards were removed and replaced with a modest, fitting refill.

{: .tip}
> If a shop you know sells something different from before, check what it specialises in. A blacksmith now stocks a smith's wares rather than a general store's.

---

## Sleeping and homes

R4 makes beds, baths and homes feel more lived in.

### Sleeping

* **Waking up.** Sleeping NPCs react when they are woken, keep breathing while they sleep, and get in and out of bed quickly. A sleeping enemy now gets up to fight instead of letting you kill them in their bed.
* **Nightwear.** NPCs sleep in nightwear and take off all their armour pieces. This also ends the exploit where an NPC re-equipped armour you had stolen from them while they slept. Simple Night Robes adds a range of sleepwear.
* **Blankets and bedrolls.** You and NPCs use a blanket or get inside a bedroll when you sleep.
* **Naps.** You can sleep on a chair when there is no bed around.
* **Solstheim.** If you sleep on Solstheim you wake at the nearest All-Maker Stone, so you are not sent somewhere random on the island.
* **Renting a room.** The conversation ends as soon as you have paid, so you don't have to tab out.

### Washing

* **Wash basins.** Wash basins work. You can groom yourself or refresh yourself, and cleaning up gives small buffs to Resist Disease and Speechcraft for four hours.
* **Baths.** Hearthfire homes have baths you can use, or you can fill your water bottles from them. The College of Winterhold has a magical bathhouse.
* **Washing off blood.** Rain and water wash blood off you and off your armour and weapons.
* **Brooms.** Use a broom to clean up a physics mess.

### Homes and camps

* **Cooking at inns.** Every inn that had no cookpot now has one, and the Winking Skeever, the Silver-Blood Inn, the Bannered Mare, the Bee and Barb and the Retching Netch have baking ovens.
* **Hearthfire.** You can adopt up to six children, and you can buy lumber without owning a Hearthfire house. Planters are faster and easier to use, the "Item Planted" pop-up no longer pauses the game, and the missing parts and furniture in the building menu are back. The Hearthfire ovens, mead barrels and butter churns come in better regional variants.
* **TNF homes.** All of goatk's TNF homes come together in one remodel, with fixes.
* **Camp storage.** Campfire containers keep the weight of what you put in them, so a barrel or chest is no longer a bottomless stash.

---

## Voices and dialogue

R4 gives more of the world a voice, and trims the voices that grated.

* **New lines for enemies.** Bandits have 500 new spliced lines, and the Forsworn and Thalmor have new lines of their own, so repeated encounters sound less alike. See also [NPC behaviour](#npc-behaviour) for the reactions to what you do.
* **Rejections.** Marriage proposals can be turned down, with voiced replies from "I'm not drunk enough" to "Sorry, we're better off as friends".
* **Followers.** Followers stay silent while you are in dialogue or watching someone else speak. The "follow me" speech option, which did nothing, is removed.
* **Skipping dialogue.** You can skip a line instantly, even in scenes that would not let you before.
* **Dialogue History.** You can look back over your conversations.
* **Scenes.** Several scenes are tidied up. Roggvir's execution has its dialogue restored and no longer drags on, the awkward laughs are gone, and there are small tweaks to the Companions' scenes.
* **Fixes to voices.** Esbern's mismatched lines use his own voice, Erandur's combat lines suit him, Taarie stops criticising your attire after "Fit for a Jarl", male Argonian shouts sound gruffer, and word walls speak in a dragon's voice.
* **Quieter undead.** The repeating zombie and thrall "Uuuh" is gone, thralls are much quieter, and draugr shouts are quieter.

---

## Descriptions

Items, spells and perks tell you what they do.

* **Item descriptions.** Description Framework adds descriptions to items that had none. Wildlander writes them for Spell Research artifacts, solutions, elixirs and theses, Campfire and camping gear, Hunterborn items, food and drink, books and notes, Creation Club items, Holidays gifts and vanilla items. The Repair Kits and Lantern Fuel explain how to use them.
* **Keys.** All 394 keys in the game have a description, including those from add-ons.
* **Long descriptions.** Legible Item Descriptions keeps a long description readable. See [Interface](#skyui-6-i4-auras-inventory-tweaks-and-needs-widget-aio).
* **Spells.** Dynamic Spell Descriptions shows the parts of a spell's description that apply to you.
* **Enchantments.** Enchantments you make yourself show up in the descriptions of special items.
* **Perks.** The text of perks that R4 changed says what they now do, such as the disarm perks.
* **Quest items.** When a quest item can't be removed, the message tells you which quest it belongs to.

---

## Death and gore

R4 improves what happens to the dead, and the mess they leave.

* **Bodies.** Dead NPCs ragdoll properly after a loading screen instead of standing in a pose. Dead animals decay and turn to bones over time, and dragons that die in the air plummet instead of landing first. Hanging carcasses disappear when you harvest them.
* **Looting the dead.** Looting the bodies of someone's own faction while they can see you is a crime, so loot in a city and you get a bounty. No one minds if you loot another faction.
* **Dragging bodies.** Anything you grab adds its weight to your inventory, which ends the trick of stuffing 100 pounds into a dead NPC and dragging them away.
* **Blood.** Blood decals now show on alpha blended meshes, and Community Overlays adds blood stains as one of its many overlays.
* **Reanimation.** There is a new raise dead animation, and thralls are quieter. See [Magic](#magic).
* **Boss deaths.** Miraak now dies properly, so his loot can be taken. A dragon's soul absorption can't get stuck on a dragon you never reach, and there is a cinematic dragon soul absorption.
* **Bleedout.** NPCs stuck in bleedout are released.
* **Executions.** Roggvir's execution scene has its bugs fixed.

---

## Removed features

R3 features that are not in R4, and what takes their place.

* **Crafting toolkits.** The toolkit items from version 1.1 are gone. They were used from the inventory to open crafting and to filter the crafting menu at a workstation or in Player Crafting. In R4 the menus are sorted by the C.O.C.K.S. categories instead, and Clean Crafting hides recipes you have none of the ingredients for. Player Crafting is still there, on the same key, but it is reduced: it only lists items you make yourself, plus roasted food when you are near a cookpot. See [Crafting menus](#crafting-menus).

---

## Acronyms

Mod names in this list are often shortened. These are the ones used on this page.

| Acronym | Stands for | What it does |
|:--|:--|:--|
| AIO | All In One | A mod or patch that bundles several into one. |
| AIT | Aura's Inventory Tweaks | Finer item and spell categories, icons, sorting and columns in the inventory. |
| BOS | Base Object Swapper | Swaps objects in the world as the game loads. |
| CS | Community Shaders | The rendering framework that replaces ENB. |
| C.O.C.K.S. | Constructible Object Custom Keyword System | Sorts recipes into categories in the crafting menus. |
| DAR | Dynamic Animation Replacer | The older animation replacer, replaced by OAR. |
| HPH | High Poly Head | High detail NPC heads. |
| I4 | Inventory Interface Information Injector | Adds icons and information to the inventory. |
| KID | Keyword Item Distributor | Gives keywords to items so other mods can sort them. |
| MCM | Mod Configuration Menu | The in-game settings menu for a mod. |
| NND | NPCs Names Distributor | Shows an NPC's name once you learn it. |
| OAR | Open Animation Replacer | Replaces animations by condition. |
| PBR | Physically Based Rendering | Textures with physical properties, used by Community Shaders. |
| PGLite | PGPatcher Lite | The runtime version of PGPatcher (ParallaxGen). |
| SCROTE | Scripts Carefully Reworked Optimized and Tactfully Enhanced | Script optimisations for better performance. |
| SKSE | Skyrim Script Extender | The extension that most of these mods need. |
| SPID | Spell Perk Item Distributor | Gives spells, perks and items to NPCs. |
| THICC | The Handy Icon Collection Collective | A large set of icons for I4. |

