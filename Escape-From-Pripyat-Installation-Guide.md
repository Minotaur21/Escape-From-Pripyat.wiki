### Video Version of This Guide: https://youtu.be/iC2PH5cTBVo

### Important Requirements

- Make sure **Windows 10** is updated with Security Updates.
     - If you have **Windows 7**, install this https://www.microsoft.com/en-us/download/details.aspx?id=47442
     - If you have **Windows 11**, EFP may not work.
- Make sure your **GPU Driver** is updated for better performance.
- Install **Visual C++**: https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads
- **7ZIP REQUIRED, Winrar causes problems**. Install 7ZIP from here: https://www.7-zip.org/a/7z1900-x64.exe

***
### Step 1 - Create EFP Folder

- Choose a drive to install EFP. The drive needs at least 60 Gb of free space.
![Making EFP Folder](https://imgur.com/NcN1kTA.png)
     - Make a new folder named `EFP` **near the start of you drive**.
     - **For example**: I want to install to `C:` drive so my `EFP` folder is in `C:\Games\EFP`
     - **DO NOT CREATE `EFP` folder in Onedrive, Program Files, Desktop, Downloads, Documents, or any other user-specific folder!**

***
### Step 2 - Installing Vanilla Anomaly Files

- **You need a fresh Anomaly installation, even if you have Anomaly already.** This is to prevent conflicting files or settings from previous mods and playthroughs.
- Download latest Anomaly: https://www.moddb.com/mods/stalker-anomaly/downloads/stalker-anomaly-151
- USE **7ZIP** to extract directly **into** EFP folder. This means if you open EFP folder then **AnomalyLauncher.exe** needs to be directly inside it.
     - Path for **AnomalyLauncher.exe** should be `...\EFP\AnomalyLauncher.exe`
![Extracting Anomaly](https://imgur.com/gCQEbvG.png)

***
### Step 3 - Installing EFP Modpack Files

- To download EFP, join the EFP Discord: https://discord.gg/vbWwuvMSTN
     - Check for a private message from Double Counter and verify that you're not a bot or alt by clicking "Verify".
     - Go to the EFP Rules channel. Read the rules and click on the emoji at the bottom of the page. This will give you access to the Download Links channel.
     - Go to the Download Links channel and download the latest version of EFP.
- USE **7ZIP** to extract directly **into** EFP folder. This means if you open EFP folder then **ModOrganizer.exe** needs to be directly inside it.
     - Path for **ModOrganizer.exe** should be `...\EFP\ModOrganizer.exe`
![Extracting EFP](https://imgur.com/oyxqaAR.png)
- **If have Windows Insider mode**, download this fix and extract into EFP folder: https://github.com/ModOrganizer2/modorganizer/files/6160977/usvfs-insider-v2.zip

***
### Step 4 - Setting Up EFP

- In your EFP folder double-click the `Install EFP.bat`. The installer will open, press any key to continue.
![Starting the Installer](https://imgur.com/8qoQLVC.png)
![Running the Installer](https://imgur.com/N9oPmFH.png)
- When the Installer is finished, there will be a "Launch EFP" shortcut on your Desktop. Run the shortcut as Administrator.

![Running the Shortcut](https://imgur.com/HTxIpJT.png)

![Setting Up EFP](https://imgur.com/chU6nGv.png)
- The first time you use the shortcut you will get an Error message. Press "OK". A new window will pop up.
- In the new window click on `Show All Supported Games` near the bottom-left. Then select `STALKER Anomaly` from the list.
- A folder window **will already be set to your EFP folder so just click on the `Select Folder` button near the bottom-right.**
     - If it says game not found, then you probably clicked on another folder by accident.
       - If this happens just close everything and use the "Launch EFP" shortcut to restart.
       - This time find your EFP folder and click on it, then click the "Select Folder" button.

![Setting Up Anomaly Launcher](https://imgur.com/1cu5XHh.png)
- The Anomaly launcher will start. In the launcher do the following:
     - Select your `DirectX` version.
     - Select `Support for AVX CPU` if your PC is newer than 2015. This helps performance.
     - Choose if you want `Debug mode` or not.
     - If you have Out of Memory errors, turn off `Prefetch Sounds`. Otherwise keep it on for performance.
     - Select `Reset graphics settings` and type in your screen resolution. Fullscreen recommended for performance.
     - Select `Delete shader cache`
- Press `Play` to start your game. All gameplay settings are already configured. You might want to change your graphical settings and keybinds.
     - Most keybinds can be changed in-game, but a few keybinds are hardcoded. Read [How To Change These Keybinds](https://github.com/Minotaur21/Escape-From-Pripyat/wiki/Support#changing-hardcoded-keybinds) if you really want to change them.
       - `C` is hardcoded to **Quick Melee**
       - `M` is hardcoded to **Shout**
       - `H` is hardcoded to **Health Screen**
       - `/` is hardcoded to **Minimap**
***
### You Can Only Start EFP Using The Shortcut Or By Running ModOrganizer.exe
- **AnomalyLauncher.exe will not start EFP!**
     - AnomalyLauncher will only run the vanilla game. EFP mods are only applied when using the shortcut or running Mod Organizer.
- **ONCE AGAIN YOU MUST USE THE SHORTCUT OR USE MODORGANIZER.EXE!**
     - EFP does not install mods into your Anomaly gamedata folder. It uses Mod Organizer to create a virtual folder system
     - The Shortcut is just a quick way of using Mod Organizer to load EFP mods.
- You can run EFP using Mod Organizer yourself without the Shortcut by going into your `EFP` folder and double-clicking `ModOrganizer.exe`
     - In the Mod Organizer window at the top-right there will be a button called 'Run'. Make sure that 'Anomaly Launcher' is written in the box next to the Run button, then click 'Run' to start EFP.