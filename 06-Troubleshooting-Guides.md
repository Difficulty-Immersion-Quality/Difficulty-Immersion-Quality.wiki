---
title: ⚡ Troubleshooting Guides
gitea:
  meta: none
---
![Wiki_Banner_66.png](uploads/Banners/Wiki_Banner_66.png)

# 📑 Wiki Pages

[[🏠 Home|00-Home]]

**Installation and updating:**

- [[✅ Pre-Install: System Requirements|01-Prerequisites]]
- [[🟠 Vortex & BG3MM|02-Vortex-and-BG3MM]]
- [[🟣 Wabbajack|03-Wabbajack]]
- [[📥 Updating|04-Updating]]

**Support:**

- [[📌 Important Info + Known Issues|05-Important-Info-and-Known-Issues]]
- [[⚡ Troubleshooting Guides|06-Troubleshooting-Guides]]
- [[❗ Help and Bug Reports|07-Help-and-Bug-Reports]]

**Supplemental Information:**

- [[📖 Changelogs|50-Changelogs]]
- [[🗂 Included Mods|51-Included-Mods]]

**Community Resources:**

- [[🧝‍♀️ Backgrounds, Races & Feats|60-Backgrounds-Races-and-Feats]]
- [[🧙‍♂️ Classes|61-Classes]]
- [[✨ Spells|62-Spells]]
- [[⚔️ Items|63-Items]]
- [[🔮 Misc Abilities|64-Misc-Abilities]]

---

![Wiki_Banner_23.png](uploads/Banners/Wiki_Banner_23.png)

# ⚡ Troubleshooting Guides

> [!caution]
>
> This page is yet to be adapted to explicitly support the [[🟣 Wabbajack|03-Wabbajack]] install, though some of what exists here is still relevant for it.

> [!important]
>
> Refer to [[📌 Important Info + Known Issues|05-Important-Info-and-Known-Issues]] if these guides are not resolving any issues you're experiencing.

---

![Wiki_Banner_39.png](uploads/Banners/Wiki_Banner_39.png)

## 📑 The Basics

---

### Basic Troubleshooting

This is the first thing you should do for pretty much any problem, especially regarding performance and stability.

