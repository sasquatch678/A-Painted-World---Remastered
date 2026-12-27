![banner image](https://raw.githubusercontent.com/sasquatch678/A-Painted-World---Remastered/refs/heads/main/Images/sunrise.png)

# <p align="center">1.2.4 / Revision 31</p>

***

## ADDED
- ModPort - replaces Magic Loader and TesSyncMap
- Stay Opaque
- Black Bow Recolor

***

## UPDATED
- Oblivion Remastered Performance Fix
- Infinitum Compendium

***

## REMOVED 
- Magic Loader - redundant
- TesSyncMap Injector - redundant
- Async Shader Compiler - redundant

***

## CHANGES
- restructured all ue4ss mods to better support linux users - no affect on windows

# <p align="center">1.2.3 / Revision 28</p>

***

## ADDED
- UE4SS Stability Fixes - Gamethread Shim - Lua Crash Tracer
- Gas Trap Bug Fix
- Placeable Mannequins
- Oblivion Renamer - Custom Spells and Enchanted Items
- Frenzy on Guards
- Cyrodiil Name Generator
- Show All Active Quest Markers on Map
- Off-Hand Staves
- Off-hand Staves - Post 1.2 Compatibility Patch
- Combat Slide
- RMU-NPCAM-NBO - True Fix
- SM Hide Script Optimization Patch
- Oblivion Foliage Motion Fix
- Champion's Ballad - (Experience + Static Skill Leveling) - optional, disabled by default
- True Transmog
- Horseback Combat
- Wizard Hats
- Arcane Soundtrack - over 50 new music tracks

***

## UPDATED
- UE4SS
- Mastery - Skill Trees - XP and Balance - MSPR
- Oblivion Remastered Performance Fix
- Smithing
- Immersive Trade
- Reshade

***

## REMOVED 
- Core Survival - replaced with my own survival mod
- Roll up the Scrolls - I really dislike how busy the texture is, makes it hard to actually read

***

## CHANGES
- DLSS Ray Reconstruction can now be enabled from the ingame options menu - needs a gpu that supports it
- all mod added flora in the imperial city now has proper ownership assigned - no more freebies
- bow headshots no longer cause stagger as the stagger animation is longer than the time it takes to draw a bow - this made it a bit too easy to permanently stunlock enemies
- intelligence no longer has an effect on magnitudes in the enchanting/spellmaking menu - only price, maximum caps, and soul gem capacity
- increased the fatigue cost to start drawing a bow to 25 (was 8)
- shields from the two deluxe edition quests now have comparable armor ratings to all other shields in the game
- increased the amount of damage that can go through a block from 10% to 50%
- implemented my own new survival system that doesn't punish the player for neglecting needs, but does reward the player for interacting with the systems. this is no longer an optional mod, since it can be ignored with no downsides.

***

# <p align="center">1.2.2 / Revision 26</p>

***

## ADDED
- Robe Clipping Fixes
- Bow Undraw - MSPR
- Display Case Glare Fix
- Clutter Glare Fix
- Shadows Reworked (with fog reduction)
- No Training Limit (or retroactive limit) OBSE
- Spellmaking Unleashed
- Simple Save Notification
- Attics Custom Virtue Points
- Menus Revamped
- Immersive Trade
- Simple Bounty System
- Aiorta's Enchantment Adjustments
- Tidy Up
- Roll Up The Scrolls
- Weightless Hub - optional, disabled by default. Can pick by category or AIO

***

## UPDATED
- Resource HUD - MSPR
- Oblivion Remastered Performance Fix
- Enemy Threat - MSPR
- Mainspring Loader (MSPR)
- Mastery - Skill Trees - XP and Balance - MSPR

***

## REMOVED
- Auto-Confirm Quantity and Barter Prompts - redundant, Turpentine has the same feature
- Invisibility and Chameleon Visuals Fix - redundant, the performance patch now fixes this on its own
- EnchantFormFix - Enchant Modded Items - crashes on load screens
- HUD Patch for Core Survival - confirmed as a frequent cause of crashes during load screens
- Melee Stagger UE4SS - incompatible with Mastery Perk system
- Dungeon Tracker - I genuinely don't understand the use for this mod since a cleared dungeon will respawn in 3 days anyway which resets the tag, and I'm not convinced it's entirely stable
- County Bounties the placement of the bounty parchments within inns causes tons of clipping and are often floating in midair. the menus are extremely delayed, and there's also just no need for them, between the infinitum mods and jobs of oblivion there is already plenty of "filler" content
- Nerfed Damage Enchantments

***

## CHANGES
- increased health granted from each point of endurance by 25%
- removed all changes that the modlist makes to food and out of combat health regen - players who want survival type mechanics are using Core Survival anyway which already gives a purpose to food. These tweaks were forcing players who don't want survival to play with survival mechanics
- the imperial greater power "Voice of the Emperor" no longer silences - it is an aoe calm instead. the long duration silence was incredibly annoying to deal with when cast by imperial npcs
- major enchanting overhaul - all magic effects are now available for enchanting, and there's been a major rebalancing to all enchanting mechanics to ensure powerful effects can't scale out of control while also bringing up regular enchantments to match the magnitudes of gear you could find or enchant with sigil stones
- the arena basin will now also dispel any lingering spell effects in addition to restoring health/magicka/fatigue
- physical techniques are now labeled by the skill they come from, so it doesn't seem like you're just getting random powers
- the magicka cost of all physical techniques has been normalized to 50 magicka for all ranks (was 20,40,60,80) - often the increasing magicka cost would outweigh the benefit you were gaining from a new rank, making you wish you could have just kept the old rank
- fully redesigned the physical techniques available for blade, blunt, marksman, and block to be more engaging. many techniques have also been buffed to make them more interesting and useable
- the Lord lesser power now only adds weakness to normal weapons (the physical counterpart to the Apprentice)
- birthsigns which damage an attribute now only damage 1 point of that attribute (was 3)
- arena raiments no longer have any value (as in vanilla), since even with a value of 1 their enchantments allow you to sell the items for an extremely high amount of gold
- mythic dawn robes and hoods no longer have any value (as in vanilla), since even with a value of 1 their enchantments allow you to sell them and come right out of the sewers with over 2k gold in value. the enchantments have been slightly buffed accordingly, since they no longer need to be balanced around gold value
- sigil stones now have value, starting at 250g and scaling by an additional 250 for each tier
- gems, clothing, and other clutter are worth significantly more
- brooms can now be used to tidy cells to their original state - useful for physics mishaps
- the gift of charity spell from giving coins to beggars now fortifies personality and mercantile by 15 (was just mercantile by 10)
- to clean up the optional section, the Cooking UI for Core Survival is now automatically enabled when enabling Core Survival
- disabling Guild Advancement in the optional section will now also disable the higher fenced goods requirement to progress in the Thieves Guild
- training is now 50% less expensive and leftover training carries over to the next level
- with Mastery as the leveling system, skill ups now grant half of the character xp they previously did
- attributes now cost more virtue points to increase as they become higher - 2 virtues from 70-84, 3 virtues from 85-100
- refinements to some npc appearances

***

## BUG FIXES
- flare is now considered a starting spell when destruction is chosen as a major skill
- fixed a bug which allowed rumors to be heard about the emperor's death before starting the main quest
- fixed a bug which could prevent the dialogue option to quit playing from appearing when playing the "Guess how many Septims" minigame
- fixed an issue where some Shivering Isles enemies weren't leveled when the unleveled patch was disabled (ie. Knights of Order)
- fixed an issue where many Shivering Isles creatures were capped at level 3, despite having multiple enemy ranks that appear at different player levels (vanilla issue)
- fixed a crash which could occur when entering Arborwatch

***


# <p align="center">1.2.1 / Revision 22</p>

***

## ADDED
- Prison Chains Redux
- Unarmored Gloves
- Oblivion Reimagined NPC and Faction Overhaul
- Torch Position Fix

***

## UPDATED
- Glorious Holes of Oblivion (GHO)
- Oblivion Remastered Performance Fix
- Mastery - Skill Trees - XP and Balance - MSPR
- Resource HUD - MSPR

***

## REMOVED
- Unique Elemental Spells - redundant with skill trees, no more green frost magic
- Bound Weapon Perks - redundant with skill trees
- Marksman Fatigue Perk Rebalanced - redundant with skill trees
- Swift Claymore - incompatible with Kei Animations. Twohanded weapons have also already been custom patched to be better balanced so it's unnecessary
- First Person Body - crashes
- Reduced Climbing Penalty - I've come full circle on this and actually like that the remaster has you move more slowly up slopes
- Ascension - Rarer Loot - implemented my own values halfway between this plugin and vanilla because getting loot is fun - dungeon delving and picking locks should feel more worthwhile as a result

***

## CHANGES
- smithing ores are now leveled when the unleveled path is disabled - no longer able to find ebony ore at level one
- ingots and ores of more rare materials are now more valuable, previously all were worth the same amount
- "bone" undead now have bonus armor, but are weak to blunt weapons
- "flesh" undead now restore additional health over time
- all undead now have a weakness to fire
- enemies drawing from the conjuration spell list no longer summon golden saints or dark seducers as this was modded behavior and felt out of place while in Cyrodiil
- imp spells now cost magicka so they can actually run out, their elemental cloak spell has been removed, and their heal only lasts 3s (was 5s)
- food items now have the first effect listed as ""Restore Health Out of Combat" rather than "Script Effect"
- alchemy vendors no longer sell food items, as it doesn't really make sense for them to do so with food having its own unique purpose outside of alchemy. Publican merchants now sell more food to offset this.
- tweaks to stealth variables to make the player harder to detect while not in line of sight and less likely to pull from behind walls
- major improvements to variety in creature leveled lists and creature level scaling for both the default and unleveled patch
- merged core survival patches into the base mod, so you dont have to use as many plugin slots
- Wear Robes With Boots Gloves Greaves now includes robes/clothing from the Shivering Isles
- discovering a location now gives twice as much XP
- removed some music tracks which I found annoying or didn't fit well

***

## BUG FIXES
- fixed an issue with the Orc passive that made them effectively immortal at low health
- fixed an issue when accepting Hunter contracts, they were giving the Guard contract instead
- reduced the aggression of Shady Sam so he won't become hostile if the player unsheathes their weapon while having low personality (vanilla bug)

***


# <p align="center">1.2.0 / Revision 21</p>

***

## ADDED
- Spell Light Dynamic Shadows
- Mainspring Loader (MSPR)
- Enemy Threat - MSPR
- Resource HUD - MSPR
- NPC Dialogue Handoff Fix (OBSE64)
- Door Close SFX
- Ghostly Ghost
- Spicy Spider
- Unique Artifacts - Sinweaver - Replacer
- Sinweaver Replacer 1.2 Patch
- Mastery - Skill Trees - XP and Balance - MSPR
- Quest Completionist
- Oblivion Symphonic Variations Music (optional)
- First Person Body (optional, disabled by default) - might be buggy, needs more testing
- BETA - Refined Cooking UI for Core Survival

***

## UPDATED
- Oblivion Remastered Performance Fix

***

## REMOVED
- Improved Wheels Plus
- Configurable Tempering Levels - incompatible with Mastery - Skill Trees
- Quick Loot - OBRE - redundant
- Mad Experience - redundant
- Mad Mod Config Menu - MCM-style Menus for Oblivion Remastered - redundant
- ConsoleUtils - UE4SS - redundant
- No Auto Saves - no longer needed as an option

***

## CHANGES
- optional mods in mo2 will now automatically disable conflicting mods
- fatigue now affects damage, natively through the game itself. no buggy ue4ss script
- bandits now scale 1:1 with the player (as in vanilla) - was +1 to the player's level
- disabled faction starts as they have bugs I am yet unable to solve - might be temporary or permanent
- added additional points to go back when choosing starting location in the alternate start mod

***

## BUG FIXES
- significantly reduced frequency of crashes when starting a new game

***


# <p align="center">1.1.18 / Revision 19</p>

***

## ADDED
- Invisibility and Chameleon Visuals Fix

***

## UPDATED
- Race Based Runestones
- Seamless Leveling - Automatic Attributes
- Async Shader Compiler
- Oblivion Remastered Performance Fix
- Menus Revamped - Search Sorting and UI Improvements

***

## REMOVED
- Engaging Combat - Oblivion

# <p align="center">1.1.17 / Revision 17</p>

***

## ADDED
- Obscured Helmets
- Shield Spell Durability Bug Fix
- Menus Revamped
- Longer Unvoiced Dialogue - OBSE
- No AutoSaves - (optional, disabled by default) game can freeze if you level up with the Mad Experience mod during an autosave (common during certain quests). Supposedly also improves stability during load screens.
- Immersive Necromancer and Conjurer Loot
- Seamless Leveling - Automatic Attributes - optional, disabled by default

***

## UPDATED
- Oblivion Remastered Performance Fix
- Oblivion Custom Music
- Improved Wheels Plus
- Race Based Runestones - adjustments and reworks to many races
- Async Shader Compiler

***

## REMOVED
- SearchLight - redundant
- SearchLight - Controller Keyboard - redundant
- Smooth Menus - redundant
- Fatigue Affects Damage - the mod is just broken and causes issues with damage scaling across various difficulties, which can result in attacks that deal 0 damage
- Sundial Wait Menu
- Simple Loadout System for Oblivion Remastered

***

## CHANGES
- weapon durability now has less impact on outgoing damage
- reduced the multiplicative scaling of strength and weapon skill on outgoing damage while increasing the base amount they contribute in the damage formula. Weapon damage still has a similar maximum as before so you won't be totally overpowered at endgame, but it will feel a lot better at lower levels while still offering a sense of progression. This also means that swinging a weapon won't feel completely useless if you lack in weapon skill (ie. pure mages using bound weapons)
- reduced the base weapon damage of warhammers from a 200% increase over vanilla to a 150% increase - still the highest damaging weapon type in the game by a significant margin, but no longer overpowered especially when stacking with other damage multipliers
- slightly increased passive health regen, scaling more with endurance
- altered the duration and magnitude of health regeneration from food - the same amount of health is restored, just in half the time
- buffed the passive abilities of Mannimarco and Mankar Camoran to increase their health and make them restore additional magicka
- vampires no longer experience sun damage up to stage 2 of vampirism (was stage 1). sun damage from stages 3 and 4 has been halved.

***

## BUG FIXES
- spectating a match in the arena will now pick music from town instead of dungeon tracks (vanilla "bug")
- added a linked storage chest to the Chorrol house (this is the only house that was missing one)
- fixed an issue where Guild Advancement wasn't actually optional and would crash the game if disabled

***

# <p align="center">1.1.16 / Revision 15</p>

***

## ADDED
- Oblivion Remastered Performance Fix
- Improved Wheels Plus
- SearchLight - Search Bars for Every Menu
- SearchLight - Controller Keyboard
- Smooth Menus - Crash Fix and Improved Performance
- IC Arboretum Echo Fix
- Nenalata Ruin Muffle Fix
- County Bounties - Bounty Quests for Oblivion Remastered
- Dungeon Tracker
- Earrings Of Oblivion
- Oblivion Custom Music - OCM
- Configurable Temper Levels - OBSE
- Cabin Window Fix
- Refited and improved Fur Armor 

***

## UPDATED
- Delete Spells - OBSE - ASI - Updated - fixes a bug which caused some controllers not to work
- Race Based Runestones - fixes issues with the Orc's low health passive and overhauls Redguard abilities to be more interesting
- Star Signs - Birthsigns Reimagined - changes to every birthsign, focused on enhancing the personality and core themes of each sign while introducing more unique and varied gameplay
- Twilight Gifts - Boons of the Doomstones - complementary changes for the Star Signs update

***

## REMOVED
- Basic Bounty System - replaced
- Quick Cast (Cast Automatically) - redundant
- Optimized Tweaks BOOST - redundant
- AMF Apocrypha Menu Framework for Oblivion Remastered - crashes
- Camera Configuration Menu - crashes

***

## CHANGES
- all music tracks now have an equal chance to play - previously the new tracks fully replaced most vanilla tracks.
- you will no longer be spammed with quest notifications upon joining the Mages Guild
- Ancestor Guardian now restores bonus magicka per second so they don't run out of magicka after casting a few spells
- reduced the amount of health coming from Strength by 75% and the health coming from Endurance by 25% - mid to late game you just end up with a massive health pool that trivializes combat
- reduced amount of passive health regen, to incentivize using food to restore health
- food items now only restore health when used out of combat, and because the first ingredient is now a scripted effect rather than restore health, can no longer be used to create giga healing potions
- food items from Core Survival have now been integrated into the health regen/food system
- reduced the cost of Calm spells by 25%
- small improvements to each of the three Reshade presets

***

## BUG FIXES
- fixed an issue causing the Legion Shield to appear invisible
- fixed an issue where Trophy Bucks would not flee the player
- fixed an issue which could cause Necromancer enemies to stop engaging in combat
- fixed an issue where Giant Slaughterfish were not aggressive

***

# <p align="center">1.1.15 / Revision 12</p>

***

## ADDED
- Sundial Wait Menus
- Simple Loadout System for Oblivion Remastered
- Camera Configuration Menu
- Apocrypha Menu Framework
- Knights Improved Infamy
- Async Shader Compiler
- Anvil Lighthouse Fire SFX Fix
- Quick Loot - OBRE

***

## UPDATED
- Alternate Start - Main Quest Delayer Enhancer

***

## REMOVED
- No Invisible World Border - crashes
- Simple Keychain - crashes
- Dynamic Difficulty Multipliers - there are cases where the scripted nature of this mod does not apply, replaced with ini for Game Settings Loader instead
- Stack Weight Display - it's implemented in a clunky/janky way that is confusing for users

***

## BUG FIXES
- fixed an issue with the original Fatigue Affects Damage mod where only the multiplier for max fatigue was applied at all fatigue levels, making physical damage 25% higher than intended - I have pre-emptively adjusted the difficulty percentages accordingly so overall combat should feel similar but with fatigue actually mattering now
- fixed multiple issues with the dog follower Clancy and the dogs in Pell's Gate
- fixed issues related to Umbra's enchantment
- fixed an issue where the game would crash after casting Mark
- fixed issues related to Enchant Form Fix never actually loading
- fixed KOTN Pilgirmage quest not progressing at each wayshrine

***


# <p align="center">1.1.14 / Revision 11</p>

***

## ADDED
- Sapiarch's Splendor (NPC Overhaul for the Altmer - High Elves)
- EnchantFormFix - Enchant Modded Items
- Roadworn - Modular Leather Armor - NBO and Vanilla
- The Viridian Knight Remastered - NBO and Vanilla

***

## UPDATED
- Alternate Start - Main Quest Delayer Enhancer
- Reshade to 6.8.0 with full addon support
- Stack Weight and Value-Weight Display
- Core Survival
- Dark Brotherhood Arsenal ReDone
- Race Based Runestones

***

## REMOVED
- Immersive Movement - causing crashes during load transitions

***

## CHANGES
- alt start now offers an option to immediately begin in the vanilla jail cell, and to go back and remake your character before choosing where you want to start

***

## BUG FIXES
- fixed 30 object scripts in Little Locations that were compiled with errors and didn't have checks to make sure only the player could activate them - could cause infinite messagebox spam if an npc ever triggered these activators, even across the map

***

# <p align="center">1.1.13 / Revision 10</p>

***

## ADDED
- I See You
- Simple Keychain
- Character Marks and Adornments
- Gray Cowl of Luminescence
- Stack Weight Display
- Food Gives Health

***

## UPDATED
- Fountains of Cyrodiil
- Oh Well
- Physical Techniques

***

## CHANGES
- unleveled patch is now disabled by default
- refactored install path of TesSyncMap to better support Linux users
- reduced timed block slo-mo duration
- npcs below level 4 now have 30% less health
- passive health regen now works while out of combat
- food items now have a small Restore Health amount as the first effect rather than Restore Fatigue, assigned in a logically consistent way such that more valuable foods restore greater amounts of health
- potions now restore health/magicka/fatigue more quickly over 5 seconds (was 10) - the idea being that potions act as a fast recovery option in combat, while food can substitute to recover health in a pinch but acts more slowly and requires more of it/higher quality and rarer foods

***

## BUG FIXES
- fixed weight of the blackwater leather cuirass
- fixed issues with the enchanting/spellmaking upgrade not appearing in the waterfront, chorrol, and cheydinhal house
- fixed telekinesis aspect of the thief lesser power to work as intended

***

# <p align="center">1.1.12 / Revision 9</p>

***

## ADDED
- Fountains Of Cyrodiil (FOC)
- Ultra Combat - Fixed Edition

***

## UPDATED
- Intelligent Magic Scaling
- Core Survival

***

## REMOVED
- Ultimate Combat - hopefully the last time you see this in the changelog
- Reforestation OR
- Connor's Flora

***

## CHANGES
- reverted texture pool size in Ultra Plus to be managed by the game itself - hopefully results in increased stability across different machines
- reverted closing menus to vanilla behavior, Tab caused issues on some machines causing the player to be stuck in the menu

***

# <p align="center">1.1.11 / Revision 8</p>

***

## ADDED
- a third new Reshade preset - the current "Colder" preset has been renamed to "Neutral", made "Colder" preset even colder
- Muted or lowered Church Bells sound
- Wraiths Sounds Redesigned
- Imp Sounds Remastered
- Better Enchanted Weapon Sound
- Fierce Ogre SFX overhaul
- Feral Daedroth SFX
- Charmed Wisp Sound Set Remastered         
- Prestige Attributes (Uncapped Attributes)
- Physical Abilities
- Arch Mage Garden - Daedric Plants At Home
- Arch-Mage's Master Alchemic Apparatus - integrated into unleveled patch only
- Ultimate Combat - the previous crashing was caused by Alert Enemies, not Ultimate Combat
- Charm Has Consequences
- Auto Hide Gear - F11 to open menu
- Connor's Flora
- Reforestation OR
- Classic Faces - Martin Septim
- Simple Classic HUD
- Engaging Combat - optional, by default is just 2% health damage for 1s on unblocked hit. If you hate it you can disable it but I think it makes endgame characters much more engaging to play without adding too much difficulty early on
- Intelligent Magic Scaling
- Buffed Allies

***

## UPDATED
- all upscaling files to latest versions (DLSS, FSR, & XeSS)

***

## REMOVED
- Ultra Combat - redundant
- Balanced Shield Bash - doesn't work
- Multi Enchant - doesn't work
- Arena Crowd - made the Arena unplayable
- NL-Tag Remover - redundant
- Passive Weapon Enchantment Recharging - Enchanted Weapons Recharge Over Time - there is just no way to balance this mod since time is not a resource. It also heavily devalues soul trap and soul gems, and why on earth would you ever recharge from a merchant? There are already additional ways to recharge items in the list, this is essentially a cheat mod.
- Dynamic Magic Crafting - redundant

***

## CHANGES
- NPC vampires and necromancers now have a small chance to drop bottles of human blood (for convenience for vampire players)
- in an effort to balance paralysis it now has an innate 10% chance to be resisted by ALL creatures and npcs. Goblin Warlords, Clanfear, Dremora Markynaz, Kynmarcher, Kynreeve, Dread Zombies, normal Minotaurs, and "Hard" trolls have an additional 15% resistance. Minotaur Lords, Atronachs, Dremora Valkynaz, Land Dreugh, Liches, and Ogres have an additional 30% chance to resist paralysis.
- increased fatigue cost of shield bash by 50%
- added a pair of unenchanted invisible cloth bracers integrated with normal clothing merchants which can be enchanted without losing spell effectiveness
- reduced the level of staff awarded in "A Mage's Staff" one tier lower in the unleveled patch
- NPCs will now react negatively after realizing their mind has been magically manipulated. If you are detected by them when an active Charm effect expires, the affected NPC permanently loses 15 points of disposition toward you. If you want to win them over again, you'll need to invest time doing Speechcraft or cast an even stronger Charm spell the next time. All premade Charm spells have had their magnitudes increased and the base Charm effect has been rebalanced accordingly so they remain effective despite this drawback
- all containers which do not respawn now have (Safe) added as a suffix (optional mod)
- buffed Orrery passives to +10/-10 (was +5/-5)
- reduced the value of arena gear
- restore fatigue and restore magicka can be used in enchanting
- reduced the duration and  proportionally increased the magnitude of restore health/magicka/fatigue potions to occur over 10s - combat felt like it needed to be played perfect, since potions were too slow to use as a recovery option. there are additionally already long variations of restore potions in Nosferat's Loot mod
- the crafted staves from Infinitum Compendium no longer have infinite charge - this was especially overpowered with the paralysis staff since you could just spam 0 cost paralysis on every enemy indefinitely while summons or damage over time killed them
- Reflect Damage can no longer be used in enchanting
- reduced equipment breakage rate by 30% and proportionally increased the rate that Armorer levels up to compensate
- reduced the passive fortify speed and athletics of arena combatants by 20 points each
- reduced the damage and durations of all spells in the Stronger Bosses mod by 30% or more
- Guild Advancement is now considered an optional mod
- Unofficial Deluxe Patch is no longer considered optional - the Deluxe esp is included in both versions of the game so it can always be left on regardless
- Show Details moved to B to avoid conflict with Ultimate Combat
- reduced the damage of Wisp absorb health spell and their damage attribute spell no longer also absorbs health over time
- Tab now works to close menus instead of Esc
- reduced the max level of the highest Dremora rank (Valkynaz) to 50 (was 60) in the unleveled patch
- reduced the overall quantity of dremora that could spawn in oblivion gates
- enemy and summon elemental Atronach passive resistances now also include 15 points of their respective elemental shield/cloak spell
- reduced the attack damage of xivilai by 33% and their level to 30 (was 37) in the unleveled patch
- nerfed the enchantment of The Grey Aegis from the Arena to "only" give 35% magic resistance (was 100% lol)
- the Death Row Inmate chest in the Bastion is now unlocked and considered owned by the player so you don't have to steal your own stuff back or go to jail again after the tutorial
- recall and extricate can no longer be used in certain quest locations, Oblivion Gates, the Shivering Isles, and prisons which would either soft lock parts of the game or completely trivialize certain quests. you will get an immersive message if trying to teleport in a restricted area.
- many secondary spell effects which were just labeled "Script Effect" now have more clear descriptions of what they actually do
- stagger resistance now scales 25% better with each point of endurance
- buffed the enchantments of Mankar Camoran's Robe and Staff
- added a cooldown to prevent certain messages from constantly being spammed in combat
- greatly reduced the amount of daedra that spawn during the final part of the main quest in the unleveled patch
- buffed the hell out of Martin so he doesn't immediately die during the final part of the main quest on higher difficulties
- magic casting enemies now have a passive magicka restoration effect so they don't run out of magicka after a few spells and just stand (or float, looking at you liches) there looking at you

***

## BUG FIXES
- fixed a bug which caused gloves worn while wearing a robe to appear invisible in third person
- fixed a bug in the unleveled patch in which during the quest "The Mages Staff" the soul trap staff wouldn't appear in the cupboard if it was chosen
- increased the range of the chapel blessing spells so that the player can't interact with the altars while being out of range of the actual blessing spell being cast and thus not receive the blessing
- fixed attribute text still appearing damaged (red) even after they were restored (requires new game to take effect)
- disabled a table which Bothiel could get stuck on when she needed to go unlock the orrery
- fixed a bug which could cause the player to be unable to move or perform any actions unless they made a save and loaded it after using a recall or extricate spell
- fixed a bug which prevented the player from reading volume 2 of the commentaries on the mysterium xarxes
- the Thief lesser power now correctly casts Telekinesis on Self instead of on Target

***


# <p align="center">1.1.10 / Revision 7</p>

***

## ADDED
- SM Combat Hide - doesn't have performance issues in the list anymore, probably because I've removed several mods adding new npcs everywhere over the last few updates
- Clavicus Vile Retextures
- Daedric Armor of Fury
- Soul Gem Show Souls
- Lavatic Daedric

***

## UPDATED
- Idle Dialogue Remaster
- ImpeREAL Empire - Unique Castles

***

## REMOVED
- Alert Enemies - causing crashes

***

## CHANGES
- reverted Supreme Magicka's changes to reduce magnitude of illusion enchantments and effects, namely Calm, Frenzy, Command, Charm, and Demoralize - you cannot rebalance these effects by making them just not work on enemies you would want to actually use them on. you rebalance them by increasing their costs, and making their durations shorter
- lowered the fatigue drain of holding shots with marksman at all skill levels by ~25%
- increased passive fatigue regen by 2/s
- all of the powers granted by Clavicus Vile's Mask have been nerfed to be greater powers and their effects are reduced to feel more natural within the game world
- tweaked difficulty settings to increase overall lethality for both the player and enemies

***

## BUG FIXES
- re-conditioned the end of The Arena quest so it's a more clear introduction into Arena Infinitum
- fixed Umbra's enchantment being able to deal permanent health damage to the player
- fixed crash when entering Cheydinhal Castle County Hall

***

# <p align="center">1.1.9 / Revision 6</p>

***

## ADDED
- SloBlivion - Ingredients And Potions
- Dark Holy Armor - distributed to Lord Lovidicus and the Dark Brotherhood orc guy
- Better Prophyric Hemophilia aka Vampire Disease
- Lost Sorceries of the Ayleids
- Body Hair for Type 2 Body
- Menu Key Bindings Configurator (UE4SS) - put Show Details on V to avoid conflict with RaceMenu Utilities
- Colored and Readable Grey Fox Wanted Poster Replacer
- Beggar Shirt First Person Fix
- Blackwater Leather Cuirass First Person Male Mesh Fix
- Brown and turquoise robe
- Madness Armor Set Restored
- Mystic Emporium Door Locked Fix
- MultiEnchant - armours - clothing - accessories
- In Shambles
- Brighter Light Spells
- Faster Gate Weather Disperse
- Spells Trigger Daedric Mines
- Jauffre's Skill-Based Chest for Oblivion Remastered
- No Daedric Quest Level Requirements
- Skooma Dealer
- Alternate Hermaeus Mora Quest Requirements
- Silvered Dwarven Armor and Weapons - It just looks so much better when you end up mix and matching pieces of it
- Knight of Order Hair Clipping Fix
- (FIXED) True Imperial Dragon Helmet
- Immersive Arena
- Main Menu Fire SFX Remover
- FuzzUI - No Intro
- Vicious Trolls Sound Replacer Remastered
- Mysterium Xarxes is Evil
- Roots Shetcombe Farm - Player Home (The Sunken One)
- Miaura's Marie Elena - IC Pirate Home
- Dark Creatures
- Expanded Greetings Redux
- TTYM - Think To Yourself Messages
- No Anachronistic Main Quest Comments Redux
- Magic Sneak Attacks - UE4SS

***

## UPDATED
- Alert Enemies
- Cauldrons Of Oblivion (COO)
- Oh Well

***

## REMOVED
- HQ Masser Blood Moon Retexture - it just looks a bit off to me
- Daedric Quests - Fame Requirements - redundant
- Advanced Followers Remastered - was a neat experiment but not something I want to keep due to jank
- Magical Item and Spell Sorter (MISS) - plays poorly with mod added items and spells
- NBO + Addons - I really tried, but it's just been non stop issues in discord since it was introduced. The juice isn't worth the squeeze.

***

## CHANGES
- increased the value of Glass, Ebony and Daedric weapons - with how scarce these items are, Sambuca's original values don't make sense and the items aren't even worth picking up due to their weight. They are still less valuable than vanilla by ~50%
- increased armor rating value by ~25%
- slightly increased skill leveling rate (moreso for minor skills) - still significantly slower than vanilla
- increased player's base magicka and magicka regen by 25%
- reduced the melee damage of summoned creatures by 25% - summons scale extremely well with increased difficulty settings so this change brings them more in line with other types of damage
- all vampire enemies now have access to an apprentice level absorb health spell
- reduced spellmaking and enchanting costs by ~30% so that the system is a bit more accessible while leveling up - not just for endgame characters
- greatly reduced the levels of the marauders for the Leyawiin recommendation quest in the unleveled patch so that the quest is more fair when the player would naturally be completing it
- removed the non-unique items added by Nosferat's Merchant & Loot Additions which greatly reduces the number of random weapons, armor, scrolls, potions, ingredients, and soul gems in vendor chests
- marauders and bandits will now drop some septims even when the unleveled patch is disabled
- taking a bath no longer restores attributes, and the Freshly Cleaned buff now Fortifies Personality and Speech by 15 points, and grants 30% disease resistance (was 10 points of just Personality and 25% resistance)
- reduced passive weapon recharge to 25% per day (was 50% per day)
- Core Survival Needs bars are now transparent when full

***

## BUG FIXES
- fixed an issue that could cause the player to get stuck with "permanent" night eye when fighting vampires
- fixed an issue that could cause high level equipment to appear on vendors at low levels even when the unleveled patch was disabled
- fixed an issue that could cause some high level enemies to appear at low levels even when the unleveled patch was disabled
- consistency patched mod added weapons and armor to match the values of Sambuca's Equipment overhauls
- fixed bug which could cause the player to be unable to advance in the fighters or mages guild depending on which skills were met above the thresholds first
- all mod added staves including the crafted staves from infinitum compendium will now carry the magicka regen buff from Mages Arsenal that previously only applied to vanilla staves
- fixed a bug which could cause the "Let's play for higher stakes" dialogue topic to appear when it shouldn't

***


# <p align="center">1.1.8 / Revision 5</p>

***

## ADDED
- Cauldrons Of Oblivion (COO)
- Spells Unlocked - No More Skill Requirements - if you have the magicka, you should be able to cast spells
- NBO and NPCAM Stability Patch
- Ultra Combat - Fixed Edition - replacing Ultimate Combat

***

## UPDATED
- Idle Dialogue Remaster
- Core Survival - now has visible bars for needs
- ImpeREAL Empire - Unique Castles
- Alert Enemies

***

## REMOVED
- Oblivion Travelers - they always just get clumped up and destroy performance whenever you encounter them
- Ultimate Combat - has been a lot more unstable than originally thought

***

## CHANGES
- increased the size of some animals to feel more intimidating
- changed text of the Travel topic to better fit in with other dialogue
- reduced recharge costs by 60% - in a world where enchantments partially recharge automatically it doesn't make sense to ever pay 6000+ gold for it
- increased spellmaking duration, magnitude, and area caps by 33%
- increased movement speed of boars
- reduced the duration of the fire damage spell Caminalda has since a 20 second dot at that low level is just kinda lame
- nerfed health of Trophy animals
- Wear Robes With Boots Gloves Greave - disabled by default
- enabled player only scaling for Spell Damage Scaling - otherwise spellcasters just do way too much damage, might also reduce/eliminate crashes when fighting against spellcasters
- reduced chance to apply stagger by 15% since it was kinda easy to stunlock slow enemies by just spamming attacks

***

## BUG FIXES
- fixed Quick Cast not working
- the Orrery rumor can no longer be spoken by orc npcs due to the difference in voice actors. the line just doesn't sound good.
- fixed invisible dark seducer boots
- reverted fatigue to original oblivion values for a handful of creatures I had missed the last time I did this (remaster sets them to 1/4 of their original amount which makes damage/drain fatigue broken)
- fixed Trophy Bucks to actually behave like other deer and not just stand still
- increased texture streaming size to 6gb in the Ultra Plus config in the hopes this will eliminate/reduce crashing during load door transitions

***


# <p align="center">1.1.7 / Revision 4</p>

***

## ADDED
- ImpeREAL Empire - Unique Castles
- ImpeREAL City
- RaceMenu Utilities
- NPC Appearance Manager
- NPC Overhaul - Oblivion Remastered
- Allure of the Magi - Mages Guild NPC Overhaul
- Velothi Vanity (NPC Overhaul for the Dunmer - Dark Elves)
- ORR Series - Orc NPCs
- Pretty Kitties - Khajiit NPC Overhaul
- NPC Revamp
- An old fisherman
- Citizens Appearance Overhaul. Shadows Hide Them
- Horrendous Hackdirt
- Deadly Visage - Dark Brotherhood NPC Overhaul
- Malignant Mannimarco - A Truly Vile Foe
- The Reclusive Count of Skingrad
- The Kids Aren't Alright - An Unexpected Voyage NPC Overhaul
- Timothee LaRouche the Able Seaman
- Battlehorn Castle NPC Overhaul
- Classic Faces - NPC Overhaul
- Curated Citizens of Cyrodiil - An NPC Overhaul
- Ongar the World Weary
- Lossless In Game Soundtrack (.wav to .wem)
- Wider Single Beds
- Fancy Black Robe
- Fancy Green Robe
- Female Complexion Edits
- Basic Bounty System
- Natural Bodies
- Natural Male Bodies
- Race Based Player & NPC Bodies for NBO
- NBO Outfit Conversion
- NBO Huntsman Vest
- Golden Saint NBO
- Dark Seducer NBO
- Golden Dream
- Chapels of Cyrodiil
- Seamless Horse
- Bay Paint Horse Replacer

***

## REMOVED
- Realistic High Quality Skin - makes presets look weird
- Shiny and Glowing Skin - makes presets look weird

***

## CHANGES
- more valuable/unique ores will be a bit more rare while more common ores (iron, silver, gold) will appear more commonly
- barrels and crates which could never carry anything valuable now have a small chance for something valuable to appear
- reduced training costs in Mad Experience so that the costs match vanilla costs (aka reduced by 90%)

***

## BUG FIXES
- fixed Anvil Mages guild vendors getting stuck and unable to get behind their counters

***


# <p align="center">1.1.6 / Revision 3</p>

***

## ADDED
- Superior Sigil Stones  
- Sigil Stones Effects - Magic Loader  
- No Invisible World Border  
- Marksman Fatigue Perk Rebalanced  
- Oh Well  
- Nosferat's Merchant and Loot Additions  
- Alert Enemies  
- Re-Evaluate Misc Item  
- Ultimate Combat  
- Amber Equipment Fix  
- Auto Horse Pathing  
- Black Robe Texture Fix  
- Blades Gauntlets Fix  
- Bound Armor Clipping Fix  
- Darker Huntsman Pants and Vest  
- Darker Orcish Armor and Shield  
- Forester - Darker Green Recolor  
- HQ Secunda Earth Moon Retexture  
- Less Cartoony Eating and Drinking SFX Replacer  
- Shivering Isles Clothing Mesh Fixes  
- Sitting Camera Fix (race-based player height)  
- ZZZ Red Diamond Jewelry  
- Shiny and Glowing Skin  
- Stop Combat Guard Fix  
- Clannfear - Viridian Reptile Retexture  
- Daedroth - Death Dragon Retexture  
- Exquisitely Chosen Original Voices (non-beast races only)  
- Shivering Isles Voice Acting Restored (non-beast races only)  

***

## UPDATED
- GSLoader  
- Radiant Knights of the Nine Dungeon Quests  
- Core Survival  

***

## REMOVED
- Ultra Combat V2 - Fixed Edition + Controller Config (redundant)  
- Protective Headgear - Daedric (updated in 1.2)  

***

## CHANGES
- MCM is now opened with **F12** to avoid keybinding conflicts  
- New reshade preset with colder, more natural lighting  
  - Toggle old/new preset in-game with **PgUp**  
- Ancestor Guardian uses lower-level fire spells  
- Renamed:
  - Fire/Frost/Shock Shield → Fire/Frost/Shock Cloak (now AoE damage)  
- Increased barter and spell cost of Cloaks (balance pass)  
- Modified loading screens (9 vanilla edits + new entries) for clarity on mechanics  
- Added new in-game racial ability descriptions  
- Wood Elf passive (Roots of Valen) no longer restores HP/Magicka  
  - Now also grants +10 Speed outdoors  
- Blackwater Blade rework:
  - No longer passive fatigue drain  
  - Now triggers higher burst absorption on hit  
- Creature fatigue restored to vanilla values  
  - Fixes unintended ragdoll spam from fatigue scaling mismatch  

***

## BUG FIXES
- Fixed Balanced Scales repeatedly applying to Dark Elves under 50% fatigue  
- Fixed Jauffre referencing Emperor’s death before MQ start  
- Hidden “spell added” messages for scripted race effects  
- Fixed missing string entries in level-up attribute descriptions  

***

# <p align="center">1.1.5</p>

***

## ADDED
- GSLoader (UE5 Game Settings Loader)  
- Denizens of Cyrodiil - All-in-One (follower compatible)  
- UE4SS Easy Tweaks  
- Loot Glow  
- Time on HUD  
- AHP Cute Rats  
- Blackwater Blade Fix  
- Reworked Race Relations Remastered  
- Disable Clipping Objects (Bliss Fountain / Fort Linchal)  
- Necromancer’s Amulet Quest Fix  
- Tempering Armor and Weapons (Smithing integration)  
- Better Origin Descriptions  
- Spell Damage Scaling - UE4SS  
- Pleasing Palettes - Dark Green Shirt  
- Amelion’s Paladin Armor (1.2 Updated)  
- Daedric Quests - Fame Requirements  
- Oblivion Music Legend - Chapter One  
- Faster Sleep and Wait (optional, Core Survival conflict noted)  

***

## REMOVED
- Runtime EditorIDs (Console)  
- Sha'dar Panther Companion  
- Dynamic AI Behavior - Animals  
- Core Survival Sound Addon  
- True Bleed  

***

## UPDATED
- Core Survival  

***

## CHANGES
- Launcher chain updated:
  - Play → GSLoader → MagicLoader → OBSE  
  - +10–15s startup time, required for UE-side settings control  
- Merged 46 plugins (load order optimization + user expansion space)  
- Difficulty scaling normalized across all modes  
  - Master ≈ current Journeyman equivalent  
- Creature damage reduced (unleveled patch rebalance)  
- Player + horse speed increased (~10%)  
- Enchanting/spellmaking costs reduced (~15%)  
- Swim speed in heavy armor +15%  
- Arrow recovery chance reduced to 50%  
- Removed delayed regen system:
  - No regen delay for HP/Magicka/Fatigue  
- Passive HP regen -25%  
- Magicka regen -25% base  
  - Willpower scaling +25% (to make stat meaningful)  
- Melee hit knockback added (scales with Strength)  
- Magic projectile speed +25%  
- Restore Attribute removed from:
  - Spellmaking  
  - Enchanting  
  - Vendors  
  - (Now chapel/potion-based only, except Lady Doomstone)  
- Intelligence now scales spell/enchant damage (0.5% per level)  
- Willpower now scales staff damage (0.5% per level)  
- Birthsign attribute damage increased (2 → 3)  
- Tower adjustments:
  - Reflection reduced (15% → 10%)  
  - Doomstone reflection (85% → 75%)  
- Mage’s Brilliance reworked:
  - Int buff instead of Magicka pool scaling  
- Lover’s Kiss simplified:
  - Charm → full Calm (10s)  
- Ritual’s Prayer reworked (adds fire weakness + AoE holy fire)  
- Serpent/Star Curse expanded attribute drain scaling  
- Shadow’s Prowl now includes blink-to-reticle  
- Smithing Anvil interaction:
  - Temporary combat buff crafting added  
- Daedra summoning detection delay moved post-Kvatch gate  
- Hircine dungeon music swap for atmosphere  
- Shield sigils buffed vs elemental shields  
- Removed mace/warhammer models from Practical Arsenal  

***

## BUG FIXES
- Fixed animal aggression regression  
- Fixed Mania fountain coin sound bug  
- Fixed Khajiit Detect Life overlay bug  
- Fixed Charm spell magicka costs  
- Fixed MCM keybind conflict (now **F10**)  

***

# <p align="center">1.1.4</p>

***

## ADDED
- Chillrend Remastered  
- DB Quick Entrance Fix  
- Turpentine (reduced patch set)  
- Sambuca’s Creature Overhaul (reach changes only)  
- Less White Wraith  
- Advanced Followers Remastered (heavily tweaked)  

***

## CHANGES
- Reduced lockpick XP (Mad Experience system)  
- Removed war axes from Practical Arsenal  
- Headshots no longer stagger (prevents stun-lock loops)  
- Tier 1 blessings: now include cure disease + restore attribute  
- Tier 3 blessings: +15 attribute fortification  
- Deluxe quest rumors gated behind Dagon Shrine completion  

***

## BUG FIXES
- Fixed faction starts missing dialogue progression topics  

***

## **1.1.3**

**Added**
- Blackwood Armour Redesign
- Mythic Dawn First Person Fix
- Optimized Tweaks OBLR
- Pointy Breton Ears
- Rabbit's Real Lights Imperial City
- Rabbit's Real Lights Skingrad
- Rabbit's Real Lights Bruma
- Rabbit's Real Lights Cheydinhal
- Altars for Temple of the One
- Alternate Start - Main Quest Delayer Enhancer
- ALTERNATIVE LEVELING - optional leveling method that forces you to use trainers to level up

**Removed**
- Classic Blackwood Company Armor
- Horses and Livestock
- TES4R Civis Sheep Wander Fix
- Ultimate Dialogue Overhaul - done trying to troubleshoot the ctds from this, the mod is broken simple as

**Updated**
- Sustaining Cyrodiil - A Farm Overhaul
- Melee Stagger UE4SS
- Race Based Runestones

**Changes**
- removed annoying initialization messages when starting a new game
- improved starting options - all starts will now be given 100 gold, 3 weak health/magicka/fatigue potions, food and drink, and more fitting equipment based on their skills
- decorated the starting room a bit so it's not so dark and empty
- removed "Guard" jobs from Jobs of Oblivion since there's a ton of overlap with Imperial Legion Infinitum, also they're kinda buggy from my experience
- lightly tweaked magicka cost scaling settings, with the goal to reduce how big the scaling cost reduction can get at endgame
- slightly buffed movement speed with shields and when a weapon is drawn
- alternate start is no longer in optional section since it requires some records to be forwarded into the conflict resolution patch. You will play the tutorial anyway when you start the main quest.

## **1.1.2**

**Added**
- Fancy Tan Robe
- Cataclysm Armor Fixes
- Tinted Glass Armour and Weapons
- Blackwood Company Wears Blackwood Armor
- Alternative shock spell icon
- HQ Masser Blood Moon Retexture
- Vampire Feed Bug Fix
- Kynareth's Grotto Restored
- Skeleton's Bane
- Masquerade (Faction Disguises) - only guard uniforms
- Rebalanced Weakness Enchantments
- Silent Torch Equip SFX - helps with the random torch equip sound bug
- Alternate Start - Main Quest Delayer
- Mad Experience - Alternate Leveling System - both static and non-static versions to optional section - pick one, or neither if you like vanilla leveling
- Radiant Mages Guild Dungeon Quests
- Radiant Knights of the Nine Dungeon Quests
- Vampires' Conditional Sun Damage
- TES Legends Classic loading screens - Remastered

**Removed**
- Not so deadly trap
- Lethal Lava
- Simple Fast Start - Adventurer's Inventory
- Enhanced Tree Bark - causes weird glossy trees in blackwood
- TES4R Civis Daedric Quests Fix
- Remastered Loading Screens

**Updated**
- Knights of the Nine - Infinitum
- Daedra Are Actually Bad
- Daedric Might - Daedric Artifacts Overhaul
- Reshade

**Changes**
- increased the base cost of Calm and Invisibility spells by 2x - it was really easy to cheese enemies with these effects
- greatly reduced the reach of Large Mudcrabs
- greatly reduced the reach of goblins
- Burden effect on Tower's Vigilance now lasts the same duration as the buff
- increased ability of actors to detect the player when the player is already in combat
- reduced the purpleness of foggy weather

**Bugfixes**
- fixed several more inconsistencies with leveled lists and creature spawns when playing without the unleveled patch
- "Trade With Clavicus Vile" is no longer considered a starting conjuration spell
- fixed ctd caused by all daedra summoning spells
- added AltVoiceFaction (used to trigger the new voice acting in the remaster) to npcs of applicable races in every mod that adds new npcs, since every single one was missing this - could cause ctd when approaching these npcs in combination with Ultimate Dialogue Overhaul
- fixed gas traps not dealing any damage


## **1.1.1**

**Added**
- Daedric Claymore Glitch Fix
- Better Oblivion Crisis - Greymarch Edition
- Vampire Hunting - Infinitum
- Imperial Legion - Infinitum - modified quest so it only begins after the player completes the quest "Imperial Corruption" rather than immediately on game start
- Initial Quest Popups Begone
- Mastercrafted Steel Armor - Remastered
- Blue Axe of Icy Darkness
- Alternative Quest Icon Colours
- Skingrad East Stable Clutter
- Major Minor Mediation
- Iron Palm - Hand to Hand Rebalanced
- Simple Leather Eyepatch (UPDATED FOR OBR 1.2)
- Enhanced Tree Bark
- Unarmed Equipment Expansion
- Oh Deer
- Scabbards Of Oblivion (SOO)
- Reduced Screen Blood Splatter
- Linked Chests - Shared Storage for Player Homes
- Reworked Race Heights
- Arcane University Player Room
- Cloud Ruler Temple Player Room
- Hoe_Rake Anim Glitch Fix
- Quarantined Oblivion Gates
- A Kvatch Survivor
- The Breton Hero Armor
- Sheogorath's Beard
- Magical Item and Spell Sorter (MISS) - Customisable Inventory Sorting (optional section)
- Swift Claymore
- Female Locomotion Replacer v2 (Crash Fix)
- Sambuca's Armors Overhaul - not the spell effectiveness changes
- Daedric Might - Daedric Artifacts Overhaul
- Gold to Septims
- Melee Stagger UE4SS
- Knights of the Nine - Infinitum
- Reduced Climbing Penalty

**Updated**
- Infinitum - Compendium
- Core Survival

**Changes**
- increased movement speed in heavy armor slightly
- reduced movement while moving backwards and strafing, primarily to make marksman players less invincible
- tweaked sneak game settings to make sound and running a higher multiplier in the overall formula
- restore magicka can no longer be used in custom spells or enchantments
- restore health and fatigue can no longer be used in custom enchantments
- paralyze can no longer be used in custom enchantments
- reworked formula for soulgems, and custom enchantments and spells. the gold cost to make custom spells/enchantments now scales less with intelligence, but the system is actually useable with a normal amount of charge now (woops). Additionally, soulgems will no longer recharge for a pitiful amount.
- small mudcrabs are now much less aggressive, practically docile. Larger mudcrabs are also a bit less aggressive
- doubled the value of daedric weapons - with the modified rarity, the original values in Sambuca's Combat Calibration don't make sense to keep
- increased reach of two-handed weapons by ~20%
- changes to the unleveled patch to make the creature variety added by ORWO more common
- ayleid wells now also restore magicka 1/s for 5 minutes in addition to their existing effects, to give a reason to continue interacting with them even after collecting their one time fortify magicka buff
- ayleid wells no longer restore hp as this just incentivized kiting difficult enemies to wells to get a onetime use full heal during the fight

**Bugfixes**
- reverted change made by TES4R Civis Master Trainers Fix to modify the GameHour variable to be a float rather than short value. This was causing a specific crash and could have also been reponsible for other odd behavior. There is no reason this mod should be changing this variable in this way, nor any mod for that matter.
- removed AI packages added by TES4R Civis Sheep Wander Fix as these could cause the game to crash - another unnecessary change for what the mod is meant to do
- may no longer hear rumors about the deluxe edition quests while in the Shivering Isles
- fixed several inconsistencies when the unleveled patch was toggled off
- fixed an issue that prevented flame atronachs from casting spells
- applied "Fix and Port Script" to all mods in the load order - this fixed over a dozen plugins with bad cell data and missing location tags that are unique to the remaster
- fixed the Blue Team Gladiator in the Bloodworks deciding they don't need to wear anything at all

## **1.1.0**

**Added**
- AI Actor limit fix and Longer Corpse Despawn
- Being A Vampire Makes People Dislike You
- Quicker Quill-Weave - Alternative Solutions for Fighters Guild Rat Problem Quest
- Sha'dar - Panther Companion (Creature follower)
- Simple Dog Follower - Clancy
- Sigil Stone Transmuter - Varla Stone Cost
- The Glarthir Dilemma
- Bathhouses of Cyrodiil
- Guards Revised
- Ultimate Dialogue Overhaul - found conflicting mod that caused it to crash in the past, and it's being removed now
- Realistic Combat Behaviour
- Fatigue Affects Damage - doesn't have issue where attacks could deal 0 damage anymore
- Balanced Shield Bash
- Still NPCs - Less Head Movement
- Wrathplate Armor Overhaul - distributed as a unique armor set to the Knights of the Thorn
- Static Loot and World - Oblivion Overhaul
- TWEAKS for Static Loot and World

**Updated**
- MO2 to latest dev build, which allows plugins to be sorted above the Altar plugins. The hope is that this will fix issues with TesSyncMap for users who don't own the deluxe edition of the game

**Removed**
- GSR Stealth Crime n Thievery - causes crashes with Ultimate Dialogue Overhaul (something to do with guards)
- Better Sneak - implemented what can be (which is most of the mod) via esp to reduce reliance on ue4ss
- Unique Artifacts - Sinweaver - Replacer - not updated to 1.2 so causes the game to ctd

**Changes**
- merchants now sometimes sell enchanted arrows instead of only regular arrows
- reverted previous change to the Atronach sign to deal aoe elemental damage as the constant spam of the effect in combat was really annoying, now it just grants elemental and physical resistance again
- spirit hounds and revenant enemies now have standard ethereal undead resistances, like you would expect from ghost-like enemies
- undead with "flesh" resistances now also restore 1 point of health per second
- reworked Stendarr and Arkay's blessings since they had some overlap with one fortifying health (doesn't even work in the remaster lol) and the other fortifying endurance. Stendarr now fortifies armor rating, while Arkay fortifies Endurance along with their other progressive bonuses based on devotion.
- decreased slow-mo duration and magnitude for various combat actions to 1s (was 2s)
- mythic dawn robes are no longer enchanted with fire shield
- increased duration of buff given by donating to a beggar to 120s (was 60s)
- moved Wear Robes With Boots Gloves Greaves to optional mods section
- slightly reduced black levels as nights and some interiors were darker than intended
- removed ability to contract blight diseases - these are just annoying
- reduced headshot damage by 50%
- nerfed the damage and enchantments on weapons added by Vampire A Cursed Arsenal to a much more reasonable level (they were all as powerful as daedric equivalents with almost infinite charge)

