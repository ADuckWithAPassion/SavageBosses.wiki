# Welcome to SavageBosses!

This is an attempt of replicating and improving the original Savage Realms SRQuests plugin. Credits to Acidsin and Cr0ssVtW (and others) for their work on the original plugin.

This plugin is intended to be used for the Savage Realms remake, created by Apallo123. Subsequently, its dependencies include SavageClasses (recoded by Apallo123/TahPie) and SavageQuests (recoded by me).

There are multiple sections of this plugin.

## 1) Custom Bosses
In an attempt to replicate the old Savage Realm's bosses, I have used NMS to override the default mob behaviour and insert my own. This allows for great control over how a mob can function. The limitations of this are that it requires knowledge of NMS, it requires updates whenever NMS updates, and it requires a lot of code. ![Image of Twiggy, the first custom boss created](https://i.imgur.com/wKkXEUZ.png)

## 2) Custom Mobs
After realising that these custom bosses were not scalable to mass-produce, I decided to take a new approach. This has led me to create custom mobs. A much less customisable version of Custom Bosses, but allows for quick creation of them in the bosses.yml file. ![As seen here](https://i.imgur.com/8w9H8p9.png). <br>These custom mobs have precoded generic abilities that can have custom parameters to give the mobs uniqueness. To spawn these custom mobs, all you do is place a mob spawner (of any type) and place a sign under it referring to a custom mob. ![Image of the Corrupted Paladin's, the first custom mob created](https://i.imgur.com/5MSIRxe.png) These are designed to be placed throughout the RPG world (or PVP world). They can drop vanilla items. ![Example of Berserker mob](https://i.imgur.com/CsNdB3i.png)

## 3) Custom Drops
All custom bosses have a preset difficulty, and this difficulty determines the loot you get from the boss. Lower difficulty bosses drop weaker items ![example of weak item](https://i.imgur.com/G12L1D5.png). Higher difficulty bosses drop much stronger items ![example of strong item](https://i.imgur.com/tuhvhK5.png) Certain items have special effects.![rares/epics/legendaries have firework explosions ](https://i.imgur.com/PZN6OuV.png)

## 4) More Custom Items
To add an extra layer of depth to the RPG/PVP system, I have added even more custom items that can drop from bosses on their death. These custom items can have many special effects, making them a valuable resource to have. These can be assigned to a boss by its name. ![Example of config ](https://i.imgur.com/6PGNWTV.png).<br> These custom effects can be easily coded and implemented on the server. ![Example of custom item](https://i.imgur.com/ApGRZMS.png) <br> Upon right clicking to consume the item, its effect will activate ![Example of custom item being used](https://i.imgur.com/byMfXBs.png) <br> The item will then be consumed upon successfully using it.<br> Bosses can also drop legendary items that are exclusive to the boss ![Example of legendary](https://i.imgur.com/GZ89EYY.png)