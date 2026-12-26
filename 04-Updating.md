---
title: 📥 Updating
gitea:
  meta: none
---
![Wiki_Banner_2.png](uploads/Banners/Wiki_Banner_2.png)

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

![Wiki_Banner_18.png](uploads/Banners/Wiki_Banner_18.png)

# 📥 DIQ Updates

---

![Wiki_Banner_59.png](uploads/Banners/Wiki_Banner_59.png)

## ✅ Pre-Update: Mid-Playthrough Updating

> [!note]
>
> If you are not updating mid-playthrough, you can just view [🟠 Updating: Vortex & BG3MM](#updating-vortex-bg3mm) or [🟣 Updating: Wabbajack](#updating-wabbajack) respectively.

> [!warning]
>
> Not every update will be save-safe, so make sure to read, read, read!

Prior to updating, it is recommended that you do the following to maintain the health of an ongoing save:

* [x] Deactivate ALL toggle passives on your hotbars.
* [x] Respec all characters to level 1 Barbarians, unless the character is already a Barbarian, in which case you should select Fighter; you will have to redo your builds after successfully updating. This includes companions, hirelings, Tavs and Durges, both in the active party and at camp.
* [x] Long rest to remove other temporary statuses, and just for the sake of ruling weirdness out.

> [!caution]
>
> Failure to do the above can result in issues for that save moving forward, though usually the same process as above can be followed retroactively if issues arise, so long as the issue isn't a save failing to load.

> [!important]
>
> Read the [[📖 Changelogs|50-Changelogs]]; not just the most recent, but all [[📖 Changelogs|50-Changelogs]] from the revision you are currently on up to the most recent.
>
> For mid-playthrough updating, you must follow any specific instructions found on the [[📖 Changelogs|50-Changelogs]]. This may consist of things such as respeccing character classes, unequipping items, etc.

> [!note]
>
> Previously [Mod Uninstaller](https://www.nexusmods.com/baldursgate3/mods/9701) would be used on select mods, but it's largely unneeded since late 2025, when [Script Extender](https://github.com/Norbyte/bg3se) received an update that fixed mod validation or whatever blah blah with its achievement-enabling functionality.

---

![Wiki_Banner_10.png](uploads/Banners/Wiki_Banner_10.png)

## 🟠 Updating: Vortex & BG3MM

1. **_Purge_** mods in [Vortex](https://www.nexusmods.com/about/vortex). Select **_Update_** on the collection through the [Vortex](https://www.nexusmods.com/about/vortex) **_Collections_** tab.

   ![Updating_Vortex_01.png](uploads/04-Updating/Updating_Vortex_01.png)
2. When prompted with **_Remove mods from old revision?_**, select **_Remove All_**.

   \
   ![Updating_Vortex_02.png](uploads/04-Updating/Updating_Vortex_02.png)
3. Additionally, you will be prompted to install the update into a new **_Profile_**. I do not recommend this if you've customised the collection in any way, as it will create more work for you.

   > [!note]
   >
   > Creating a new profile is completely optional and can be skipped assuming all other instructions are followed.\
   > The primary benefit is the ability to swap between the **_Revision_** you've updated to and the **_Revision_** you were on via **_Profiles_**, which is helpful if you run into any issues, e.g. you didn't respec a character using an updated class mod.

   > [!important]
   >
   > Always put your addon collections into the same profile as the main collection, just like the original installation.

   ![Updating_Vortex_03.webp](uploads/04-Updating/Updating_Vortex_03.webp)
4. If you're prompted with external changes, it's likely because you didn't **_Purge_** mods prior to updating, and [Vortex](https://www.nexusmods.com/about/vortex) has just removed many mod files. You can go ahead and save these changes; **_Deploying_** mods after the update will restore any loose files in use by the new collection revision.

   ![Updating_Vortex_04.png](uploads/04-Updating/Updating_Vortex_04.png)

   ![Updating_Vortex_05.png](uploads/04-Updating/Updating_Vortex_05.png)

   > [!tip]
   >
   > If you get this prompt under different circumstances, not in the context of updating, I'd recommend selecting **_Revert change (restore file)_**. In other contexts, it's likely a harmful change that's taken place, e.g. you just verified the integrity of your game files through [Steam](https://store.steampowered.com/about/) without **_Purging_** mods beforehand.
5. Go through the process of downloading updates, much the same as you did previously in [📥 Step 2 - Vortex: Download & Installation](02-Vortex-and-BG3MM#step-2-vortex-download-installation).

   > [!note]
   >
   > You don't need to go and view the installation guide unless, for whatever reason, you need a reminder of what that looks like.
6. Make sure to filter the mods by **_Recommended_** on the [Vortex](https://www.nexusmods.com/about/vortex) **_Collection_** page and download any new versions of optional mods you were using. If optional mods you were using (that have not been removed from the collection) have been **_Uninstalled_** or **_Disabled_**, please **_Install_** and/or **_Enable_** them.

   > [!important]
   >
   > In many cases, when updating the mods, it will not grab the new file for an optional mod; it will just delete it. This is due to signature changes with the mod and/or just [Vortex](https://www.nexusmods.com/about/vortex) not understanding that it's a new iteration of the same mod, for whatever reason.
7. On the [Vortex](https://www.nexusmods.com/about/vortex) **_Mods_** page, uninstall leftover mod files from the **_Collection_** group titled **_Unspecified_**.

   > [!note]
   >
   > You'll have mods grouped by **_Collection_** per the 5th step in [📥 Step 2 - Vortex: Download & Installation](02-Vortex-and-BG3MM#step-2-vortex-download-installation).

   > [!warning]
   >
   > The only exception is the **_Enabled_** collection itself; don't remove that! While you're there, smash the **_Endorse_** button!
   >
   > ![Updating_Vortex_06.png](uploads/04-Updating/Updating_Vortex_06.png)
8. Under the **_Version_** column, you will see some mods in the collection displaying that they have additional archives (orange boxes); these can be deleted too. These are just leftovers from updating mod files.

   \
   Click on it to display the dropdown; the version at the top is the one currently installed. Select the **_minus -_** icon for the versions below to remove them. When prompted, toggle the box in the bottom corner to delete archives.

   \
   ![Updating_Vortex_07.png](uploads/04-Updating/Updating_Vortex_07.png)

   > [!note]
   >
   > If you're using some of the optional mods, the **_Some mods are redundant_** warning will be present and not a problem; otherwise, both of these warnings will go away once leftover mod files are all removed.
   >
   > ![Updating_Vortex_08.png](uploads/04-Updating/Updating_Vortex_08.png)
9. Once you've cleaned out the leftover mod files, **_Deploy_** in [Vortex](https://www.nexusmods.com/about/vortex).

   ![Vortex_Step2_02.png](uploads/02-Vortex-and-BG3MM/Vortex_Step2_02.png)

10. Download and export the new load order to the game through [BG3MM](https://github.com/LaughingLeader/BG3ModManager).

> [!tip]
>
> If you need a refresher on the load order, please view [📋 Step 3 - BG3MM: Load Order Management](02-Vortex-and-BG3MM#step-3-bg3mm-load-order-management).

---

![Wiki_Banner_34.png](uploads/Banners/Wiki_Banner_34.png)

## 🟣 Updating: Wabbajack

To update DIQ, follow [[🟣 Wabbajack - Step 2 - Downloading Wabbajack Into its Own Directory and Installing DIQ|03-Wabbajack#step-2-downloading-wabbajack-into-its-own-directory-and-installing-diq]] again. Any mods that have not been updated will not be re-downloaded, and the only mods removed will be those not included in the new version of DIQ. This makes updating a fairly painless process, as all you need to do is select the same install directory you originally selected and run [Wabbajack](https://www.wabbajack.org/) again.

> [!tip]
>
> If you've customised your install with additional mods and do not wish for them to be removed in the updating process, edit the mod names to have `[NODELETE]` at the front.

After you update, use the [Auto-Clean-Cache Script for Baldur's Gate 3](https://www.nexusmods.com/baldursgate3/mods/14495). Alternatively, delete the `LevelCache` folder inside `%LocalAppData%\Larian Studios\Baldur's Gate 3`, though this won't clear out old shaders and other temp files.

---

![Wiki_Banner_15.png](uploads/Banners/Wiki_Banner_15.png)

# ⚠️ Game & Script Extender Updates

> [!warning]
>
> The contents of the two following sections need updating and are not currently relevant.

---

![Wiki_Banner_67.png](uploads/Banners/Wiki_Banner_67.png)

## 📀 BG3 Version Control

> [!important]
>
> At this stage, most game updates from Larian aren't going to be more than a hotfix with narrow focus, and should largely work without much of any issue. However, it's best to get confirmation from my posts or in the [Discord](https://discord.gg/baldursgoonsacks) prior to committing to updating the game to a version that the collection was not explicitly made for.

- If [Steam](https://store.steampowered.com/about/) is not open, you don't use a [Steam](https://store.steampowered.com/about/) shortcut for the game executable, and you don't have **_Launch Through Steam_** enabled in [BG3MM](https://github.com/LaughingLeader/BG3ModManager), [Steam](https://store.steampowered.com/about/) will not open and no updates will be downloaded.
- If [Steam](https://store.steampowered.com/about/) is open, it **HAS** to be in **_Offline Mode_** prior to launching the game, in addition to **_Automatic Updates_** being set to **_Wait until I launch the game_** per the setup instructions for this collection.
- If your copy of BG3 is from [GOG](https://www.gog.com/galaxy), it's much easier to avoid updating. From the game's page in your [GOG Galaxy](https://www.gog.com/galaxy) library, select **_Manage Installation_**, then **_Configure..._**, and under **_Installation_**, untick the box for **_Automatically update to newest version_**.
- **_Verifying integrity of game files_** will fetch files from the latest release; don't do it. If your install is cooked, you'll have to use the [Steam Community :: Guide :: Rollback to a Previous Game Version](https://steamcommunity.com/sharedfiles/filedetails/?id=3023295121) guide to get previous patch/hotfix data.

<details>
<summary>

❓ Example of download commands for an older version

</summary>

**Patch 7/Hotfix 26 files:** **Game ID:** 1086940

1. (Game files) Gustav Content: **Package ID:** 1086941 **ManifestID:** 6483822355797047945\
   **Command:** `download_depot 1086940 1086941 6483822355797047945`
2. (Executables) Gustav Content - Bin: **Package ID:** 1419652 **ManifestID:** 2842160510861147200\
   **Command:** `download_depot 1086940 1419652 2842160510861147200`
3. (Launcher) Gustav Content - Launcher: **Package ID:** 1419653 **ManifestID:** 1768323781032205484\
   **Command:** `download_depot 1086940 1419653 1768323781032205484`

   > [!note]
   >
   > The folder location of the download will be shown in the console window; open it in File Explorer. Overwrite the game install with the downloaded packages, **_Purging_** mods in [Vortex](https://www.nexusmods.com/about/vortex) beforehand.

</details>

> [!tip]
>
> To double down on removing [Steam's](https://store.steampowered.com/about/) ability to update the game:
>
> 1. Inside your `Steam\steamapps` folder, find `appmanifest_1086940.acf`.
> 2. Right-click on `appmanifest_1086940.acf` and select **_Properties_** (or press **_Alt+Enter_**).
> 3. In the **_Properties_** window, under **_Attributes_**, tick the box for **_Read-only_**.
> 4. Select **_Apply_** before exiting to save the changes.
>
> I'm pretty sure that [Steam](https://store.steampowered.com/about/) won't even let you launch the game while it's open, so you'll be launching directly from the game's executable or [BG3MM](https://github.com/LaughingLeader/BG3ModManager) and will have to use **_Direct Connect_** for multiplayer, but that's already the best practice provided in [[✅ Staying Signed Out of In-Game Accounts|01-Prerequisites#staying-signed-out-of-in-game-accounts-not-using-the-in-game-mod-manager]].

> [!caution]
>
> If you update your game before there's a matching collection revision available, it's out of my scope, and any issues which arise from playing the scrambled install are not my fault or responsibility. If the update is not benign for the functionality of the collection, you will have to wait or downgrade.
>
> For example, **_Patch 7/Hotfix 27_** was so busted it required using a hex editor on the game's `.exe` files or using [Hotfix 27 Loading time fixer](https://www.nexusmods.com/baldursgate3/mods/13071). The load times were actually 20 minutes long, with the hotfix having no upside for collection users in the slightest. The fix was found less than a week before **_Hotfix 28_** came out.

---

![Wiki_Banner_72.png](uploads/Banners/Wiki_Banner_72.png)

## 🖥️ Script Extender Version Control

> [!important]
>
> This is generally not something end users need to worry about, but the old information exists here anyway.

> [!caution]
>
> **Everything below, including the following image, is simply for your reference, not a reflection of currently used versions, and in no way a recommendation of what should be used.**

![Updating_SEVersion_01.png](uploads/04-Updating/Updating_SEVersion_01.png)

- [Script Extender](https://github.com/Norbyte/bg3se) will attempt to automatically update when launching the game.
- Updates are usually released when the game gets a new patch, and I do not update the collection until mods such as [Script Extender](https://github.com/Norbyte/bg3se) are functional.
- What this means is that [Script Extender](https://github.com/Norbyte/bg3se) updating can be a problem for your existing collection install when you're playing on a previous game version.

---

[BG3MM](https://github.com/LaughingLeader/BG3ModManager) rollback for Patch 6/Hotfix 25 [Script Extender](https://github.com/Norbyte/bg3se) compatibility:

1. In [BG3MM](https://github.com/LaughingLeader/BG3ModManager), under **_Settings_**, select **_Open Preferences_**.\
   ![Updating_SEVersion_02.png](uploads/04-Updating/Updating_SEVersion_02.png)
2. In the **_Preferences_** window, head to **_Advanced_** and check the box for **_Mod Developer Mode_**.\
   ![Updating_SEVersion_03.png](uploads/04-Updating/Updating_SEVersion_03.png)
3. Now you'll see a new tab in the **_Preferences_** window called **_Updater_**. To the right of **_Select Version_**, click the dropdown menu where it says **_Latest_**, then select the last release of version **_19.0.0.0_**. That's it!\
   ![Updating_SEVersion_04.png](uploads/04-Updating/Updating_SEVersion_04.png)
4. When updating to **_Patch 7_**, just set it to **_Latest_**. This doesn't download the update itself; it just allows the **_Dwrite.dll_** installed with the collection to fetch the update on game launch.

### Ghetto Rollback

- After launching into the game, exit out and head to **_AppData \> Local \> BG3ScriptExtender \> ScriptExtender_**, then put the contents of the **_19.0.0.0_** folder into the **_20.0.0.0_** folder and overwrite.
- Whenever you actually want to update [Script Extender](https://github.com/Norbyte/bg3se), just delete the **_19.0.0.0_** folder; the real one will be fetched on launch.
- If another version comes out, you will have to do this again; just overwrite the latest folder with the desired version of [Script Extender](https://github.com/Norbyte/bg3se).