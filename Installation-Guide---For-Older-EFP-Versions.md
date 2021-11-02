
### HOW TO INSTALL EFP FROM SCRATCH:
### All Steps Are Important! Please Be Patient And Read Carefully, It's Easier Than It Seems!
### Video guide here, (first half of video is installation, second half is recommended settings) https://youtu.be/bgiEZSRVe0I

### (Step 0.) Preparations

- Make sure your Windows is updated to the latest version or else your mods may not get loaded automatically.
     - If you are on Windows 7 for some reason, install this security update https://www.microsoft.com/en-us/download/details.aspx?id=47442

- Make sure your GPU driver is updated to the latest version.

- Make sure that you have installed the latest version of Visual C++:
     - https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads

- Make sure that you have 7zip installed
     - https://www.7-zip.org/a/7z1900-x64.exe

### (Step 1.) Installing Anomaly

- Whether or not you already have Anomaly installed, it doesn't matter. **YOU NEED TO INSTALL A NEW COPY OF ANOMALY** to a new folder or else EFP will not work. So keep reading. 
- You need the Anomaly 1.5.1 .7z file. If you don't have it, download it from here (there is also a torrent link on that page in the description section): https://www.moddb.com/mods/stalker-anomaly/downloads/stalker-anomaly-151
- Make an empty folder called `EFP` near the start of whatever drive you want to install the modpack to.
     - For example, if you want to install the modpack to your `C drive` then your EFP folder should be `C:\EFP` or `C:\Games\EFP`.
	 - **DO NOT CREATE THE EFP FOLDER INSIDE YOUR USER FOLDERS! User folders include Downloads, Desktop, Documents, etc. YOU WILL CRASH IF YOU PLACE EFP INTO THESE FOLDERS.**
- Open the Anomaly .7z file with 7zip
- Move everything that's inside that Anomaly .7z into the EFP folder you just made.
- **You need to start the vanilla game in DEBUG MODE once from the EFP folder** so that your settings files are created. To do this correctly, find AnomalyLauncher.exe in the EFP folder and run it. When the launcher shows up, turn on the debug mode option near the left, and click Play to start the vanilla game. Quit the game once you reach the main menu.

### (Step 2.) Installing EFP

- Download the Escape From Pripyat `modpack` and the `EFP installer` from the official EFP Discord's #download-links channel
     - To get access to the #download-links channel, join the Discord and read the #rules channel. https://discord.gg/vbWwuvMSTN

- Download a tool called Mod Organizer from here: https://github.com/ModOrganizer2/modorganizer/releases/download/v2.4.2/Mod.Organizer-2.4.2.7z
	 - This is what we will use to load EFP mods into the game. Very important!

- Open the `Escape From Pripyat 2.0.7z` modpack with 7zip. You will see two folders named `move_contents_into_Anomaly_folder` and `move_contents_into_MO2_folder`
     - Open the `move_contents_into_Anomaly_folder` and move all the stuff inside it into your EFP folder. Let it overwrite if it asks.
	 - Now open the `move_contents_into_MO2_folder` and move everything inside it into your EFP folder. Let it overwrite if it asks.

- Open the `Mod.Organizer-2.4.2.7z` with 7zip.
	 - Move all the stuff inside the `Mod.Organizer-2.4.2.7z` into your EFP folder. Let it overwrite if it asks.
	 
- Open the `EFP installer.7z` using 7zip.
     - Inside of it, open the `EFP Installer` folder.
     - Find the `downloads`, `EFP_Temp`, `mods`, `tools`, `EFP_Mod_Downloader`, and `EFP_Mod_Installer` then move all of those things into your EFP folder. Let it overwrite if it asks.

- There's one more important mod that we weren't allowed to include in the modpack download. Instead, we have an automated way for you to download that mod from its original moddb page.
	 - Open your EFP folder and double-click the `EFP_Mod_Downloader.bat`. A command window will pop up. Press any key to begin the download. This will open your web browser and automatically download the required mod .zip file. There will be a brief pause before the download starts.
     - After the download is finished move that entire mod .zip file into the `downloads` folder **that is located inside your EFP folder**. Don't extract the .zip yourself!
	 
- We have an automated way to properly install that mod .zip you just downloaded. In your EFP folder double-click the `EFP_Mod_Installer.bat`. A command window will pop up. Press any key to begin installation. It will tell you when it's finished installing. Press any key to exit the installer.

### (Step 3.) Setting Up Mod Organizer