**Bugfixes**
- fixed bug preventing power attacks from being triggered on controller
- skeletons can no longer bleed

## **1.0.17**

**Added**
- Ultra Combat V2 - Fixed Edition
- Grass Replacer - WildGrass 2.0

**Updated**
- Core Survival Sound Addon
- Oblivion Travelers
- More Immersive Daedra Worshippers Redux

**Removed**
- Ultra Combat
- True Fatigue - Stamina Management Overhaul
- SM Combat Hide
- Turpentine

**Changes**
- Ultra Plus is now enabled by default - with Ultra Combat - Fixed Edition this no longer seems to crash when starting a new game

## **1.0.16**

**Added**
- Grass Replacer - Cattail 2.1

**Updated**
- Glorious Holes of Oblivion (GHO)
- Map Experience Overhaul
- Brazier Meets Wood (BMW)

**Removed**
- Natural Bodies and all addons/dependencies for it - unstable and too many clipping issues
- Practical Arsenal - uniques - was not properly updated for 1.2, still crashes the game
- Lived In - Imperial Waterfront - simply way too heavy on fps

**Changes**
- Khajiit Stalk passive now grants movement speed while sneaking instead of Chameleon, renamed to Feline Grace
- removed controller profile, added controller config for Ultra Combat to optional section instead
- Quick Cast (Cast Automatically) moved to optional mods
- Mythic Dawn now use leveled fire spells instead of shock spells
- removed the random unowned horse you could just take for free on the Talos Bridge
- removed Dispel on touch from the Lover lesser power as this made the npc you use it on hostile if used for purposes of the charm effect
- increased amount of each attribute absorbed by the Serpent lesser power to 25 (was 15)
- Atronach passive now grants 5 points of each elemental shield to make use of Supreme Magicka's change to make these effects deal damage in an area around you (was 15 points of resistance to each element and 15 points of Shield)

