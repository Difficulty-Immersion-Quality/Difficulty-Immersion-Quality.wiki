---
title: "\U0001F7E3 Wabbajack"
---
![Wiki_Banner_35.png](uploads/Banners/Wiki_Banner_35.png){width="1000" height="65"}

# :bookmark_tabs: Wiki Pages

[[:homes: Home|00-Home]]

**Installation and updating:**

- [[:white_check_mark: Pre-Install: System Requirements|01-Prerequisites]]
- [[:orange_circle: Vortex & BG3MM|02-Vortex-&-BG3MM]]
- [[:purple_circle: Wabbajack|03-Wabbajack]]
- [[:inbox_tray: Updating|04-Updating]]

**Support:**

- [[:pushpin: Important Info + Known Issues|05-Important-Info-+-Known-Issues]]
- [[⚡ Troubleshooting Guides|06-Troubleshooting-Guides]]
- [[❗ Help and Bug Reports|07-Help-and-Bug-Reports]]

**Further information:**

- [[:book: Changelogs|04-Changelogs]]
- [[:dividers: Included Mods|06-Included-Mods]]

# :books: Table of Contents

[[_TOC_]]

---

![Wiki_Banner_3.png](uploads/Banners/Wiki_Banner_3.png){width="1000" height="65"}

# :bookmark_tabs: 1: Installation Guide - Wabbajack

> [!important]
>
> If you're looking to install DIQ via [[:orange_circle: Vortex & BG3MM|02-Vortex-&-BG3MM]], please see the other page. These are mutually exclusive installation methods.

---

![Wiki_Banner_32.png](uploads/Banners/Wiki_Banner_32.png){width="1000" height="65"}

## Section 1: Requirements

