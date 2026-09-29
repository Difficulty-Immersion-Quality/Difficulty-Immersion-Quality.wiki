---
title: ⚡ Troubleshooting Guides
---
![Wiki_Banner_17.png](uploads/Banners/Wiki_Banner_17.png){width="1000" height="65"}

<!--TODO: new banner-->

# :bookmark_tabs: Wiki Pages

[[:homes: Home|00-Home]]

**Installation and updating:**

- [[:white_check_mark: Pre-Install: System Requirements|01-Prerequisites]]
- [[:orange_circle: Vortex & BG3MM|02-Vortex-&-BG3MM]]
- [[:purple_circle: Wabbajack|03-Wabbajack]]
- [[:inbox_tray: Updating|04-Updating]]

**Support:**

- [[:pushpin: Important Info + Known Issues|05-Important-Info-+-Known-Issues]]
- [[:zap: Troubleshooting Guides|06-Troubleshooting-Guides]]
- [[:exclamation: Help and Bug Reports|07-Help-and-Bug-Reports]]

**Further information:**

- [[:book: Changelogs|04-Changelogs]]
- [[:dividers: Included Mods|06-Included-Mods]]

# :books: Table of Contents

[[_TOC_]]

---

![Wiki_Banner_23.png](uploads/Banners/Wiki_Banner_23.png){width="1000" height="65"}

# :zap: Troubleshooting Guides

> [!caution]
>
> This page is yet to be adapted to explicitly support the [[:purple_circle: Wabbajack|03-Wabbajack]] install, though some of what exists here is still relevant for it.

> [!important]
>
> Refer to [[:pushpin: Important Info + Known Issues|05-Important-Info-+-Known-Issues]] if these guides are not resolving any issues you're experiencing.

---

![Wiki_Banner_39.png](uploads/Banners/Wiki_Banner_39.png){width="1000" height="65"}

## :bookmark_tabs: The Basics

---

### Basic Troubleshooting

The first thing you should be doing if there's pretty much any problem, especially regarding performance and stability.