**Bugfixes**
- fixed issue that could cause player to get stuck in the air when pressing jump

## **1.0.14**

**Added**
- Immersive Movement
- Sustaining Cyrodiil - A Farm Overhaul
- Idle Dialogue Remaster
- Supreme Magicka - Extrication Spell Freeze Fix
- Vampirism Eye Fix
- TES4R Civis Deluxe Content Fix
- Map Experience Overhaul
- Basin of Renewal Crash Fix
- True Fatigue - Stamina Management Overhaul
- True Bleed - A Damage Over Time Bleeding Overhaul
- Dynamic Difficulty Multipliers (MCM) - default settings make Master 4x damage taken 25% damage dealt (vanilla is 6x damage taken 16.7% damage dealt)

**Removed**
- Little Quests
- Eyebrow Retexture
- Analog Controller Speed and remove Inertia - Gliding (UE4SS)
- Amelion's Paladin Armor - sword ctds
- Ultimate Dialogue Overhaul - many ctds tied to this mod
- NPCs Catch Fire
- Faster Mountain Slope Climbing - conflicts and redundant with Immersive Movement

**Changes**
- enchanting magnitudes now have an intelligence cap to prevent a fortify intelligence loop
- removed insane fortify health passives added by Stronger Bosses
- added a separate controller profile - currently this only does two things, changes the dodge button to B (or O) and disables one button power attacks

