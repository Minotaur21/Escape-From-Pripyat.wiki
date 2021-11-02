### Work in progress

### HOW TO INSTALL EFP v2.2 AND HIGHER

### Important Requirements

- Make sure **Windows 10** is updated (specifically the Security Updates so that mods get loaded).
     - If you are on **Windows 7**, install this https://www.microsoft.com/en-us/download/details.aspx?id=47442
     - If you are on **Windows 11**, EFP may not work.
- Make sure to update your **GPU Driver**. Very important for performance.
- Install latest **Visual C++**: https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads
- **7ZIP REQUIRED, Winrar causes problems**. Install 7ZIP from here: https://www.7-zip.org/a/7z1900-x64.exe

### Step 1 - Create EFP Folder

- Choose a drive to install EFP. The drive needs at least 60 Gb of free space.
     - Make a new folder named `EFP` **near the start of you drive**.
     - **For example**: if I wanted to install to `D:` drive then my `EFP` folder would be `D:\Games\EFP` or just `D:\EFP`
     - **Do not create `EFP` on your Desktop, Downloads, Documents, or any other user-specific folder!**

### Step 2 - Vanilla Anomaly Files

- **You need a fresh Anomaly installation to prevent conflicts, even if you have Anomaly already.**
- Download latest Anomaly from here: https://www.moddb.com/mods/stalker-anomaly/downloads/stalker-anomaly-151
- USE **7ZIP** to extract directly into your EFP folder. The path for AnomalyLauncher.exe needs to be `...\EFP\AnomalyLauncher.exe`

### Step 3 - EFP Modpack Files

- To get the latest EFP version, go to EFP Discord Rules channel. Click on the emoji button at the bottom of the page: https://discord.gg/m6tprK9nNc
- This will give you access to the Download Links channel, go to this channel and download the most recent EFP package.
- USE **7ZIP** to extract directly into your EFP folder. The path for ModOrganizer.exe needs to be `...\EFP\ModOrganizer.exe`
     - If have **Windows Insider mode**, download this fix and extract directly into your EFP folder: https://github.com/ModOrganizer2/modorganizer/files/6160977/usvfs-insider-v2.zip

### Step 4 - Installing EFP

- In your EFP folder, double click the `Install EFP.bat`. The installer will open, press any key to continue.
- When the Installer is finished, there will be a "Launch EFP" shortcut on your Desktop. Use this shortcut to launch EFP.
- The first time you use the shortcut you will get an Error message. Press "OK". A new window will pop up.
- In the new window click on `Show All Supported Games` near the bottom-left. Then select `STALKER Anomaly` from the list.
- A folder window **will already be set to your EFP folder so just click on the `Select Folder` button near the bottom-right.**
     - If it says game not found, then you probably clicked on another folder by accident.
       - If this happens just close everything and use the "Launch EFP" shortcut to restart.
       - This time find your EFP folder and click on it, then click the "Select Folder" button.
- The Anomaly launcher will start. In the launcher do the following:
     - Select your `DirectX` version.
     - Select `AVX CPU` if your PC is newer than 2015. This helps performance.
     - Select `Reset graphical settings` and type in your screen resolution. Fullscreen recommended for performance.
     - Select `Delete shader cache`
- Press `Play` to start your game. All gameplay settings are already configured. You might want to change your graphical settings and keybinds.
     - Most keybinds can be changed in-game, but a few keybinds are hardcoded. Read Guide to Features to change them.
       - `C` is hardcoded to **Quick Melee**
       - `M` is hardcoded to **Shout**
       - `H` is hardcoded to **Health Screen**
       - `/` is hardcoded to **Minimap**