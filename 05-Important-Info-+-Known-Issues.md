---
title: "\U0001F4CC Important Info + Known Issues"
---
![Wiki_Banner_14.png](uploads/Banners/Wiki_Banner_14.png){width="1000" height="65"}

# :bookmark_tabs: Wiki Pages

[[:homes: Home|01-Home]]

**Installation and updating:**

- [[:orange_circle: Vortex & BG3MM|02-Vortex-&-BG3MM]]
- [[:purple_circle: Wabbajack|03-Wabbajack]]

**Further information:**

- [[:book: Changelogs|04-Changelogs]]
- [[:pushpin: Important Info + Known Issues|05-Important-Info-+-Known-Issues]]
- [[:dividers: Included Mods|06-Included-Mods]]

# :books: Table of Contents

[[_TOC_]]

---

![Wiki_Banner_49.png](uploads/Banners/Wiki_Banner_49.png){width="1000" height="65"}

# 🎮Gameplay

* [WASD Character Movement](https://www.nexusmods.com/baldursgate3/mods/781) keybinds:\
  - Auto-run, by default with **_Shift_**+**_W_**.\
  - Toggle between jogging and walking, by default with **_Insert_**. \
  - Toggle the mod on and off with **_Caps Lock_**.\
  ![](https://i.postimg.cc/k5sgjq1b/781-1691761313-2064208011.webp){width="inherit" height="inherit"}
* [Configurable Party Limit](https://www.nexusmods.com/baldursgate3/mods/11172) By default the party limit is still 4, edit the limit through the [MCM](https://www.nexusmods.com/baldursgate3/mods/9162) in-game.\
  **Note:** Increasing the party limit beyond 4 has its own set of bugs, educate yourself on the subject by reading the mod's page.
* [Animate Dead Plus Plus - Necromancy Patch](https://www.nexusmods.com/baldursgate3/mods/642) and [Automated Summons](https://www.nexusmods.com/baldursgate3/mods/10922) will add some toggleable passives to your main character whenever you first Short Rest or toggle Non-Lethal Attacks.\
  This GIF shows the two automation toggles for summons and the button to remove all these passives from your character, which is only really useful for updating or removing the mods.\
  There is another which is not shown here which toggles the corpse requirement for Necromancy summons off.\
  ![](https://i.postimg.cc/FsnDMTJf/Untitled-1000-x-250-px.gif){width="inherit" height="inherit"}

---

![Wiki_Banner_8.png](uploads/Banners/Wiki_Banner_8.png){width="1000" height="65"}

# 📦 Custom Items and Where to Find Them

You can purchase custom items from [Withers](https://bg3.wiki/wiki/Withers) through the power of [Trade with Withers](https://www.nexusmods.com/baldursgate3/mods/2458) and [DIQ Patches - Treasure Tables and More](https://www.nexusmods.com/baldursgate3/mods/9095)! The items primarily serve some gameplay functionality, and cosmetic clothing and dye only show up if the [DIQ Patches - Treasure Tables and More](https://www.nexusmods.com/baldursgate3/mods/9095) _No Cosmetics Patch_ is removed.

* All items included for cosmetic purposes have stats that reflect that, and are not accessible outside in the game world as it would be clutter.
* All other items are distributed through the game world for immersive and balanced acquisition. This is largely done by the mods that the items come from and not something heavily patched on my end.

> [!note]
>
> You don't really need to access cosmetics from Withers or elsewhere because you can just use [Armory - Auto-Transmog Vanity Outfit Manager](https://www.nexusmods.com/baldursgate3/mods/14717) For all your transmogging needs, view the mod page for further information, there's also a tutorial video [here](https://github.com/osirisOfGit/BG3_The_Armory/wiki/Tutorial-Video)!

> [!caution]
>
> * [Yield to Temptation - Tutorial Chest Anti-Cheat](https://www.nexusmods.com/baldursgate3/mods/4913) is included for a multitude of reasons, removing it defeats the purpose of all the item curation and will probably just crash your game on the nautaloid.
> * If [DIQ Patches - Treasure Tables and More](https://www.nexusmods.com/baldursgate3/mods/9095) _No Cosmetics Patch_ is removed trading with Withers will take substantially longer and seemingly freeze the game temporarily.

> [!tip]
>
> Wither's doesn't have a dialogue option for trading, you have to use the button shown below.
>
> ![](https://i.postimg.cc/BvnHJ0BD/Screenshot-2024-05-19-062307.png)

---

![Wiki_Banner_27.png](uploads/Banners/Wiki_Banner_27.png){width="1000" height="65"}

# :bookmark_tabs: 4: Additional Information

---

![Wiki_Banner_28.png](uploads/Banners/Wiki_Banner_28.png){width="1000" height="65"}

## :book: Mod Types

* All mods with a specific **_Mod Type_** are listed as such in their instructions on Vortex and below.
* All mods should be set as their correct type automatically upon finishing the installation process.

> [!tip]
>
> Selecting the **_Mod Type_** drop down box after double clicking on a mod allows you to change it, if needed. (**_Purge_** mods prior to making changes.)

* **_BG3 BG3SE_** - Only used by [Script Extender](https://www.nexusmods.com/baldursgate3/mods/2172). (deploys to the **_bin_** folder.)
* **_Engine Injector_** - Used by mods such as [WASD Character Movement](https://www.nexusmods.com/baldursgate3/mods/781), [Native Mod Loader](https://www.nexusmods.com/baldursgate3/mods/944), [Native Camera Tweaks](https://www.nexusmods.com/baldursgate3/mods/945), and [Baldur's Priority - CPU Performance FPS Optimizer](https://www.nexusmods.com/baldursgate3/mods/1326). (deploys to the **_bin_** folder. Mods require a **_bin_** folder in their file structure for correct deployment.)
* **_BG3 Loose_** - Used by many mods, mostly just texture/mesh replacers. (deploys to the **_data_** folder.)
* **_BG3 Replacer_** - Not currently used in the collection, would be used for setting up override mods for a Vortex only install. (deploys to the **_data_** folder.)
* **_BG3 LSLib_** - Only used by the [LSLib/Divine Tool](https://github.com/Norbyte/lslib), which is not being used in this collection. (doesn't deploy to anywhere.)

---

![Wiki_Banner_25.png](uploads/Banners/Wiki_Banner_25.png){width="1000" height="65"}

## :book: Folder Locations

> [!note]
>
> WIP.

**Script Extender related Appdata folders:**

* [Script Extender](https://github.com/Norbyte/bg3se) itself, you'll find the SE versions from auto updates here: `%localappdata%\BG3ScriptExtender`
* This is where you'll find all the SE configs/caches for mods using SE: `%localappdata%\Larian Studios\Baldur's Gate 3\Script Extender`

**Crash logs and stuff:**

`Steam\steamapps\common\Baldurs Gate 3\bin`