## **1.0.13**
**Added**
- Hides His Heart Voice Fix
- Underwater Treasures
- Sensible Shields - Daedric
- Protective Headgear - Glass
- Protective Headgear - Amber
- Protective Headgear - Elven
- Sensible Shields - Iron
- Practical Duskfang and Dawnfang
- Practical Order of Jyggalag
- Sensible Shields - Leather
- Sensible Shields - Knights of the Thorn
- Sensible Shields - Elven
- Practical Uniques

**Updated**
- Ultimate Dialogue Overhaul
- Harrada Spiddal Plants Dart Traps Fix
- Jobs of Oblivion
- More Immersive Daedra Worshippers
- Nirnroots Glow Fix

## **1.0.12**

**Added**
- Castle Brazier Fix
- CRT West Wing Door Fix
- TES4R Civis Ascended Immortals Spawn Fix
- Simple Fast Start - Adventurer's Inventory

**Updated**
- TES4R Civis Sheep Wander Fix
- Ultimate Dialogue Overhaul

**Removed**
- Simple Player Eating Idle - the Core Survival version is outdated

**Changes**
- reverted Jewel of the Rumare enchantment effect to waterbreathing instead of waterwalking
- Core Survival moved to optional section (disabled by default), removed my custom script edits as they were breaking the mod in some places

