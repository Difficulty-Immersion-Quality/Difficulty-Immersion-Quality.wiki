# :bookmark_tabs: 1: Installation Guide - Vortex, BG3MM & Configs

> [!important]
>
> If you're looking to install DIQ via Wabbajack, please see the other page.

---

## :books: Table of Contents

[[_TOC_]]

---

## :computer: Video Guide (Deprecated)

Video: [BG3 Mods: Difficulty, Immersion, Quality Collection full installation guide! (Deprecated)](https://youtu.be/5u67KMwlfQY?si=vwGaGvDgRbtcuRf1)

> [!caution]
>
> * :exclamation: It's essential to follow along the with written guides for clarity and updated information.
> * :warning: Consider this video complimentary, it's not a full replacement for reading.

---

## :zap: Pre-Install: System Prerequisites - Step #0

> [!warning]
>
> - Mac operating systems (OS) are not supported **PERIOD** due to lack of support from [Script Extender (SE)](https://github.com/Norbyte/bg3se) and game updates. Windows 10/11 work without much messing around, Linux systems have extra hoops to jump through, see the below drop down if you're a Linux user.
> - [BG3MM](https://github.com/LaughingLeader/BG3ModManager) requires [.NET 8.0](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-8.0.15-windows-x64-installer), the [.NET 8.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/sdk-8.0.416-windows-x64-installer) and [the latest C++ redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe) installed. You may already have them but it's best to check.

> [!important]
>
> - :gear: You must use both [Vortex](https://www.nexusmods.com/about/vortex/) and [BG3 Mod Manager](https://github.com/LaughingLeader/BG3ModManager/releases) ([BG3MM](https://github.com/LaughingLeader/BG3ModManager)) for this collection.
> - :warning: Please do not even attempt to use [Vortex](https://www.nexusmods.com/about/vortex/) for handling the load order, use [BG3MM](https://github.com/LaughingLeader/BG3ModManager).

---

<details>
<summary>

### Linux stuff provided by DIQ users in thigh highs

</summary>

Related [Discord](https://discord.gg/baldursgoonsacks) thread: [Adventures Through Linux Gaming ( R&D Thread )](https://ptb.discord.com/channels/1174823496086470716/1357103513162874911) \\\\ \\\\ \\\*\\\*Note:\\\*\\\* Because there's a Linux version of Baldur's Gate 3 now, you \\\*\\\*must\\\*\\\* force compatibility with a proton layer in the Steam settings, otherwise it will download and install the native Linux version, which will break [Vortex](https://www.nexusmods.com/about/vortex/) functionality.\\\\ \\\\ !\\\[\](https://i.postimg.cc/bJjYcSj8/image-34.png)

:question: Kyozel's Endeavours to Play DIQ on EndeavourOS

\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\*\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\*Distro:\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\*\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\* EndeavourOS \\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\*\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\*Setup:\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\*\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\*

- Steam through AUR
- Nvidia GPU, using NVidia-open-dkms
- DX11

**Collections**:

- DIQ
- DIQ Extras

**Installation:**

- Issue 1) Symlink does not work through wine, `hardlink` deployment is required,
- Issue 2) Using bottles or lutris did not work for me even when I symlinked the appdata folders, Vortex refused to identify the appdata folder as being on the same drive as the game and staging folder, therefore disabling Hardlinking,
- SteamTinkerLaunch refused to install Vortex through its menu but for some reason `SteamTinkerLaunch-git` worked,
- In STL, it can install vortex in a proton layer, I chose the same version as the one I'm running BG3 (not sure if Important),
- In `Symlink` STL tab, inspect to make sure it properly linked your bg3 appdata to the vortex profile BEFORE running vortex for the first time,
- Upon running Vortex, if it says there's a .NET 6 error and Vortex is unable to fix, don't fret. Download the \[installer\](https://dotnet.microsoft.com/en-us/download/dotnet/6.0 "installer(https://dotnet.microsoft.com/en-us/download/dotnet/6.0)") and run the following commands:

`export WINEPREFIX="/home/[user]/.config/steamtinkerlaunch/vortex/compatdata/pfx"` `wine /home/user/Downloads/windowsdesktop-runtime-6.0.36-win-x64.exe`

- This sets wine to install the runtime into the exported wineprefix,
- Run Vortex, follow the settings from Modpack instructions, Validate Hardlink is enabled,
- Follow rest of modpack instructions to download and install modpack,
- Running Baldurs Gate 3 Mod Manager through Lutris/Bottles does work,,
- Make sure to install .NET 8.0 and the latest C++ redistributable into the bottle or lutris profile containing [BG3MM](https://github.com/LaughingLeader/BG3ModManager).

on the main setup popup that appears when first running the app, Set `Game Data Path` , `Game Executable Path`, and `Override AppData Path`

- In [BG3MM](https://github.com/LaughingLeader/BG3ModManager) when it says "Missing Mods in Load Order", Press Remove All Missing, It might not say 'removed x missing mods from current order\` but it has. Can check the active mod list to make sure,
- Save updated load order to the json file and to `Current`. When I restarted my pc, because I didn't save on Current, it reset my mod load order but it was a simple fix,

**STEAM:**

- You must add `WINEDLLOVERRIDES="DWrite.dll=n,b" %command%  --skip-launcher` in Launch Options for the game to enable Script Extender to work properly or do it through winecfg,

**Gameplay:**

- Flawless, consistently hit 165 fps no stutters inside Nautiloud and on beach

:question: Guide for Linux From Lina

1\. to all of the insane people trying to run this shit on linux here's a tip for you: when you're pointing vortex to the game on steam it has no idea that the actual mods folder is in the corresponding proton wineprefix for baldur's gate 3 and you have to symlink it manually in the vortex wineprefix 2. this is presuming that you're running vortex off its own wineprefix which you should be doing through say lutris 3. so the command would be \`ln -s $HOME/.local/share/Steam/steamapps/compatdata/1086940/pfx/drive_c/users/steamuser/AppData/Local/Larian\\ Studios/Baldur\\'s\\ Gate\\ 3/ $WINEPREFIX/drive_c/users/user/AppData/Local/Larian\\ Studios/Baldur\\'s\\ Gate\\ 3\` or something to this extent change the wineprefix and username paths to what corresponds to your system 4. this step has to happen before Vortex starts managing baldurs gate 3 5. and you have to do the same thing with [BG3MM](https://github.com/LaughingLeader/BG3ModManager) but it's easier with [BG3MM](https://github.com/LaughingLeader/BG3ModManager) you add this string \` "DocumentsFolderPathOverride": "Z:\\\\home\\\\\\\\.steam\\\\steam\\\\steamapps\\\\compatdata\\\\1086940\\\\pfx\\\\drive_c\\\\users\\\\steamuser\\\\AppData\\\\Local\\\\Larian Studios\\\\Baldur's Gate 3\\\\",\` to \`Data\\settings.json\`

> [!tip]
>
> Video: [How to be a Linux User](https://www.youtube.com/watch?v=cC1CqyCN9Q0)

</details>

---

### Storage Requirements

- Make sure you're prepared to only use [NTFS](https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview) formatted Solid State Drives (SSD) as the storage device(s) for your modded install.\
  This is primarily so [Vortex](https://www.nexusmods.com/about/vortex/) can actually deploy the mods, if your drive is formatted to FAT or anything else it will likely result in the collection not functioning.

> [!tip]
>
> Video: [How to Initialize and Format a New Hard Drive in Windows 10](https://www.youtube.com/watch?v=ZxV6IcNvbek)

- The GB size listed at the top of the collection page includes optional mods, but the mods are **stored twice** on your system, once in the [Vortex](https://www.nexusmods.com/about/vortex/) **_Staging_** folder and a second time as `.zip` file archives in the **_Download_** folder. On the plus side, using **_Symlink Deployment_** in [Vortex](https://www.nexusmods.com/about/vortex/) as your **_Deployment Method_** you can set the [Vortex](https://www.nexusmods.com/about/vortex/) **_Staging_** and **_Download_** folders to a different drive from your game installation.

> [!caution]
>
> The **_Download_** folder can be housed on a Hard Disk Drive (HDD) instead of an SSD, if that is your preference for saving space, but you cannot have the **_Staging_** folder on an HDD due to performance and stability issues.

> [!tip]
>
> [Learn more about the difference between SSD and HDD storage devices.](https://support.microsoft.com/en-au/windows/all-about-ssd-hdd-and-storage-types-9c6c7c59-7d1c-4611-9ba9-676d53cc0ff1)

- As a general rule of them you should consider Larian's **recommended** specs as this collection's **minimum** specs, however, you will absolutely need additional storage for the mods.

  ![](https://i.postimg.cc/FsFXx35D/Screenshot-2024-08-27-011852.png)

---

### Memory Requirements

> [!note]
>
> Your PC likely comes with the page file enabled for the C: drive by default, with Windows managing the size dynamically. In most cases this is preferred and it's unlikely you will have to change anything.

- To play the collection with 16GB of Random Access Memory (RAM) you'll want to be getting the most out of your hardware by having your system only running required processes and the game itself, otherwise you'll likely end up relying on your page file (virtual memory) which will hinder performance, and is not necessarily healthy for Solid State Drives (SSDs) when relied upon long-term.
- A functional page file may be required even if you have a large quantity of RAM, but it's 100% non-negotiable if you don't have adequate RAM; you will experience crashes, and you may not even be able to reach the main menu.

> [!caution]
>
> Your page file should be on the same storage device as your operating system e.g.: drive (C:) if you're using Windows, as for an unknown reason it will not allocate the page file from other drives to the game's process. If you have more information on this conundrum please share it with me!

> [!tip]
>
> Video: [How to Set and Adjust Virtual Memory In Windows 11 \[Guide\]](https://www.youtube.com/watch?v=xh91YywWaEo)
>
> [Learn more about page files and virtual memory.](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/introduction-to-the-page-file)

---

### Navigating file explorer

- You'll need to be able to view hidden files to easily access appdata folders etc.
  1. Open **_File Explorer_** from the taskbar.
  2. Select **_View_** \> **_Show_** \> **_Hidden items_**.\
     \
     ![](https://i.postimg.cc/VkBZykf6/Screenshot-2024-07-17-125957.png){width="505" height="450"}

     You can also just search "hidden files" and select the following.\
     \
     ![](https://i.postimg.cc/xdXmv642/Screenshot-2024-07-17-130344.png){width="415" height="272"}
  3. **Bonus:** Seeing file extensions is very handy as well, if you don't have that enabled do it now.\
     \
     ![](https://i.postimg.cc/CKp071vx/Screenshot-2024-07-17-130415.png){width="790" height="150"}

---

### 3rd Party Applications

- Do not use [WeMod](https://www.wemod.com) or [Cheat Engine](https://www.cheatengine.org) with your modded BG3, there's been a few occurrences of save instability correlated with use of these programs. For cheating and debug needs use [EasyCheat with in-game UI (MCM)(SE)](https://www.nexusmods.com/baldursgate3/mods/9827) and [The Debug Book](https://www.nexusmods.com/baldursgate3/mods/2119), both included in the collection.

  > [!caution]
  >
  > The above mods are not foolproof and can also damage saves depending on how they're used.

---

## :white_check_mark: Pre-Install: Having and Maintaining a Clean Install - Step #1

1. If you haven't confirmed that the folder you've installed the game to was empty prior to downloading the game, you might have a dirty install. You might also just be unaware of how much is stored in Larian's appdata folder, and how little is removed when the game itself is uninstalled.

   > [!caution]
   >
   > Using an application such as [Revo Uninstaller](https://www.revouninstaller.com) is not sufficient for ensuring a clean installation, especially in the context of mods. Use your own eyes to determine that the relevant folders are empty or non-existent.

   If in doubt, follow my guide :zap: **_Cleaning Out Your BG3 Game Install, Appdata and Caches_** under **_3: Troubleshooting Guides_** :zap: prior to continuing with the installation.\
   \
   ![](https://i.postimg.cc/4ykzRZXx/image-2024-06-02-221319767.png)

   ---
2. [Auto-Clean-Cache Script for Baldur's Gate 3](https://www.nexusmods.com/baldursgate3/mods/14495) is an executable script you can add to your startup applications, so each time Windows starts the game's `%LocalAppData%\Larian Studios\Baldur's Gate 3\LevelCache` and other temp files are cleared. This is highly beneficial for avoiding issues that may arise over time were it otherwise not cleaned out.

   > [!tip]
   >
   > Alternatively, you can just run the executable file manually before playing the game, keep it on your desktop or wherever you want!

   ![](https://i.postimg.cc/qML7qJyM/cache-clean.png)

   ---
3. Here's a [Steam](https://store.steampowered.com/about/) guide going over a bunch of stuff to potentially increase performance, a clean PC is a happy PC!

   > [!tip]
   >
   > [Essential PC Tweaks to Improve Game Performance and Stability](https://steamcommunity.com/sharedfiles/filedetails/?id=3016159305)

---

## :bulb: Game: Setup - Step #2

1. In [Steam](https://store.steampowered.com/about/), go to **_Library_** and right click **_Baldur's Gate 3_** select **_Properties_** -\> **_Updates_** -\> **_Automatic Updates_** set it to **_Only update the game when I launch it_**.

   ![](https://i.postimg.cc/zGWhHZQP/image2222222222222222222222222222.png)

   > [!caution]
   >
   > There's a good reason for this, you don't want to update the game prior to collection revisions coming out, if there's an update available without a matching collection revision set [Steam](https://store.steampowered.com/about/) into **_Offline Mode_** prior to launching.

   > [!important]
   >
   > For more information please read [**:bookmark_tabs: 2: Updating Guide - Collection & Game Updates**](https://gitlab.com/Difficulty-Immersion-Quality/DIQ-Meta-Files/Difficulty-Immersion-Quality/-/wikis/Vortex-&-BG3MM?edit=true#bookmark_tabs-1-installation-guide---vortex-bg3mm--configs).

   ---
2. In [Steam](https://store.steampowered.com/about/) go to **_Library_** and right click **_Baldur's Gate 3_** select **_Properties_** -\> **_Installed Files_** select **_Verify integrity of game files_**. You'll need to wait for this process to complete before continuing.

   ![](https://i.postimg.cc/gkjqJ7df/image11111111111111111111.png)

   > [!note]
   >
   > I've even seen fresh installs get fixed from doing this, you are not above this step!

   > [!caution]
   >
   > If you're playing on a downgraded install you cannot **_Verify integrity of game files_** without [Steam](https://store.steampowered.com/about/) fetching files from the latest version, so in these cases skip this step. For more information please read [**:bookmark_tabs: 2: Updating Guide - Collection & Game Updates**](https://gitlab.com/Difficulty-Immersion-Quality/DIQ-Meta-Files/Difficulty-Immersion-Quality/-/wikis/Vortex-&-BG3MM?edit=true#bookmark_tabs-1-installation-guide---vortex-bg3mm--configs).

   ---
3. Once your install is finished being verified by [Steam](https://store.steampowered.com/about/) launch the game to open the **_Larian Launcher_** and select **_DirectX 11_** instead of **_Vulkan_** as your game's graphics API. Then select the **_Settings_** cog icon, underneath **_General_** untick the box for **_Enable stats tracking_**.

   \
   ![](https://i.postimg.cc/VLNQNzJm/image.png)![](https://i.postimg.cc/MpFWwv5C/image.png)![](https://i.postimg.cc/cChSbH65/image.png)

   > [!note]
   >
   > These are general recommendation for performance and stability, I've seen very few users have a better time with **_Vulkan_**.

   ---
4. Make sure you're not signed in to **ANY** in game accounts, including the launcher! If you're signed in to accounts the game will subscribe you to collection mods that are also present on [mod.io](https://mod.io/g/baldursgate3). This can cause dirty installs, especially when updating DIQ.

   > [!note]
   >
   > Being signed out of in-game accounts is not harmful for multiplayer functionality, as you should be using **_direct connect_** as your method of connection anyway.

   ---
5. Launch into the game at least once on a clean game install to generate files.

   > [!important]
   >
   > This includes going through character creation and into the tutorial level!

   ---
6. Under **_Video_** -\> **_General_** set **_Display Mode_** to **_Fullscreen_**.

   > [!note]
   >
   > Unless you're constantly tabbing out of the game It's generally better for performance and stability, if you tab out a lot however it could lead to the opposite, causing infrequent crashing or lead to noticeable performance loss over the course of a long play session.

   ![](https://i.postimg.cc/FFBGjvP9/image.png)

   ---
7. Under **_Video_** -\> **_Quality_** set **_Animation Level of Detail_** to **_High_**, otherwise custom heads and hair will have graphical issues.\
   \
   ![](https://i.postimg.cc/HnxZTsBN/image.png)

   > [!important]
   >
   > Quit the game properly instead of ending the process by hitting Alt+F4 or Task Manager, otherwise your settings might not save.

---

## :bulb: Vortex: Setup - Step #3

1. Download and install [Vortex](https://www.nexusmods.com/about/vortex/). In the **_Games_** tab, select **_Manage_** on Baldur's Gate 3. The installed path should be recognised automatically, if is does not recognise the game install location you will have to set it yourself via **_Manually Set Location_**.\
   \
   ![](https://i.postimg.cc/nL1GD6zZ/image.png)

   ---
2. **DO NOT** install [LSLib/Divine Tool](https://github.com/Norbyte/lslib) when prompted by [Vortex](https://www.nexusmods.com/about/vortex/), **_Uninstall_** it if need be and do not just **_Disable_** it. This tool is needed by [Vortex](https://www.nexusmods.com/about/vortex/) to touch the load order, we do not want [Vortex](https://www.nexusmods.com/about/vortex/) touching the load order and the application runs much faster without it overall.

   ![](https://i.postimg.cc/DyqFLgq5/image.png)

   > [!caution]
   >
   > If you needed to uninstall the [LSLib/Divine Tool](https://github.com/Norbyte/lslib) please restart [Vortex](https://www.nexusmods.com/about/vortex/) before continuing with the installation.

   > [!important]
   >
   > You will get prompted to install it every time you open [Vortex](https://www.nexusmods.com/about/vortex/), just don't get tricked into installing it.

   ---
3. In [Vortex](https://www.nexusmods.com/about/vortex/) under **_Settings_** -\> **_Download_** set the **_Downloads_** folder outside of the game files. Default path is fine, below is where I have mine located.

   ![](https://i.postimg.cc/SxgKYdh3/image.png)

   > [!caution]
   >
   > If you're setting up a custom location it's important to not put them inside any of the game's folders, or any protected folders as it may cause issues.

   > [!tip]
   >
   > [Learn more about protected folders.](https://learn.microsoft.com/en-us/defender-endpoint/controlled-folders)

   ---
4. In [Vortex](https://www.nexusmods.com/about/vortex/) under **_Settings_** -\> **_Mods_** set the **_Mod Staging Folder_** outside of the game files. Default path is fine, below is where I have mine located.\
   \
   ![](https://i.postimg.cc/4dLnC18p/image.png)

   ---
5. In [Vortex](https://www.nexusmods.com/about/vortex/) under **_Settings_** -\> **_Mods_** set **_Deployment Method_** to **_Symlink Deployment_**.

   > [!important]
   >
   > **_Hardlink Deployment_** is the default, however **_Symlink Deployment_** is used when the Vortex staging folder is on a different storage device to the game's folders (including both the appdata folder and the game install). **_Symlink Deployment_** will also save you storage space, and is what I choose to use.

   ![](https://i.postimg.cc/sXZbyjmK/image.png)

   > [!warning]
   >
   > Always **_Purge_** mods in [Vortex](https://www.nexusmods.com/about/vortex/) prior to changing **_Deployment Methods_**. Otherwise mods already deployed to the game's folders could fail to be managed by [Vortex](https://www.nexusmods.com/about/vortex/), and you will have to remove them manually just as you may have done towards the beginning of this guide.

   ---
6. In [Vortex](https://www.nexusmods.com/about/vortex/) under **_Settings_** -\> **_Mods_** disable **_Auto export load order_**.\
   \
   ![](https://i.postimg.cc/brhNbFF0/image.png)

   ---
7. In [Vortex](https://www.nexusmods.com/about/vortex/) under **_Settings_** -\> **_Workarounds_** enable **_Allow Symlinks without elevation_**.\
   \
   ![](https://i.postimg.cc/G28n2JLF/image.png)

   ---
8. In [Vortex](https://www.nexusmods.com/about/vortex/) under **_Settings_** -\> **_Interface_** -\> **_Automation_** -\> disable **_Run Vortex when my computer starts_** and **_Deploy Mods when Enabled_**.\
   \
   ![](https://i.postimg.cc/wTbYYGcW/image.png)

   ---
9. **Restart your PC for changes to take affect.**\
   \
   ![](https://i.postimg.cc/3JWJGptc/image.png)

---

## :inbox_tray: Vortex: Download & Installation - Step #4

1. Click the orange **_Add collection_** button at the top of this page to begin the collection download.

   > [!note]
   >
   > If you have [Nexus Premium](https://www.nexusmods.com/premium) it will begin downloading all of the mods, if not you will have to click through the download prompts for each mod.

   ![](https://i.postimg.cc/3JwyMVC7/Screenshot-2024-10-27-150805.png)

   ---
2. If you get stuck at 100% install/download, mods are missing, or anything weird happens during the download and installation that does not resolve itself, please follow :zap:**_Soft Rebooting Your Vortex Collection Install_** under **_3: Troubleshooting Guides_**:zap:.\
   \
   ![](https://i.postimg.cc/4ykzRZXx/image-2024-06-02-221319767.png)

   ---
3. Read over **_5: Optional Mods_**:toolbox: for information on each optional mod prior installing them, they're optional for a multitude of reasons.\
   \
   ![](https://i.postimg.cc/SsWFRMxK/9-Optional-Archived-Mods.png)

   This step ensures you won't have question such as: "Why does my Tav have different tattoos?", "How can I remove this chat box?", and "Why is my main menu black?"

   > [!tip]
   >
   > When downloading optional mods you can hold the **_CTRL key_** and left click mods you wish to install, before installing them from the bar at the bottom of your screen. This saves time as [Vortex](https://www.nexusmods.com/about/vortex/) will automatically **_Deploy_** whenever an optional mod is installed.

   > [!note]
   >
   > **_Deploy_** means to send the mods (or symlinks for the mods) to the game files from [Vortex](https://www.nexusmods.com/about/vortex/)'s staging folders.

   ![](https://i.postimg.cc/B6z3J72c/Screenshot-2023-11-25-082156.png)

   ---
4. Both in the next step and in the future whenever you're making more changes in [Vortex](https://www.nexusmods.com/about/vortex/) (updating etc.), verifying integrity of game files through [Steam](https://store.steampowered.com/about/), or cleaning out your game folders **ALWAYS** **_Purge_** mods prior!

   > [!note]
   >
   > **_Purging_** removes mods from the game files, it doesn't delete them permanently or harm your install. It increases the efficiency of [Vortex](https://www.nexusmods.com/about/vortex/), and reduces the potential for issues to occur.

   ![](https://i.postimg.cc/B6z3J72c/Screenshot-2023-11-25-082156.png)

   ---
5. It's at this point you may also wish to install [DIQ Extras](https://www.nexusmods.com/games/baldursgate3/collections/k3zucg) and/or [DIQ Horny](https://www.nexusmods.com/games/baldursgate3/collections/1uysmm) alongside [Difficulty, Immersion, Quality](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv).

   > [!note]
   >
   > Just like the previous step explains you should **Purge** mods prior to adding these addon collections.

   > [!tip]
   >
   > These addon collections can be added mid-playthrough and at a later date if you just want to try the base collection first.

   > [!important]
   >
   > The addon collections must be installed into the same **_profile_** in [Vortex](https://www.nexusmods.com/about/vortex/).

   ---
6. Toggle the column for **_Collection_** on your [Vortex](https://www.nexusmods.com/about/vortex/) **_Mods_** page, by clicking the cog icon in the top right. Click the **_Group_** icon for Collection as it will be mandatory for removing old mod files when updating the collection in the future.\
   Also toggle the column for **_Mod Type_** just for easier access to some of the more important mods, such as [Script Extender](https://github.com/Norbyte/bg3se), [WASD Character Movement](https://www.nexusmods.com/baldursgate3/mods/781), [Native Camera Tweaks](https://www.nexusmods.com/baldursgate3/mods/945) and [Native Mod Loader](https://www.nexusmods.com/baldursgate3/mods/944).\
   \
   ![](https://i.postimg.cc/rmF30Gqn/Screenshot-2024-02-29-115337.png)

   ---
7. Make sure to **_Deploy_** mods before moving on from [Vortex](https://www.nexusmods.com/about/vortex/).\
   \
   ![](https://i.postimg.cc/B6z3J72c/Screenshot-2023-11-25-082156.png)

   ---
8. Once all of the above looks good, you are ready to begin managing the load order with [BG3 Mod Manager](https://github.com/LaughingLeader/BG3ModManager/releases) ([BG3MM](https://github.com/LaughingLeader/BG3ModManager)).

   > [!warning]
   >
   > Do not attempt to use [Vortex](https://www.nexusmods.com/about/vortex/) for handling the load order.

---

## :floppy_disk: Manual Installation: Configuration Files - Step #5

While [Script Extender](https://github.com/Norbyte/bg3se) based mods will generate their configuration files upon creating/loading a game they will not have any of the custom settings which are **critical** for the functionality of DIQ.

1. If you haven't cleaned out old configs please delete the `Script Extender` folder inside `%AppData%\Local\Larian Studios\Baldur's Gate 3`

   ---
2. You can find the files as an all in one `.zip` under [Difficulty Immersion Quality Collection - Misc Files](https://www.nexusmods.com/baldursgate3/mods/9784)**_,_** or get them from my [Discord](https://discord.gg/baldursgoonsacks), under **_=== DIFFICULTY, IMMERSION, QUALITY ===_** \> **_#_**:bookmark_tabs:**_bg3-configs_**.

   ---
3. Inside the **_.zip_** folder you will see a folder called **_Script Extender_**. Extract the **_.zip_** folder into `%AppData%\Local\Larian Studios\Baldur's Gate 3`

   ---
4. Overwrite the existing files and `Script Extender` folder if they exist, if it doesn't exist then extracting the `.zip` will create it.

   ---
5. It should look like the following, with a bunch of different files and folders inside:\
   `Local Disk C:\Users\(Your account)\Appdata\Local\Larian Studios\Baldur's Gate 3\Script Extender`

---

## :clipboard: BG3MM: Load Order Management - Step #6

> [!important]
>
> Before continuing make sure to have the collection(s) installed in and deployed from [Vortex](https://www.nexusmods.com/about/vortex/), including any optional mods which you want to use from [Difficulty, Immersion, Quality](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv), and/or the [DIQ Extras](https://www.nexusmods.com/games/baldursgate3/collections/k3zucg) and [DIQ Horny](https://www.nexusmods.com/games/baldursgate3/collections/1uysmm) addon collections.
>
> If you decide to add more optional mods afterwards, or install [DIQ Extras](https://www.nexusmods.com/games/baldursgate3/collections/k3zucg) and/or [DIQ Horny](https://www.nexusmods.com/games/baldursgate3/collections/1uysmm) at a later date, you will want to get a fresh load order `.json` file so the mods are placed correctly.

 1. Get [BG3MM](https://github.com/LaughingLeader/BG3ModManager) and extract it to your desktop, or somewhere else nice and easy. Not inside Vortex or game related folders. There is no installation executable, it's good to go upon extraction.

    > [!warning]
    >
    > Make sure you have the appropriate version!\
    > Patch #8+ - [1.0.12.0](https://github.com/LaughingLeader/BG3ModManager/releases)+\
    > Patch #7 - [1.0.11.1](https://github.com/LaughingLeader/BG3ModManager/releases/tag/1.0.11.1) \
    > Patch #6 - [1.0.10.0](https://github.com/LaughingLeader/BG3ModManager/releases/tag/1.0.10.0)

    ![](https://i.postimg.cc/0jHzLyRC/image-2025-09-15-114606159.png)

    ---
 2. **_Under Settings_** \> **_Preferences_** \> **_General_** check that your **_Game Data Path_** and **_Game Executable Path_** are correct, and match where you installed the game.\
    \
    ![](https://i.postimg.cc/FHVWQPSf/Screenshot-2024-03-22-041956.png)

    ---
 3. Get the `REVISION_#.JSON` file from my [Discord](https://discord.gg/baldursgoonsacks) under **_=== DIFFICULTY, IMMERSION, QUALITY ===_** \> **_#_**:bookmark_tabs:**_bg3-load-order_** or [Difficulty Immersion Quality Collection - Misc Files](https://www.nexusmods.com/baldursgate3/mods/9784) (requires extraction from the `.zip` folder) and place it in `BG3ModManager_Latest\Orders` folder.\
    \
    (You may need to create the `Orders` folder yourself, or select **_Save As_** in [BG3MM](https://github.com/LaughingLeader/BG3ModManager) to create a load order file and generate the folder.)\
    \
    ![](https://i.postimg.cc/5tjDpDQs/image-10.png)![](https://i.postimg.cc/sfGPLsH1/Screenshot-2024-07-30-215439.png)

    ---
 4. Open or **_Refresh_** [BG3MM](https://github.com/LaughingLeader/BG3ModManager).\
    \
    ![](https://i.postimg.cc/nzw67dVR/image.png)

    ---
 5. In [BG3MM](https://github.com/LaughingLeader/BG3ModManager), select the `.json` file on the **_Mod Order_** drop-down menu. Make sure you've always got the correct load order selected, matching the collection revision you have installed.\
    \
    ![](https://i.postimg.cc/7LNCxzPY/image.png)

    ---
 6. When prompted with **_Missing Mods in Load Order_** select **_REMOVE ALL MISSING_**, then **_OK_**.

    > [!note]
    >
    > This will show all of the optional mods, as well as mods from [DIQ Extras](https://www.nexusmods.com/games/baldursgate3/collections/k3zucg) and [DIQ Horny](https://www.nexusmods.com/games/baldursgate3/collections/1uysmm) that you don't have installed, enabled, and deployed through [Vortex](https://www.nexusmods.com/about/vortex/).

    ![](https://i.postimg.cc/fbsK2Ygw/image.png)

    > [!caution]
    >
    > It won't provide any feedback for selecting **_REMOVE ALL MISSING_**. You can confirm that it's worked by saving the load order and refreshing [BG3MM](https://github.com/LaughingLeader/BG3ModManager), you will not get the popup again.

    ---
 7. **_Save_** the load order.\
    \
    ![](https://i.postimg.cc/x1zxFffP/image.png)

    ---
 8. **_Export_** the load order to game. You must do this anytime the load order changes, collection updates etc. No such thing as too much here, click it every time you launch into the game if you wish.\
    \
    ![](https://i.postimg.cc/HxHhyqC9/image.png)

    ---
 9. When you go to **_Export_** the load order for the first time you will get the following popup, you can ignore it and select **_Ok_**.

    > [!note]
    >
    > [Script Extender](https://github.com/Norbyte/bg3se)'s updater DLL has been installed through [Vortex](https://www.nexusmods.com/about/vortex/), but the updater won't download and install SE properly until the game is launched.

    ![](https://i.postimg.cc/N0CTwTjq/image.png)

    ---
10. We want to be particular about how we launch the game, so you should copy my [BG3MM](https://github.com/LaughingLeader/BG3ModManager) settings from below (with the exception of my **_Game Data Path_** and **_Game Executable Path_**), and launch the game from there. While you can launch from [Steam](https://store.steampowered.com/about/) or the .exe files directly (not [Vortex](https://www.nexusmods.com/about/vortex/)), this comes recommended for the average user; and I don't really trust the launcher settings for confirming that you are indeed using the DX11 API.\
    \
    ![](https://i.postimg.cc/FHHgWXtv/Screenshot-2025-10-01-220052.png)![](https://i.postimg.cc/vBBJbN6V/Screenshot-2025-10-01-215227.png)![](https://i.postimg.cc/FRzH8GrS/image-2025-10-01-221220889.png)

---

## :face_holding_back_tears: IMPORTANT: Creating a New Game! - Step #7

Play the game on **_Custom Mode_**, turn **_Honour Ruleset_** on and click **_Restore Defaults_** to toggle Tactician difficulty and other custom settings of mine. From there, you can choose to edit things as you wish within the context of DIQ's intended settings as a baseline.\
\
**_Honour Ruleset_** does not make the game super scary, it introduces [balance changes](https://bg3.wiki/wiki/Guide:Undocumented_Patch_5_updates#Honour_mode) and gives bosses new [Legendary Actions](https://bg3.wiki/wiki/Legendary_actions). The collection is designed with this ruleset in mind so it will provide the most consistent experience.

![](https://i.postimg.cc/hvGTCQBR/custom-difficulty-options.gif)

> [!note]
>
> Having a single save file is not inherent with the **_Honour Ruleset_**, it's an optional setting just below it and otherwise a feature of the **_Honour Mode_** difficulty.

> [!tip]
>
> _For further information on difficulty modes check out the _[_wiki page_](https://bg3.wiki/wiki/Difficulty)_._

> [!warning]
>
> **_Honour ruleset_** won't be saved if setting up **_Custom difficulty_** in a multiplayer lobby. Given that my recommendation is to play **_Custom difficulty_** with **_honour rules_** toggled you should do so by setting up the game solo, then getting your homie(s) to join via **_direct connect_**. Double check once you're in the game that **_honour rules_** are active.

**Congratulations** on reaching the end of my somewhat exhaustive, positively handholding and hopefully helpful enough guide!

Please **Endorse** (the thumbs up button) the collection if you enjoy it! If you really enjoy and want to support the continued DIQ growth I have a [Ko-fi](https://ko-fi.com/baldursgoonsack) you can donate to!

- The :beetle:**_Known Issues + Workarounds_** [pinned comment](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv/comments?commentId=172148) is a super important reference, and gives a list of mods you should update prior to the next revision being available.
- Don't sleep on further information provided on this page if you have questions, such as **_4: Everything Else You Need to Know!_** :pushpin: and **_3: Troubleshooting Guides_**:zap:if something goes wrong.
- Don't update mid-playthrough without reading [**:bookmark_tabs: 2: Updating Guide - Collection & Game Updates**](https://gitlab.com/Difficulty-Immersion-Quality/DIQ-Meta-Files/Difficulty-Immersion-Quality/-/wikis/Vortex-&-BG3MM?edit=true#bookmark_tabs-1-installation-guide---vortex-bg3mm--configs) and [changelogs](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv?tab=changelog)!
- If you need further assistance or just want to be a part of the DIQ community join [Discord](https://discord.gg/baldursgoonsacks)!
- If you have any feedback, criticism, bug reports or need assistance provide as much information as possible so I, or another DIQ community member can remedy it effectively!

![](https://i.postimg.cc/28tjLb9L/1265981445042733066.webp)

THANKS AND HAVE FUN!

---

# [**:bookmark_tabs:**](https://gitlab.com/Difficulty-Immersion-Quality/DIQ-Meta-Files/Difficulty-Immersion-Quality/-/wikis/Vortex-&-BG3MM?edit=true#bookmark_tabs-1-installation-guide---vortex-bg3mm--configs) 2: Updating Guide - Collection & Game Updates

> [!warning]
>
> :construction_site: This section is under construction.

---

> [!caution]
>
> * Do no update your game prior to a matching collection revision getting released.

## [**:zap:**](https://gitlab.com/Difficulty-Immersion-Quality/DIQ-Meta-Files/Difficulty-Immersion-Quality/-/wikis/Vortex-&-BG3MM?edit=true#zap-pre-install-system-prerequisites---step-0)**Pre-Update:** Mid-Playthrough Updating - Step #0

> [!note]
>
> If you are starting a new game skip to [**:bulb: Vortex: Updating - Step #1**](https://gitlab.com/Difficulty-Immersion-Quality/DIQ-Meta-Files/Difficulty-Immersion-Quality/-/wikis/Vortex-&-BG3MM#bulb-vortex-updating---step-1)**.**

1. Prior to updating It is recommended that you do the following to maintain the health of an ongoing save:
   * [ ] Deactivate ALL toggle passives on your hotbars.
   * [ ] Respec characters to level 1 Barbarians, unless the character is already a Barbarian in which case you should select Fighter; you will have to redo your builds after successfully updating.

     > [!note]
     >
     > This includes companions, hirelings, Tavs and Durges, both actively in the party and at camp.
   * [ ] Long rest to remove other temporary statuses and just for the sake of ruling weirdness out.

     > [!caution]
     >
     > Failure to do the above can result in issues for that save moving forward, though, usually the same process as above can be followed retroactively if issues arise, so long as the said issue isn't a save failing to load.

     ---
2. Read the [changelog](https://next.nexusmods.com/baldursgate3/collections/pns4qv?tab=changelog), not just the most recent; but all changelogs from the revision you are currently on, up to the most recent.

   > [!important]
   >
   > For mid-playthrough updating you must follow any specific instructions found on the [changelogs](https://next.nexusmods.com/baldursgate3/collections/pns4qv?tab=changelog). This may consist of things such as: Respeccing character classes, unequipping or deleting items and uninstalling a mod through [Mod Uninstaller](https://www.nexusmods.com/baldursgate3/mods/9701).

   [Mod Uninstaller](https://www.nexusmods.com/baldursgate3/mods/9701) allows you to remove mods via the [Mod Configuration Menu (MCM)](https://www.nexusmods.com/baldursgate3/mods/9162) interface, making it easier to cleanly uninstall mods that add items, passives, statuses etc. by removing them from the game world, for that saved game specifically.\
   \
   **Using **[**Mod Uninstaller**](https://www.nexusmods.com/baldursgate3/mods/9701)**:**
   1. Open the [Mod Configuration Menu (MCM)](https://www.nexusmods.com/baldursgate3/mods/9162) in game while loaded into the save you wish to continue playing on
   2. Select the [Mod Uninstaller](https://www.nexusmods.com/baldursgate3/mods/9701) tab and wait for data to be analyzed
   3. Select the mod(s) you want to uninstall, click **_uninstall_**
   4. Save your game and exit, the mods are now ready to be safely removed outside of the game.\
      \
      _Example of using_ [_Mod Uninstaller_](https://www.nexusmods.com/baldursgate3/mods/9701): (The interface looks a bit different nowadays)\
      ![](https://i.imgur.com/ZWL1YkP.gif)

---

## :bulb: Vortex: Updating - Step #1

 1. **_Purge_** mods in [Vortex](https://www.nexusmods.com/about/vortex/). Select **_Update_** on the collection through the [Vortex](https://www.nexusmods.com/about/vortex/) **_Collections_** tab.

    ![](https://i.postimg.cc/WzPVHWr9/Screenshot-2024-02-02-033034.png)

    ---
 2. When prompted with **_Remove mods from old revision?_** select **_Remove All_**.

    \
    ![](https://i.postimg.cc/nLKGDhtp/Screenshot-2024-02-02-033301.png)

    ---
 3. Additionally you will be prompted to install the update into a new **_Profile_**. I do not recommend this if you've customised the collection in any way, it will create more work for you.

    > [!note]
    >
    > Creating a new profile is completely optional, and can be skipped assuming all other instructions are followed.\
    > The primary benefit is the ability to swap between the **_Revision_** you've updated to, and the **_Revision_** you were on via **_Profiles_**; helpful if you run into any issues, e.g.: you didn't respec a character using an updated class mod.

    > [!important]
    >
    > Always put your addon collections into the same profile as the main collection, just like original installation.

    ![](https://i.postimg.cc/Px1YTkYP/image-11.webp)

    ---
 4. If you're prompted with external changes it's likely because you didn't **_Purge_** mods prior to updating, and [Vortex](https://www.nexusmods.com/about/vortex/) has just removed many mod files. You can go ahead and save these changes, **_Deploying_** mods after the update will restore any loose files in use by the new collection revision.

    ![](https://i.postimg.cc/pLvvZ6xy/Screenshot-2024-03-08-183724.png)

    ![](https://i.postimg.cc/hGKYzFnb/Screenshot-2024-03-08-184000.png)

    > [!tip]
    >
    > If you get this prompt under different circumstances, not in the context of updating, I'd recommend selecting **_Revert change (restore file)_**. In other contexts is likely a harmful change that's taken place, E.g.: You just verified the integrity of your game files through[ Steam](https://store.steampowered.com/about/) without **_Purging_** mods prior.

    ---
 5. Go through the process of downloading updates, just like initial installation.

    ---
 6. Make sure to filter the mods by **_Recommended_** on the [Vortex](https://www.nexusmods.com/about/vortex/) **_Collection_** page and download any new versions of optional mods you were using. In certain cases when updating it will not grab the new file for an optional mod, it will just delete it. This is due to file changes in the mod and [Vortex](https://www.nexusmods.com/about/vortex/) not understanding that it's a new iteration of the same mod.

    ---
 7. If optional mods included in the current revision which you were using have been **_Uninstalled_** or **_Disabled_**, please **_Install_** or **_Enable_** them. This just happens on occasion, it's hit or miss. Read [changelogs](https://next.nexusmods.com/baldursgate3/collections/pns4qv?tab=changelog) so you're aware of what has actually been removed, some mods cannot simply be removed mid-playthrough.

    ---
 8. Uninstall leftover mod files from the **_Collection_** group titled **_Unspecified_**.

    > [!note]
    >
    > You'll have mods grouped by **_Collection_** on your [Vortex](https://www.nexusmods.com/about/vortex/) **_Mods_** page, per the 6th step in [**:inbox_tray: Vortex: Download & Installation - Step #4**](https://gitlab.com/Difficulty-Immersion-Quality/DIQ-Meta-Files/Difficulty-Immersion-Quality/-/wikis/Vortex-&-BG3MM?edit=true#inbox_tray-vortex-download--installation---step-4)**.**

    > [!warning]
    >
    > The only exception is the **_Enabled_** collection itself, don't remove that! While you're there smash the **_Endorse_** button!
    >
    > ![](https://i.postimg.cc/5yyybnmD/imageeeeeeeeeeeeeee.png)

    ---
 9. Under the **_Version_** column you will see some mods in the collection displaying that they have additional archives (orange boxes), these can be deleted too. These are just leftovers from updating mod files.\
    Click on it to display the drop down, the version at the top is currently installed. Select the **_minus -_** icon for the version below to remove them. Toggle the little box in the bottom right to delete archives.\
    ![](https://i.postimg.cc/DzVXBF0L/Screenshot-2024-03-05-082217.png)

    If you're using some of the optional mods the **_Some mods are redundant warning_** will be present and not a problem, otherwise both of these warnings will go away once leftover mod files are all removed.\
    ![](https://i.postimg.cc/R0XvqQkh/Screenshot-2024-02-02-032627.png)

    Once you've cleaned things out properly **_Deploy_** mods in [Vortex](https://www.nexusmods.com/about/vortex/).
10. Extract new configuration files if they've been updated.\
    If you need a refresher on the configuration files please view **_1: Installation Guide - Vortex, BG3MM & Configs_**:bulb:-\>:floppy_disk:**_Manual Installation: Configuration Files - Step #5_**.

    ---
11. Export the new load order to the game through [BG3MM](https://github.com/LaughingLeader/BG3ModManager).\
    If you need a refresher on the load order please view **_1: Installation Guide - Vortex, BG3MM & Configs_**:bulb: -\>:clipboard:**_BG3MM: Load Order Management - Step #6_**.

    ---
12. The :beetle:**_Known Issues + Workarounds_** [pinned comment](https://www.nexusmods.com/games/baldursgate3/collections/pns4qv/comments?commentId=172148) is a super important reference, and gives a list of mods you should update prior to the next revision being available.

---

<details>
<summary>

## :exclamation: These two included drop-downs need updating and are not currently relevant.

</summary>

<details>
<summary>

:zap: Game Updates + Rolling Back Your Game Version

> [!note]
>
> If you update your game before there's a matching collection revision available it's out of my scope and any issues which arise from playing the scrambled install are not my fault or responsibility. You'll either have to wait, downgrade, or attempt to maintain the updates for mods yourself which I would highly discourage.
>
> There's good reason for this, for example Patch #7/Hotfix #27 was so busted it required using a hex editor on the game's .exe files or using [Hotfix 27 Loading time fixer](https://www.nexusmods.com/baldursgate3/mods/13071). The load times were actually 20 minutes long with the hotfix having no upside for collection users in the slightest. The fix was found less than a week before **_Hotfix #28_** came out.

<details>
<summary>:question:Staying on Patch #6/Hotfix #25?</summary>

> [!warning]
>
> Shouldn't have to be said but if you're not intending to play an old version of the game or collection no downgrading is required, you will use the latest version of [**BG3MM**](https://github.com/LaughingLeader/BG3ModManager), and as of Revision 110 any changes to the [**Script Extender**](https://github.com/Norbyte/bg3se) version will be overwritten by the collection and the most recent release acquired on launch.

* **REVISION 107 OF **[**Difficulty, Immersion, Quality**](https://next.nexusmods.com/baldursgate3/collections/pns4qv)** IS THE LAST REVISION FOR PATCH #6/HOTFIX #25!**
* **REVISION 26 OF **[**DIQ Extras**](https://next.nexusmods.com/baldursgate3/collections/k3zucg)** IS THE LAST REVISION FOR PATCH #6/HOTFIX #25!**
* **REVISION 7 OF **[**DIQ Expanded**](https://next.nexusmods.com/baldursgate3/collections/y0iw7z)** IS THE LAST REVISION FOR PATCH #6/HOTFIX #25!**
* **STAY ON PATCH #6/HOTFIX #25! It's easily done through **[**Steam**](https://store.steampowered.com/about/)** betas**
* Open your [Steam](https://store.steampowered.com/about/) **_Library_**, right click **_Baldur's Gate 3_** and head to **_Properties_** -\> **_Betas_** -\> **_Beta Participation_** and select **_release_patch6_hf9_** from the drop down menu.\\
  - Wait for [Steam](https://store.steampowered.com/about/) to install Hotfix #25.
* **STAY ON **[**BG3MM**](https://github.com/LaughingLeader/BG3ModManager)** Release **[**1.0.10.0**](https://github.com/LaughingLeader/BG3ModManager/releases/tag/1.0.10.0)**! NOT 1.0.11.0 +**\
  You may need to delete your `modsettings.lsx` in `%LocalAppData%\Larian Studios\Baldur's Gate 3\PlayerProfiles\Public` if downgrading/updating [**BG3MM**](https://github.com/LaughingLeader/BG3ModManager). But realistically you should have already cleaned the install.
* **STAY ON **[**Script Extender**](https://github.com/Norbyte/bg3se)** V19! Easily done through **[**BG3MM**](https://github.com/LaughingLeader/BG3ModManager)**!**\
  View:warning:**_script extender updates + rolling back your script extender version_** in the below drop down.

![](https://i.postimg.cc/vT3dpz9G/Screenshot-2024-09-06-105734.png)

</details>

#### Preventing the updates without using Steam's beta branch:

- If [Steam](https://store.steampowered.com/about/) is not open, you don't use a [Steam](https://store.steampowered.com/about/) shortcut for the game executable, and you don't have **_Launch Through Steam_** enabled in [BG3MM](https://github.com/LaughingLeader/BG3ModManager), [Steam](https://store.steampowered.com/about/) will not open and no updates will be downloaded.
- If [Steam](https://store.steampowered.com/about/) is open it **HAS** to be in in **_Offline Mode_** prior to launching the game, in addition to **_Automatic Updates_** being set to **_Only update this game when I launch it_** per the setup instructions for this collection.
- **_Verifying integrity of game files_** will fetch files from the latest release, don't do it. If your install is cooked you'll have to use the [Steam Community :: Guide :: Rollback to a Previous Game Version](https://steamcommunity.com/sharedfiles/filedetails/?id=3023295121) guide to get previous patch/hotfix data.
- If your copy of BG3 is from [GOG](https://www.gog.com/galaxy) it's much easier to avoid updating. From the game's page in your [GOG Galaxy](https://www.gog.com/galaxy) library select **_Manage Installation_** then **_Configure..._**, underneath **_Installation_** untick the box for **_Automatically update to newest version_**.

#### To double down on removing [Steam's](https://store.steampowered.com/about/) ability to update the game:

I'm pretty sure that [Steam](https://store.steampowered.com/about/) won't even let you launch the game while it's open so you'll be launching directly from the game's executable and will have to use **_Direct Connect_** for multiplayer.

1. Inside your `Steam\steamapps` folder find `appmanifest_1086940.acf`.
2. Right click on `appmanifest_1086940.acf` and select **_Properties_** (or press **_Alt+Enter_**).
3. In the **_Properties_** window underneath **_Attributes_** tick the box for **_Read-only_**.
4. Select **_Apply_** before exiting to save the changes.

---

#### You can use this guide [Steam Community :: Guide :: Rollback to a Previous Game Version](https://steamcommunity.com/sharedfiles/filedetails/?id=3023295121) to roll back your game version through depot downloads below listed below, or those found yourself if looking for a different game version.

</summary>

> [!note]
>
> The folder location of the download will be shown in the console window, open it in your file explorer. Overwrite the game install with the downloaded packages, **_purge_** mods in [Vortex](https://www.nexusmods.com/about/vortex/) prior.

**Patch #7/Hotfix #26 files:** **Game ID:** 1086940

1. (Game files) Gustav Content: **Package ID:** 1086941 **ManifestID:** 6483822355797047945\
   **Command:** `download_depot 1086940 1086941 6483822355797047945`
2. (Executables) Gustav Content - Bin: **Package ID:** 1419652 **ManifestID:** 2842160510861147200\
   **Command:** `download_depot 1086940 1419652 2842160510861147200`
3. (Launcher) Gustav Content - Launcher: **Package ID:** 1419653 **ManifestID:** 1768323781032205484\
   **Command:** `download_depot 1086940 1419653 1768323781032205484`

> [!note]
>
> For **_Patch #7/Hotfix #25_** there's an exception to the rule, it's easier to just opt in to the [Steam](https://store.steampowered.com/about/) beta branch as shown above in :question:**_Staying on Patch #6/Hotfix #25?_**

# **Patch #7/Hotfix #25 files:** **Game ID:** 1086940

1. (Game files) Gustav Content: **Package ID:** 1086941 **ManifestID:** 4016443084035836922\
   **Command:** `download_depot 1086940 1086941 4016443084035836922`
2. (Executables) Gustav Content - Bin: **Package ID:** 1419652 **ManifestID:** 6054390892227846984\
   **Command:** `download_depot 1086940 1419652 6054390892227846984`
3. (Launcher) Gustav Content - Launcher: **Package ID:** 1419653 **ManifestID:** 5004287504333497038\
   **Command:** `download_depot 1086940 1419653 5004287504333497038`

</details>


<details>
<summary>

### :warning:Script Extender Updates + Rolling Back Your [Script Extender](https://github.com/Norbyte/bg3se) Version

> [!note]
>
> As of Revision 134, [Script Extender](https://github.com/Norbyte/bg3se) will not auto-update to Patch #8 versions, 23.0.0.0+. When the collection is updated for Patch #8 this version control will be lifted, and the collection will begin fetching automatic updates again.

**Everything below the following image is simply for your reference, and not a reflection of currently used versions.**

![](https://i.postimg.cc/YqwKrcDM/image-26.png)

- [Script Extender](https://github.com/Norbyte/bg3se) will attempt to automatically update when launching the game.
- Updates are usually released when the game gets a new patch, and I do not update the collection until mods such as [Script Extender](https://github.com/Norbyte/bg3se) are functional.
- What this means is that [Script Extender](https://github.com/Norbyte/bg3se) updating can be a problem for your existing collection install when you're playing on a previous game version.

---

#### [BG3MM](https://github.com/LaughingLeader/BG3ModManager) rollback for Patch #6/Hotfix #25 [Script Extender](https://github.com/Norbyte/bg3se) compatibility:

1. In [BG3MM](https://github.com/LaughingLeader/BG3ModManager) under **_Settings_** select **_Open Preferences_**.\
   ![](https://i.postimg.cc/FRRfV0WJ/Screenshot-2024-09-06-132322.png)
2. In the **_Preferences_** window head to **_Advanced_** and check the box for **_Mod Developer Mode_**.\
   ![](https://i.postimg.cc/Y9pPnCYF/Screenshot-2024-09-06-132402.png)
3. Now you'll see a new tab in the **_Preferences_** window called **_Updater_**. To the right of **_Select Version_** click the drop down menu where it says **_Latest_** then select the last release of version **_19.0.0.0_**. That's it!\
   ![](https://i.postimg.cc/MpqrKG3F/Screenshot-2024-09-06-132443.png)
4. When updating to **_Patch #7_** just set it to **_Latest_**. This doesn't download the update itself, it just allows the **_Dwrite.dll_** installed with the collection to fetch the update on game launch.

---

</summary>

#### Ghetto Rollback

- After launching into the game exit out and head to **_AppData \> Local \> BG3ScriptExtender \> ScriptExtender_** put the contents of the **_19.0.0.0_** folder into the **_20.0.0.0_** folder and overwrite.
- Whenever you actually want to update [Script Extender](https://github.com/Norbyte/bg3se) just delete the **_19.0.0.0_** folder, the real one will be fetched on launch.
- If another version comes out you will have to do this again, just overwrite the latest folder with the desired version of [Script Extender](https://github.com/Norbyte/bg3se).

</details>

</details>

