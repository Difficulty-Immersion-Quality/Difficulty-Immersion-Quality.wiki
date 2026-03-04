---
title: "\U0001F7E3 Wabbajack"
---
![Wiki_Banner_35.png](uploads/Banners/Wiki_Banner_35.png){width="1000" height="65"}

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

![Wiki_Banner_3.png](uploads/Banners/Wiki_Banner_3.png){width="1000" height="65"}

# :bookmark_tabs: 1: Installation Guide - Wabbajack

> [!important]
>
> If you're looking to install DIQ via [[:orange_circle: Vortex & BG3MM|02-Vortex-&-BG3MM]], please see the other page. These are mutually exclusive installation methods.

> [!caution]
>
> The 144.0 version of the Wabbajack isn't a perfect 1:1 of the collection; however, there's no game breaking issues and it's mostly just some missing cosmetic files. These inconsistencies will be resolved in the next release.

---

![Wiki_Banner_32.png](uploads/Banners/Wiki_Banner_32.png){width="1000" height="65"}

## Section 1: Requirements

* Windows operating system, as MacOS is not supported. Linux is supported using [**Proton or Wine**](https://www.reddit.com/r/linux4noobs/comments/1gmsxkx/how_to_download_steam_and_protonwine), but I am not able to help with troubleshooting as I am not a Linux user. Consider Linux voiding warranty.
* \~195GB of space for install. You can save \~88GB of space by deleting the downloaded archives after installation. 
* 32GB minimum of RAM is recommended. Playing with 16GB of RAM is not recommended, but is possible if all other applications are closed. Expect slowdowns and performance issues, primarily in Act III.
* A legal copy of Baldur's Gate 3 obtained through [**Steam**](https://store.steampowered.com/about) or [**GOG**](https://www.gog.com/en), installed and ran one time before [**Wabbajack**](https://www.wabbajack.org/) installation.
* A Nexus premium account is VERY HEAVILY recommended.
* The [**Wabbajack**](https://www.wabbajack.org/) program.
* Install [**Visual C++ x64**](https://aka.ms/vs/17/release/vc_redist.x64.exe).
* Install [**.NET Runtime 8.X.X Desktop x64**](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-8.0.13-windows-x64-installer).
* Install [**.NET 6.0 Runtime Desktop x64**](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-6.0.30-windows-x64-installer).

---

![Wiki_Banner_26.png](uploads/Banners/Wiki_Banner_26.png){width="1000" height="65"}

## Section 2: Ensuring a clean BG3 Root

It is imperative that your BG3 root is fully clean. Before installing the [**Wabbajack**](https://www.wabbajack.org/), nuke BG3 by performing the following steps:

* Uninstall the game via [**Steam**](https://store.steampowered.com/about) or [**GOG**](https://www.gog.com/en), whichever you have.
* Delete your installation folder for BG3 from [**Steam**](https://store.steampowered.com/about) or [**GOG**](https://www.gog.com/en).
* Delete the `LarianStudios` `%localappdata%` folder.
* Reinstall BG3 from [**Steam**](https://store.steampowered.com/about) or [**GOG**](https://www.gog.com/en) onto a root folder if possible. Examples are not limited to but include `D:\Steam\steamapps\common\BaldursGate3` or `C:\SteamLibrary\steamapps\common\BaldursGate3`. Installing to a root folder and outside of _ProgramFiles_ ensures maximum compatibility with [**Wabbajack**](https://www.wabbajack.org/).
* Launch the game once to ensure everything is working purely vanilla.

---

![Wiki_Banner_37.png](uploads/Banners/Wiki_Banner_37.png){width="1000" height="65"}

## Section 3: Creating a Difficulty, Immersion, Quality Folder

Create a folder on your machine, preferentially as close to a root as possible. I use `D:\Modding\DIQ`, but you are free to use whatever you want. Just make it as close to the root of the drive as you possibly can. For those less versed in technology, the "root" of a drive is as close to the letter as you can be. An example of as close to the root as you can be would be `C:\DIQ`. You cannot possibly get closer to the root of the C drive than that, and the same goes for any other drive letter.

---

![Wiki_Banner_40.png](uploads/Banners/Wiki_Banner_40.png){width="1000" height="65"}

## Section 4: Downloading and installing Difficulty, Immersion, Quality via Wabbajack

Now is time to download and install the list. There are two options for this.

#### _Option 1 (primary method):_ 

Install the list from the [**Wabbajack**](https://www.wabbajack.org/) launcher. Do this by opening [**Wabbajack**](https://www.wabbajack.org/), proceeding to "Browse Lists," selecting "Baldur's Gate 3" under the "Game" dropdown, and clicking on [Difficulty, Immersion, Quality](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv)'s listing. You will then select the folder we created in [Section 3: Creating a Difficulty, Immersion, Quality Folder](#section-3-creating-a-difficulty-immersion-quality-folder) to install the [**MO2**](https://www.modorganizer.org/) instance to via Wabbajack.

#### Option 2 (secondary method): 

Install the list from the _.wabbajack_ file hosted on the [**Discord**](https://discord.gg/baldursgoonsacks). Whenever the [**Wabbajack**](https://www.wabbajack.org/) is updated, Vexorant will upload the `.wabbajack` file you can install via the Browse Lists \> Install from Disk button in [**Wabbajack**](https://www.wabbajack.org/), and this file will be found in the modlist announcements channel. This option is secondary to the primary method and should only be used if you for some reason cannot find [Difficulty, Immersion, Quality](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv) on the list browser.

---

![Wiki_Banner_42.png](uploads/Banners/Wiki_Banner_42.png){width="1000" height="65"}

## Section 5: Disabling auto-updates for Baldur's Gate 3 on Steam

* Open your [**Steam**](https://store.steampowered.com/about) and navigate to your Games Library
* Right click the Baldur's Gate 3 listing
* Select Properties
* Select the Updates tab
* At the top, for "Automatic Updates," change it from "Use global setting" to "Wait until I launch the game."

> [!important]
>
> This is to ensure that any future hotfixes that Larian pushes that often introduce new bugs or issues to the game are not automatically downloaded. Never launch the game via [**Steam**](https://store.steampowered.com/about), always launch the game via the [**Mod Organizer 2**](https://www.modorganizer.org/) program located in your [Difficulty, Immersion, Quality](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv) install.

---

![Wiki_Banner_55.png](/Difficulty-Immersion-Quality/Difficulty-Immersion-Quality/-/wikis/uploads/Banners/Wiki_Banner_55.png){width="1000" height="65"}

## Section 7: Setting Up MO2 & Clearing Your Overwrite

Look for the [**MO2**](https://www.modorganizer.org/) `ModOrganizer.exe` inside of your [Difficulty, Immersion, Quality](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv) install folder and double click it.

In [**MO2**](https://www.modorganizer.org/), at the bottom of your list of mods you will see "Overwrite". Ensure this is cleared by right clicking it and selecting "Clear overwrite...", you will be prompted to recursively delete the contents, select "OK".

> [!note]
>
> Nothing of value is lost from this unless you're customising configs yourself in game, but given this is the initial installation there should be absolutely nothing of value in there. You can wipe the overwrite folder as much as you want, it might even be beneficial.

---

![Wiki_Banner_47.png](uploads/Banners/Wiki_Banner_47.png){width="1000" height="65"}

## Section 8: Launching the game via Mod Organizer 2 and selecting optional mods

The only thing left to do outside of the game is select any optional mods you want before launching the game.

> [!warning]
>
> If you any of your game install and DIQ install on different drives you will need to swap the root builder from "link" to "copy".
>
> 1. Select root builder (the puzzle piece looking thing at the top of MO2)
> 2. Change root builder from "link" to "copy"
> 3. Close MO2 (If you skip this step, you will have to run the game twice to get your `modsettings.lsx` to properly load)

Select any optional mod you want by clicking the empty checkmark box to the left of the mod name. The [**Wabbajack**](https://www.wabbajack.org/) for Difficulty, Immersion, Quality contains EVERY [Difficulty, Immersion, Quality](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv) Addon collection prepackaged. Sort through them by typing in the following tags in the left pane of [**MO2**](https://www.modorganizer.org/) at the bottom that says "Filter."

> [!note]
>
> \[OPTIONAL\] for [main collection](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv) optional mods.\
> \[EXTRAS\] for [DIQ Extras](https://www.nexusmods.com/games/baldursgate3/collections/k3zucg) mods.\
> \[HORNY\] for [DIQ Horny](https://www.nexusmods.com/games/baldursgate3/collections/1uysmm) mods.

> [!caution]
>
> If you're using addon collections it's recommend you enable all of the mods with the tag. While using just some is likely possible it's intended that they are used together, not enabling all of them may lead to unintended loss of functionality.

> [!important]
>
> Be sure to read any notes for the mods directly to the right of the mod name. Red note lines are inserted by me to offer additional steps for certain optional or extras mods.

---

![Wiki_Banner_29.png](uploads/Banners/Wiki_Banner_29.png){width="1000" height="65"}

## Section 9: In-Game Settings and Starting a Playthrough

[Difficulty, Immersion, Quality](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv) has a few in game settings that need adjusting. To start with, to ensure maximum compatibility with modded cosmetics, you absolutely MUST have "Animation Level of Detail" set to "High". Failure to do this will cause issues with modded heads and other cosmetics, such as hairs.\
\
When starting a new playthrough, select the custom difficulty option. Hit the "_Restore Default_" button, and select the "_Honour Ruleset_" at the top to play [Difficulty, Immersion, Quality](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv)'s intended experience. If you don't do this now, you will not be able to do it later, and the Honour Ruleset is very important to play the intended experience!

\
![](https://i.postimg.cc/hvGTCQBR/custom-difficulty-options.gif)

---

![Wiki_Banner_34.png](uploads/Banners/Wiki_Banner_34.png){width="1000" height="65"}

# :bookmark_tabs: 2: Updating Guide - Wabbajack

To update [Difficulty, Immersion, Quality](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv), follow the primary or secondary method again. Any mods that have not been changed, whether that be removal, addition, or modification, will not be redownloaded. This makes updating a fairly painless process, as all you need to do is select the same install directory you originally selected and run the [**Wabbajack**](https://www.wabbajack.org/) again. After you update, go to `%appdata%` and delete the `LevelCache` folder inside of the `Local/LarianStudios/Baldur's Gate 3` folder.

> [!important]
>
> Be sure to read any [[:book: Changelogs|04-Changelogs]] to ensure you follow all updating instructions needed for current playthroughs.

> [!warning]
>
> Not every update will be save safe, so make sure to read, read, read!