## **1.0.11**

**Added**
- Amelion's Paladin Armor (1.2 Updated)
- Protective Headgear - Leather (1.2 Updated)
- Protective Headgear - Crusader (1.2 Updated)
- Protective Headgear - Glass Helmet (1.2 Updated)
- Practical Arsenal - Glass (1.2 Updated)
- More Immersive Daedra Worshippers Redux
- Injuries

**Updated**
- Arena Armor Overhaul (WIP)
- Core Survival
- Ultimate Dialogue Overhaul
- Dark Brotherhood Arsenal ReDone (WIP)

**Removed**
- Faster Sleep and Wait - conflicts with sleep system
- Fatigue Affects Damage - strange behavior on higher difficulties (enemies healing/taking no damage)
- Engaging Combat - redundant with Injuries, which I think is a better system

**Changes**
- negative survival effects reworded for clarity/immersion

## **1.0.10**

**Added**
- Pleasing Palettes - Red Silk Hood and Robe
- Honorable Arena
- Two Sides of the Coin Quest Tweaks
- Spell Tomes DLC - Tweaks and Fixes
- Jobs of Oblivion
- Better Sneak

**Removed**
- Unlocked Arena - causes some weird bugs, and I think it gives too much freedom. Implemented my own version with Honorable Arena that just allows you to loot enemies in the arena, but doing so adds a point of infamy (also plays the crowd boo sound, immersive!).

