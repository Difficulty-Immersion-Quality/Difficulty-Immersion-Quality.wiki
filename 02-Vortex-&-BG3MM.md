---
title: "\U0001F7E0 Install: Vortex & BG3MM"
---
![Wiki_Banner_17.png](uploads/Banners/Wiki_Banner_17.png){width="1000" height="65"}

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

![Wiki_Banner_43.png](uploads/Banners/Wiki_Banner_43.png){width="1000" height="65"}

# :orange_circle: Installation Guide - Vortex & BG3MM

> [!important]
>
> If you're looking to install DIQ via [[:purple_circle: Wabbajack|03-Wabbajack]], please see the other page. These are mutually exclusive installation methods.

---

## :computer: Video Guide (Deprecated)

Video: [BG3 Mods: Difficulty, Immersion, Quality Collection full installation guide! (Deprecated)](https://youtu.be/5u67KMwlfQY?si=vwGaGvDgRbtcuRf1)

> [!warning]
>
> * :exclamation: It's essential to follow along the with written guides for clarity and updated information.
> * :warning: Consider this video complimentary, it's not a full replacement for reading.

---

![Wiki_Banner_19.png](uploads/Banners/Wiki_Banner_19.png){width="1000" height="65"}

## :white_check_mark: Pre-Install: System Requirements - Step #1

---

Moved to [[:white_check_mark: Pre-Install: System Requirements|01-Prerequisites]]

> [!warning]
>
> This is mandatory and much more than hardware, don't just think "I have a powerful PC" and try to skip anything.

---

![Wiki_Banner_2.png](uploads/Banners/Wiki_Banner_2.png){width="1000" height="65"}

## :bulb: Game: Setup - Step #2

1. In [Steam](https://store.steampowered.com/about/), go to **_Library_** and right click **_Baldur's Gate 3_** select **_Properties_** -\> **_Updates_** -\> **_Automatic Updates_** set it to **_Only update the game when I launch it_**.

   ![](https://i.postimg.cc/zGWhHZQP/image2222222222222222222222222222.png){width="807" height="328"}

   > [!caution]
   >
   > There's a good reason for this, you don't want to update the game prior to collection revisions coming out, if there's an update available without a matching collection revision set [Steam](https://store.steampowered.com/about/) into **_Offline Mode_** prior to launching.

   > [!important]
   >
   > For more information please read [[:inbox_tray: Updating|04-Updating]].
2. In [Steam](https://store.steampowered.com/about/) go to **_Library_** and right click **_Baldur's Gate 3_** select **_Properties_** -\> **_Installed Files_** select **_Verify integrity of game files_**. You'll need to wait for this process to complete before continuing.

   ![](https://i.postimg.cc/gkjqJ7df/image11111111111111111111.png){width="803" height="357"}

   > [!note]
   >
   > I've even seen fresh installs get fixed from doing this, you are not above this step!

   > [!caution]
   >
   > If you're playing on a downgraded install you cannot **_Verify integrity of game files_** without [Steam](https://store.steampowered.com/about/) fetching files from the latest version, so in these cases skip this step. For more information please read [[:inbox_tray: Updating|04-Updating]].
3. Once your install is finished being verified by [Steam](https://store.steampowered.com/about/) launch the game to open the **_Larian Launcher_** and select **_DirectX 11_** instead of **_Vulkan_** as your game's graphics API. Then select the **_Settings_** cog icon, underneath **_General_** untick the box for **_Enable stats tracking_**.

   \
   ![](https://i.postimg.cc/VLNQNzJm/image.png){width="559" height="102"}

   ![](https://i.postimg.cc/MpFWwv5C/image.png){width="552" height="187"}

   ![](https://i.postimg.cc/cChSbH65/image.png){width="546" height="182"}

   > [!note]
   >
   > These are general recommendation for performance and stability, I've seen very few users have a better time with **_Vulkan_**.
4. Make sure you're not signed in to **ANY** in game accounts, including the launcher! If you're signed in to accounts the game will subscribe you to collection mods that are also present on [mod.io](https://mod.io/g/baldursgate3). This can cause dirty installs, especially when [[:inbox_tray: Updating|04-Updating]] DIQ.

   > [!note]
   >
   > Being signed out of in-game accounts is not harmful for multiplayer functionality, as you should be using **_direct connect_** as your method of connection anyway.
5. Launch into the game at least once on a clean game install to generate files.

   > [!important]
   >
   > This includes going through character creation and into the tutorial level!
6. Under **_Video_** -\> **_General_** set **_Display Mode_** to **_Fullscreen_**.

   > [!note]
   >
   > Unless you're constantly tabbing out of the game It's generally better for performance and stability, if you tab out a lot however it could lead to the opposite, causing infrequent crashing or lead to noticeable performance loss over the course of a long play session.

   ![](https://i.postimg.cc/FFBGjvP9/image.png){width="807" height="164"}
7. Under **_Video_** -\> **_Quality_** set **_Animation Level of Detail_** to **_High_**, otherwise custom heads and hair will have graphical issues.\
   \
   ![](https://i.postimg.cc/HnxZTsBN/image.png){width="807" height="154"}

   > [!important]
   >
   > Quit the game properly instead of ending the process by hitting Alt+F4 or Task Manager, otherwise your settings might not save.

---

![Wiki_Banner_9.png](uploads/Banners/Wiki_Banner_9.png){width="1000" height="65"}

## :bulb: Vortex: Setup - Step #3

1. Download and install [Vortex](https://www.nexusmods.com/about/vortex). In the **_Games_** tab, select **_Manage_** on Baldur's Gate 3. The installed path should be recognised automatically, if is does not recognise the game install location you will have to set it yourself via **_Manually Set Location_**.\
   \
   ![](https://i.postimg.cc/nL1GD6zZ/image.png){width="856" height="214"}
2. **DO NOT** install [LSLib/Divine Tool](https://github.com/Norbyte/lslib) when prompted by [Vortex](https://www.nexusmods.com/about/vortex), **_Uninstall_** it if need be and do not just **_Disable_** it. This tool is needed by [Vortex](https://www.nexusmods.com/about/vortex) to touch the load order, we do not want [Vortex](https://www.nexusmods.com/about/vortex) touching the load order and the application runs much faster without it overall.

   ![](https://i.postimg.cc/DyqFLgq5/image.png){width="707" height="399"}

   > [!caution]
   >
   > If you needed to uninstall the [LSLib/Divine Tool](https://github.com/Norbyte/lslib) please restart [Vortex](https://www.nexusmods.com/about/vortex) before continuing with the installation.

   > [!important]
   >
   > You will get prompted to install it every time you open [Vortex](https://www.nexusmods.com/about/vortex), just don't get tricked into installing it.
3. In [Vortex](https://www.nexusmods.com/about/vortex) under **_Settings_** -\> **_Download_** set the **_Downloads_** folder outside of the game files. Default path is fine, below is where I have mine located.

   ![](https://i.postimg.cc/SxgKYdh3/image.png){width="547" height="95"}

   > [!caution]
   >
   > If you're setting up a custom location it's important to not put them inside any of the game's folders, or any protected folders as it may cause issues.

   > [!tip]
   >
   > [Learn more about protected folders.](https://learn.microsoft.com/en-us/defender-endpoint/controlled-folders)
4. In [Vortex](https://www.nexusmods.com/about/vortex) under **_Settings_** -\> **_Mods_** set the **_Mod Staging Folder_** outside of the game files. Default path is fine, below is where I have mine located.\
   \
   ![](https://i.postimg.cc/4dLnC18p/image.png){width="597" height="100"}
5. In [Vortex](https://www.nexusmods.com/about/vortex) under **_Settings_** -\> **_Mods_** set **_Deployment Method_** to **_Symlink Deployment_**.

   > [!important]
   >
   > **_Hardlink Deployment_** is the default, however **_Symlink Deployment_** is used as the default when the Vortex staging folder is on a different storage device to the game's folders (including both the appdata folder and the game install). **_Symlink Deployment_** will also save you storage space and is what I choose to use; it's just better period.

   > [!caution]
   >
   > Other deployment methods from the above are not worth considering.

   ![](https://i.postimg.cc/sXZbyjmK/image.png){width="389" height="131"}

   > [!warning]
   >
   > Always **_Purge_** mods in [Vortex](https://www.nexusmods.com/about/vortex) prior to changing **_Deployment Methods_**. Otherwise mods already deployed to the game's folders could fail to be managed by [Vortex](https://www.nexusmods.com/about/vortex), and you will have to remove them manually just as you may have done towards the beginning of this guide.
6. In [Vortex](https://www.nexusmods.com/about/vortex) under **_Settings_** -\> **_Mods_** disable **_Auto export load order_**.\
   \
   ![](https://i.postimg.cc/brhNbFF0/image.png){width="481" height="87"}
7. In [Vortex](https://www.nexusmods.com/about/vortex) under **_Settings_** -\> **_Workarounds_** enable **_Allow Symlinks without elevation_**.\
   \
   ![](https://i.postimg.cc/G28n2JLF/image.png){width="440" height="79"}
8. In [Vortex](https://www.nexusmods.com/about/vortex) under **_Settings_** -\> **_Interface_** -\> **_Automation_** -\> disable **_Run Vortex when my computer starts_** and **_Deploy Mods when Enabled_**.\
   \
   ![](https://i.postimg.cc/wTbYYGcW/image.png){width="313" height="138"}
9. **Restart your PC for changes to take affect.**\
   \
   ![](https://i.postimg.cc/3JWJGptc/image.png){width="145" height="31"}

---

![Wiki_Banner_13.png](uploads/Banners/Wiki_Banner_13.png){width="1000" height="65"}

## :inbox_tray: Vortex: Download & Installation - Step #4

1. Click the orange **_Add collection_** button at the top of the [collection page](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv) to begin the collection download.

   > [!note]
   >
   > If you have [Nexus Premium](https://www.nexusmods.com/premium) it will begin downloading all of the mods, if not you will have to click through the download prompts for each mod.

   ![](https://i.postimg.cc/3JwyMVC7/Screenshot-2024-10-27-150805.png){width="333" height="133"}
2. Read over [:bookmark_tabs: Optional Mods](06-Included-Mods#bookmark_tabs-optional-mods) for information on each optional mod prior installing them, they're optional for a multitude of reasons.\
   This step ensures you won't have question such as: "Why does my Tav have different tattoos?", "How can I remove this chat box?", and "Why is my main menu black?"

   > [!tip]
   >
   > When downloading optional mods you can hold the **_CTRL key_** and left click mods you wish to install, before installing them from the bar at the bottom of your screen. This saves time as [Vortex](https://www.nexusmods.com/about/vortex) will automatically **_Deploy_** whenever an optional mod is installed.

   > [!note]
   >
   > **_Deploy_** means to send the mods (or symlinks for the mods) to the game files from [Vortex](https://www.nexusmods.com/about/vortex)'s staging folders.

   ![](https://i.postimg.cc/B6z3J72c/Screenshot-2023-11-25-082156.png){width="119" height="64"}
3. Both in the next step and in the future whenever you're making more changes in [Vortex](https://www.nexusmods.com/about/vortex) ([[:inbox_tray: Updating|04-Updating]] etc.), verifying integrity of game files through [Steam](https://store.steampowered.com/about/), or cleaning out your game folders **ALWAYS** **_Purge_** mods prior!

   > [!note]
   >
   > **_Purging_** removes mods from the game files, it doesn't delete them permanently or harm your install. It increases the efficiency of [Vortex](https://www.nexusmods.com/about/vortex), and reduces the potential for issues to occur.

   ![](https://user-content.gitlab-static.net/fa9084560152f7e391e77737c14f5cbb0b8d95e6/68747470733a2f2f692e706f7374696d672e63632f42367a334a3732632f53637265656e73686f742d323032332d31312d32352d3038323135362e706e67){width="119" height="64"}
4. It's at this point you may also wish to install [DIQ Extras](https://www.nexusmods.com/games/baldursgate3/collections/k3zucg) and/or [DIQ Horny](https://www.nexusmods.com/games/baldursgate3/collections/1uysmm) alongside [Difficulty, Immersion, Quality](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv).

   > [!note]
   >
   > Just like the previous step explains you should **Purge** mods prior to adding these addon collections.

   > [!tip]
   >
   > These addon collections can be added mid-playthrough and at a later date if you just want to try the base collection first.

   > [!important]
   >
   > The addon collections must be installed into the same **_profile_** in [Vortex](https://www.nexusmods.com/about/vortex).
5. Toggle the column for **_Collection_** on your [Vortex](https://www.nexusmods.com/about/vortex) **_Mods_** page, by clicking the cog icon in the top right. Click the **_Group_** icon for Collection as it will be mandatory for removing old mod files when [[:inbox_tray: Updating|04-Updating]] the collection in the future.\
   Also toggle the column for **_Mod Type_** just for easier access to some of the more important mods, such as [Script Extender](https://github.com/Norbyte/bg3se), [WASD Character Movement](https://www.nexusmods.com/baldursgate3/mods/781), [Native Camera Tweaks](https://www.nexusmods.com/baldursgate3/mods/945) and [Native Mod Loader](https://www.nexusmods.com/baldursgate3/mods/944).\
   \
   ![](https://i.postimg.cc/rmF30Gqn/Screenshot-2024-02-29-115337.png){width="843" height="378"}
6. Make sure to **_Deploy_** mods before moving on from [Vortex](https://www.nexusmods.com/about/vortex).\
   \
   ![](https://user-content.gitlab-static.net/fa9084560152f7e391e77737c14f5cbb0b8d95e6/68747470733a2f2f692e706f7374696d672e63632f42367a334a3732632f53637265656e73686f742d323032332d31312d32352d3038323135362e706e67){width="119" height="64"}
7. Once all of the above looks good, you are ready to begin managing the load order with [BG3 Mod Manager](https://github.com/LaughingLeader/BG3ModManager/releases) ([BG3MM](https://github.com/LaughingLeader/BG3ModManager)).

   > [!warning]
   >
   > Do not attempt to use [Vortex](https://www.nexusmods.com/about/vortex) for handling the load order.

---

![Wiki_Banner_20.png](uploads/Banners/Wiki_Banner_20.png){width="1000" height="65"}

## :floppy_disk: Manual Installation: Configuration Files - Step #5

> [!important]
>
> While [Script Extender](https://github.com/Norbyte/bg3se) based mods will generate their configuration files upon creating/loading a game they will not have any of the custom settings which are **CRITICAL** for the functionality of DIQ.

1. If you haven't cleaned out old configs please delete the `Script Extender` folder inside `%AppData%\Local\Larian Studios\Baldur's Gate 3`
2. You can find the files as an all in one `.zip` under [Difficulty Immersion Quality Collection - Misc Files](https://www.nexusmods.com/baldursgate3/mods/9784)**_,_** or get them from my [Discord](https://discord.gg/baldursgoonsacks), under **_=== DIFFICULTY, IMMERSION, QUALITY ===_** \> **_#_** :bookmark_tabs: **_bg3-configs_**.
3. Inside the **_.zip_** folder you will see a folder called **_Script Extender_**. Extract the **_.zip_** folder into `%AppData%\Local\Larian Studios\Baldur's Gate 3`
4. Overwrite the existing files and `Script Extender` folder if they exist, if it doesn't exist then extracting the `.zip` will create it.
5. It should look like the following, with a bunch of different files and folders inside:\
   `Local Disk C:\Users\(Your account)\Appdata\Local\Larian Studios\Baldur's Gate 3\Script Extender`

---

![Wiki_Banner_5.png](uploads/Banners/Wiki_Banner_5.png){width="1000" height="65"}

## :clipboard: BG3MM: Load Order Management - Step #6

> [!important]
>
> Before continuing make sure to have the collection(s) installed in and deployed from [Vortex](https://www.nexusmods.com/about/vortex), including any optional mods which you want to use from [Difficulty, Immersion, Quality](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv), and/or the [DIQ Extras](https://www.nexusmods.com/games/baldursgate3/collections/k3zucg) and [DIQ Horny](https://www.nexusmods.com/games/baldursgate3/collections/1uysmm) addon collections.
>
> If you decide to add more optional mods afterwards, or install [DIQ Extras](https://www.nexusmods.com/games/baldursgate3/collections/k3zucg) and/or [DIQ Horny](https://www.nexusmods.com/games/baldursgate3/collections/1uysmm) at a later date, you will want to get a fresh load order `.json` file so the mods are placed correctly.

 1. Get [BG3MM](https://github.com/LaughingLeader/BG3ModManager) and extract it to your desktop, or somewhere else nice and easy. Not inside Vortex or game related folders. There is no installation executable, it's good to go upon extraction.

    > [!warning]
    >
    > Make sure you have the appropriate version!\
    > Patch #8+ - [1.0.12.0](https://github.com/LaughingLeader/BG3ModManager/releases)+\
    > Patch #7 - [1.0.11.1](https://github.com/LaughingLeader/BG3ModManager/releases/tag/1.0.11.1) \
    > Patch #6 - [1.0.10.0](https://github.com/LaughingLeader/BG3ModManager/releases/tag/1.0.10.0)

    ![](https://i.postimg.cc/0jHzLyRC/image-2025-09-15-114606159.png){width="904" height="413"}

    > [!tip]
    >
    > Don't use [BG3MM](https://github.com/LaughingLeader/BG3ModManager) in fullscreen, the performance is a lot better when it's windowed.
 2. **_Under Settings_** \> **_Preferences_** \> **_General_** check that your **_Game Data Path_** and **_Game Executable Path_** are correct, and match where you installed the game.\
    \
    ![](https://i.postimg.cc/FHVWQPSf/Screenshot-2024-03-22-041956.png){width="892" height="143"}
 3. Get the `REVISION_#.JSON` file from my [Discord](https://discord.gg/baldursgoonsacks) under **_=== DIFFICULTY, IMMERSION, QUALITY ===_** \> **_#_** :bookmark_tabs: **_bg3-load-order_** or [Difficulty Immersion Quality Collection - Misc Files](https://www.nexusmods.com/baldursgate3/mods/9784) (requires extraction from the `.zip` folder) and place it in `BG3ModManager_Latest\Orders` folder.\
    \
    (You may need to create the `Orders` folder yourself, or select **_Save As_** in [BG3MM](https://github.com/LaughingLeader/BG3ModManager) to create a load order file and generate the folder.)\
    \
    ![](https://i.postimg.cc/5tjDpDQs/image-10.png){width="881" height="243"}

    ![](https://i.postimg.cc/sfGPLsH1/Screenshot-2024-07-30-215439.png){width="879" height="282"}
 4. Open or **_Refresh_** [BG3MM](https://github.com/LaughingLeader/BG3ModManager).\
    \
    ![](https://i.postimg.cc/nzw67dVR/image.png){width="924" height="36"}
 5. In [BG3MM](https://github.com/LaughingLeader/BG3ModManager), select the `.json` file on the **_Mod Order_** drop-down menu. Make sure you've always got the correct load order selected, matching the collection revision you have installed.\
    \
    ![](https://i.postimg.cc/7LNCxzPY/image.png){width="916" height="42"}
 6. When prompted with **_Missing Mods in Load Order_** select **_REMOVE ALL MISSING_**, then **_OK_**.

    > [!note]
    >
    > This will show all of the optional mods, as well as mods from [DIQ Extras](https://www.nexusmods.com/games/baldursgate3/collections/k3zucg) and [DIQ Horny](https://www.nexusmods.com/games/baldursgate3/collections/1uysmm) that you don't have installed, enabled, and deployed through [Vortex](https://www.nexusmods.com/about/vortex).

    ![](https://i.postimg.cc/fbsK2Ygw/image.png){width="582" height="246"}

    > [!caution]
    >
    > It won't provide any feedback for selecting **_REMOVE ALL MISSING_**. You can confirm that it's worked by saving the load order and refreshing [BG3MM](https://github.com/LaughingLeader/BG3ModManager), you will not get the popup again.
 7. **_Save_** the load order.\
    \
    ![](https://i.postimg.cc/x1zxFffP/image.png){width="923" height="35"}
 8. **_Export_** the load order to game. You must do this anytime the load order changes, collection updates etc. No such thing as too much here, click it every time you launch into the game if you wish.\
    \
    ![](https://i.postimg.cc/HxHhyqC9/image.png){width="922" height="40"}
 9. When you go to **_Export_** the load order for the first time you will get the following popup, you can ignore it and select **_Ok_**.

    > [!note]
    >
    > [Script Extender](https://github.com/Norbyte/bg3se)'s updater DLL has been installed through [Vortex](https://www.nexusmods.com/about/vortex), but the updater won't download and install SE properly until the game is launched.

    ![](https://i.postimg.cc/N0CTwTjq/image.png){width="596" height="247"}
10. We want to be particular about how we launch the game, so you should copy my [BG3MM](https://github.com/LaughingLeader/BG3ModManager) settings from below (with the exception of my **_Game Data Path_** and **_Game Executable Path_**), and launch the game from there. While you can launch from [Steam](https://store.steampowered.com/about/) or the .exe files directly (not [Vortex](https://www.nexusmods.com/about/vortex)), this comes recommended for the average user; and I don't really trust the launcher settings for confirming that you are indeed using the DX11 API.\
    \
    ![](https://i.postimg.cc/FHHgWXtv/Screenshot-2025-10-01-220052.png){width="382" height="147"}

    ![](https://i.postimg.cc/vBBJbN6V/Screenshot-2025-10-01-215227.png){width="793" height="604"}

    ![](https://i.postimg.cc/FRzH8GrS/image-2025-10-01-221220889.png){width="794" height="62"}

---

![Wiki_Banner_21.png](uploads/Banners/Wiki_Banner_21.png){width="1000" height="65"}

## :face_holding_back_tears: IMPORTANT: Creating a New Game! - Step #7

Play the game on **_Custom Mode_**, turn **_Honour Ruleset_** on and click **_Restore Defaults_** to toggle Tactician difficulty and other custom settings of mine. From there, you can choose to edit things as you wish within the context of DIQ's intended settings as a baseline.\
\
**_Honour Ruleset_** does not make the game super scary, it introduces [balance changes](https://bg3.wiki/wiki/Guide:Undocumented_Patch_5_updates#Honour_mode) and gives bosses new [Legendary Actions](https://bg3.wiki/wiki/Legendary_actions). The collection is designed with this ruleset in mind so it will provide the most consistent experience.

![](https://i.postimg.cc/hvGTCQBR/custom-difficulty-options.gif){width="704" height="502"}

> [!note]
>
> Having a single save file is not inherent with the **_Honour Ruleset_**, it's an optional setting just below it and otherwise a feature of the **_Honour Mode_** difficulty.

> [!tip]
>
> _For further information on difficulty modes check out the _[_wiki page_](https://bg3.wiki/wiki/Difficulty)_._

> [!warning]
>
> **_Honour ruleset_** won't be saved if setting up **_Custom difficulty_** in a multiplayer lobby, you should do so by set up the game solo then get your homie(s) to join via **_direct connect_**.
>
> Double check once you're in the game that **_honour ruleset_** is active.

**Congratulations** on reaching the end of my somewhat exhaustive, positively handholding and hopefully helpful enough guide!

Please **Endorse** (the thumbs up button) the collection if you enjoy it! If you really enjoy and want to support the continued DIQ growth I have a [Ko-fi](https://ko-fi.com/baldursgoonsack) you can donate to!

- Don't sleep on further information provided on this wiki, such as [[:pushpin: Important Info + Known Issues|05-Important-Info-+-Known-Issues]] and [[:zap: Troubleshooting Guides|06-Troubleshooting-Guides]] if something goes wrong or you end up with questions.
- Don't update mid-playthrough without reading [[:inbox_tray: Updating|04-Updating]] and [[:book: Changelogs|04-Changelogs]]!
- If you need further assistance or just want to be a part of the DIQ community join [Discord](https://discord.gg/baldursgoonsacks)!
- If you have any feedback, criticism, bug reports or need assistance provide as much information as possible so I, or another DIQ community member can remedy it effectively!

![](https://i.postimg.cc/28tjLb9L/1265981445042733066.webp){width="165" height="165"}

**THANKS AND HAVE FUN!**