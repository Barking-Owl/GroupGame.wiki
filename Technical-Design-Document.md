**PREFACE:** The version of the game will be on **Unity 2020.3.26f1**. Question marks are low priority assets and may not be on the first release.

# 0. Table of Contents
1. [Asset List](#1-asset-list)
   - Credits
2. [Class Coding Assignments](#2-class-coding-assignments)
3. [Coding Organization](#3-coding-organization)
   - UML Diagram
4. [Coding Conventions](#4-coding-conventions)
5. [Other](#5-other)
   - Branching Policy

# 1. Asset List

This is for sprites, sounds, and music. Sprites are required - sounds and music can come later once the primary requirements of project are fulfilled. Name will be your GitHub name.

| Asset Name        | Artist           | Completed?  |
| ------------- |:-------------:| -----:|
| Charlie Archer      | Barking-Owl | YES |
| Basic Enemy (Melee)     | Barking-Owl      |   YES |
| Basic Enemy (Ranged)     | Barking-Owl      |   YES |
| Basic Enemy (Armored)     | Barking-Owl      |   YES |
| Dungeon Floor | Barking-Owl      |    YES |
| Dungeon Wall | Barking-Owl      |    YES |
| Outside Floor | Barking-Owl      |    YES |
| Boss (Based on Basic Melee Enemy) | Barking-Owl      |    YES (Depends on Basic Enemy (Melee)) |

Tiles will be based on prefabs and are placed accordingly (cubes with sprite as that material in the overworld, one cube or square is one tile). The projection is orthographic and based on **Unity 3D**.

## UI Elements

Because the game will have an inventory system and it is also an RPG, with the player being able to make various moves on their turn, there will be some requirements for the UI.

| Asset Name        | Artist           | Completed?  |
| ------------- |:-------------:| -----:|
| Overworld BG      | Barking-Owl | YES |
| Regular Battle BG     | Barking-Owl      |   YES |
| Boss Battle BG     | Barking-Owl      |   YES |
| Menu & Inventory Icon(?)     | Campinator      |   CUT |
| Item Icons(?)     | Campinator      |   CUT |
| Health Hearts     | Barking-Owl      |   CUT |
| Attack Icons(?)     | Barking-Owl      |   CUT |
| Inventory Grid (Box with Gradient) (?)    | Campinator      |   CUT |

Items would have been presented like a list. Icons for each of them are currently low priority.

## Level Design

The battle is simply putting your character on the left side and the enemy on the right, and with the battle UI/options on the bottom. For the rest, there are these levels:

* Tutorial Dungeon (DONE)

* First Dungeon (TO DO - Camera should also follow player)

* Overworld (**CUT**)

Due to time, we may simply have the first two, and the game will end by defeating a boss at first dungeon.

## Credits

For assets made by others. Currently blank.

# 2. Class Coding Assignments

Some classes, such as game manager will be worked on by the whole team. For others, it will mostly be a solo effort.

| Class Name        | Programmer           | Completed?  |
| ------------- |:-------------:| -----:|
| Game Manager      | All | YES |
| Canvas Managers     | All/TBD      |   YES  |
| Player's Script     | Campinator      |   YES |
| Enemy's Script (Basic)     | tcpeoples      |   MOSTLY FINISHED |
| Boss Script(?)     | All/TBD      |   CUT |
| Battle MANAGER     | Barking-Owl      |   YES |
| Inventory(?)     | All      |   CUT |
| Item/Weapons     | Campinator      |   ONLY HEALTH POTION |
| Chest/Loot(?)     | All/TBD      |   CUT |
| Prefab Manager     | tcpeoples      |   CUT |
| Tutorial Manager     | Campinator      |   YES |
| Door Script     | Campinator      |   YES |
| moveCamera     | Campinator      |   NO |

The canvas manager will mainly be a matter of making it interact with menu options. The battle canvas is the most complex one and will interact with a battlemanager script. The overworld HUD ought to have the player be able to heal and see their health.

Enemy will have a script, it will have variables, and those will be determined by the enemy prefab. Spawning enemies will be done in the level editor. We need to decide base stats for players and enemies

Since enemies are the source of loot, same with the boss (could simply check a boolean if they are the boss for prefabs), the chest script is low priority (**Cut** due to time).

Each item/weapon is its own object, and the inventory stores these in its list. Player will choose the item based on its index **(CUT)**.

**(CUT)** The inventory is displayed like a list, in its contents. However, there may not be an inventory system, and instead there will be a simplified version of it. The items below are necessary, but the shortsword may replace the knife, and only the healing potion will accumulate stocks. The shield will be automatically equipped, and the "items" option in the battle will simply go to a heal, with a number corresponding to the number of potions the player has.

As it seems the boss will be too similar to the enemy, for now they will use the enemy script. The healing potion will be a value for Charlie, and not require its own script.

| Item Name        | Programmer           | Completed?  |
| ------------- |:-------------:| -----:|
| Starter Knife      | Campinator | CUT |
| Shortsword      | Campinator | CUT |
| Healing Potion      | Campinator | NO |
| Bow(?)      | Campinator | CUT |
| Shield      | Campinator | CUT |

The player will have their weapon,  healing potions, and a shield that can be picked up from a defeated enemy. The weapon can subsequently be upgraded from defeating certain enemies.

# 3. Coding Organization

## UML Diagram

![](https://github.com/Barking-Owl/GroupGame/blob/main/ClassDiagram2.png)
We had Visual Studio make a UML Diagram.

# 4. Coding Conventions 

* If a sprite is just one sprite, like a tile, it should be named Sprite_NAME.

* If a sprite is an entire sheet, it should be named Spritesheet_NAME.

* Stats are all lower case, such as hitpoints.

* Materials are named Material_NAME.

* Sounds and Music are Sound_NAME and Track_NAME respectively, if we get to them.

Where NAME is the name of the thing in question.

# 5. Other

## Branching Policy

* The main branch (Barking-Owl's) is for the most up to date and working, and eventually the final project, change only if implemented changes work with the current main branch.

* Each team member gets own branch.

* The separate branches are to be used for testing. Discuss with other team members first before making final changes. Don't make merges at the end.