**Changes**
- nerfed Arena equipment enchantments and reduced gold value so they can't be exploited for huge gold
- hypothermia and hygiene system are enabled by default (requires new game to take effect)

**Bugfixes**
- fixed Owyn wandering around the Bloodworks which could soft-lock the player if they spoke to him from the other side of the gate after a match as the gate would close immediately after
- consistency patched elven waraxes and enchanted variants to the same speed
- fixed nude body option not working
- removed thigh and butt physics on male body presets

## **1.0.9**

**Added**
- Dynamic Magic Crafting
- Classic Blackwood Company Armor
- Less Bulky Iron Armor
- Less Bulky Fur Armor
- HD Reworked Leather Armor
- HD Reworked Ebony Armor
- Natural Bodies of Oblivion (NBO) with Body Morph - (nevernude enabled by default)
- Natural Male Bodies - NBO Addon - (nevernude enabled by default)
- Race-based Player Body and NPC Bodies for NBO
- NBO - Outfit Conversion - All-in-One
- NBO and NPCAM Stability Patch
- Labelled Skill Books

**Changes**
- slightly reduced boar attack damage
- slaughterfish are more aggressive and a bit faster
- Ultra Plus moved to optional section and disabled by default for a better new user experience

**Bugfixes**
- fixed minor clipping with the statue plaques in the Arboretum
- fixed vilverin bandits having a negative level offset which could result in infinite hp if the player was low level
- fixed UW hud options missing from install