1. If it's installed, remove the [LSLib/Divine Tool](https://github.com/Norbyte/lslib) from [Vortex](https://www.nexusmods.com/about/vortex); **_Uninstall_** it, don't just **_Disable_** it.
2. **_Purge_** mods in [Vortex](https://www.nexusmods.com/about/vortex).
3. Verify integrity of game files through [Steam](https://store.steampowered.com/about/) or [GOG](https://www.gog.com/galaxy).
4. **_Deploy_** mods in [Vortex](https://www.nexusmods.com/about/vortex).
5. Restart your system, with the [Auto-Clean-Cache Script for Baldur's Gate 3](https://www.nexusmods.com/baldursgate3/mods/14495) installed.
6. **_Export_** the load order to the game from [BG3MM](https://github.com/LaughingLeader/BG3ModManager).
7. Launch the game from the DX11 `.exe`, or from [BG3MM](https://github.com/LaughingLeader/BG3ModManager) with DX11 enabled in the preferences.

> [!tip]
>
> The above and more is covered in the install guide; there's no harm in going back over installation instructions and making sure you haven't missed something.

---

### Soft Rebooting Your Vortex Collection Install

This is generally done to resolve [Vortex](https://www.nexusmods.com/about/vortex) installation issues. It should also be done if you've previously had the [LSLib/Divine Tool](https://github.com/Norbyte/lslib) installed when you shouldn't have and are now stuck getting a warning about a "corrupt load order".

1. **_Purge_** mods in [Vortex](https://www.nexusmods.com/about/vortex).
2. Left-click on any mod on the [Vortex](https://www.nexusmods.com/about/vortex) **_Mods_** page, then press **_CTRL + A_** to select all mods.
3. You will see an options bar in the bottom-left; select **_Remove_**.\
   ![Troubleshooting_SoftReboot_01.png](uploads/06-Troubleshooting-Guides/Troubleshooting_SoftReboot_01.png)
4. You will be greeted with a popup window with two boxes; tick the box for **_Remove Mods_** and leave the box for **_Delete Archives_** empty.

   > [!important]
   >
   > Deleting archives means you will have to re-download the mods, and we don't want that.

   ![Troubleshooting_SoftReboot_02.png](uploads/06-Troubleshooting-Guides/Troubleshooting_SoftReboot_02.png)
5. Remove the collection from the [Vortex](https://www.nexusmods.com/about/vortex) **_Collections_** tab; do not tick any of the boxes for removing mods with the collection.
6. Close and re-open [Vortex](https://www.nexusmods.com/about/vortex).
7. Add the collection to [Vortex](https://www.nexusmods.com/about/vortex) again, from [Nexus](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv).\
   ![Troubleshooting_SoftReboot_03.png](uploads/06-Troubleshooting-Guides/Troubleshooting_SoftReboot_03.png)
8. Once the install has finished, [Vortex](https://www.nexusmods.com/about/vortex) should automatically **_Deploy_**.
9. **_Export_** the load order to the game from [BG3MM](https://github.com/LaughingLeader/BG3ModManager) and try again.\
   ![Vortex_Step3_10.png](uploads/02-Vortex-and-BG3MM/Vortex_Step3_10.png)

---

![Wiki_Banner_41.png](uploads/Banners/Wiki_Banner_41.png)

## 🧹 Cleaning Out Your BG3 Game Install, Appdata and Caches

* You can also view [How to Remove All Mods from BG3](https://wiki.bg3.community/en/Tutorials/Mod-Use/How-to-remove-mods) and [Cleaning Cache](https://steamcommunity.com/sharedfiles/filedetails/?id=3018203217), but my guide is preferable in the context of the collection.
* File paths shown below are based on a default [Steam](https://store.steampowered.com/about/) install.
* If some of these folders and files don't exist for you, it's not a cause for alarm; just follow it through.

 1. **_Purge_** mods in [Vortex](https://www.nexusmods.com/about/vortex).\
    \
    ![Vortex_Step2_02.png](uploads/02-Vortex-and-BG3MM/Vortex_Step2_02.png)
 2. Go to your `%LocalAppData%` folder, find the `BG3ScriptExtender` folder and delete it.\
    \
    ![Troubleshooting_CleanInstall_01.png](uploads/06-Troubleshooting-Guides/Troubleshooting_CleanInstall_01.png)
 3. Go to `%LocalAppData%\Larian Studios\Baldur's Gate 3` and delete:
    - Everything except the `PlayerProfiles` folder.\
      \
      ![Troubleshooting_CleanInstall_02.png](uploads/06-Troubleshooting-Guides/Troubleshooting_CleanInstall_02.png)
 4. Go to `%LocalAppData%\Larian Studios\Baldur's Gate 3\PlayerProfiles` and delete:
    - Everything except the `Public` folder and `playerprofiles8.lsf` file.\
      \
      ![Troubleshooting_CleanInstall_03.png](uploads/06-Troubleshooting-Guides/Troubleshooting_CleanInstall_03.png)
 5. Go to `%LocalAppData%\Larian Studios\Baldur's Gate 3\PlayerProfiles\Public` and delete the:
    - `modsettings.lsx`
    - `modsettings.lsx.backup`

    ![Troubleshooting_CleanInstall_04.png](uploads/06-Troubleshooting-Guides/Troubleshooting_CleanInstall_04.png)
 6. Go to `SteamLibrary\steamapps\common\Baldurs Gate 3\Bin` and delete the:
    - `NativeMods` folder
    - `SDL2.dll`
    - `Dwrite.dll`
    - `bink2w64.dll`
    - `bink2w64_original.dll`
    - `ScriptExtenderSettings.json`
    - `ScriptExtenderUpdaterConfig.json`
    - You might as well delete **_every_** `log` file too, and make sure there are no remnants from previously using **_Achievement Enabler_**, if you ever had it installed.
    - Any other non-vanilla files and folders not in the images below.

    ![Troubleshooting_CleanInstall_05.png](uploads/06-Troubleshooting-Guides/Troubleshooting_CleanInstall_05.png)
 7. Go to `SteamLibrary\steamapps\common\Baldurs Gate 3\Data` and delete the:
    - `Cursors` folder
    - `Generated` folder
    - `Mods` folder
    - `Public` folder
    - Any other non-vanilla files and folders not in the images below.

    > [!warning]
    >
    > If you mod with the toolkit, do NOT delete the `Editor` and `Projects` folders! Also, do NOT delete the `mod` folders in `Mods` and `Public`! To be safe, back up/move both `Mods` and `Public` instead of deleting them.

    ![Troubleshooting_CleanInstall_06.png](uploads/06-Troubleshooting-Guides/Troubleshooting_CleanInstall_06.png)

    ![Troubleshooting_CleanInstall_07.png](uploads/06-Troubleshooting-Guides/Troubleshooting_CleanInstall_07.png)
 8. Go to `SteamLibrary\steamapps\common\Baldurs Gate 3\Data\Localization` and delete:
    - Any non-vanilla files and folders not in the images below, assuming your install is in English.

    ![Troubleshooting_CleanInstall_08.png](uploads/06-Troubleshooting-Guides/Troubleshooting_CleanInstall_08.png)
 9. In [Steam](https://store.steampowered.com/about/), go to **_Library_**, right-click **_Baldur's Gate 3_** and select **_Properties_** -\> **_Installed Files_**, then select **_Verify integrity of game files_**. You'll need to wait for this process to complete and download any files it needs.

    ![Troubleshooting_CleanInstall_09.png](uploads/06-Troubleshooting-Guides/Troubleshooting_CleanInstall_09.png)
10. Run the [Auto-Clean-Cache Script for Baldur's Gate 3](https://www.nexusmods.com/baldursgate3/mods/14495) executable file.

    ![Prereq_TempFiles_01.png](uploads/01-Prerequisites/Prereq_TempFiles_01.png)
11. If you're getting errors about no deployment method being available:
    - Restart [Vortex](https://www.nexusmods.com/about/vortex), then, under **_Settings_** -\> **_Mods_**, set **_Deployment Method_** to **_Symlink Deployment_**.

    > [!tip]
    >
    > The following errors don't matter and can safely be ignored.
    >
    > ![Troubleshooting_CleanInstall_10.png](uploads/06-Troubleshooting-Guides/Troubleshooting_CleanInstall_10.png)
12. **_Deploy_** mods in [Vortex](https://www.nexusmods.com/about/vortex).

    ![Vortex_Step2_02.png](uploads/02-Vortex-and-BG3MM/Vortex_Step2_02.png)
13. Make sure your load order is handled properly; refer to:
    - [[📋 Step 3 - BG3MM: Load Order Management|02-Vortex-and-BG3MM#step-3-bg3mm-load-order-management]]

---

### Temporarily Reverting Your Game to a Vanilla State

> "I want to return to a vanilla playthrough without deleting the collection. Is it possible?"

**You can easily return the game to a near-vanilla state temporarily by:**

1. **_Purging_** mods in [Vortex](https://www.nexusmods.com/about/vortex/), or swapping to another empty **_profile_** in [Vortex](https://www.nexusmods.com/about/vortex/).
2. **_Exporting_** an empty load order with [BG3MM](https://github.com/LaughingLeader/BG3ModManager), or just deleting the `modsettings.lsx` inside `%LocalAppData%\Larian Studios\Baldur's Gate 3\PlayerProfiles\Public`.

> [!note]
>
> The second step isn't even really needed, as the `modsettings.lsx` is reset to vanilla when the game is launched with even a single listed mod not present.

**To reactivate your collection install, just:**

1. **_Deploy_** mods in [Vortex](https://www.nexusmods.com/about/vortex/), or swap to the DIQ [Vortex](https://www.nexusmods.com/about/vortex/) **_profile_**.
2. **_Export_** the appropriate load order with [BG3MM](https://github.com/LaughingLeader/BG3ModManager).

> [!warning]
>
> This is not the same as a clean install, and is just for temporarily swapping to vanilla. It also assumes that there's nothing wrong with the install, i.e. that it's a clean and functional [Vortex](https://www.nexusmods.com/about/vortex/) setup with nothing manually installed from elsewhere.

---

![Wiki_Banner_68.png](uploads/Banners/Wiki_Banner_68.png)

## 👥 Multiplayer Issues & Troubleshooting

Patch 7 was a bad time for multiplayer, and it seems that with Patch 8 improving Larian's mod validation and whatnot, multiplayer has improved too. If you're having trouble connecting to your friends, it's very likely not an inherent issue with the collection or the mods included in the collection.

Some general information for successfully playing modded multiplayer:

* Direct connect is the best means of connecting: no Steam, no Larian account, no BS; it just works™.
* All mods in your active load order must match; only loose files can be different, e.g. some of the optional texture mods.
* All players should have the same configs provided for the collection; even though most only matter for the host, there are exceptions, e.g. configuring [Universal Feat Every X Level(s) - MCM](https://www.nexusmods.com/baldursgate3/mods/13193) to increase the number of feats you gain.
* All players should have their games in the same language.
* Sometimes the game is just circumstantially bad about letting people connect, e.g. you may need to finish up camp events before it lets people join.

> "We've tried everything, so it must be the collection's fault!"

No u

* The following tool can help with identifying version mismatches between [Vortex](https://www.nexusmods.com/about/vortex) installs, but it's very rarely the case, and it will likely just diagnose something that the [Soft Rebooting Your Vortex Collection Install](#soft-rebooting-your-vortex-collection-install) guide would otherwise fix. [https://github.com/Rykarix/bg3mmcc](https://github.com/Rykarix/bg3mmcc "https://github.com/Rykarix/bg3mmcc")
* If someone has a dirty install, it might not work, and even if it does work there might be other issues besides. It pretty well goes without saying, but this is by and large the most common reason people have problems, and it's already well covered in [[✅ Pre-Install: System Requirements|01-Prerequisites]].
* Basically everyone who fixes it does so by following my existing [[⚡ Troubleshooting Guides|06-Troubleshooting-Guides]].
* When in doubt, go full nuclear; wipe it all and start from scratch.

---

![Wiki_Banner_56.png](uploads/Banners/Wiki_Banner_56.png)

## 🔨 Stuff Is Missing or Broken

> [!tip]
>
> The following issues should be more or less resolved by following the above guides. I recommend following those first, and looking at these if issues persist; one issue could mean multiple, and it's best to be thorough.

---

### Mods Missing in Game + "MCM is 'inactive' in your load order" Main Menu Error

Below are the multiple potential causes of this issue and their respective fixes, from most likely to least likely.

1. You did something incorrectly when handling the load order in [BG3MM](https://github.com/LaughingLeader/BG3ModManager):\
   \
   Go over [[📋 Step 3 - BG3MM: Load Order Management|02-Vortex-and-BG3MM#step-3-bg3mm-load-order-management]] again.\
   \
   ![Troubleshooting_ModsMissing_01.webp](uploads/06-Troubleshooting-Guides/Troubleshooting_ModsMissing_01.webp)
2. Dirty or modified installation with a bad egg mod:\
   \
   Patch 7 exposed many mods as having malformed UUIDs and such in their `meta.lsx` files, and they simply will not work in the active load order. In addition, [Mod Fixer](https://www.nexusmods.com/baldursgate3/mods/141) scripts are no longer relevant as of that patch and are destructive unless housed in a `ForceRecompile.txt` file specifically. If you've been intentionally customising your install, you will have to go through a process of elimination, removing the potential causes.\
   \
   ![Troubleshooting_ModsMissing_02.png](uploads/06-Troubleshooting-Guides/Troubleshooting_ModsMissing_02.png)
3. You need to delete any **_Debug_** profiles found in `%LocalAppData%\Larian Studios\Baldur's Gate 3\PlayerProfiles`:\
   \
   I don't believe these simply existing is harmful any more, but the information is here anyway. \
   They can be created from a few things, such as:
   - Having ANY [Achievement Enabler](https://www.nexusmods.com/baldursgate3/mods/668) files installed (including any log files), as it conflicts with [Script Extender](https://github.com/Norbyte/bg3se)'s achievement-enabling functionality.
   - Having multiple instances of the game running (can include hidden background processes); check Task Manager and force close them, or just restart your PC.
   - Refresh [BG3MM](https://github.com/LaughingLeader/BG3ModManager) and check the **_Profile_** dropdown menu; it should just show **_Public_**.\
     \
     ![Troubleshooting_ModsMissing_03.png](uploads/06-Troubleshooting-Guides/Troubleshooting_ModsMissing_03.png)
4. You need to delete your `modsettings.lsx` found in `%LocalAppData%\Larian Studios\Baldur's Gate 3\PlayerProfiles\Public`:

> [!tip]
>
> In some rare cases, [BG3MM](https://github.com/LaughingLeader/BG3ModManager) doesn't appear able to properly overwrite the file; deleting it and then **_Exporting_** in [BG3MM](https://github.com/LaughingLeader/BG3ModManager) should fix it.

---

### Missing or Broken WASD Character Movement and/or Native Camera Tweaks

> [!tip]
>
> First, make sure your issue is not simply with one of the below [WASD Character Movement](https://www.nexusmods.com/baldursgate3/mods/781) keybinds:
>
> * Toggle between character movement and camera movement with **_Caps Lock_**.
> * DIQ's `bin\NativeMods\BG3WASD.toml`, from the `Native Mod Configs` file of [Difficulty Immersion Quality Collection - Misc Files](https://www.nexusmods.com/baldursgate3/mods/9784), removes the default auto-run (**_Shift_**+**_W_**) and walk/jog toggle (**_Insert_**) keybinds.

1. **_Purge_** mods in [Vortex](https://www.nexusmods.com/about/vortex).
2. Go to your game install's `Bin` folder, e.g. `Steam\steamapps\common\Baldurs Gate 3\Bin`, and **delete** the `NativeMods` folder.
3. In Vortex, find [WASD Character Movement](https://www.nexusmods.com/baldursgate3/mods/781), [Native Camera Tweaks](https://www.nexusmods.com/baldursgate3/mods/945) and [Native Mod Loader](https://www.nexusmods.com/baldursgate3/mods/944).\
   \
   ![Troubleshooting_WASD_01.png](uploads/06-Troubleshooting-Guides/Troubleshooting_WASD_01.png)
4. Right-click on them and select **_Reinstall_**.
5. **_Deploy_** mods in [Vortex](https://www.nexusmods.com/about/vortex).

---

### Missing Dialogue Audio

1. **_Purge_** mods in [Vortex](https://www.nexusmods.com/about/vortex).
2. In Vortex, find all the [Dialogue Voice Quality Restoration (DVQR)](https://www.nexusmods.com/baldursgate3/mods/8224) files: _DVQR - Voice1_, _DVQR - Voice2_ and _DVQR - VoiceMeta_.\
   \
   ![Troubleshooting_DialogueAudio_01.png](uploads/06-Troubleshooting-Guides/Troubleshooting_DialogueAudio_01.png)
3. Right-click on them and select **_Reinstall_**.
4. **_Deploy_** mods in [Vortex](https://www.nexusmods.com/about/vortex).

> [!note]
>
> AI voice replacer mods and such conflict with [DVQR](https://www.nexusmods.com/baldursgate3/mods/8224); if you're customising your install with such mods, you'll have to pick one or the other unless there's a functional compatibility patch.

---

### Script Extender Won't Update or Performance Message Spam

The [Script Extender](https://github.com/Norbyte/bg3se) ([BG3SE](https://github.com/Norbyte/bg3se)) configuration files from [Difficulty Immersion Quality Collection - Misc Files](https://www.nexusmods.com/baldursgate3/mods/9784) that come packaged with the collection enable achievements while using mods and turn off performance message spam. The separate console window is turned off; open the debug console in-game with **_Ctrl_**+**_F12_** instead (a per-session toggle).\
\
Not only can they be overwritten, but the staging folders for them in [Vortex](https://www.nexusmods.com/about/vortex) can become infected, for lack of a better term. This means the DIQ settings won't apply unless you've otherwise set them via [BG3MM](https://github.com/LaughingLeader/BG3ModManager) or manually via [Norbyte's documentation](https://github.com/Norbyte/bg3se). In addition, [BG3MM](https://github.com/LaughingLeader/BG3ModManager) seems to want to mess stuff up and not let settings reset, so we have to get nuclear with that.

1. **_Purge_** mods in [Vortex](https://www.nexusmods.com/about/vortex).
2. Completely nuke your [BG3MM](https://github.com/LaughingLeader/BG3ModManager) installation.
3. Go to your `%LocalAppData%` folder, find the `BG3ScriptExtender` folder and delete it.
4. Go to your game install's `Bin` folder, e.g. `Steam\steamapps\common\Baldurs Gate 3\Bin`, and **delete** the `ScriptExtenderSettings.json` and `ScriptExtenderUpdaterConfig.json` files.
5. In Vortex, find [Difficulty Immersion Quality Collection - Misc Files](https://www.nexusmods.com/baldursgate3/mods/9784) _BG3SE Bin Configs_.
6. Right-click it and select **_Reinstall_**.
7. **_Deploy_** mods in [Vortex](https://www.nexusmods.com/about/vortex).
8. Delete [BG3MM](https://github.com/LaughingLeader/BG3ModManager) in its entirety and redo [[📋 Step 3 - BG3MM: Load Order Management|02-Vortex-and-BG3MM#step-3-bg3mm-load-order-management]].

---

![Wiki_Banner_4.png](uploads/Banners/Wiki_Banner_4.png)

## ⚡ Texture Issues

---

### Flickering & Pop-in

1. Run [Basic Troubleshooting](#basic-troubleshooting).
2. Force appropriate settings for the game through your GPU's software, such as Nvidia Control Panel, or equivalent apps for Intel and AMD.
   * Anisotropic Filtering to "x16"
   * Negative LOD Bias to "Allow"
   * Texture Filtering Quality to Quality (NOT HIGH QUALITY).

> [!tip]
>
> [Nvidia Profile Inspector](https://github.com/Orbmu2k/nvidiaProfileInspector) is a cooler alternative to Nvidia Control Panel.

**Additional things to try:**

1. Update or clean reinstall your display drivers.
2. Disable [Immersive World Textures](https://www.nexusmods.com/baldursgate3/mods/18252) and any other optional high-resolution texture mods (see [📑 Optional Mods](51-Included-Mods#optional-mods)). These are a common cause of flickering and pop-in.
3. Experiment with unequipping pieces of gear, primarily cosmetics from DIQ Extras with high-resolution textures.

> [!note]
>
> The issue has been observed sporadically among users; it may even be observed happening randomly between play sessions. Ultimately, the issue is a vanilla bug, as you can see in the popular GIF below, but the game also has a tendency to dislike higher-resolution textures from mods.
>
> ![Troubleshooting_Flickering_01.gif](uploads/06-Troubleshooting-Guides/Troubleshooting_Flickering_01.gif)

---

### Black Textures on the Environment

* You're probably playing the game with Vulkan instead of DX11.
* Your install might be dirty.
* Maybe your graphics drivers are out of date or have issues.
* It's exceedingly rare.