- **To start EFP you will always need to use `ModOrganizer.exe`. Mod Organizer (also called MO2) is what loads your mods when you start the game. If you don't start EFP using ModOrganizer.exe, then the mods won't load.**
	 - If you are running Windows Insider mode, download this tweak and place its files inside your EFP folder: https://github.com/ModOrganizer2/modorganizer/files/6160977/usvfs-insider-v2.zip

- Open `ModOrganizer.exe`. Since this is the first time you're running it, there will be a popup window to set everything up. I will walk you through it.
     - In the popup window click on the button that says `Create a PORTABLE instance`
	 - Next it will ask you to select a game. Click on the `Browse` button near the bottom and select the EFP folder.
	 - The popup window will ask you to "select a folder where the data will be stored". Make sure that it's also set to the EFP folder. Click `Next`.
	 - Then it will ask you to connect to your Nexus account. **IGNORE THIS**. We do not use Nexus since none of the mods are found on Nexus. Just click `Next`.
	 - Finally there will be a review page. Click `Finish`.
	 
- The full Mod Organizer window will open. Near the top-left of the window there is a dropdown bar named `Profile`. Click on the bar and select `EFP 2.0`. Restart Mod Organizer.
     - A bunch of mods in the list will be automatically enabled (a mod is enabled if its box is checkmarked). These mods are already in the correct order, so **don't move them around** and **don't deactivate them** unless we specifically tell you to.
	 - I've included some optional mods and voice mods near the bottom of the list. If you want to activate them just checkmark their boxes.

### (Step 4.) Starting EFP

- At the top-right of Mod Organizer there is a button called `Run` and a box to its left. Make sure that box is set to `Anomaly Launcher`. Click the `Run` button to load the mods and start the launcher. **THIS IS HOW YOU SHOULD ALWAYS START EFP**
     - The launcher window will pop up and will pause for a few seconds as mods are loaded. Since we're playing with mods there will be some red warning text at the bottom, you should ignore it.
	 - In the launcher make sure to select the DirectX version you want the game to run in. Underneath the DirectX section, you should enable the `AVX CPU` option unless you're playing with a CPU made before 2015.
	 - Next **turn off the** `Debug mode` **option** underneath the DirectX section. If you want to play with debug mode, there are very specific things you need to do that are written in the #important-notes channel of the EFP Discord. If you don't do those things, then there's a chance you will crash.
	 - Underneath the `Play` button, you need to enable the `Delete shader cache` option. It's a good habit to enable this every time you launch the game. It will make sure that your game shaders are always correct.
	 - Finally you can click `Play` to start EFP.

- You've just finished installing EFP! Congrats! But there are still some game settings you need to change for things work correctly. Don't give up yet! If you've made it this far then the rest of the steps will be easy.

### (Step 5.) Adjusting Game Settings for EFP (you can skip this step if you have experience with Anomaly)

- After you reach the main menu, click on `Settings` to open the settings menus. I will walk you through the most important settings below.
- Visuals Tab -> Basic:
     - Set your screen resolution. I recommend playing at a 16:9 or 21:9 aspect ratio so that all mod items are scaled correctly.
	 - Set your `HUD FOV` to `0.6` so that your hand models are correct. You can use any `FOV` but the 70-80 range looks best for most people.
- Visuals Tab -> Advanced (turn off or lower these settings if you have poor fps/performance):
     - `Rendering Distance` -> `World`
	 - `Grass Shadows` / `Grass Size` / `Grass Density` / `Grass Rendering Distance`
	 - `Sun Rays`
	 - `SSAO Mode` (the default 'Agressor' reshade we use already has Ambient Occlusion, so game `SSAO` is unnecessary)
	 - `Volumetric Smoke`
	 - Turn off `Motion blur` and `Depth of field`. Motion blur can cause your game to crash and Depth of field is buggy since it sometimes focuses on your weapon instead of what's in front of you.
- Visuals Tab -> UI/HUD:
     - Turn on `Show HUD` so that you see bleeding effects. By default EFP disables all other HUD elements.
	 - Set `Ironsights zoom factor` to 1.
- Visuals Tab -> Player:
	 - Turn on `Item usage animations`, `Item swap animations`, and `Enhanced recoil effects`
- Gameplay Tab -> General:
	 - Turn on `Hardcore AI aim`
- Gameplay Tab -> Stealth kills:
	 - Turn on `Enable silent kills`
	 - Turn on `All melee weapons are valid for silent kills`
- Gameplay Tab -> Fast travel:
	 - Set `Fast travel state` to `Visited only`. If you crash when moving to a different map, then it means you have debug mode enabled and you didn't follow the instructions in the #important-notes channel of the EFP Discord.