## **1.0.8**

**Added**
- Statues of Cyrodiil
- Little Locations
- Little Quests
- Tribal Minotaur Camps
- Vampires Cursed Arsenal
- Sinweaver Replacer
- Hircine Quest Expansion
- Lived In - Arcane University
- Lived In - Imperial Waterfront - tweaked to improve fps
- Lived In - Imperial Gateway - tweaked to improve fps
- Lived In - Imperial Docks - tweaked to improve fps
- Realistic High Quality Skin
- Young Textures Revamped
- Indoril Odyssey
- Urban Bypass - Alternative City Entrances and Exits
- Mages Guild (Remastered)
- Oblivion Travelers
- Smithing
- More Natural Elf Male Head
- More Natural Elf Female Head
- Nerfed Damage Enchantments
- Devastation of Kvatch Redux Remastered
- Balanced NPC Level Cap
- Simple Creature Level Cap
- Faster Sleep Wait
- Better City Gate Sound FX
- Wooden Door SFX

**Removed**
- Better Dialogue - I would rather have paused dialogue menus than deal with npcs moving while you talk to them every other conversation. Also potentially causes issues with scheduling since time is not truly paused.
- Aldos Othran VA Restored
- Beast Voice Variety
- Shivering Isles Voice Acting Restored - the way these mods are implemented causes the affected npcs to lose their lip sync

**Updated**
- Guild Advancement
- Core Survival (Needs - Cooking - Fishing)

**Changes**
- weapons will now recharge 50% of their charge per day (was 3,200 points per day) to not totally invalidate soul gems
- reduced amount of mudcrab spawns in leveled lists
- increased slope climbing speed
- no longer need to sleep to level up, it just happens automatically
- nerfed enchantments on dark brotherhood equipment
- spellmaking and enchanting altars in the mages guildhalls will now use the frostcrag altar model to look a bit more official, like they are officially sanctioned by the arcane university
- increased gold cost to enchant items significantly
- arena raiment now adds 50% resistance to paralysis, and the raiment of valor adds 100% resistance
- arena combatants now all have 100 sneak and passive night eye, so they can more easily detect if the player is trying to sneak back in one of the hallways
- nerfed damage of trophy boars
- added ores from Smithing to blacksmith leveled lists

