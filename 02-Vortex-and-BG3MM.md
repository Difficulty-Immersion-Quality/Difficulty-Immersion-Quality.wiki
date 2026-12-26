---
title: '🟠 Install: Vortex & BG3MM'
gitea:
  meta: none
---
![Wiki_Banner_17.png](uploads/Banners/Wiki_Banner_17.png)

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

![Wiki_Banner_43.png](uploads/Banners/Wiki_Banner_43.png)

# 🟠 Installation Guide - Vortex & BG3MM

> [!important]
>
> If you're looking to install DIQ via [[🟣 Wabbajack|03-Wabbajack]], please see the other page. These are mutually exclusive installation methods.

> [!warning]
>
> Ensure you've properly followed [[✅ Pre-Install: System Requirements|01-Prerequisites]] before continuing.
>
> This is mandatory and covers much more than hardware; don't just think "I have a powerful PC" and try to skip anything.

> [!note]
>
> This guide needs some updating for numerous interface changes that happened with the release of [Vortex](https://www.nexusmods.com/about/vortex) 2.0+.
>
> If you want to use the legacy UI this guide is currently based on: head to _Home_ \> _Settings_ \> _Theme_ and enable _Use legacy Vortex UI_.
>
> ![Vortex_Intro_01.png](uploads/02-Vortex-and-BG3MM/Vortex_Intro_01.png)

---

![Wiki_Banner_9.png](uploads/Banners/Wiki_Banner_9.png)

## 💡 Step 1 - Vortex: Setup

1. Download and install [Vortex](https://www.nexusmods.com/about/vortex). In the **_Games_** tab, select **_Manage_** on Baldur's Gate 3. The installed path should be recognised automatically; if it doesn't recognise the game install location, you will have to set it yourself via **_Manually Set Location_**.

   > [!warning]
   >
   > Please ensure you have the latest stable version of [Vortex](https://www.nexusmods.com/about/vortex) unless you're advised to use a beta version.
   > * 2.8 introduced native [Script Extender](https://github.com/Norbyte/bg3se) config support
   > * 2.12 resolved a critical issue with deployment that was introduced in 2.8

   ![Vortex_Step1_01.png](uploads/02-Vortex-and-BG3MM/Vortex_Step1_01.png)
2. **DO NOT** install [LSLib/Divine Tool](https://github.com/Norbyte/lslib) when prompted by [Vortex](https://www.nexusmods.com/about/vortex); **_Uninstall_** it if need be, and do not just **_Disable_** it. This tool is needed by [Vortex](https://www.nexusmods.com/about/vortex) to touch the load order; we do not want [Vortex](https://www.nexusmods.com/about/vortex) touching the load order, and the application runs much faster without it overall.

   ![Vortex_Step1_02.png](uploads/02-Vortex-and-BG3MM/Vortex_Step1_02.png)

   > [!caution]
   >
   > If you needed to uninstall the [LSLib/Divine Tool](https://github.com/Norbyte/lslib), please restart [Vortex](https://www.nexusmods.com/about/vortex) before continuing with the installation.

   > [!important]
   >
   > You will get prompted to install it every time you open [Vortex](https://www.nexusmods.com/about/vortex); just don't get tricked into installing it.
3. In [Vortex](https://www.nexusmods.com/about/vortex), under **_Settings_** -\> **_Download_**, set the **_Downloads_** folder outside of the game files. The default path is fine; below is where I have mine located.

   ![Vortex_Step1_03.png](uploads/02-Vortex-and-BG3MM/Vortex_Step1_03.png)

   > [!caution]
   >
   > If you're setting up a custom location, it's important not to put it inside any of the game's folders or any protected folders, as it may cause issues.

   > [!tip]
   >
   > [Learn more about protected folders.](https://learn.microsoft.com/en-us/defender-endpoint/controlled-folders)
4. In [Vortex](https://www.nexusmods.com/about/vortex), under **_Settings_** -\> **_Mods_**, set the **_Mod Staging Folder_** outside of the game files. The default path is fine; below is where I have mine located.\
   \
   ![Vortex_Step1_04.png](uploads/02-Vortex-and-BG3MM/Vortex_Step1_04.png)
5. In [Vortex](https://www.nexusmods.com/about/vortex), under **_Settings_** -\> **_Mods_**, set **_Deployment Method_** to **_Symlink Deployment_**.

   > [!important]
   >
   > **_Hardlink Deployment_** is the default; however, **_Symlink Deployment_** is used as the default when the Vortex staging folder is on a different storage device to the game's folders (including both the appdata folder and the game install). **_Symlink Deployment_** will also save you storage space and is what I choose to use; it's just better, period.

   > [!caution]
   >
   > Deployment methods other than the above are not worth considering.

   ![Vortex_Step1_05.png](uploads/02-Vortex-and-BG3MM/Vortex_Step1_05.png)

   > [!warning]
   >
   > Always **_Purge_** mods in [Vortex](https://www.nexusmods.com/about/vortex) prior to changing **_Deployment Methods_**. Otherwise, mods already deployed to the game's folders could fail to be managed by [Vortex](https://www.nexusmods.com/about/vortex), and you will have to remove them manually just as you may have done towards the beginning of this guide.
6. In [Vortex](https://www.nexusmods.com/about/vortex), under **_Settings_** -\> **_Mods_**, disable **_Auto export load order_**.\
   \
   ![Vortex_Step1_06.png](uploads/02-Vortex-and-BG3MM/Vortex_Step1_06.png)
7. In [Vortex](https://www.nexusmods.com/about/vortex), under **_Settings_** -\> **_Workarounds_**, enable **_Allow Symlinks without elevation_**.

   > [!warning]
   >
   > As of some version of [Vortex](https://www.nexusmods.com/about/vortex) past 2.0, this feature is seemingly broken for some people. It's just for quality of life, so if the setting won't save after restarting your PC later, it is what it is.

   ![Vortex_Step1_07.png](uploads/02-Vortex-and-BG3MM/Vortex_Step1_07.png)
8. In [Vortex](https://www.nexusmods.com/about/vortex), under **_Settings_** -\> **_Interface_** -\> **_Automation_**, disable **_Run Vortex when my computer starts_** and **_Deploy Mods when Enabled_**.\
   \
   ![Vortex_Step1_08.png](uploads/02-Vortex-and-BG3MM/Vortex_Step1_08.png)
9. **Restart your PC for changes to take effect.**\
   \
   ![Vortex_Step1_09.png](uploads/02-Vortex-and-BG3MM/Vortex_Step1_09.png)

---

![Wiki_Banner_13.png](uploads/Banners/Wiki_Banner_13.png)

## 📥 Step 2 - Vortex: Download & Installation

1. Click the orange **_Add collection_** button at the top of the [collection page](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv) to begin the collection download.

   > [!note]
   >
   > If you have [Nexus Premium](https://www.nexusmods.com/premium), it will begin downloading all of the mods; if not, you will have to click through the download prompts for each mod.

   > [!tip]
   >
   > If you see a game version mismatch with the current revision, it's either a big deal or not a problem at all. If you have the latest version, it's probably fine; if you have some old version of the game, it's probably not. If you're in doubt, take a look at your installed version and compare it with the [patch notes](https://bg3.wiki/wiki/Patch_notes).
   >
   > Hotfixes Larian pushes typically don't break anything; if native mods or Script Extender get broken, they're pretty quick to be updated. All in all, just don't assume the worst and jump the gun into downgrading when it's very likely to just be a complete waste of time.

   ![Vortex_Step2_01.png](uploads/02-Vortex-and-BG3MM/Vortex_Step2_01.png)
2. Read over [📑 Optional Mods](51-Included-Mods#optional-mods) for information on each optional mod prior to installing them; they're optional for a multitude of reasons.\
   This step ensures you won't have questions such as: "Why does my Tav have different tattoos?", "How can I remove this chat box?", and "Why is my main menu black?"

   > [!tip]
   >
   > When downloading optional mods, you can hold the **_CTRL key_** and left-click mods you wish to install, before installing them from the bar at the bottom of your screen. This saves time, as [Vortex](https://www.nexusmods.com/about/vortex) will automatically **_Deploy_** whenever an optional mod is installed.

   > [!note]
   >
   > **_Deploy_** means to send the mods (or symlinks for the mods) to the game files from [Vortex](https://www.nexusmods.com/about/vortex)'s staging folders.

   ![Vortex_Step2_02.png](uploads/02-Vortex-and-BG3MM/Vortex_Step2_02.png)
3. Both in the next step and in the future whenever you're making more changes in [Vortex](https://www.nexusmods.com/about/vortex) ([[📥 Updating|04-Updating]] etc.), verifying integrity of game files through [Steam](https://store.steampowered.com/about/), or cleaning out your game folders, **ALWAYS** **_Purge_** mods beforehand!

   > [!note]
   >
   > **_Purging_** removes mods from the game files; it doesn't delete them permanently or harm your install. It increases the efficiency of [Vortex](https://www.nexusmods.com/about/vortex) and reduces the potential for issues to occur.

   ![Vortex_Step2_02.png](uploads/02-Vortex-and-BG3MM/Vortex_Step2_02.png)
4. It's at this point you may also wish to install [DIQ Extras](https://www.nexusmods.com/games/baldursgate3/collections/k3zucg) alongside [Difficulty, Immersion, Quality](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv).

   > [!note]
   >
   > Just like the previous step explains, you should **_Purge_** mods before adding these addon collections.

   > [!tip]
   >
   > These addon collections can be added mid-playthrough or at a later date if you just want to try the base collection first.

   > [!important]
   >
   > The addon collections must be installed into the same **_profile_** in [Vortex](https://www.nexusmods.com/about/vortex).
5. Toggle the column for **_Collection_** on your [Vortex](https://www.nexusmods.com/about/vortex) **_Mods_** page by clicking the cog icon in the top right. Click the **_Group_** icon for **_Collection_**, as it will be mandatory for removing old mod files when [[📥 Updating|04-Updating]] the collection in the future.\
   Also toggle the column for **_Mod Type_**, just for easier access to some of the more important mods, such as [Script Extender](https://github.com/Norbyte/bg3se), [WASD Character Movement](https://www.nexusmods.com/baldursgate3/mods/781), [Native Camera Tweaks](https://www.nexusmods.com/baldursgate3/mods/945) and [Native Mod Loader](https://www.nexusmods.com/baldursgate3/mods/944).\
   \
   ![Vortex_Step2_03.png](uploads/02-Vortex-and-BG3MM/Vortex_Step2_03.png)
6. Make sure to **_Deploy_** mods before moving on from [Vortex](https://www.nexusmods.com/about/vortex).\
   \
   ![Vortex_Step2_02.png](uploads/02-Vortex-and-BG3MM/Vortex_Step2_02.png)
7. Once all of the above looks good, you are ready to begin managing the load order with [BG3 Mod Manager](https://github.com/LaughingLeader/BG3ModManager/releases) ([BG3MM](https://github.com/LaughingLeader/BG3ModManager)).

   > [!warning]
   >
   > Do not attempt to use [Vortex](https://www.nexusmods.com/about/vortex) for handling the load order.

---

![Wiki_Banner_5.png](uploads/Banners/Wiki_Banner_5.png)

## 📋 Step 3 - BG3MM: Load Order Management

> [!important]
>
> Before continuing, make sure to have the collection(s) installed in and deployed from [Vortex](https://www.nexusmods.com/about/vortex), including any optional mods which you want to use from [Difficulty, Immersion, Quality](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv), and/or the [DIQ Extras](https://www.nexusmods.com/games/baldursgate3/collections/k3zucg) addon collection.
>
> If you decide to add more optional mods afterwards, or install [DIQ Extras](https://www.nexusmods.com/games/baldursgate3/collections/k3zucg) at a later date, you will want to get a fresh load order `.json` file so the mods are placed correctly.

 1. Get [BG3MM](https://github.com/LaughingLeader/BG3ModManager) and extract it to your desktop, or somewhere else nice and easy. Not inside Vortex or game-related folders. There is no installation executable; it's good to go upon extraction.

    > [!warning]
    >
    > Make sure you have the appropriate version!\
    > Patch 8+ - [1.0.12.0](https://github.com/LaughingLeader/BG3ModManager/releases)+\
    > Patch 7 - [1.0.11.1](https://github.com/LaughingLeader/BG3ModManager/releases/tag/1.0.11.1) \
    > Patch 6 - [1.0.10.0](https://github.com/LaughingLeader/BG3ModManager/releases/tag/1.0.10.0)

    ![Vortex_Step3_01.png](uploads/02-Vortex-and-BG3MM/Vortex_Step3_01.png)

    > [!tip]
    >
    > Don't use [BG3MM](https://github.com/LaughingLeader/BG3ModManager) in fullscreen; the performance is a lot better when it's windowed.
 2. Under **_Settings_** \> **_Preferences_** \> **_General_**, check that your **_Game Data Path_** and **_Game Executable Path_** are correct and match where you installed the game.\
    \
    ![Vortex_Step3_02.png](uploads/02-Vortex-and-BG3MM/Vortex_Step3_02.png)

    You'll also want to alter these critical settings:

    Disable **_Add Missing Dependencies When Exporting_**, and enable **_DirectX 11_**.

    ![Vortex_Step3_03.png](uploads/02-Vortex-and-BG3MM/Vortex_Step3_03.png)
 3. Get the `REVISION_#.JSON` file from my [Discord](https://discord.gg/baldursgoonsacks) under **_=== DIFFICULTY, IMMERSION, QUALITY ===_** \> **_#_** 📑 **_bg3-load-order_** or [Difficulty Immersion Quality Collection - Misc Files](https://www.nexusmods.com/baldursgate3/mods/9784) (requires extraction from the `.zip` folder) and place it in the `BG3ModManager_Latest\Orders` folder.\
    \
    (You may need to create the `Orders` folder yourself, or select **_Save As_** in [BG3MM](https://github.com/LaughingLeader/BG3ModManager) to create a load order file and generate the folder.)\
    \
    ![Vortex_Step3_04.png](uploads/02-Vortex-and-BG3MM/Vortex_Step3_04.png)

    ![Vortex_Step3_05.png](uploads/02-Vortex-and-BG3MM/Vortex_Step3_05.png)
 4. Open or **_Refresh_** [BG3MM](https://github.com/LaughingLeader/BG3ModManager).\
    \
    ![Vortex_Step3_06.png](uploads/02-Vortex-and-BG3MM/Vortex_Step3_06.png)
 5. In [BG3MM](https://github.com/LaughingLeader/BG3ModManager), select the `.json` file on the **_Mod Order_** drop-down menu. Make sure you've always got the correct load order selected, matching the collection revision you have installed.\
    \
    ![Vortex_Step3_07.png](uploads/02-Vortex-and-BG3MM/Vortex_Step3_07.png)
 6. When prompted with **_Missing Mods in Load Order_**, select **_REMOVE ALL MISSING_**, then **_OK_**.

    > [!note]
    >
    > This will show all of the optional mods, as well as mods from [DIQ Extras](https://www.nexusmods.com/games/baldursgate3/collections/k3zucg) that you don't have installed, enabled, and deployed through [Vortex](https://www.nexusmods.com/about/vortex).

    ![Vortex_Step3_08.png](uploads/02-Vortex-and-BG3MM/Vortex_Step3_08.png)

    > [!caution]
    >
    > It won't provide any feedback for selecting **_REMOVE ALL MISSING_**. You can confirm that it's worked by saving the load order and refreshing [BG3MM](https://github.com/LaughingLeader/BG3ModManager); you will not get the popup again.
 7. **_Save_** the load order.\
    \
    ![Vortex_Step3_09.png](uploads/02-Vortex-and-BG3MM/Vortex_Step3_09.png)
 8. **_Export_** the load order to the game. You must do this any time the load order changes, the collection updates, etc. There's no such thing as too much here; click it every time you launch into the game if you wish.\
    \
    ![Vortex_Step3_10.png](uploads/02-Vortex-and-BG3MM/Vortex_Step3_10.png)
 9. When you go to **_Export_** the load order for the first time, you will get the following popup; you can ignore it and select **_Ok_**.

    > [!note]
    >
    > [Script Extender](https://github.com/Norbyte/bg3se)'s updater DLL has been installed through [Vortex](https://www.nexusmods.com/about/vortex), but the updater won't download and install SE properly until the game is launched.

    ![Vortex_Step3_11.png](uploads/02-Vortex-and-BG3MM/Vortex_Step3_11.png)
10. We want to be particular about launching the game from [BG3MM](https://github.com/LaughingLeader/BG3ModManager) instead of alternatives.

    While you can launch from [Steam](https://store.steampowered.com/about/) or the .exe files directly (not [Vortex](https://www.nexusmods.com/about/vortex)), launching from [BG3MM](https://github.com/LaughingLeader/BG3ModManager) comes recommended for the average user, as I don't really trust the launcher settings for confirming that you are indeed using the DX11 graphics API.

    ![Vortex_Step3_12.png](uploads/02-Vortex-and-BG3MM/Vortex_Step3_12.png)

---

![Wiki_Banner_21.png](uploads/Banners/Wiki_Banner_21.png)

## 🥹 Step 4 - In Game: Creating a New Game!

Play the game on **_Custom Mode_**, turn **_Honour Ruleset_** on and click **_Restore Defaults_** to toggle Tactician difficulty and other custom settings of mine. From there, you can choose to edit things as you wish within the context of DIQ's intended settings as a baseline.\
\
**_Honour Ruleset_** does not make the game super scary; it introduces [balance changes](https://bg3.wiki/wiki/Guide:Undocumented_Patch_5_updates#Honour_mode) and gives bosses new [Legendary Actions](https://bg3.wiki/wiki/Legendary_actions). The collection is designed with this ruleset in mind, so it will provide the most consistent experience.

![Vortex_Step4_01.gif](uploads/02-Vortex-and-BG3MM/Vortex_Step4_01.gif)

> [!note]
>
> Having a single save file is not inherent to the **_Honour Ruleset_**; it's an optional setting just below it and otherwise a feature of the **_Honour Mode_** difficulty.

> [!tip]
>
> _For further information on difficulty modes, check out the [wiki page](https://bg3.wiki/wiki/Difficulty)._

> [!warning]
>
> **_Honour Ruleset_** won't be saved if setting up **_Custom difficulty_** in a multiplayer lobby; you should do so by setting up the game solo, then getting your homie(s) to join via **_direct connect_**.
>
> Double-check once you're in the game that **_Honour Ruleset_** is active.

**Congratulations** on reaching the end of my somewhat exhaustive, positively hand-holding and hopefully helpful enough guide!

Please **Endorse** (the thumbs-up button) the collection if you enjoy it! If you really enjoy it and want to support DIQ's continued growth, I have a [Ko-fi](https://ko-fi.com/baldursgoonsack) you can donate to!

- Don't sleep on further information provided on this wiki, such as [[📌 Important Info + Known Issues|05-Important-Info-and-Known-Issues]] and [[⚡ Troubleshooting Guides|06-Troubleshooting-Guides]], if something goes wrong or you end up with questions.
- Don't update mid-playthrough without reading [[📥 Updating|04-Updating]] and [[📖 Changelogs|50-Changelogs]]!
- If you need further assistance or just want to be a part of the DIQ community, join [Discord](https://discord.gg/baldursgoonsacks)!
- If you have any feedback, criticism, bug reports, or need assistance, provide as much information as possible so I, or another DIQ community member, can remedy it effectively!

![Vortex_Step4_02.webp](uploads/02-Vortex-and-BG3MM/Vortex_Step4_02.webp)

**THANKS AND HAVE FUN!**

---

![Wiki_Banner_20.png](uploads/Banners/Wiki_Banner_20.png)

## 💾 Old: Configuration Files

> [!caution]
>
> This was previously step 3, but it's not really relevant, as with Revision 151+ and [Vortex](https://www.nexusmods.com/about/vortex) 2.8+ the configs are natively included in Vortex. There are some things to document around that, but until then just take note of the following list to know if they're not working.

> [!warning]
>
> While [Script Extender](https://github.com/Norbyte/bg3se) based mods will generate their configuration files upon creating/loading a game, they **WILL NOT** have any of the custom settings which are **CRITICAL** for the functionality of DIQ.
>
> This step is mandatory, and important to get right. If not, you will experience the following:
>
> * Not being granted level 3 after earning any amount of XP
> * Unable to equip magical weapons due to low attunement requirements
> * Large groups of skeletons ganking you in every combat
> * Much faster movement speed than vanilla
> * Loot getting randomly sorted between characters and camp chest
> * Much steeper difficulty in the beginning that falls off, half-functional NPC class archetypes
> * Higher camp supply costs for long rests
> * Incorrect origin deities
> * Incorrect tooltip highlights
> * And much more!

1. If you haven't cleaned out old configs, please delete the `Script Extender` folder inside `%LocalAppData%\Larian Studios\Baldur's Gate 3`
2. You can find the files as an all-in-one `.zip` under [Difficulty Immersion Quality Collection - Misc Files](https://www.nexusmods.com/baldursgate3/mods/9784), or get them from my [Discord](https://discord.gg/baldursgoonsacks), under **_=== DIFFICULTY, IMMERSION, QUALITY ===_** \> **_#_** 📑 **_bg3-configs_**.
3. Inside the **_.zip_** folder you will see a folder called **_Script Extender_**. Extract the **_.zip_** folder into `%LocalAppData%\Larian Studios\Baldur's Gate 3`
4. Overwrite the existing files and `Script Extender` folder if they exist; if it doesn't exist, extracting the `.zip` will create it.
5. It should look like the following, with a bunch of different files and folders inside:\
   `Local Disk C:\Users\<Your account>\AppData\Local\Larian Studios\Baldur's Gate 3\Script Extender`