* Windows 10 or 11 operating system, as MacOS is not supported. Linux is unofficially supported. See more below.
* Meet the BG3 minimum requirements for PC specs.
* An SSD is **HIGHLY RECOMMENDED.** HDDs will struggle heavily with this list.
* \~195GB of space for the download and install. You can save \~88GB of space by deleting the downloaded archives after installation. 
* 16GB minimum of RAM. Playing with 16GB of RAM is not recommended, but is possible if all other applications are closed. Expect slowdowns and performance issues, primarily in Act III. For Linux users, the list is generally less performant than Windows. As such, 32GB of RAM is heavily recommended for Linux.
* A legal copy of Baldur's Gate 3 obtained through [**Steam**](https://store.steampowered.com/about) or [**GOG**](https://www.gog.com/en), installed and ran one time before [**Wabbajack**](https://www.wabbajack.org/) installation.
* An entirely clean Baldur's Gate 3 root.
* A Nexus premium account is VERY HEAVILY recommended.
* The [**Wabbajack**](https://www.wabbajack.org/) program.
* Install [**Visual C++ x64**](https://aka.ms/vs/17/release/vc_redist.x64.exe).
* Install [**.NET Runtime 8.X.X Desktop x64**](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-8.0.13-windows-x64-installer).
* Install [**.NET 6.0 Runtime Desktop x64**](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-6.0.30-windows-x64-installer).

---

![Wiki_Banner_26.png](uploads/Banners/Wiki_Banner_26.png){width="1000" height="65"}

## Section 2: Ensuring a clean BG3 Root

It is imperative that your BG3 root is fully clean. Before installing the [**Wabbajack**](https://www.wabbajack.org/), nuke BG3 by performing the following steps:

* Boot BG3 and ensure that you are not logged into the in-game mod manager (IGMM) by loading into the main title screen and clicking your profile icon in the bottom right of the main menu. If you are not logged in, it will say `mod.io disconnected`. This is what we want. If you are logged in, log out and deactivate all IGMM mods.
* Uninstall the game via [**Steam**](https://store.steampowered.com/about) or [**GOG**](https://www.gog.com/en), whichever you have.
* Delete your installation folder for BG3 from [**Steam**](https://store.steampowered.com/about) or [**GOG**](https://www.gog.com/en). This is found within your Steam Library.
* Delete the `LarianStudios` `%localappdata%` folder.
* If you have previously modded BG3 using [Norbyte's Script Extender](https://github.com/Norbyte/bg3se), also delete the `BG3ScriptExtender` folder inside of the %localappdata% folder.
* Reinstall BG3 from [**Steam**](https://store.steampowered.com/about) or [**GOG**](https://www.gog.com/en) onto a root folder. This is absolutely a necessary step. If you have only one drive, you can utilize the [Steam Library Manager](https://github.com/mertcreates/Steam-Library-Manager) to create a new library for your games that is not contained within Program Files. Examples are not limited to but include `D:\Steam\steamapps\common\BaldursGate3` or `C:\SteamLibrary\steamapps\common\BaldursGate3`. Installing to a root folder and outside of _ProgramFiles_ ensures maximum compatibility with [**Wabbajack**](https://www.wabbajack.org/).
* Launch the game once to ensure everything is working purely vanilla.

---

![Wiki_Banner_37.png](uploads/Banners/Wiki_Banner_37.png){width="1000" height="65"}

## Section 3: Creating a Difficulty, Immersion, Quality Folder

Create a folder on your machine, preferentially as close to a root as possible. I use `D:\Modding\DIQ`, but you are free to use whatever you want. Just make it as close to the root of the drive as you possibly can. For those less versed in technology, the "root" of a drive is as close to the letter as you can be. An example of as close to the root as you can be would be `C:\DIQ`. You cannot possibly get closer to the root of the C drive than that, and the same goes for any other drive letter. We will refer to this directory as the MO2 instance from here on out. If I reference MO2 instance, it refers to this folder.

---

![Wiki_Banner_40.png](uploads/Banners/Wiki_Banner_40.png){width="1000" height="65"}

## Section 4: Downloading and installing Difficulty, Immersion, Quality via Wabbajack

Now is time to download and install the list. Do this by opening [**Wabbajack**](https://www.wabbajack.org/), proceeding to "Browse Lists," selecting "Baldur's Gate 3" under the "Game" dropdown, filtering for "non-featured" and "NSFW" lists at the same time and clicking on [Difficulty, Immersion, Quality](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv)'s listing. You will then select the folder we created in [Section 3: Creating a Difficulty, Immersion, Quality Folder](#section-3-creating-a-difficulty-immersion-quality-folder) to install the [**MO2**](https://www.modorganizer.org/) instance to via Wabbajack. Wabbajack will then assign a downloads folder inside of the DIQ folder you just made. You may change this if you wish, but for simplicity's sake, I prefer to keep my downloaded archives inside of the MO2 instance.

Nexus Premium is heavily recommended, as outlined in Section 1. This will dramatically speed up the process and make it a simple waiting game. The program will then download archives, unpack them, and reinstall file for file the instance directly into the folder you've selected. Do not close or stop the program during this period, even if it appears to be not responding.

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
> This is to ensure that any future hotfixes that Larian pushes that often introduce new bugs or issues to the game are not automatically downloaded. Never launch the game via [**Steam**](https://store.steampowered.com/about) if you are playing with mods, always launch the game via the [**Mod Organizer 2**](https://www.modorganizer.org/) program located in your [Difficulty, Immersion, Quality](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv) install.

---

![Wiki_Banner_55.png](/Difficulty-Immersion-Quality/Difficulty-Immersion-Quality/-/wikis/uploads/Banners/Wiki_Banner_55.png){width="1000" height="65"}

## Section 7: Setting Up MO2 & Clearing Your Overwrite

Look for the [**MO2**](https://www.modorganizer.org/) `ModOrganizer.exe` inside of your [Difficulty, Immersion, Quality](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv) install folder and double click it.

In [**MO2**](https://www.modorganizer.org/), at the bottom of your list of mods you will see "Overwrite". Ensure this is cleared by right clicking it and selecting "Clear overwrite...", you will be prompted to recursively delete the contents, select "OK".

> [!note]
>
> Nothing of value is lost from this unless you're customizing configs yourself in game, but given this is the initial installation there should be absolutely nothing of value in here. You can wipe the overwrite folder as much as you want, it might even be beneficial.

---

![Wiki_Banner_47.png](uploads/Banners/Wiki_Banner_47.png){width="1000" height="65"}

## Section 8: Launching the game via Mod Organizer 2 and selecting optional mods

The only thing left to do outside of the game is select any optional mods you want before launching the game.

> [!warning]
>
> If your game install and DIQ install are on different drives you will need to swap the root builder from "link" to "copy".
>
> 1. Select root builder (the puzzle piece looking icon at the top of MO2)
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
> If you're using addon collections (EXTRAS or HORNY) it's recommend you enable all of the mods with the tag. While using just some is likely possible it's intended that they are used together, not enabling all of them may lead to unintended loss of functionality. However, be sure to **READ** all optional or addon mods that have notes beside them. Notes in white are important information about the mod, while notes in red are **MUST READ!**

> [!important]
>
> Be sure to read any notes for the mods directly to the right of the mod name. Red note lines are inserted by me to offer additional steps for certain optional or extras mods.

---

![Wiki_Banner_29.png](uploads/Banners/Wiki_Banner_29.png){width="1000" height="65"}

## Section 9: In-Game Settings and Starting a Playthrough

[Difficulty, Immersion, Quality](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv) has a few in game settings that need adjusting. To start with, to ensure maximum compatibility with modded cosmetics, you absolutely **MUST** have "Animation Level of Detail" set to "High". Failure to do this will cause issues with modded heads and other cosmetics, such as hairs.\
\
When starting a new playthrough, select the custom difficulty option. Hit the "_Restore Default_" button, and select the "_Honour Ruleset_" at the top to play [Difficulty, Immersion, Quality](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv)'s intended experience. If you don't do this now, you will not be able to do it later, and the Honour Ruleset is very important to play the intended experience!

\
![](https://i.postimg.cc/hvGTCQBR/custom-difficulty-options.gif)

---

![Wiki_Banner_61.png](uploads/Banners/Wiki_Banner_61.png){width="1000" height="65"}

## Section 10: Unofficial Linux Support

> [!important]
>
> Follow every single step in this section! Failure to do so will result in a non-working wabbajack install. Make sure to read everything in all of its detail. Respect your time, and the time of those that you would enlist to help you in the discord should your install fail!

Currently, I (vexorant) do "unofficially" support Linux users that wish to utilize the Wabbajack fork. There are some specific instructions these users will have to follow to use the list on Linux. I currently use the list on CachyOS. Before I get into the meat of the guide, a special thank you to UncleSlapnuts and Ashesofamind on the Baldur's Goonsacks discord for paving the path to get this list working on Linux. Without them, this unofficial guide would not exist on the Wiki. Be sure to give them your thanks if you join the discord!

First of all, ensure you have read and followed section 1, excluding the requirements for C++ and .NET runtimes. You will absolutely need to meet the minimum requirements to run DIQ on Linux, as it's a bit less performant than on Windows.

After following section 1 of this guide, ensure you have selected the proton compatibility layer you'd like to use in Baldur's Gate 3 on Steam and launch and run the game to the main menu at least one time.

> [!note]
>
> You are theoretically able to use any compatibility layer for DIQ and BG3, but Proton-CachyOS, Proton-GE, and Proton Experimental are the most recommended and highest success rate.

![image.png](uploads/05f3400d255a91fb77e964efa622f7a0/image.png){width="835" height="600"}

> [!warning]
>
> **Ensure that you have selected your compatibility layer and run the game to the main menu at least one time before continuing! Failure to do so will be _catastrophic_ and result in issues!**

While still in Steam, add the following command to the "General" tab for Baldur's Gate 3.

```
gamemoderun WINEDLLOVERRIDES="DWrite.dll=n,b" %command% --skip-launcher
```

![image.png](uploads/ac74aad19c57eead3f62e6157af19a1c/image.png){width="835" height="600"}

Next, ensure your system is entirely up to date. For my distro, which is CachyOS, that is done through the terminal using "sudo pacman -Syu." Research what your update command is for your distro. I cannot provide this for you.

![image.png](uploads/1971535351b01fffb7c92206b537cca9/image.png){width="900" height="108"}

Now download and install [Jackify](https://github.com/Omni-guides/Jackify) from GitHub. In my use case, I am using the AppImage provided in the Releases tab on the Jackify GitHub. All credit to Omniborous for this spectacular software. I keep my Jackify inside of /home/vexorant/Documents/Jackify. You are welcome to keep it anywhere you'd like, but make sure you remember where you're placing the AppImage. As with all AppImage applications, you will have to ensure the AppImage has executable permissions. If your Jackify is in the same place as mine, your command in terminal to make the AppImage executable would look like this.

_cd /home/vexorant/Documents/Jackify_

_chmod +x Jackify.AppImage_

> [!note]
>
> Alternatively, if your file manager supports such an option, you can right click the AppImage, select properties, and tick the executable box, or "Allow this file to run as a program."

Now, in Jackify, click the "Modlist Tasks" button. Then click "Install a Modlist (Automated)." Under "Game Type," select "Other." Then, click on "Select Modlist." Search for DIQ on Jackify.

> [!important]
>
> Ensure when searching within Jackify that the "Show NSFW" box is ticked. If this is not selected, DIQ will not appear.

![image.png](uploads/e386b36cc1fd11bd76922c5a27f856e7/image.png){width="900" height="555"}

Finish this step by selecting an install and downloads directory. Mine are as shown below. Yours can be whatever you'd like.

![image.png](uploads/a065588a7c3ab1dd6de984160ea7a898/image.png){width="900" height="521"}

Once this looks correct, press "Start Installation." If your directories are previously uncreated, Jackify will ask you if you'd like to create them. Simply select "Yes."

![image.png](uploads/a9df0db8d8fab33b10ec4c2a23b94ff4/image.png){width="557" height="592"}

Jackify will then pop up with the box above. Simply select continue, as we will handle all configuration using the NaK tool. Allow the modlist to download and install to the directory you've selected. Once it's finished, the folder should look like this.

![image.png](uploads/af0aa44b514385c767d47d7be7c5b794/image.png){width="900" height="532"}

> [!note]
>
> Jackify may warn you about its inability to automatically configure the list. That is fine, as it does not concern us.

Now it's time to download and install [NaK.](https://github.com/SulfurNitride/NaK) Get it from the Releases tab of the linked GitHub. Unzip the .zip file into a directory you will remember. It will contain only a single file. Double click the file in the directory and you will see the following screen.

![image.png](uploads/ad7629aba789150c0ca092de8a8f129a/image.png){width="577" height="600"}

Now click the MO2 tab on the left side of the program. Click the "Setup Existing MO2" button.

![image.png](uploads/e69d1b742beb5ecf3e83435ae945fcf6/image.png){width="577" height="600"}

Insert the name you'd like your Steam shortcut to have in your Steam library. I use the name "Difficulty, Immersion, Quality."

![image.png](uploads/6eb43f5be311e5a8e7c5a08167af2cb0/image.png){width="577" height="600"}

Click Next. Type in your existing MO2 directory. Mine, as previously mentioned, is at /home/vexorant/Games/DIQ.

![image.png](uploads/2165a5e846ce3b63d5ca9dbaf8242085/image.png){width="580" height="600"}

You will now see a page that looks like this.

![image.png](uploads/ed141476af8b344c570d9e1514faf5bd/image.png){width="582" height="600"}

Here, you absolutely must select the proton compatibility layer you are using for Baldur's Gate 3. In my case, it will be Proton-CachyOS Latest. Then, click Setup Instance. You may have different options for proton, but if you've followed all the instructions up to this point, the proton layer you used for Baldur's Gate 3 should absolutely be here in this list. Allow NaK to run and do it's thing. It will take a few minutes.

![image.png](uploads/5633b5bbee6f516fc0820cbe7dd18e0b/image.png){width="581" height="600"}

The following screen will pop up. I recommend to just keep the settings to default.

![image.png](uploads/e46db1475006db30fb3486e1ad11f391/image.png){width="581" height="600"}

Finally, you will see this screen. This means your DIQ is ready to launch. Navigate to Steam and open the new game listing in your library called "Difficulty, Immersion, Quality" or whatever you named it.

![image.png](uploads/cca5e30c707a82e2723c688f604010da/image.png){width="581" height="600"}

You will then see Baldur's Goonsack's scary face pop up on your screen and MO2 will open. It may ask you to associate the program with NXM links. It does not matter what you select here, as it won't work without further NaK configuration, which I am not getting into in this guide. You will then see this screen.

![image.png](uploads/4f8cb30c405c59a221d8762461e59b64/image.png){width="900" height="547"}

I recommend you copy a new profile by clicking the "Profile" box dropdown, selecting \<Manage\>, and copying the default Difficulty, Immersion, Quality profile. This is so that you don't touch the default settings in case something goes wrong.

![image.png](uploads/d5862b8bf0e2e06fc7d97cb7b3bf5a00/image.png){width="380" height="272"}

This is what I've named mine. Once you've created that profile, select it with the button in the bottom of that window. You are now free to sort the \[OPTIONAL\], \[EXTRAS\], and \[HORNY\] mods using the "Filter" on the bottom of the left pane in MO2.

![image.png](uploads/c86c01d336bf39c359b9b1bbef3979b3/image.png){width="900" height="551"}

Here is an example of what sorting for \[OPTIONAL\] looks like.

> [!warning]
>
> Make sure to read all the notes attached to each optional, extras, and horny mod. Some of them are marked as do not enable, or incompatible currently with the collection, and are only there for 1:1 parity with the main Difficulty, Immersion, Quality branch on Vortex.

Once you are done getting whatever optionals you want, click the red and white puzzle piece at the top of MO2. Open the Root Builder menu.

![image.png](uploads/ed849b930412bc47be9093567be1f76f/image.png){width="900" height="551"}

Ensure that Root Builder is set to Copy. It may default to Link. You absolutely must change it to Copy, as seen below.

![image.png](uploads/701ad727afc8be1c08f607dd9626f98a/image.png){width="900" height="551"}

After selecting the Copy option, click "Build," and then click "Sync." Any time you make changes to your mods in MO2 on Linux, you must "Clear" in Root Builder. Then you must Build and Sync again.

Root Builder will look like this. Once you've done all of these steps, close Root Builder and you can now launch DIQ using MO2 by clicking the orange "Run" button in the top right of MO2. MO2 may hang for a moment. Allow it to work. The MO2 program will then lock, and you should see the game launch and a Script Extender console open.

> [!warning]
>
> **DO NOT EVER UNLOCK MO2 WHILE THE GAME IS RUNNING. ALLOW MO2 TO LOCK AND UNLOCK WHEN THE PROGRAM LAUNCHES, AND ALLOW IT TO LOCK WHEN CLOSING THE GAME. FAILURE TO DO SO CAN CAUSE ISSUES WITH YOUR SAVE!!!**

This concludes the unofficial Linux DIQ guide. Any questions please direct them to the [Discord](https://discord.gg/baldursgoonsacks) in the #unofficial-linux-help channel.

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