1. If it's installed remove the [LSLib/Divine Tool](https://github.com/Norbyte/lslib) from [Vortex](https://www.nexusmods.com/about/vortex), **_Uninstall_** it, don't just **_Disable_** it.
2. **_Purge_** mods in [Vortex](https://www.nexusmods.com/about/vortex).
3. Verify integrity of game files through [Steam](https://store.steampowered.com/about/) or [GOG](https://www.gog.com/galaxy).
4. **_Deploy_** mods in [Vortex](https://www.nexusmods.com/about/vortex).
5. Restart your system, with the [Auto-Clean-Cache Script for Baldur's Gate 3](https://www.nexusmods.com/baldursgate3/mods/14495) installed.
6. **_Export_** the load order to the game from [BG3MM](https://github.com/LaughingLeader/BG3ModManager).
7. Launch the game from the DX11 .exe, or from [BG3MM](https://github.com/LaughingLeader/BG3ModManager) with DX11 enabled in the preferences.

> [!tip]
>
> The above and more is covered in the install guide, there's no harm in going back over installation instructions and making sure you've not missed something.

---

### Soft Rebooting Your Vortex Collection Install

This is generally followed for resolving [Vortex](https://www.nexusmods.com/about/vortex) installation issues. It should also be done if you've previously had the [LSLib/Divine Tool](https://github.com/Norbyte/lslib) installed when you shouldn't have, and are now stuck getting a warning about a "corrupt load order".

1. **_Purge_** mods in [Vortex](https://www.nexusmods.com/about/vortex).
2. Left click on any mod on the [Vortex](https://www.nexusmods.com/about/vortex) **_Mods_** page, then press **_CTRL + A_** to select all mods.
3. You will see an options bar in the bottom left, select **_Remove_**.\
   ![](https://i.postimg.cc/7h49BfCB/Screenshot-2024-08-03-215953.png){width="833" height="114"}
4. You will be greeted with a popup window with two boxes, tick the box for **_Remove Mods_** and leave it empty for **_Delete Archives_**.

   > [!important]
   >
   > Deleting archives means you will have to redownload the mods, and we don't want that.

   ![](https://i.postimg.cc/zByYJ20m/Screenshot-2024-08-03-215800.png){width="684" height="393"}
5. Remove the collection from the [Vortex](https://www.nexusmods.com/about/vortex) **_Collections_** tab, do not tick any of the boxes for removing mods with the collection.
6. Close and re-open [Vortex](https://www.nexusmods.com/about/vortex).
7. Add the collection to [Vortex](https://www.nexusmods.com/about/vortex) again, from [Nexus](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv).\
   ![](https://i.postimg.cc/d06Z0tS9/Screenshot-2025-09-14-095725.png){width="318" height="118"}
8. Once the install has finished [Vortex](https://www.nexusmods.com/about/vortex) should automatically **_Deploy_**.
9. **_Export_** the load order to the game from [BG3MM](https://github.com/LaughingLeader/BG3ModManager) and try again.\
   ![](https://i.postimg.cc/HxHhyqC9/image.png){width="923" height="40"}

---

![Wiki_Banner_41.png](uploads/Banners/Wiki_Banner_41.png){width="1000" height="65"}

## :broom: Cleaning Out Your BG3 Game Install, Appdata and Caches

* You can also view [How to Remove All Mods from BG3](https://wiki.bg3.community/en/Tutorials/Mod-Use/How-to-remove-mods) and [Cleaning Cache](https://steamcommunity.com/sharedfiles/filedetails/?id=3018203217), but my guide is preferable in the context of the collection.
* File paths shown below are based on a default [Steam](https://store.steampowered.com/about/) install.
* If some of these folders and files don't exist for you it's not a cause for alarm, just follow it through.

 1. **_Purge_** mods in [Vortex](https://www.nexusmods.com/about/vortex).\
    \
    ![](https://user-content.gitlab-static.net/fa9084560152f7e391e77737c14f5cbb0b8d95e6/68747470733a2f2f692e706f7374696d672e63632f42367a334a3732632f53637265656e73686f742d323032332d31312d32352d3038323135362e706e67){width="119" height="64"}
 2. Go to your `%LocalAppData%` find the `BG3ScriptExtender` folder and delete it.\
    \
    ![](https://i.postimg.cc/MK0QYYSQ/BG3-Script-Extender.png){width="557" height="153"}
 3. Go to `%LocalAppData%\Larian Studios\Baldur's Gate 3` and delete the:
    - Everything except the `PlayerProfiles` folder.\
      \
      ![](https://i.postimg.cc/Pf6dmpLZ/Larian-appdata.png){width="682" height="159"}
 4. Go to `%LocalAppData%\Larian Studios\Baldur's Gate 3\PlayerProfiles` and delete the:
    - Everything except the `Public` folder and `playerprofiles8.lsf` file.\
      \
      ![](https://i.postimg.cc/9QqznFdd/playerprofiles.png){width="716" height="204"}
 5. Go to `%LocalAppData%\Larian Studios\Baldur's Gate 3\PlayerProfiles\Public` and delete the:
    - `modsettings.lsx`
    - `modsettings.lsx.backup`.

      ![](https://i.postimg.cc/mZzDDgn8/image-2025-10-10-123600121.png){width="704" height="256"}
 6. Go to `SteamLibrary\steamapps\common\Baldurs Gate 3\Bin` and delete the:
    - `NativeMods` folder
    - `SDL2.dll`
    - `Dwrite.dll`
    - `bink2w64.dll`
    - `bink2w64_original.dll`
    - `ScriptExtenderSettings.json`
    - `ScriptExtenderUpdaterConfig.json`
    - You might as well delete **_every_** `log` file too, and make sure there's no remnants from previously using **_Achievement Enabler_** if you ever had it installed
    - Any other non-vanilla files and folders not in the images below.

      ![](https://i.postimg.cc/DwSMXRrk/bin.png){width="716" height="639"}
 7. Go to `SteamLibrary\steamapps\common\Baldurs Gate 3\Data` and delete the:
    - `Cursors` folder
    - `Generated` folder
    - `Mods` folder
    - `Public` folder
    - Any other non-vanilla files and folders not in the images below.

    > [!warning]
    >
    > If you mod with the toolkit do NOT delete the `Editor` and `Projects` folders! Also, do NOT delete the `mod` folders in `Mods` and `Public`! To be safe, backup/move both `Mods` and `Public` instead of deleting them.

    ![](https://i.postimg.cc/vZyvQj0g/data-1.png){width="525" height="774"}

    ![](https://i.postimg.cc/258FWWRL/data-2.png){width="529" height="499"}
 8. Go to `SteamLibrary\steamapps\common\Baldurs Gate 3\Data\Localization` and delete the:
    - Any non-vanilla files and folders not in the images below, assuming your install is in English.

      ![](https://i.postimg.cc/YqfhKqjY/localisation.png){width="636" height="293"}
 9. In [Steam](https://store.steampowered.com/about/) go to **_Library_** and right click **_Baldur's Gate 3_** select **_Properties_** -\> **_Installed Files_** and select **_Verify integrity of game files_**. You'll need to wait for this process to complete, and download any files it needs.

    ![](https://i.postimg.cc/gkjqJ7df/image11111111111111111111.png){width="778" height="346"}
10. Run the [Auto-Clean-Cache Script for Baldur's Gate 3](https://www.nexusmods.com/baldursgate3/mods/14495) executable file.

    ![](https://i.postimg.cc/qML7qJyM/cache-clean.png){width="780" height="370"}
11. If you're getting errors about no deployment method being available:
    - Restart [Vortex](https://www.nexusmods.com/about/vortex), then, under **_Settings_** -\> **_Mods_** set **_Deployment Method_** to **_Symlink Deployment_**.

    > [!tip]
    >
    > The following errors don't matter, and can safely be ignored.
    >
    > ![](https://i.postimg.cc/jqJbBsZH/failed-to-migrate.png){width="387" height="104"}
12. **_Deploy_** mods in [Vortex](https://www.nexusmods.com/about/vortex).

    ![](https://user-content.gitlab-static.net/fa9084560152f7e391e77737c14f5cbb0b8d95e6/68747470733a2f2f692e706f7374696d672e63632f42367a334a3732632f53637265656e73686f742d323032332d31312d32352d3038323135362e706e67){width="119" height="64"}
13. Make sure your configuration files and load order are handled properly, refer to:
    - [:floppy_disk: Manual Installation: Configuration Files - Step #5](#floppy_disk-manual-installation-configuration-files---step-5)
    - [:clipboard: BG3MM: Load Order Management - Step #6](#clipboard-bg3mm-load-order-management---step-6)

---

### Temporarily Reverting Your Game to a Vanilla State

> "I want to return to a vanilla playthrough without deleting the collection, is it possible?"

**You can easily return the game to a near-vanilla state temporarily by:**

1. **_Purging_** mods in [Vortex](https://www.nexusmods.com/about/vortex/), or swapping to another empty **_profile_** in [Vortex](https://www.nexusmods.com/about/vortex/).
2. **_Exporting_** an empty load order with [BG3MM](https://github.com/LaughingLeader/BG3ModManager), or, you can just delete the `modsettings.lsx` inside `%LocalAppData%\Larian Studios\Baldur's Gate 3\PlayerProfiles\Public`.

> [!note]
>
> The second step isn't even really needed, as the `modsettings.lsx` is reset to vanilla when the game is launched with even a single listed mod not present.

**To reactivate your collection install just:**

1. **_Deploy_** mods in [Vortex](https://www.nexusmods.com/about/vortex/), or swap to the DIQ [Vortex](https://www.nexusmods.com/about/vortex/) **_profile_**.
2. **_Export_** the appropriate load order with [BG3MM](https://github.com/LaughingLeader/BG3ModManager).

> [!warning]
>
> This is not the same as a clean install, and just for temporarily swapping to vanilla. It also assumes that there's nothing wrong with the install, that it's a clean and functional [Vortex](https://www.nexusmods.com/about/vortex/) setup with nothing manually installed from elsewhere.

---

<!--TODO: new banner-->

## :busts_in_silhouette: Multiplayer Issues & Troubleshooting

Patch #7 was a bad time for multiplayer, and it seems that with Patch #8 improving Larian's mod validation and what not multiplayer has been improved also. If you're having trouble connecting to your friends, it's very likely to not be an inherent issue with the collection, or the mods included in the collection.

Some general information for successfully playing modded multiplayer:

* Direct connect is the best means of connecting, no Steam, no Larian account, no BS; it just works™.
* All mods in your active load order must match, only loose files can be different. E.g. Some of the optional texture mods.
* All players should have the same configs provided for the collection, even though most only matter for the host there are exceptions. E.g. configuring [Universal Feat Every X Level(s) - MCM](https://www.nexusmods.com/baldursgate3/mods/13193) to increase the number of feats you gain.
* All players should have their games in the same language.
* Sometimes the game is just circumstantially bad about letting people connect. E.g. you may need to finish up camp events before it lets people join.

> "We've tried everything, so it must be the collection's fault!"

No u

* The following tool can help with identifying version mis-matches between [Vortex](https://www.nexusmods.com/about/vortex) installs, but it's very rarely the case and likely just diagnosis something that the [Soft Rebooting Your Vortex Collection Install](#soft-rebooting-your-vortex-collection-install) guide would otherwise fix. [https://github.com/Rykarix/bg3mmcc](https://github.com/Rykarix/bg3mmcc "https://github.com/Rykarix/bg3mmcc")
* If someone has a dirty install it might not work, and even if it does work there might be other issues besides. It pretty well goes without saying, but this is by and large the most common reason people have problems, and it's already well covered in [[:white_check_mark: Pre-Install: System Requirements|01-Prerequisites]].
* Basically everyone who fixes it does so by following my existing [[:zap: Troubleshooting Guides|06-Troubleshooting-Guides]].
* When in doubt go full nuclear, wipe it all and start from scratch.

---

![Wiki_Banner_56.png](uploads/Banners/Wiki_Banner_56.png){width="1000" height="65"}

## :hammer: Stuff Is Missing or Broken

> [!tip]
>
> The following issues should be more or less resolved by following the above guides, I recommend following those first and looking at these if issues persist, one issue could mean multiple and it's best to be thorough.

---

### Mods Missing in Game + "MCM is 'inactive' in your load order" Main Menu Error

Below are the multiple potential causes of this issue and their respective fixes, from most likely to least likely.

1. You did something incorrectly when handling the load order in [BG3MM](https://github.com/LaughingLeader/BG3ModManager):\
   \
   Go over [[:clipboard: Step #4 - BG3MM: Load Order Management|02-Vortex-&-BG3MM#clipboard-step-4---bg3mm-load-order-management]] again.\
   \
   ![](https://i.postimg.cc/Vvsp629m/Chance-GB3-S.webp){width="256" height="148"}
2. Dirty or modified installation with a bad egg mod:\
   \
   Patch #7 exposed many mods as having malformed UUIDs and such in their `meta.lsx` files and they simply will not work in the active load order, in addition, [Mod Fixer](https://www.nexusmods.com/baldursgate3/mods/141) scripts are no longer relevant as of that patch and are destructive unless housed in a `ForceRecompile.txt` file specifically. If you've been intentionally customising your install you will have to go through a process of elimination, removing the potential causes.\
   \
   ![](https://i.postimg.cc/fTNjxY1S/image-2025-09-25-173136376.png){width="788" height="373"}
3. You need to delete any **_Debug_** profiles found in `%AppData%\Local\Larian Studios\Baldur's Gate 3\PlayerProfiles`:\
   \
   I don't believe these simply existing is harmful anymore, but the information is here anyway. \
   They can be created from a few things, such as:
   - Having ANY [Achievement Enabler](https://www.nexusmods.com/baldursgate3/mods/668) files installed (including any log files), as it conflicts with [Script Extender](https://github.com/Norbyte/bg3se)'s achievement enabling functionality
   - Having multiple instances of the game running (can include hidden background processes), check task manager and force close them or just restart your PC
   - Refresh [BG3MM](https://github.com/LaughingLeader/BG3ModManager) and check the **_Profile_** drop down menu, it should just show **_Public_**.\
     \
     ![](https://i.postimg.cc/fbrJBhLg/image-2025-09-25-172633134.png){width="384" height="178"}
4. You need to delete your `modsettings.lsx` found in `%AppData%\Local\Larian Studios\Baldur's Gate 3\PlayerProfiles\Public`:

> [!tip]
>
> In some rare cases [BG3MM](https://github.com/LaughingLeader/BG3ModManager) doesn't appear able to properly overwrite the file, deleting it and then **_Exporting_** in [BG3MM](https://github.com/LaughingLeader/BG3ModManager) should fix it.

---

### Missing or Broken WASD Character Movement and/or Native Camera Tweaks

> [!tip]
>
> First make sure your issue is not simply with one of the below [WASD Character Movement](https://www.nexusmods.com/baldursgate3/mods/781) keybinds:
>
> * Auto-run, by default with **_Shift_**+**_W_**
> * Toggle between jogging and walking, by default with **_Insert_**
> * Toggle the mod on and off with **_Caps Lock_**.

1. **_Purge_** mods in [Vortex](https://www.nexusmods.com/about/vortex).
2. Go to your game install's `Bin` folder, e.g. `Steam\steamapps\common\Baldurs Gate 3\Bin` and **delete** the `NativeMods` folder.
3. In Vortex find [WASD Character Movement](https://www.nexusmods.com/baldursgate3/mods/781), [Native Camera Tweaks](https://www.nexusmods.com/baldursgate3/mods/945) and [Native Mod Loader](https://www.nexusmods.com/baldursgate3/mods/944).\
   \
   ![](https://i.postimg.cc/L8bNW1LV/image-2025-09-25-210714941.png){width="473" height="114"}
4. Right click on them and select **_Reinstall_**.
5. **_Deploy_** mods in [Vortex](https://www.nexusmods.com/about/vortex).

---

### Missing Dialogue Audio

1. **_Purge_** mods in [Vortex](https://www.nexusmods.com/about/vortex).
2. In Vortex find all the [Dialogue Voice Quality Restoration (DVQR)](https://www.nexusmods.com/baldursgate3/mods/8224) files, _DVQR - Voice1_, _DVQR - Voice2_ & _DVQR - VoiceMeta_.\
   \
   ![](https://i.postimg.cc/t4kHn204/erberbvqwevwqev.png){width="610" height="125"}
3. Right click on them and select **_Reinstall_**.
4. **_Deploy_** mods in [Vortex](https://www.nexusmods.com/about/vortex).

> [!note]
>
> AI voice replacer mods and such conflict with [DVQR](https://www.nexusmods.com/baldursgate3/mods/8224), if you're customising your install with such mods you'll have to pick one or the other unless there's a functionality compatibility patch.

---

### Script Extender Won't Update, Missing Console Window or Performance Message Spam

The [Script Extender](https://github.com/Norbyte/bg3se) ([BG3SE](https://github.com/Norbyte/bg3se)) configuration files from [Difficulty Immersion Quality Collection - Misc Files](https://www.nexusmods.com/baldursgate3/mods/9784) that come packaged with the collection enable the [BG3SE](https://github.com/Norbyte/bg3se) console, as well as achievements while using mods.\
\
Not only can they be overwritten, the staging folders for them in [Vortex](https://www.nexusmods.com/about/vortex) can become infected, for lack of a better term. This means no [BG3SE](https://github.com/Norbyte/bg3se) console unless you've otherwise enabled them in via [BG3MM](https://github.com/LaughingLeader/BG3ModManager) or manually via [Norbyte's documentation](https://github.com/Norbyte/bg3se). In addition [BG3MM](https://github.com/LaughingLeader/BG3ModManager) seems to want to mess stuff up and not let settings reset, so we have to get nuclear with that.

1. **_Purge_** mods in [Vortex](https://www.nexusmods.com/about/vortex).
2. Completely nuke your [BG3MM](https://github.com/LaughingLeader/BG3ModManager) installation.
3. Go to your `%LocalAppData%` find the `BG3ScriptExtender` folder and delete it.
4. Go to your game install's `Bin` folder, e.g. `Steam\steamapps\common\Baldurs Gate 3\Bin` and **delete** the `ScriptExtenderSettings.json` and `ScriptExtenderUpdaterConfig.json` files.
5. In Vortex find [Difficulty Immersion Quality Collection - Misc Files](https://www.nexusmods.com/baldursgate3/mods/9784) _BG3SE Configs_ and/or _BG3SE Configs - Advanced_.
6. Right click and it and select **_Reinstall_**.
7. **_Deploy_** mods in [Vortex](https://www.nexusmods.com/about/vortex).
8. Reinstall [BG3MM](https://github.com/LaughingLeader/BG3ModManager), redoing [:floppy_disk: Manual Installation: Configuration Files - Step #5](#floppy_disk-manual-installation-configuration-files---step-5).

---

![Wiki_Banner_4.png](uploads/Banners/Wiki_Banner_4.png){width="1000" height="65"}

## :zap: Texture Issues

---

### Flickering & Pop-in

1. Run [Basic Troubleshooting](#basic-troubleshooting).
2. Force appropriate settings for the game through your GPU's software; such as Nvidia control panel, or equivalent apps for Intel and AMD.
   * Anisotropic Filtering to "x16"
   * Negative LOD Bias to "Allow"
   * Texture Filtering Quality to Quality (NOT HIGH QUALITY).

> [!tip]
>
> [Nvidia Profile Inspector](https://github.com/Orbmu2k/nvidiaProfileInspector) is a cooler alternative to Nvidia Control Panel.

**Additional things to try:**

1. Update display drivers/clean reinstall display drivers
2. Disable both files for [Upscaled Armour and Clothes Textures](https://www.nexusmods.com/baldursgate3/mods/1827)
3. Disable other 4k texture mods (optional mods, view section 5)
4. Experiment with unequipping pieces of gear, primarily cosmetics from DIQ Extras with high resolution textures.

> [!note]
>
> The issue has been observed sporadically among users, it may even be observed happening randomly in between play sessions. Ultimately the issue is a vanilla bug as you can see in this popular GIF below, but the game also has a tendancy to dislike higher resolution textures from mods.
>
> ![](https://i.postimg.cc/MGrbQP6Z/baldur-s-gate-baldur-s-gate-3.gif){width="335" height="335"}

---

### Black or Missing

[Upscaled Armour and Clothes Textures](https://www.nexusmods.com/baldursgate3/mods/1827) _TEXTURES_ & _VTEX to TEX_ are the relevant mod files here, this is an optional mod.

![](https://i.postimg.cc/cJs6kQ1N/upscale.png){width="948" height="128"}

1. Make sure that both files are installed for [Upscaled Armour and Clothes Textures](https://www.nexusmods.com/baldursgate3/mods/1827).
2. If they are and you're experiencing the issue regardless, **_right click_** and select **_reinstall_** on the **_Textures_** file, then **_deploy_** mods.

### Black textures on the environment:

* You're probably playing the game with Vulkan instead of DX11.
* Your install might be dirty.
* Maybe your graphics drivers are out of date or have issues.
* It's exceedingly rare.