---
layout: default
title: Weapons
nav_order: 2
description: Weapon types, damage scaling, and comparative analysis.
---

<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.6.1/jquery.min.js"></script>
<script>
$(document).ready(function(){
  initWeaponsFilters();
});

function initWeaponsFilters() {
  document.getElementById('weaponsSearch').addEventListener('keyup', filterWeaponsTable);
  document.getElementById('weaponsClearFilters').addEventListener('click', clearWeaponsFilters);
  filterWeaponsTable();
}

function filterWeaponsTable() {
  const searchTerm = document.getElementById('weaponsSearch').value.toLowerCase();
  
  const table = document.querySelector('.weapons-table table');
  const rows = Array.from(table.querySelectorAll('tbody tr'));
  
  let visibleCount = 0;
  rows.forEach(row => {
    const cells = row.querySelectorAll('td');
    const weaponName = cells[0]?.textContent.toLowerCase() || '';
    
    const isVisible = weaponName.includes(searchTerm);
    row.style.display = isVisible ? '' : 'none';
    if (isVisible) visibleCount++;
  });
  
  updateWeaponsFilterCount(visibleCount, rows.length);
}

function updateWeaponsFilterCount(visible, total) {
  const counter = document.getElementById('weaponsFilterResultCount');
  if (counter) {
    counter.textContent = `Showing ${visible} of ${total} weapons`;
  }
}

function clearWeaponsFilters() {
  document.getElementById('weaponsSearch').value = '';
  filterWeaponsTable();
}
</script>


<a class="btn btn-pink" href="https://docs.google.com/spreadsheets/d/1Xp1LE79R4uHC2yP7KkA2p1sS-l_TkaRAQfdHV4t0aOM/edit#gid=0" target="_blank" rel="noopener noreferrer">Direct link <svg viewBox="0 0 24 24" aria-labelledby="svg-external-link-title" width="1em" height="1em"><use xlink:href="#svg-external-link"></use></svg></a>

Note: Swing speed is defined as the amount of swings the weapon can do in a second,  the higher number the faster the weapon.

<div class="weapons-controls">
  <input type="text" id="weaponsSearch" placeholder="Search weapons by name..." />
  <button id="weaponsClearFilters" onclick="clearWeaponsFilters()">Clear Filters</button>
  <div id="weaponsFilterResultCount" class="filter-result-count-weapons"></div>
</div>

<div class="weapons-table" markdown="1">