**Bugfixes**
- fixed several more clipping conflicts in the Anvil and Chorrol Mages Guild
- fixed several clipping conflicts and small issues in the Cheydinhal Sanctuary
- fixed Land Dreugh being unable to attack

## **1.0.7**

**Added**
- Sketchy Merchants
- GSR Stealth Crime n Thievery
- Gamblers of Cyrodiil
- Yami's Conjuration Rebalanced
- Yami's Lore Friendly Daedric Artifacts
- More Unique look for Unique Daedric Realms
- Sambuca's Weapons Overhaul
- Sambuca's Badass Enemies
- Immersive Quest Marker Overhaul

**Updated**
- Let's Eat - Core Survival Version

**Removed**
- Responsive Combat AI - redundant

**Changes**
- enabled health regen by default
- further reduced necromancer and mythic dawn enchantments to lower the sell value
- Trophy Boars and Bucks will now drop a higher value hide than their regular counterparts + fixed AI for Trophy Bucks to run away now
- Mudcrab Chitin and Rat Pelts no longer have Cure Disease as their first alchemical property as this created an extremely easy way to get rid of diseases. Instead Chitin now has waterwalking and Rat Pelts have Resist Disease as the first property
- Skeleton key now fortifies luck by 10 instead of sneak by 25
- reworked Divine blessing tiers, see [Gods and Worship](https://github.com/sasquatch678/A-Painted-World---Remastered/blob/main/Gameplay/Miscellaneous.md) for details
- reduced scale of giant slaughterfish, and the amount of items in its inventory
- reduced attack reach of all mudcrab variants and skeletons
- disabled spell burn by default as I find getting hit by a spell generally punishing enough without it

**Bugfixes**
- fixed issues with the arena raiment
- fixed the emperor's entourage getting stuck at the door during the tutorial where the wall breaks open with rats

## **1.0.6**

**Added**
- Beneficial Enchantment Glow Begone
- TES4R Civis Sheep Wander Fix
- Noble Horse Armour - Steel Horse Armour Retexture
- Reduced Procedural Slope Leaning
- Better Reticle
- Devotion - Blessings Remastered
- Dark Brotherhood Sanctuary Player Room
- Dangerous Waters
- Quick Cast (Cast Automatically)
- No Vignettes
- SM Combat Hide

**Updated**
- Ultimate Dialogue Overhaul
- Core Survival

**Removed**
- Mad Spell Pack - LUA Magic Effects - UE4SS - just doesn't fit into the list very well and causes black screen issue/crashes
- Mad Mod Config Menu - it can apparently cause some crashes on load and there just isn't a great reason to keep it
- Rebalanced Movement - Slower Run and Sprint - redundant and could have a conflicting hook with Analog Controller Speed and remove Inertia - Gliding (UE4SS)

**Changes**
- made Imperial Palace Guard armor playable
- made sunrises a bit less purple
- nerfed run and sprint speeds to a reasonable level

**Bugfixes**
- downgraded Wonger's Shield on Back to 0.3 to avoid ctd issues

## **1.0.5**

**Added**
- Arborwatch interior renovation
- Waterfront Shack interior renovation
- Cheydinhal House interior improvement
- Miaura's Dunbarrow Cove Enchanted
- Immersive Player Homes - Deepscorn Hollow
- Unique Elemental Spells
- Unread Skill Books Glow
- ORWO - Ghosts and Spirits
- Vile Lair DLC - Tweaks and Fixes
- Benirus Minor Makeover
- Practical Arsenal - Fine Steel
- Protective Headwear - Guard
- Protective Headgear - Steel Closed Helmet
- Protective Headgear - Iron
- Portals to Hell
- Knights of the White Stallion Armor
- Another Lock Retexture
- Thieves Guild Hoods
- Hooded Outlaws
- No Starting Spells
- Original Font (Kingthings Petrock)
- Mages Wear Robes (Mages Guild Outfit Overhaul)
- Two-handed Weapons Reach and Damage Increased
- IRON ARMOR - BATTLEWORN RETEXTURE
- Enemy's Weapon Stays on Corpse
- Faster Mountain Slope Climbing

**Removed**
- Eli's Waterfront Shack Overhaul - causing crashes
- Leyawiin Home Overhaul - invalidates home upgrade system
- No Player Health Regen - can be added via Altar.ini instead, better to avoid UE4SS where possible

**Changes**
- Rebalanced robe enchantments (again). Only Mythic Dawn, Necromancer, and Mages, Apprentice, and Conjurer robes have enchantments now.
- High elf Highborn power now restores magicka over 60 seconds instead of fortifying intelligence and dispel. The Reman upgrade now adds spell absorb instead of spell reflect, and the Sidri upgrade is now the only one with the dispel.
- Khajiit no longer have Eye of Night as a bonus lesser power, instead the effects are baked into Prowl
- Nord Sidri and Hestra effects have been swapped
- Orc Stormrunner passive now grants 15% magic resistance and 25% resistance to shock (was just 50% shock resistance)
- Breton magic resist is now spell absorb. Reman upgrade now also adds 50% spell reflect. Sidri upgrade now grants 75 Chameleon
- the skeleton key now fortifies sneak by 25 points, rather than a borderline useless 40 points of security
- greatly reduced the amount of junk you start with when using the alternate start mod

**Bugfixes**
- fixed equipment not degrading by default
- fixed some clipping conflicts between Infinitum Compendium and Available Arcane Enchanters

## **1.0.4**

**Added**
- Ultimate Dialogue Overhaul

**Updated**
- Core Survival
- Core Survival SFX Addon

**Removed**
- Backpacks of Cyrodiil - causing crashes
- Mad OBScript Extender - redundant
- Close Menus - causing crashes
- Spell & Arrow Stagger Chance - causing crashes
- Map Experience Overhaul - causing crashes
- Dynamic Multiple Summons - causing crashes
- Statues of Cyrodiil - causing crashes

**Changes**
- rebalanced robe enchantments

**Bugfixes**
- fixed bug that could cause a low level character to deal 0 damage when playing on a high difficulty setting

## **1.0.3**

**Added**
- TesSyncMap
- MagicLoader2
- Armored Legion Horses
- No Player Health Regen (optional)
- Wayshrines - Quaint addon (non SyncMap version)
- Pell's Gate - Quaint addon
- Inns - Quaint addon
- Quaint Roads - More Road Signs
- Constant Orrery Effects
- Daedra Are Actually Bad
- Better Oblivion Crisis - Cultists Replace Conjurers
- Roadside Grass to Little Weeds
- Vamped Up Vampires
- Infinitum Compendium
- Unseelium's Sufferthorn - Standalone
- Dark Brotherhood Arsenal ReDone
- Arena Armor Overhaul
- Backpacks of Cyrodiil
- Robes Plus - Mage Arsenal
- Diverse Staves
- Enhanced Goblin Wars
- Faction Home Improvements
- Mythic Dawn Rising
- Statues of Cyrodiil
- Stronger Bosses
- The True Staff of Mannimarco
- Core Survival
- Core Survival SFX addon
- Let's Eat - Core Survival version
- Core Survival Simple Hunting Overhaul Patch
- Core Survival TesSyncMap Patch

**Updated**
- Reshade to latest version

**Changes**
- added Telekinesis script from Supreme Magicka to Thief's Spree, so you can use it to blink/teleport
- altar blessings now last for 1800s (was 300) and wayshrines last for 3600s (was 600)
- changed major skills for Knight, Warrior, Barbarian, Crusader, Archer, and Battlemage to not have more than one weapon skill so they aren't so useless
- slightly improved color grading
- removed unused reshade shaders for quicker shader compiling

**Bugfixes**
- fixed missing string table entry for khajiit stalk passive, and ayleid well, rune stone, and obelisk of order map markers
- fixed shadow's prowl lesser power causing the player to stay (visually) permanently invisible by removing the chameleon effect
- fixed lighting/fog bug that could appear in the following cells: Fort Farragut, Fort Sutch, Cheydinhal Sanctuary, Battlehorn Castle Master Bedroom, and the Archmage's Lobby
- fixed some mudcrabs moving extremely quickly
- fixed several "Trophy" creatures which could drop duplicate versions of pelts/fat/meat/ingredients that did not stack
- fixed conflicts with Quest Journal Directions and Battlehorn Castle Expanded
- fixed altars not restoring an attribute
- fixed being unable to buy gardens for player homes

## **1.0.2**

**Removed**
- MagicLoader and every mod that was dependent on it
- TesSyncMap and every mod that was dependent on it
- NPC Appearance Manager and every mod that was dependent on it
- RaceMenu Utilities

## **1.0.1**

**Removed**
- Skip Intro Screens - apparently it can sometimes cause issues launching the game
- Alternative Intro Main Menu
- Kwa Stacking Notifications - incompatible with Notification Watchdog

**Bugfixes**
- fixed Reshade not initializing correctly
- fixed being unable to use spacebar to skip/close menus