- Zone Tab -> General:
	 - `Mutants Population Factor` and `Stalkers Population Factor` control the number of AI npcs and have a **big impact on performance**. The game is single-threaded and only runs on one CPU core. If these settings are too high, then even modern gaming PCs have trouble keeping up. Lower these settings to gain performance (changing these settings will only take effect when you move to a different map).
	 - Set `Offline Combat` to `Smart Terrains Only`
- Zone Tab -> Events:
	 - Under the `Emissions` section change `Warning` to `Siren only`
- Zone Tab -> Warfare -> General:
	 - In the top-right of the menu there will be a dropdown bar named `Preset`. Change it to `Alife Overhaul`
	 - Scroll down the list of settings to find `Enable mutant offline combat`. Turn it `Off`
- Go back to the main menu and click on `Mod Configuration Menu`
	- In this Mod Configuration Menu (also called the MCM), find the `Sorting Plus` mod tab and click on it to open its settings. Scroll down its settings till you find the `Use sortingplus.ltx` option and turn it on.
	- If you don't like how your items are sorted in your inventory, then disable that option and manually set the sorting order using the other options in that menu.
- The last two important settings require you to start a `New Game` since they only show up when you're loaded in. Once you start a New Game, press your Escape key to open the pause menu and click on `Settings`.
	 - In Visual Tab -> AscendantCrosshairs you can adjust the crosshairs how you want or turn them off entirely. The default crosshairs are set by the mod, and they can be annoying.
	 - In Gameplay Tab -> Progression diff, scroll down and turn on `Full-percentage system for parts`.
- You can now change all other settings how you'd like.

### (Step 6.) Final Steps. You're Nearly Finished

- Visit the #download-links channel of the Discord and **install any updates/fixes by reading the instructions provided** on that channel. These are important since they solve bugs and crashes.
- Some keybinds don't have in-game options to change them. To use these keybinds you will need to make some quick edits to the mod files using notepad. I'll walk you through it.
	 - Quit the game if you have it running.
     - In Mod Organizer you can use the `Filter` bar near the bottom-center of your screen to search for mods easily. Just type the name of the mod into the Filter bar and they will show up in the modlist. You can click the broom button next to the filter bar to reset the list.
	 - Find the `Quickmelee Edit` mod and right-click on it. Then select `Open in Explorer` to open this mod's folder.
		 - In this mod's folder open `gamedata` -> `scripts`. Find the file named `quickdraw.script` and open it with notepad.
		 - In notepad find the line that starts with `if (key == 13)`. The number `13` on this line corresponds to a keyboard keycode. Change this `13` to another keycode from this page: https://geck.bethsoft.com/index.php?title=Template:DirectX_Scancodes. Save and close when you're done.
	 - Find the `Scream At Them Base` mod and right-click on it. Then select `Open in Explorer`.
		 - In this mod's folder open `gamedata` -> `scripts`. Find the file named `screamback.script` and open it with notepad.
		 - In notepad find the line that starts with `if dik == DIK_keys.DIK_M` and change the `DIK_M` to another keycode from this page (it's a different type of keycode, not a number keycode like before) https://community.bistudio.com/wiki/DIK_KeyCodes. Save and close when you're done.
	 - Find the `Minimap Toggle` mod and right-click on it. Then select `Open in Explorer`
		 - In this mod's folder open `gamedata` -> `scripts`. Find the file named `mini_map_toggle.script` and open it with notepad.
		 - In notepad find the line that starts with `if (key ~= DIK_keys.DIK_SLASH)` and change `DIK_SLASH` to another keycode from this page https://community.bistudio.com/wiki/DIK_KeyCodes. Save and close when you're done.
- If you don't like how the grass or ground looks, then you can disable the `Agressor - Grass Edit` mod and the `Agressor - Ground Edit` mod by unchecking their checkboxes.
- If you want to remove the Reshade to gain performance you can go into your EFP folder -> bin folder and delete `d3d9.dll` and `dxgi.dll`
- For performance tweaks, read [PERFORMANCE HELP](https://github.com/Minotaur21/Escape-From-Pripyat/wiki/Performance-Help)
- If you're confused by gameplay or think something is bugged, read the [GUIDE TO FEATURES](https://github.com/Minotaur21/Escape-From-Pripyat/wiki/Guide-to-Features) page first in case you were unaware of our mod-related changes.
- If you run into issues, make sure to read the #important-notes channel in the EFP Discord since most solutions are posted there for convenience. If you still run into issues, post on the EFP Discord and someone there will be able to help.