| FULL Name | Base Damage (excluding perks) | Value | Weight | Swing Speed | Reach | Damage Per Second (Not including Enchants) |
|--|--|--|--|--|--|--|
| Aegisbane | 114 | 60 | 24 | 0.6 | 0.91 | 68 |
| Aetherium Crest | 48 | 1000 | 0 | 1.3 | 0.49 | 62 |
| Aetherium Staff | 0 | 41880 | 8 | 1 | 1.3 | 0 |
| Akaviri Katana | 66 | 315 | 10 | 1 | 0.7 | 66 |
| Alessandra's Dagger | 24 | 10 | 2 | 1.3 | 0.49 | 31 |
| Alik'ri Fishing Rod | 24 | 75 | 2 | 1.2 | 0.7 | 29 |
| Amren's Family Sword | 42 | 25 | 9 | 1 | 0.7 | 42 |
| Ancient Nord Dagger | 30 | 15 | 3 | 1.3 | 0.49 | 39 |
| Ancient Nord Honed Dagger | 42 | 60 | 3 | 1.3 | 0.49 | 55 |
| Ancient Nordic Battleaxe | 108 | 35 | 22 | 0.7 | 0.91 | 76 |
| Ancient Nordic Dagger | 30 | 5 | 3 | 1.3 | 0.49 | 39 |
| Ancient Nordic Greatsword | 102 | 30 | 18 | 0.75 | 0.91 | 76 |
| Ancient Nordic Hero Battleaxe | 126 | 600 | 20 | 0.7 | 0.91 | 88 |
| Ancient Nordic Hero Dagger | 48 | 110 | 2 | 1.3 | 0.49 | 62 |
| Ancient Nordic Hero Greatsword | 120 | 540 | 16 | 0.75 | 0.91 | 90 |
| Ancient Nordic Hero Heavy Bow | 70 | 200 | 8 | 0.3704 | 1 | 26 |
| Ancient Nordic Hero Heavy Crossbow | 85 | 750 | 24 | 0.4445 | 1 | 38 |
| Ancient Nordic Hero Mace | 78 | 390 | 13 | 0.8 | 0.7 | 62 |
| Ancient Nordic Hero Sword | 66 | 270 | 9 | 1 | 0.7 | 66 |
| Ancient Nordic Hero War Axe | 72 | 330 | 11 | 0.9 | 0.7 | 65 |
| Ancient Nordic Hero Warhammer | 138 | 660 | 24 | 0.6 | 0.91 | 83 |
| Ancient Nordic Honed Battleaxe | 126 | 65 | 22 | 0.7 | 0.91 | 88 |
| Ancient Nordic Honed Dagger | 48 | 10 | 3 | 1.3 | 0.49 | 62 |
| Ancient Nordic Honed Greatsword | 120 | 60 | 18 | 0.75 | 0.91 | 90 |
| Ancient Nordic Honed Heavy Bow | 60 | 235 | 18 | 0.3704 | 1 | 22 |
| Ancient Nordic Honed Mace | 78 | 45 | 15 | 0.8 | 0.7 | 62 |
| Ancient Nordic Honed Sword | 66 | 30 | 11 | 1 | 0.7 | 66 |
| Ancient Nordic Honed War Axe | 72 | 35 | 13 | 0.9 | 0.7 | 65 |
| Ancient Nordic Honed Warhammer | 138 | 75 | 26 | 0.6 | 0.91 | 83 |
| Ancient Nordic Light Bow | 23 | 45 | 12 | 0.4167 | 1 | 10 |
| Ancient Nordic Mace | 60 | 20 | 15 | 0.8 | 0.7 | 48 |
| Ancient Nordic Pickaxe | 30 | 500 | 10 | 0.9 | 0.7 | 27 |
| Ancient Nordic Sword | 48 | 15 | 11 | 1 | 0.7 | 48 |
| Ancient Nordic Sword - Ceremonial | 48 | 35 | 11 | 1 | 0.7 | 48 |
| Ancient Nordic War Axe | 54 | 20 | 13 | 0.9 | 0.7 | 49 |
| Ancient Nordic War Axe - Ceremonial | 54 | 45 | 13 | 0.9 | 0.7 | 49 |
| Ancient Nordic Warhammer | 120 | 35 | 26 | 0.6 | 0.91 | 72 |
| Ancient Stalhrim Battleaxe | 138 | 4000 | 26 | 0.7 | 0.91 | 97 |
| Ancient Stalhrim Bow | 25 | 2000 | 10 | 0.4167 | 1 | 10 |
| Ancient Stalhrim Dagger | 60 | 720 | 5 | 1.3 | 0.49 | 78 |
| Ancient Stalhrim Greatsword | 132 | 3600 | 22 | 0.75 | 0.91 | 99 |
| Ancient Stalhrim Mace | 90 | 2600 | 19 | 0.8 | 0.7 | 72 |
| Ancient Stalhrim Sword | 78 | 1800 | 15 | 1 | 0.7 | 78 |
| Ancient Stalhrim War Axe | 84 | 2200 | 17 | 0.9 | 0.7 | 76 |
| Ancient Stalhrim Warhammer | 150 | 4400 | 30 | 0.6 | 0.91 | 90 |
| Angi's Bow | 20 | 50 | 5 | 0.4167 | 1 | 8 |
| Argonian Fishing Rod | 24 | 55 | 3.5 | 1.2 | 0.7 | 29 |
| Auriel's Bow | 100 | 80000 | 7 | 0.4167 | 1 | 42 |
| Auriel's Bow Replica | 80 | 490 | 7 | 0.4167 | 1 | 33 |
| Axe of Eastmarch | 126 | 600 | 20 | 0.7 | 0.91 | 88 |
| Axe of Hjaalmarch | 126 | 600 | 20 | 0.7 | 0.91 | 88 |
| Axe of Whiterun | 72 | 330 | 11 | 0.9 | 0.7 | 65 |
| Axe of Winterhold | 72 | 330 | 11 | 0.9 | 0.7 | 65 |
| Balgruuf's Greatsword | 102 | 90 | 17 | 0.75 | 0.91 | 76 |
| Battleaxe of Soulreaping | 21 | 65 | 22 | 0.7 | 1.3 | 15 |
| Bearheart Ancestral Sword | 66 | 70 | 10 | 1.2 | 0.7 | 79 |
| Blade of Falkreath | 120 | 540 | 16 | 0.8 | 0.91 | 96 |
| Blade of Haafingar | 66 | 270 | 9 | 1 | 0.7 | 66 |
| Blade of Markarth | 66 | 270 | 9 | 1 | 0.7 | 66 |
| Blade of Sacrifice | 60 | 720 | 5 | 1.3 | 0.49 | 78 |
| Blade of Sacrifice Replica | 60 | 290 | 5 | 1.3 | 0.49 | 78 |
| Blade of the Pale | 120 | 540 | 16 | 0.8 | 0.91 | 96 |
| Blade of the Rift | 66 | 270 | 9 | 1 | 0.7 | 66 |
| Blade of the Rourken | 120 | 2500 | 15 | 0.75 | 0.91 | 90 |
| Blade of Woe | 60 | 720 | 5 | 1.3 | 0.49 | 78 |
| Blade of Woe Awakened | 72 | 5000 | 5 | 1.3 | 0.49 | 94 |
| Blade of Woe Replica | 72 | 290 | 3 | 1.3 | 0.49 | 94 |
| Bloodscythe | 78 | 1800 | 15 | 1 | 0.7 | 78 |
| Bloodskal Blade | 102 | 1000 | 17 | 0.75 | 0.91 | 76 |
| Bloodskal Blade Replica | 126 | 100 | 16 | 0.8 | 0.91 | 101 |
| Bloodskal Blade Replica | 126 | 1250 | 16 | 0.8 | 0.91 | 101 |
| Bloodthorn | 30 | 20 | 2.5 | 1.3 | 0.49 | 39 |
| Bolar's Oathblade | 66 | 360 | 10 | 1 | 0.7 | 66 |
| Bone and Flint Dagger | 24 | 18 | 2 | 1.3 | 0.63 | 31 |
| Bone Battlestaff | 24 | 35 | 8 | 0.9 | 1.05 | 22 |
| Bone Dagger | 24 | 18 | 1.25 | 1.3 | 0.63 | 31 |
| Bone Divining Knife | 6 | 1 | 0.25 | 1.3 | 0.49 | 8 |
| Bone Hunting Knife | 6 | 2 | 0.5 | 1.3 | 0.49 | 8 |
| Bone Light Bow (Disabled) | 18 | 30 | 5 | 0.3704 | 1 | 7 |
| Bone Masterwork Heavy Bow (Disabled) | 60 | 180 | 8 | 0.3704 | 1 | 22 |
| Bone Masterwork Sword | 54 | 110 | 10 | 1 | 0.7 | 54 |
| Bone Masterwork War Axe | 78 | 200 | 12 | 0.9 | 0.49 | 70 |
| Bone Sword | 30 | 17 | 10 | 1 | 0.7 | 30 |
| Bone War Axe | 48 | 30 | 10 | 0.9 | 0.7 | 43 |
| Bonemold Battleaxe (Crude) | 96 | 50 | 24 | 0.7 | 0.91 | 67 |
| Bonemold Battleaxe (Good) | 102 | 100 | 24 | 0.7 | 0.91 | 71 |
| Bonemold Battleaxe (Superlative) | 108 | 300 | 24 | 0.7 | 0.91 | 76 |
| Bonemold Bow (Crude) | 46 | 1 | 8 | 0.3704 | 1 | 17 |
| Bonemold Bow (Good) | 48 | 50 | 8 | 0.3704 | 1 | 18 |
| Bonemold Bow (Superlative) | 50 | 270 | 8 | 0.3704 | 1 | 19 |
| Bonemold Dagger (Crude) | 18 | 1 | 2.5 | 1.3 | 0.49 | 23 |
| Bonemold Dagger (Good) | 24 | 20 | 2.5 | 1.3 | 0.49 | 31 |
| Bonemold Dagger (Superlative) | 30 | 55 | 2.5 | 1.3 | 0.49 | 39 |
| Bonemold Greatsword (Crude) | 90 | 50 | 17 | 0.7 | 0.91 | 63 |
| Bonemold Greatsword (Good) | 96 | 90 | 17 | 0.7 | 0.91 | 67 |
| Bonemold Greatsword (Superlative) | 102 | 270 | 17 | 0.7 | 0.91 | 71 |
| Bonemold Mace (Crude) | 48 | 25 | 13 | 0.8 | 0.7 | 38 |
| Bonemold Mace (Good) | 54 | 65 | 13 | 0.8 | 0.7 | 43 |
| Bonemold Mace (Superlative) | 60 | 190 | 13 | 0.8 | 0.7 | 48 |
| Bonemold Sword (Crude) | 36 | 7 | 13 | 1 | 0.7 | 36 |
| Bonemold Sword (Good) | 42 | 45 | 13 | 1 | 0.7 | 42 |
| Bonemold Sword (Superlative) | 48 | 135 | 13 | 1 | 0.7 | 48 |
| Bonemold Waraxe (Crude) | 42 | 55 | 12 | 0.9 | 0.7 | 38 |
| Bonemold Waraxe (Good) | 48 | 65 | 13 | 0.9 | 0.7 | 43 |
| Bonemold Waraxe (Superlative) | 54 | 100 | 13 | 0.9 | 0.7 | 49 |
| Bonemold Warhammer (Crude) | 108 | 25 | 28 | 0.6 | 0.91 | 65 |
| Bonemold Warhammer (Good) | 114 | 75 | 28 | 0.6 | 0.91 | 68 |
| Bonemold Warhammer (Superlative) | 120 | 110 | 28 | 0.6 | 0.91 | 72 |
| Borvir's Dagger | 36 | 55 | 1.5 | 1.3 | 0.49 | 47 |
| Bouncer | 78 | 325 | 17 | 0.8 | 0.7 | 62 |
| Bound Sword | 84 | 0 | 0 | 1 | 0.7 | 84 |
| Bound Sword | 84 | 0 | 0 | 1 | 0.7 | 84 |
| Bow of the Hawk | 30 | 5000 | 7 | 0.4167 | 1 | 13 |
| Briarheart Geis | 42 | 10 | 10 | 0.9 | 0.7 | 38 |
| Broken Staff | 17 | 5 | 10 | 1 | 1.3 | 17 |
| Champion's Cudgel | 120 | 110 | 25 | 0.6 | 0.91 | 72 |
| Champion's Cudgel Replica | 144 | 1100 | 27 | 0.6 | 0.91 | 86 |
| Chillrend | 78 | 1125 | 8 | 1 | 0.7 | 78 |
| Chillrend Replica | 78 | 450 | 8 | 1 | 0.7 | 78 |
| Chitin Battleaxe (Crude) | 96 | 50 | 24 | 0.7 | 0.91 | 67 |
| Chitin Battleaxe (Good) | 102 | 100 | 24 | 0.7 | 0.91 | 71 |
| Chitin Battleaxe (Superlative) | 108 | 300 | 24 | 0.7 | 0.91 | 76 |
| Chitin Bow (Crude) | 46 | 1 | 8 | 0.5 | 1 | 23 |
| Chitin Bow (Good) | 48 | 50 | 8 | 0.5 | 1 | 24 |
| Chitin Bow (Superlative) | 50 | 270 | 8 | 0.5 | 1 | 25 |
| Chitin Dagger (Crude) | 18 | 1 | 2.5 | 1.3 | 0.49 | 23 |
| Chitin Dagger (Good) | 24 | 20 | 2.5 | 1.3 | 0.49 | 31 |
| Chitin Dagger (Superlative) | 30 | 55 | 2.5 | 1.3 | 0.49 | 39 |
| Chitin Greatsword (Crude) | 90 | 50 | 17 | 0.7 | 0.91 | 63 |
| Chitin Greatsword (Good) | 96 | 90 | 17 | 0.7 | 0.91 | 67 |
| Chitin Greatsword (Superlative) | 102 | 270 | 17 | 0.7 | 0.91 | 71 |
| Chitin Mace (Crude) | 48 | 5 | 12 | 0.8 | 0.7 | 38 |
| Chitin Mace (Good) | 54 | 65 | 13 | 0.8 | 0.7 | 43 |
| Chitin Mace (Superlative) | 60 | 190 | 13 | 0.8 | 0.7 | 48 |
| Chitin Sword (Crude) | 36 | 1 | 10 | 1 | 0.7 | 36 |
| Chitin Sword (Good) | 42 | 45 | 13 | 1 | 0.7 | 42 |
| Chitin Sword (Superlative) | 48 | 135 | 13 | 1 | 0.7 | 48 |
| Chitin Waraxe (Crude) | 42 | 1 | 12 | 0.9 | 0.7 | 38 |
| Chitin Waraxe (Good) | 48 | 55 | 13 | 0.9 | 0.7 | 43 |
| Chitin Waraxe (Superlative) | 54 | 165 | 13 | 0.9 | 0.7 | 49 |
| Chitin Warhammer (Crude) | 108 | 25 | 27 | 0.6 | 0.91 | 65 |
| Chitin Warhammer (Good) | 114 | 75 | 28 | 0.6 | 0.91 | 68 |
| Chitin Warhammer (Superlative) | 120 | 110 | 28 | 0.6 | 0.91 | 72 |
| Crude Ivory Claymore | 15 | 1 | 20 | 0.7 | 1.3 | 10 |
| Daedric Battleaxe | 150 | 10000 | 28 | 0.7 | 0.91 | 105 |
| Daedric Battlestaff | 102 | 8000 | 17 | 0.9 | 1.05 | 92 |
| Daedric Crafting | 0 | 0 | 0 | 0.3704 | 1 | 0 |
| Daedric Dagger | 72 | 1800 | 6 | 1.3 | 0.49 | 94 |
| Daedric Greatsword | 144 | 9000 | 24 | 0.75 | 0.91 | 108 |
| Daedric Heavy Bow | 100 | 9000 | 21 | 0.3704 | 1 | 37 |
| Daedric Heavy Crossbow | 120 | 13500 | 31.5 | 0.4445 | 1 | 53 |
| Daedric Hunting Knife | 66 | 4500 | 10 | 1.3 | 0.49 | 86 |
| Daedric Mace | 102 | 6500 | 21 | 0.8 | 0.7 | 82 |
| Daedric Sword | 90 | 4500 | 17 | 1 | 0.7 | 90 |
| Daedric War Axe | 96 | 5500 | 19 | 0.9 | 0.7 | 86 |
| Daedric Warhammer | 162 | 11000 | 32 | 0.6 | 0.91 | 97 |
| Damaged Control Rod | 1 | 25 | 8 | 1 | 1.3 | 1 |
| Dark Brotherhood Heavy Crossbow | 100 | 1650 | 16 | 0.4445 | 1 | 44 |
| Dart Trap Weapon | 30 | 0 | 0 | 10 | 0.7 | 300 |
| Dart Trap Weapon | 30 | 1 | 0 | 10 | 0.7 | 300 |
| Dart Trap Weapon | 36 | 0 | 0 | 10 | 0.7 | 360 |
| Dart Trap Weapon | 36 | 1 | 0 | 10 | 0.7 | 360 |
| Dawnbreaker | 78 | 78500 | 10 | 1 | 0.7 | 78 |
| Dawnbreaker Replica | 78 | 500 | 10 | 1 | 0.7 | 78 |
| Dawnguard Crossbow (Disabled) | 88 | 550 | 21 | 0.4445 | 1 | 39 |
| Dawnguard Improved Light Crossbow | 78 | 500 | 12 | 0.5333 | 1 | 42 |
| Dawnguard Light Crossbow | 60 | 300 | 12 | 0.5333 | 1 | 32 |
| Dawnguard Rune War Axe | 66 | 5000 | 12 | 0.9 | 0.7 | 59 |
| Dawnguard Rune War Axe Replica | 78 | 175 | 13 | 0.9 | 0.7 | 70 |
| Dawnguard Rune Warhammer | 132 | 5000 | 25 | 0.6 | 0.91 | 79 |
| Dawnguard Rune Warhammer Replica | 132 | 350 | 26 | 0.6 | 0.91 | 79 |
| Dawnguard War Axe | 54 | 330 | 12 | 0.9 | 0.7 | 49 |
| Dawnguard War Axe SPR | 666 | 55 | 7 | 1 | 0.7 | 666 |
| Dawnguard Warhammer | 120 | 660 | 25 | 0.6 | 0.91 | 72 |
| Dragon Priest Dagger | 36 | 9 | 5 | 1.3 | 0.49 | 47 |
| Dragon Priest Staff | 0 | 25 | 8 | 1 | 1.3 | 0 |
| Dragon Priest Staff | 2 | 25 | 8 | 1 | 1.3 | 2 |
| Dragonbane | 72 | 5000 | 11 | 1 | 0.7 | 72 |
| Dragonbone Battleaxe | 144 | 8000 | 27 | 0.7 | 0.91 | 101 |
| Dragonbone Battleaxe (Crude) | 120 | 2950 | 27 | 0.7 | 0.91 | 84 |
| Dragonbone Battleaxe (Good) | 132 | 3000 | 27 | 0.7 | 0.91 | 92 |
| Dragonbone Battleaxe (Superlative) | 144 | 3950 | 27 | 0.7 | 0.91 | 101 |
| Dragonbone Dagger | 66 | 1440 | 5.5 | 1.3 | 0.49 | 86 |
| Dragonbone Dagger (Crude) | 54 | 500 | 5.5 | 1.3 | 0.49 | 70 |
| Dragonbone Dagger (Good) | 60 | 600 | 5.5 | 1.3 | 0.49 | 78 |
| Dragonbone Dagger (Superlative) | 66 | 900 | 5.5 | 1.3 | 0.49 | 86 |
| Dragonbone Greatsword | 138 | 7200 | 23 | 0.75 | 0.91 | 104 |
| Dragonbone Greatsword (Crude) | 114 | 2500 | 23 | 0.7 | 0.91 | 80 |
| Dragonbone Greatsword (Good) | 126 | 2725 | 23 | 0.7 | 0.91 | 88 |
| Dragonbone Greatsword (Superlative) | 138 | 3650 | 23 | 0.7 | 0.91 | 97 |
| Dragonbone Heavy Bow | 90 | 7000 | 20 | 0.3704 | 1 | 33 |
| Dragonbone Heavy Bow (Crude) | 86 | 1900 | 20 | 0.3704 | 1 | 32 |
| Dragonbone Heavy Bow (Good) | 88 | 2725 | 20 | 0.3704 | 1 | 33 |
| Dragonbone Heavy Bow (Superlative) | 90 | 3750 | 20 | 0.3704 | 1 | 33 |
| Dragonbone Heavy Crossbow | 108 | 10500 | 30 | 0.4445 | 1 | 48 |
| Dragonbone Hunting Knife | 60 | 450 | 5 | 1.3 | 0.49 | 78 |
| Dragonbone Mace | 96 | 5200 | 20 | 0.8 | 0.7 | 77 |
| Dragonbone Mace (Crude) | 84 | 1800 | 20 | 0.8 | 0.7 | 67 |
| Dragonbone Mace (Good) | 90 | 2000 | 20 | 0.8 | 0.7 | 72 |
| Dragonbone Mace (Superlative) | 96 | 2800 | 20 | 0.8 | 0.7 | 77 |
| Dragonbone Sword | 84 | 3600 | 16 | 1 | 0.7 | 84 |
| Dragonbone Sword (Crude) | 72 | 1250 | 16 | 1 | 0.7 | 72 |
| Dragonbone Sword (Good) | 78 | 1500 | 16 | 1 | 0.7 | 78 |
| Dragonbone Sword (Superlative) | 84 | 2200 | 16 | 1 | 0.7 | 84 |
| Dragonbone War Axe | 90 | 4400 | 18 | 0.9 | 0.7 | 81 |
| Dragonbone Waraxe (Crude) | 78 | 1500 | 18 | 0.9 | 0.7 | 70 |
| Dragonbone Waraxe (Good) | 84 | 1700 | 18 | 0.9 | 0.7 | 76 |
| Dragonbone Waraxe (Superlative) | 90 | 2300 | 18 | 0.9 | 0.7 | 81 |
| Dragonbone Warhammer | 156 | 8800 | 31 | 0.6 | 0.91 | 94 |
| Dragonbone Warhammer (Crude) | 144 | 4000 | 27 | 0.6 | 0.91 | 86 |
| Dragonbone Warhammer (Good) | 150 | 4275 | 29 | 0.6 | 0.91 | 90 |
| Dragonbone Warhammer (Superlative) | 156 | 5500 | 31 | 0.6 | 0.91 | 94 |
| Dravin's Light Bow | 20 | 50 | 5 | 0.4167 | 1 | 8 |
| Dwarven Battleaxe | 120 | 400 | 23 | 0.7 | 0.91 | 84 |
| Dwarven Dagger | 42 | 70 | 3.5 | 1.3 | 0.49 | 55 |
| Dwarven Fishing Rod | 30 | 110 | 6 | 1 | 0.7 | 30 |
| Dwarven Greatsword | 114 | 360 | 19 | 0.75 | 0.91 | 86 |
| Dwarven Heavy Black Bow of Fate | 52 | 270 | 10 | 0.3704 | 1 | 19 |
| Dwarven Heavy Bow | 60 | 270 | 9 | 0.3704 | 1 | 22 |
| Dwarven Heavy Crossbow | 72 | 300 | 13.5 | 0.4445 | 1 | 32 |
| Dwarven Hunting Knife | 30 | 27 | 2.5 | 1.3 | 0.49 | 39 |
| Dwarven Improved Light Crossbow | 90 | 1000 | 16 | 0.5333 | 1 | 48 |
| Dwarven Mace | 72 | 260 | 16 | 0.8 | 0.7 | 58 |
| Dwarven Masterwork Light Crossbow | 108 | 1500 | 16 | 0.5333 | 1 | 58 |
| Dwarven Sword | 60 | 180 | 12 | 1 | 0.7 | 60 |
| Dwarven War Axe | 66 | 220 | 14 | 0.9 | 0.7 | 59 |
| Dwarven Warhammer | 132 | 440 | 27 | 0.6 | 0.91 | 79 |
| Ebony Battleaxe | 138 | 4000 | 26 | 0.7 | 0.91 | 97 |
| Ebony Battlestaff | 90 | 3200 | 15 | 0.9 | 1.05 | 81 |
| Ebony Blade | 132 | 80000 | 19 | 0.75 | 0.91 | 99 |
| Ebony Blade Replica | 132 | 1520 | 19 | 0.75 | 0.91 | 99 |
| Ebony Dagger | 60 | 720 | 5 | 1.3 | 0.49 | 78 |
| Ebony Greatsword | 132 | 3600 | 22 | 0.75 | 0.91 | 99 |
| Ebony Heavy Bow | 75 | 2950 | 16 | 0.3704 | 1 | 28 |
| Ebony Heavy Crossbow | 90 | 4425 | 24 | 0.4445 | 1 | 40 |
| Ebony Hunting Knife | 54 | 800 | 4.5 | 1.3 | 0.49 | 70 |
| Ebony Mace | 90 | 2600 | 19 | 0.8 | 0.7 | 72 |
| Ebony Sword | 78 | 1800 | 15 | 1 | 0.7 | 78 |
| Ebony War Axe | 84 | 2200 | 17 | 0.9 | 0.7 | 76 |
| Ebony Warhammer | 150 | 4400 | 30 | 0.6 | 0.91 | 90 |
| Ebony Warrior's Sword | 78 | 1800 | 15 | 1 | 0.7 | 78 |
| Eduj | 66 | 270 | 9 | 1 | 0.7 | 66 |
| Elven Battleaxe | 114 | 300 | 19 | 0.7 | 0.91 | 80 |
| Elven Bow of Stunning | 52 | 470 | 12 | 0.3704 | 1 | 19 |
| Elven Dagger | 36 | 55 | 1.5 | 1.3 | 0.49 | 47 |
| Elven Greatsword | 108 | 270 | 15 | 0.75 | 0.91 | 81 |
| Elven Hunting Knife | 36 | 63 | 1 | 1.3 | 0.49 | 47 |
| Elven Light Bow | 28 | 470 | 7 | 0.4167 | 1 | 12 |
| Elven Light Crossbow | 33 | 705 | 10.5 | 0.5333 | 1 | 18 |
| Elven Mace | 66 | 195 | 12 | 0.8 | 0.7 | 53 |
| Elven Sword | 54 | 135 | 8 | 1 | 0.7 | 54 |
| Elven War Axe | 60 | 165 | 10 | 0.9 | 0.7 | 54 |
| Elven Warhammer | 126 | 330 | 23 | 0.6 | 0.91 | 76 |
| Enchanted Iron Dagger of Annihilation | 24 | 10 | 2 | 1.3 | 0.49 | 31 |
| Enchanted Iron Dagger of Arcane Power | 24 | 10 | 2 | 1.3 | 0.49 | 31 |
| Enchanted Iron Dagger of Elemental Fury | 24 | 10 | 2 | 1.3 | 0.49 | 31 |
| Enchanted Iron Dagger of Flamebursting | 24 | 10 | 2 | 1.3 | 0.49 | 31 |
| Enchanted Iron Dagger of Force | 24 | 10 | 2 | 1.3 | 0.49 | 31 |
| Enchanted Iron Dagger of Frostbursting | 24 | 10 | 2 | 1.3 | 0.49 | 31 |
| Enchanted Iron Dagger of Greater Force | 24 | 10 | 2 | 1.3 | 0.49 | 31 |
| Enchanted Iron Dagger of Shockbursting | 24 | 10 | 2 | 1.3 | 0.49 | 31 |
| Enchanted Iron Dagger of Spellbreaking | 24 | 10 | 2 | 1.3 | 0.49 | 31 |
| Enhanced Crossbow SPR | 476 | 200 | 15 | 0.4445 | 1 | 212 |
| Eye of Melka | 0 | 50 | 8 | 1 | 1.3 | 0 |
| Falmer Dagger | 42 | 40 | 2.5 | 1.3 | 0.49 | 55 |
| Falmer Heavy Bow | 45 | 15 | 8 | 0.3704 | 1 | 17 |
| Falmer Honed Dagger | 54 | 100 | 3.5 | 1.3 | 0.49 | 70 |
| Falmer Honed Light Bow | 30 | 25 | 10 | 0.4167 | 1.3 | 13 |
| Falmer Honed Sword | 60 | 20 | 10 | 1 | 0.7 | 60 |
| Falmer Honed War Axe | 66 | 30 | 12 | 0.9 | 0.7 | 59 |
| Falmer Light Bow (Crude) | 23 | 1 | 8 | 0.4167 | 1.3 | 10 |
| Falmer Light Bow (Good) | 24 | 15 | 8 | 0.4167 | 1.3 | 10 |
| Falmer Light Bow (Superlative) | 25 | 20 | 8 | 0.4167 | 1.3 | 10 |
| Falmer Staff | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Falmer Staff of Chain Lightning | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Falmer Staff of Fireball | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Falmer Staff of Firesparks | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Falmer Staff of Healing Hands | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Falmer Staff of Icy Spear | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Falmer Staff of Lightning Bolt | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Falmer Staff of Paralysis | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Falmer Staff of Storms | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Falmer Staff of the Flame Atronach | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Falmer Staff of the Zombie | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Falmer Sword | 42 | 10 | 10 | 1 | 0.7 | 42 |
| Falmer Sword (Crude) | 30 | 1 | 10 | 1 | 0.7 | 30 |
| Falmer Sword (Good) | 36 | 5 | 10 | 1 | 0.7 | 36 |
| Falmer Sword (Superlative) | 42 | 8 | 10 | 1 | 0.7 | 42 |
| Falmer War Axe | 48 | 15 | 12 | 0.9 | 0.7 | 43 |
| Falmer Waraxe (Crude) | 36 | 1 | 12 | 0.9 | 0.7 | 32 |
| Falmer Waraxe (Good) | 42 | 5 | 12 | 0.9 | 0.7 | 38 |
| Falmer Waraxe (Superlative) | 48 | 10 | 12 | 0.9 | 0.7 | 43 |
| Fang of Haynekhtnamet | 66 | 1440 | 5.5 | 1.3 | 0.49 | 86 |
| Firiniel's End | 28 | 470 | 7 | 0.4167 | 1 | 12 |
| Fishing Rod | 18 | 10 | 3 | 1.2 | 0.7 | 22 |
| Flint Dagger | 24 | 18 | 1.5 | 1.3 | 0.49 | 31 |
| Forsworn Battlestaff | 54 | 70 | 10 | 0.9 | 1.05 | 49 |
| Forsworn Light Bow | 25 | 120 | 11 | 0.4167 | 1 | 10 |
| Forsworn Staff | 9 | 5 | 10 | 0.9 | 1.5 | 8 |
| Forsworn Staff of Chain Lightning | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Forsworn Staff of Fireball | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Forsworn Staff of Firesparks | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Forsworn Staff of Healing Hands | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Forsworn Staff of Icy Spear | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Forsworn Staff of Lightning Bolt | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Forsworn Staff of Paralysis | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Forsworn Staff of Storms | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Forsworn Staff of the Flame Atronach | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Forsworn Staff of the Zombie | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Forsworn Sword | 36 | 10 | 8 | 1 | 0.7 | 36 |
| Forsworn War Axe | 42 | 10 | 10 | 0.9 | 0.7 | 38 |
| Froki's Heavy Bow | 40 | 60 | 6 | 0.3704 | 1 | 15 |
| FXdustDropWEP | 0 | 0 | 0 | 0.5 | 0.7 | 0 |
| Gadnor's Staff of Charming | 0 | 5 | 8 | 1 | 1.3 | 0 |
| GasTrap Dummy | 0 | 0 | 0 | 1 | 0.7 | 0 |
| Gauldur Blackblade | 66 | 30 | 11 | 1 | 0.7 | 66 |
| Gauldur Blackbow | 30 | 1800 | 18 | 0.3704 | 1 | 11 |
| Gauldur Heavy Blackbow | 70 | 1800 | 18 | 0.3704 | 1 | 26 |
| General Tullius' Sword | 78 | 1800 | 15 | 1 | 0.7 | 78 |
| Ghostblade | 66 | 2000 | 0 | 1 | 0.7 | 66 |
| Giant Club | 480 | 1 | 18 | 0.6 | 0.91 | 288 |
| Giant Fishman Weapon | 540 | 1 | 18 | 0.6 | 0.91 | 324 |
| Glass Battleaxe | 132 | 2500 | 20 | 0.7 | 0.91 | 92 |
| Glass Battlestaff | 84 | 2000 | 9 | 0.9 | 1.05 | 76 |
| Glass Dagger | 54 | 450 | 2 | 1.3 | 0.49 | 70 |
| Glass Greatsword | 126 | 2250 | 16 | 0.75 | 0.91 | 94 |
| Glass Hunting Knife | 48 | 675 | 1.5 | 1.3 | 0.49 | 62 |
| Glass Light Bow | 33 | 1900 | 8 | 0.4167 | 1 | 14 |
| Glass Light Bow of the Stag Prince | 33 | 1900 | 8 | 0.4167 | 1 | 14 |
| Glass Light Crossbow | 39 | 2850 | 12 | 0.5333 | 1 | 21 |
| Glass Mace | 84 | 1625 | 13 | 0.8 | 0.7 | 67 |
| Glass Sword | 72 | 1125 | 9 | 1 | 0.7 | 72 |
| Glass War Axe | 78 | 1375 | 11 | 0.9 | 0.7 | 70 |
| Glass Warhammer | 144 | 2750 | 24 | 0.6 | 0.91 | 86 |
| Gorak's Troll Gutting Knife | 60 | 100 | 13 | 1 | 0.7 | 60 |
| Greatsword of Soulreaping | 20 | 60 | 18 | 0.8 | 1.3 | 16 |
| Grimsever | 126 | 2250 | 16 | 0.75 | 0.91 | 94 |
| Guardian Meridia War Axe | 84 | 135 | 14 | 0.9 | 0.7 | 76 |
| Halldir's Staff | 17 | 5 | 8 | 1 | 1.3 | 17 |
| Harkon's Sword | 78 | 1800 | 15 | 1 | 0.7 | 78 |
| Harkon's Sword Replica | 102 | 750 | 7 | 0.875 | 0.73 | 89 |
| Harrald's Sword | 48 | 45 | 10 | 1 | 0.7 | 48 |
| Heartwood Heavy Bow (Disabled) | 70 | 510 | 11 | 0.3704 | 1 | 26 |
| Heavy Bow of Soulreaping | 60 | 235 | 18 | 0.3704 | 1 | 22 |
| Hevnoraak's Staff | 0 | 25 | 8 | 1 | 1.3 | 0 |
| Hjalti's Sword | 48 | 15 | 11 | 1 | 0.7 | 48 |
| Hoarfrost | 30 | 500 | 10 | 0.9 | 0.7 | 27 |
| Honorblade of Whiterun | 48 | 1000 | 10 | 1 | 0.7 | 48 |
| Horksbane | 10 | 250 | 14 | 0.8 | 1 | 8 |
| Hunting Bow | 0 | 5 | 4 | 1 | 1 | 0 |
| Hunting Bow | 140 | 5 | 4 | 1 | 1 | 140 |
| Huntsman's Last Resort | 48 | 25 | 2.5 | 1.3 | 0.49 | 62 |
| Imperial Bow | 50 | 90 | 8 | 0.41 | 1 | 20 |
| Imperial Crossbow | 24 | 75 | 7.5 | 0.5333 | 1 | 13 |
| Imperial Dagger | 30 | 25 | 2.5 | 1.3 | 0.49 | 39 |
| Imperial Heavy Bow | 50 | 90 | 8 | 0.3704 | 1 | 19 |
| Imperial Heavy Crossbow | 60 | 145 | 12 | 0.4445 | 1 | 27 |
| Imperial Mace | 60 | 85 | 14 | 0.8 | 0.7 | 48 |
| Imperial Shortsword | 42 | 60 | 9 | 1.15 | 0.63 | 48 |
| Imperial Sword | 48 | 60 | 10 | 1 | 0.7 | 48 |
| Irkngthand War Axe | 66 | 220 | 14 | 0.9 | 0.7 | 59 |
| Iron Battleaxe | 102 | 55 | 20 | 0.7 | 0.91 | 71 |
| Iron Battlestaff | 54 | 45 | 9 | 0.9 | 1.05 | 49 |
| Iron Dagger | 24 | 10 | 2 | 1.3 | 0.49 | 31 |
| Iron Dagger of Toxicity | 24 | 10 | 2 | 1.3 | 0.49 | 31 |
| Iron Fork | 6 | 1 | 0.2 | 1.3 | 0.49 | 8 |
| Iron Greatsword | 96 | 50 | 16 | 0.75 | 0.91 | 72 |
| Iron Headsman's Axe | 102 | 100 | 18 | 0.7 | 1.05 | 71 |
| Iron Heavy Crossbow | 48 | 90 | 9 | 0.4445 | 1 | 21 |
| Iron Hunting Knife | 18 | 9 | 1.5 | 1.3 | 0.49 | 23 |
| Iron Knife | 12 | 1 | 0.2 | 1.3 | 0.49 | 16 |
| Iron Mace | 54 | 35 | 13 | 0.8 | 0.7 | 43 |
| Iron Pickaxe | 30 | 35 | 9 | 0.9 | 0.7 | 27 |
| Iron Shiv | 30 | 5 | 1 | 1.3 | 0.49 | 39 |
| Iron Sword | 42 | 25 | 9 | 1 | 0.7 | 42 |
| Iron War Axe | 48 | 30 | 11 | 0.9 | 0.7 | 43 |
| Iron Warhammer | 114 | 60 | 24 | 0.6 | 0.91 | 68 |
| Iron Woodcutter's Axe | 36 | 15 | 10 | 0.9 | 0.7 | 32 |
| Ivory Battleaxe (Crude) | 102 | 1 | 23 | 0.7 | 0.91 | 71 |
| Ivory Battleaxe (Good) | 108 | 100 | 24 | 0.7 | 0.91 | 76 |
| Ivory Battleaxe (Superlative) | 114 | 300 | 24 | 0.7 | 0.91 | 80 |
| Ivory Claymore | 17 | 90 | 20 | 0.7 | 1.3 | 12 |
| Ivory Dagger (Crude) | 24 | 1 | 2 | 1.3 | 0.49 | 31 |
| Ivory Dagger (Good) | 30 | 20 | 2 | 1.3 | 0.49 | 39 |
| Ivory Dagger (Superlative) | 36 | 55 | 2 | 1.3 | 0.49 | 47 |
| Ivory Greatsword (Crude) | 96 | 50 | 20 | 0.75 | 0.91 | 72 |
| Ivory Greatsword (Crude) | 102 | 90 | 20 | 0.75 | 0.91 | 76 |
| Ivory Greatsword (Superlative) | 108 | 270 | 20 | 0.75 | 0.91 | 81 |
| Ivory Heavy Bow (Crude) | 40 | 60 | 12 | 0.3704 | 1 | 15 |
| Ivory Heavy Bow (Good) | 50 | 110 | 12 | 0.3704 | 1 | 19 |
| Ivory Heavy Bow (Superlative) | 60 | 270 | 12 | 0.3704 | 1 | 22 |
| Ivory Heavy Crossbow (Crude) | 48 | 70 | 18 | 0.4445 | 1 | 21 |
| Ivory Heavy Crossbow (Good) | 60 | 130 | 18 | 0.4445 | 1 | 27 |
| Ivory Heavy Crossbow (Superlative) | 72 | 235 | 18 | 0.4445 | 1 | 32 |
| Ivory Mace (Crude) | 54 | 35 | 15 | 0.8 | 0.7 | 43 |
| Ivory Mace (Good) | 60 | 65 | 15 | 0.8 | 0.7 | 48 |
| Ivory Mace (Superlative) | 90 | 190 | 15 | 0.8 | 0.7 | 72 |
| Ivory Sword (Crude) | 42 | 25 | 10 | 1 | 0.7 | 42 |
| Ivory Sword (Good) | 48 | 45 | 13 | 1 | 0.7 | 48 |
| Ivory Sword (Superlative) | 54 | 135 | 13 | 1 | 0.7 | 54 |
| Ivory Waraxe (Crude) | 48 | 30 | 12 | 0.9 | 0.7 | 43 |
| Ivory Waraxe (Good) | 54 | 55 | 13 | 0.9 | 0.7 | 49 |
| Ivory Waraxe (Superlative) | 60 | 165 | 13 | 0.9 | 0.7 | 54 |
| Ivory Warhammer (Crude) | 114 | 60 | 27 | 0.6 | 0.91 | 68 |
| Ivory Warhammer (Good) | 120 | 110 | 28 | 0.6 | 0.91 | 72 |
| Ivory Warhammer (Superlative) | 126 | 325 | 28 | 0.6 | 0.91 | 76 |
| Jailer's Battle Axe | 138 | 300 | 20 | 0.8 | 0.91 | 110 |
| Jon's Heavy Crossbow | 60 | 200 | 14 | 0.4445 | 1 | 27 |
| Jon's Twohander | 96 | 50 | 16 | 0.75 | 0.91 | 72 |
| Kahvozein's Fang | 66 | 2000 | 5.5 | 1.3 | 0.49 | 86 |
| Kaie's Sword of Harvesting | 10 | 200 | 13 | 1 | 1 | 10 |
| Kaie's Sword of Leeching | 10 | 200 | 13 | 1 | 1 | 10 |
| Keening | 78 | 50000 | 6 | 1.3 | 0.49 | 101 |
| Keening Replica | 84 | 95 | 7 | 1.3 | 0.49 | 109 |
| Lunar Iron Mace | 54 | 35 | 13 | 0.8 | 0.7 | 43 |
| Lunar Iron Sword | 42 | 25 | 9 | 1 | 0.7 | 42 |
| Lunar Iron War Axe | 48 | 30 | 11 | 0.9 | 0.7 | 43 |
| Lunar Steel Mace | 60 | 65 | 14 | 0.8 | 0.7 | 48 |
| Lunar Steel Sword | 48 | 45 | 10 | 1 | 0.7 | 48 |
| Lunar Steel War Axe | 54 | 55 | 12 | 0.9 | 0.7 | 49 |
| Mace of Molag Bal | 90 | 80000 | 23 | 0.8 | 0.7 | 72 |
| Mace of Molag Bal Replica | 102 | 2000 | 23 | 0.8 | 0.7 | 82 |
| Mammoth Bone Club | 108 | 45 | 25 | 0.6 | 0.91 | 65 |
| Mammoth Bone Masterwork Club | 126 | 270 | 25 | 0.6 | 0.91 | 76 |
| Masterwork Ivory Claymore | 19 | 270 | 20 | 0.7 | 1.3 | 13 |
| Mehrunes' Razor | 60 | 80000 | 5 | 1.3 | 0.49 | 78 |
| Mehrunes' Razor Replica | 72 | 600 | 6 | 1.3 | 0.49 | 94 |
| Miraak's Staff | 0 | 850 | 8 | 1 | 1.3 | 0 |
| Miraak's Sword | 84 | 720 | 3 | 1 | 0.7 | 84 |
| Miraak's Sword | 90 | 9000 | 15 | 1 | 0.7 | 90 |
| Miraak's Sword Replica | 90 | 1250 | 15 | 1 | 0.7 | 90 |
| Mournbringer | 102 | 2500 | 15 | 0.75 | 0.91 | 76 |
| Necromantic Staff | 17 | 5 | 8 | 1 | 1.3 | 17 |
| Nettlebane | 60 | 720 | 5 | 1.3 | 0.49 | 78 |
| Nightingale Blade | 78 | 410 | 13 | 1 | 0.7 | 78 |
| Nightingale Blade | 84 | 15000 | 11 | 1 | 0.7 | 84 |
| Nightingale Bow | 68 | 820 | 13 | 0.3704 | 1 | 25 |
| Nightingale Bow | 75 | 15000 | 16 | 0.3704 | 1 | 28 |
| Nordic Battleaxe | 120 | 200 | 22 | 0.7 | 0.91 | 84 |
| Nordic Dagger | 42 | 35 | 3 | 1.3 | 0.49 | 55 |
| Nordic Greatsword | 114 | 180 | 18 | 0.75 | 0.91 | 86 |
| Nordic Heavy Bow | 60 | 150 | 8 | 0.3704 | 1 | 22 |
| Nordic Heavy Crossbow | 84 | 850 | 11 | 0.4445 | 1 | 37 |
| Nordic Mace | 72 | 130 | 15 | 0.8 | 0.7 | 58 |
| Nordic Sword | 60 | 90 | 11 | 1 | 0.7 | 60 |
| Nordic War Axe | 66 | 110 | 13 | 0.9 | 0.7 | 59 |
| Nordic Warhammer | 132 | 220 | 26 | 0.6 | 0.91 | 79 |
| Okin | 72 | 330 | 11 | 0.9 | 0.7 | 65 |
| Orcish Battleaxe | 126 | 500 | 24 | 0.7 | 0.91 | 88 |
| Orcish Dagger | 48 | 90 | 4 | 1.3 | 0.49 | 62 |
| Orcish Greatsword | 120 | 450 | 20 | 0.75 | 0.91 | 90 |
| Orcish Heavy Bow | 65 | 300 | 10 | 0.3704 | 1 | 24 |
| Orcish Heavy Crossbow | 78 | 350 | 15 | 0.4445 | 1 | 35 |
| Orcish Hunting Knife | 42 | 86 | 3.5 | 1.3 | 0.49 | 55 |
| Orcish Mace | 78 | 325 | 17 | 0.8 | 0.7 | 62 |
| Orcish Sword | 66 | 225 | 13 | 1 | 0.7 | 66 |
| Orcish War Axe | 72 | 275 | 15 | 0.9 | 0.7 | 65 |
| Orcish Warhammer | 138 | 550 | 28 | 0.6 | 0.91 | 83 |
| Phantom Sword | 6 | 0 | 0 | 1 | 0.7 | 6 |
| Poacher's Axe | 216 | 15 | 10 | 0.9 | 0.49 | 194 |
| Poison Bottle | 0 | 0 | 0 | 0.6 | 0.56 | 0 |
| Prelate's Dagger | 36 | 55 | 1.5 | 1.3 | 0.49 | 47 |
| Prelate's Mace | 66 | 195 | 12 | 0.8 | 0.7 | 53 |
| Queen Freydis' Sword | 48 | 45 | 10 | 1 | 0.7 | 48 |
| Ragnok's Toothpick | 48 | 45 | 10 | 1 | 0.7 | 48 |
| Ralya's Shiv | 54 | 5 | 0.5 | 1.3 | 0.49 | 70 |
| Red Eagle's Bane | 66 | 5000 | 11 | 1.075 | 0.7 | 71 |
| Red Eagle's Fury | 48 | 15 | 11 | 1.075 | 0.7 | 52 |
| Rocksplinter | 30 | 35 | 10 | 1.3 | 0.49 | 39 |
| Rueful Axe | 138 | 80000 | 21 | 0.7 | 0.91 | 97 |
| Rueful Axe Replica | 150 | 720 | 23 | 0.7 | 0.91 | 105 |
| Rundi's Dagger | 30 | 20 | 2.5 | 1.3 | 0.49 | 39 |
| Rusty Mace | 42 | 5 | 23 | 0.8 | 0.7 | 34 |
| Rusty Old Dagger | 18 | 5 | 2 | 1.3 | 0.49 | 23 |
| Sanguine Rose | 0 | 80000 | 10 | 1 | 1.3 | 0 |
| Shagrol's Warhammer | 138 | 550 | 28 | 0.6 | 0.91 | 83 |
| Shardsword | 48 | 1000 | 10 | 1 | 0.7 | 48 |
| Sild's Staff | 17 | 5 | 8 | 1 | 1.3 | 17 |
| Silver Battlestaff | 60 | 160 | 10 | 0.9 | 1.05 | 54 |
| Silver Greatsword | 102 | 180 | 17 | 0.75 | 0.91 | 76 |
| Silver Sword | 48 | 90 | 10 | 1 | 0.7 | 48 |
| Skull of Corruption | 0 | 80000 | 10 | 1 | 1.3 | 0 |
| Skull Staff of Chain Lightning | 0 | 0 | 9 | 1 | 1.3 | 0 |
| Skull Staff of Fireball | 0 | 0 | 9 | 1 | 1.3 | 0 |
| Skull Staff of Firesparks | 0 | 0 | 9 | 1 | 1.3 | 0 |
| Skull Staff of Healing Hands | 0 | 0 | 9 | 1 | 1.3 | 0 |
| Skull Staff of Lightning Bolt | 0 | 0 | 9 | 1 | 1.3 | 0 |
| Skull Staff of Paralysis | 0 | 0 | 9 | 1 | 1.3 | 0 |
| Skull Staff of Storms | 0 | 0 | 9 | 1 | 1.3 | 0 |
| Skull Staff of the Flame Atronach | 0 | 0 | 9 | 1 | 1.3 | 0 |
| Skull Staff of the Zombie | 0 | 0 | 9 | 1 | 1.3 | 0 |
| Skulll Staff of Icy Spear | 0 | 0 | 9 | 1 | 1.3 | 0 |
| Skyforge Steel Battleaxe | 126 | 700 | 21 | 0.7 | 0.91 | 88 |
| Skyforge Steel Dagger | 48 | 125 | 2.5 | 1.3 | 0.49 | 62 |
| Skyforge Steel Greatsword | 120 | 630 | 17 | 0.75 | 0.91 | 90 |
| Skyforge Steel Heavy Bow | 70 | 705 | 8 | 0.3704 | 1 | 26 |
| Skyforge Steel Mace | 78 | 450 | 14 | 0.8 | 0.7 | 62 |
| Skyforge Steel Sword | 66 | 315 | 10 | 1 | 0.7 | 66 |
| Skyforge Steel War Axe | 72 | 385 | 12 | 0.9 | 0.7 | 65 |
| Skyforge Steel Warhammer | 138 | 745 | 25 | 0.6 | 0.91 | 83 |
| Soul Burner | 36 | 14 | 5 | 1.3 | 0.49 | 47 |
| Soulrender | 78 | 1000 | 13 | 1 | 0.7 | 78 |
| Spectral Battleaxe | 126 | 0 | 0 | 0.7 | 0.91 | 88 |
| Spectral Battleaxe | 126 | 100 | 0 | 0.7 | 0.91 | 88 |
| Spectral Bow | 60 | 0 | 0 | 0.3704 | 1 | 22 |
| Spectral Bow | 60 | 50 | 0 | 0.3704 | 1 | 22 |
| Spectral Sword | 66 | 45 | 0 | 1 | 0.7 | 66 |
| Spider Control Rod | 1 | 25 | 8 | 1 | 1.3 | 1 |
| Spiked Club (Crude) | 24 | 10 | 5 | 0.9 | 1.05 | 22 |
| Spiked Club (Good) | 30 | 15 | 5 | 0.9 | 1.05 | 27 |
| Spiked Club (Superlative) | 36 | 20 | 5 | 0.9 | 1.05 | 32 |
| Spriggan Staff of Chain Lightning | 0 | 0 | 7 | 1 | 1.3 | 0 |
| Spriggan Staff of Fireball | 0 | 0 | 7 | 1 | 1.3 | 0 |
| Spriggan Staff of Firesparks | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Spriggan Staff of Healing Hands | 0 | 0 | 7 | 1 | 1.3 | 0 |
| Spriggan Staff of Icy Spear | 0 | 0 | 7 | 1 | 1.3 | 0 |
| Spriggan Staff of Lightning Bolt | 0 | 0 | 7 | 1 | 1.3 | 0 |
| Spriggan Staff of Paralysis | 0 | 0 | 7 | 1 | 1.3 | 0 |
| Spriggan Staff of Storms | 0 | 0 | 7 | 1 | 1.3 | 0 |
| Spriggan Staff of the Flame Atronach | 0 | 0 | 7 | 1 | 1.3 | 0 |
| Spriggan Staff of the Zombie | 0 | 0 | 7 | 1 | 1.3 | 0 |
| Staff of Arcane Authority | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Banishing | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Calm | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Chain Lightning | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Courage | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Daedric Command | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Dread Zombies | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Expulsion | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Fear | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Fireballs | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Firebolts | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Flames | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Frenzy | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Fury | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Grand Turning | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Hag's Wrath | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Heal Other | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Ice Spikes | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Ice Storms | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Icewind | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Icy Spears | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Incineration | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Inspiration | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Jyrik Gauldurson | 0 | 500 | 8 | 1 | 1.3 | 0 |
| Staff of Lightning Bolts | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Magelight | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Magnus | 0 | 70000 | 8 | 2 | 1.3 | 0 |
| Staff of Minor Turning | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Paralysis | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Reanimation | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Repulsion | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Revenants | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Ruunvald | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Soul Trapping | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Sparks | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Sunfire | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Tandil | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Teleport | 0 | 3000 | 14 | 1 | 1.3 | 0 |
| Staff of the Flame Atronach | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of the Flame Wall | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of the Frost Atronach | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of the Frost Wall | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of the Healing Hand | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of the Spirit Wolf | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of the Storm Atronach | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of the Storm Wall | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Thunderbolts | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Turning | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Vanquishing | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Velehk Sain | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Staff of Zombies | 0 | 5 | 8 | 1 | 1.3 | 0 |
| Stalhrim Battleaxe | 138 | 4000 | 25 | 0.7 | 0.91 | 97 |
| Stalhrim Battlestaff | 90 | 2800 | 19 | 0.9 | 1.05 | 81 |
| Stalhrim Dagger | 60 | 720 | 4.5 | 1.3 | 0.49 | 78 |
| Stalhrim Greatsword | 132 | 3600 | 21 | 0.75 | 0.91 | 99 |
| Stalhrim Heavy Crossbow | 95 | 5525 | 23 | 0.4445 | 1 | 42 |
| Stalhrim Hero Battleaxe | 144 | 4000 | 25 | 0.7 | 0.91 | 101 |
| Stalhrim Hero Bow | 26 | 2000 | 9 | 0.4167 | 1 | 11 |
| Stalhrim Hero Dagger | 66 | 720 | 4.5 | 1.3 | 0.49 | 86 |
| Stalhrim Hero Greatsword | 138 | 3600 | 21 | 0.75 | 0.91 | 104 |
| Stalhrim Hero Mace | 96 | 2600 | 18 | 0.8 | 0.7 | 77 |
| Stalhrim Hero Sword | 84 | 1800 | 14 | 1 | 0.7 | 84 |
| Stalhrim Hero War Axe | 90 | 2200 | 16 | 0.9 | 0.7 | 81 |
| Stalhrim Hero Warhammer | 156 | 4400 | 29 | 0.6 | 0.91 | 94 |
| Stalhrim Light Bow | 38 | 2950 | 8 | 0.4167 | 1 | 16 |
| Stalhrim Mace | 90 | 2600 | 18 | 0.8 | 0.7 | 72 |
| Stalhrim Sword | 78 | 1800 | 14 | 1 | 0.7 | 78 |
| Stalhrim War Axe | 84 | 2200 | 16 | 0.9 | 0.7 | 76 |
| Stalhrim Warhammer | 150 | 4400 | 29 | 0.6 | 0.91 | 90 |
| Steel Battleaxe | 108 | 100 | 21 | 0.7 | 0.91 | 76 |
| Steel Battleaxe of Fiery Souls | 108 | 100 | 21 | 0.7 | 0.91 | 76 |
| Steel Battlestaff | 60 | 80 | 10 | 0.9 | 1.05 | 54 |
| Steel Crossbow of Banishing | 60 | 200 | 12 | 0.4445 | 1 | 27 |
| Steel Dagger | 30 | 20 | 2.5 | 1.3 | 0.49 | 39 |
| Steel Greatsword | 102 | 90 | 17 | 0.75 | 0.91 | 76 |
| Steel Heavy Crossbow | 60 | 135 | 12 | 0.4445 | 1 | 27 |
| Steel Hunting Knife | 24 | 16 | 2 | 1.3 | 0.49 | 31 |
| Steel Mace | 60 | 65 | 14 | 0.8 | 0.7 | 48 |
| Steel Scimitar | 48 | 45 | 10 | 1 | 0.7 | 48 |
| Steel Sword | 48 | 45 | 10 | 1 | 0.7 | 48 |
| Steel War Axe | 54 | 55 | 12 | 0.9 | 0.7 | 49 |
| Steel Warhammer | 120 | 110 | 25 | 0.6 | 0.91 | 72 |
| Stone Hatchet | 30 | 10 | 7 | 0.9 | 0.7 | 27 |
| Stone Hunting Knife | 12 | 4 | 1.5 | 1.3 | 0.49 | 16 |
| Stormcloak Heavy Crossbow | 60 | 145 | 12 | 0.4445 | 1 | 27 |
| Stormfang | 102 | 500 | 17 | 0.8 | 0.91 | 82 |
| Sword of Soulreaping | 11 | 30 | 11 | 1 | 1 | 11 |
| The Left Crossed Dagger | 48 | 18 | 2.5 | 1.3 | 0.49 | 62 |
| The Longhammer | 120 | 110 | 16 | 0.8 | 0.91 | 96 |
| The Pale Blade | 66 | 30 | 11 | 1 | 0.7 | 66 |
| The Patient Hunter | 60 | 50 | 7 | 0.3704 | 1 | 22 |
| The Right Crossed Dagger | 48 | 18 | 2.5 | 1.3 | 0.49 | 62 |
| The Warhammer of Inebriation | 132 | 220 | 26 | 0.6 | 0.91 | 79 |
| Thieves Guild Light Crossbow | 32 | 350 | 11 | 0.4445 | 1 | 14 |
| Trollsbane | 120 | 110 | 25 | 0.6 | 0.91 | 72 |
| Tsun's Battleaxe | 162 | 1000 | 36 | 0.7 | 0.91 | 113 |
| Tyranus' Greatsword | 102 | 180 | 17 | 0.75 | 0.91 | 76 |
| Valdr's Lucky Dagger | 30 | 20 | 2.5 | 1.3 | 0.49 | 39 |
| Velehk's Scimitar | 66 | 10 | 10 | 1 | 0.7 | 66 |
| Volendrung | 150 | 80000 | 37 | 0.6 | 0.91 | 90 |
| Volendrung Replica | 162 | 4275 | 37 | 0.6 | 0.91 | 97 |
| Wabbajack | 0 | 80000 | 10 | 1 | 1.3 | 0 |
| Wabbajack | 1 | 5 | 10 | 1 | 1.3 | 1 |
| Wand of Chain Lightning | 0 | 0 | 1 | 1 | 1.3 | 0 |
| Wand of Fireball | 0 | 0 | 1 | 1 | 1.3 | 0 |
| Wand of Flames | 0 | 0 | 1 | 1 | 1.3 | 0 |
| Wand of Healing Hands | 0 | 0 | 1 | 1 | 1.3 | 0 |
| Wand of Icy Spear | 0 | 0 | 1 | 1 | 1.3 | 0 |
| Wand of Lightning Bolt | 0 | 0 | 1 | 1 | 1.3 | 0 |
| Wand of Paralysis | 0 | 0 | 1 | 1 | 1.3 | 0 |
| Wand of Storms | 0 | 0 | 1 | 1 | 1.3 | 0 |
| Wand of the Atronach | 0 | 0 | 1 | 1 | 1.3 | 0 |
| Wand of the Zombie | 0 | 0 | 1 | 1 | 1.3 | 0 |
| War Axe of Soulreaping | 12 | 35 | 13 | 0.9 | 1 | 11 |
| Wave-Breaker Blade | 120 | 400 | 19 | 0.7 | 0.91 | 84 |
| Windshear | 48 | 45 | 10 | 1 | 0.7 | 48 |
| Wood Staff of Chain Lightning | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Wood Staff of Fireball | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Wood Staff of Firesparks | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Wood Staff of Healing Hands | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Wood Staff of Icy Spear | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Wood Staff of Lightning Bolt | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Wood Staff of Paralysis | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Wood Staff of Storms | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Wood Staff of the Flame Atronach | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Wood Staff of the Zombie | 0 | 0 | 8 | 1 | 1.3 | 0 |
| Wooden Battlestaff | 24 | 20 | 3 | 0.9 | 1.05 | 22 |
| Wooden Fishing Rod | 18 | 10 | 3 | 1.2 | 0.7 | 22 |
| Wooden Heavy Bow | 40 | 60 | 6 | 0.3704 | 1 | 15 |
| Wooden Light Bow | 20 | 50 | 5 | 0.4167 | 1 | 8 |
| Wooden Sword | 12 | 10 | 3 | 1 | 0.7 | 12 |
| Woodsman's Friend | 102 | 55 | 20 | 0.7 | 0.91 | 71 |
| Wuuthrad | 138 | 50000 | 26 | 0.7 | 0.91 | 97 |
| Wuuthrad Replica | 138 | 1585 | 26 | 0.7 | 0.91 | 97 |
| Zahkrii Do Dovahkiin | 84 | 1250 | 16 | 1 | 0.7 | 84 |
| Zephyr | 60 | 550 | 10 | 0.4815 | 1 | 29 |
</div>