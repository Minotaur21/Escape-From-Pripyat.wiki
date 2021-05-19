### REMEMBER, TO PLAY EFP YOU NEED TO START THE GAME FROM INSIDE THE MOD ORGANIZER APPLICATION.

This guide will teach you how to set everything up from scratch. Be sure to read the notes at the end as well.

### (Step 0.)

- Make sure your Windows is updated to the latest version, or else Mod Organizer not function properly.

- Next make sure your GPU driver is updated to the latest version, or else you will get suspended errors.

- Finally make sure that you have installed the current version of Visual C++:
   - https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads

**IF YOU HAVE DOWNLOADED THE "SEMI-REPACK" VERSION FROM THE DISCORD, THEN USE THIS GUIDE LINKED BELOW**:
- https://drive.google.com/file/d/1tPv980DJlgbsckfms89m1Hhf62hNYpS4/view?usp=sharing
- **Before you start EFP through Mod Organizer for the first time**, run vanilla Anomaly by launching AnomalyLauncher.exe from within your Anomaly Folder. This will make sure you have the correct settings and won't crash when try to launch EFP. After you launch vanilla and load into the main menu, exit and run EFP through Mod Organizer.

**IF YOU DOWNLOADED THE REGULAR MODPACK VERSION, READ THE REST OF THE INSTALLTION GUIDE ON THIS PAGE:**

### (Step 1.)

- Download Anomaly and extract it into a BRAND NEW FOLDER. You CANNOT use your old Anomaly installation folder for this modpack, even if you deleted all your mods. If you have the "Anomaly-1.5.1.2.7z" file downloaded, then extract it into an empty folder. Name your folder something convenient, I will now refer to this folder as your "Anomaly folder".
   - Here is the link to the correct Anomaly file: https://www.moddb.com/mods/stalker-anomaly/downloads/stalker-anomaly-151

### (Step 2.)

- Download the Escape From Pripyat modpack if you haven't already, links are provided in the Discord. After you finish downloading the modpack file named "Escape From Pripyat 2.0.7z" extract it OUTSIDE OF YOUR ANOMALY FOLDER. DO NOT EXTRACT IT INTO YOUR ANOMALY FOLDER!

- Extracting this file will create a folder named "Escape From Pripyat 2.0". Inside this "Escape From Pripyat 2.0" folder there are two folders named "move_contents_into_Anomaly_folder" and "move_contents_into_MO2_folder". Open the "move_contents_into_Anomaly_folder" and move everything inside this folder into your Anomaly folder you created in Step 1 of this guide. If it asks to you overwrite files click 'Yes to all'.

### (Step 3.)

- Download Mod Organizer (also known as MO2) using this link: https://github.com/ModOrganizer2/modorganizer/releases/download/v2.4.1/Mod.Organizer-2.4.1.7z

- After you finish downloading Mod Organizer, extract it to the lowest possible level of your drive. For example, if you want to install it to your "C:" drive, you should extract it to "C:\EFP" NOT to "C:\Games\EFP" or to any other folder. This is because Mod Organizer won't function correctly if it's located within too many folders. Also, DO NOT extract it into your Anomaly folder! Rename this newly extracted folder something short and convenient. This is where we will be storing our mod files. I will refer to this folder as the "MO2 folder".

### (Step 4.)

- Inside the MO2 folder, find "ModOrganizer.exe". This is the application we will use to manage our mods. I will refer to ModOrganizer.exe as MO2. Create a shortcut to MO2 and place this shortcut somewhere convenient since you will need to open MO2 every time you want to launch EFP.

- Open MO2. Since this is your first time opening MO2, a window will pop up named "Create a new instance". Select the button that says "Create a PORTABLE instance". Next the window will ask you to "select a game to manage". Click the "Browse" button and select the Anomaly folder you created in Step 1 of this guide.

- The popup will then ask you to "select a folder where the data will be stored". By default it should display the MO2 folder you created in Step 3 of this guide. If it doesn't show this folder, then select the MO2 folder. Once you have set the correct folder, click "Next".

- The popup will now give you an option to connect to your Nexus account. IGNORE THIS. You do not need to connect to Nexus to play this pack. Just click "Next". Finally there will be a review page, click "Finish". ModOrganizer will open but we are not ready to use it yet, so quit the program.

- Set MO2 to run in administrator mode to avoid issues related to incomplete mod-loading. To do this, right-click ModOrganizer.exe -> select Properties -> go to the Compatibility tab -> check the box that says "Run this program as an administrator" -> click Apply.

- If you are running Windows Insider mode, you will need to use this fix for MO2 to load your files correctly. Extract this download and place its files inside your ModOrganizer folder: https://github.com/ModOrganizer2/modorganizer/files/6160977/usvfs-insider-v2.zip

### (Step 5.)

- Go back to the "Escape From Pripyat 2.0" folder you extracted in Step 2 of this guide and open it. Open the "move_contents_into_MO2_folder" and move everything inside this folder into your MO2 folder that you created in Step 3. Let it overwrite if it asks you.

### (Step 6.)

- Open MO2 and near the top-left of the application window find the dropdown menu named "Profile". Select the profile called "EFP 2.0". Close MO2 and reopen it. Now if you look in the left-panel list you will see that many mods have been enabled (a checkmark means that a mod is enabled). These mods will also be in the correct order, so DO NOT MOVE THESE MODS.
   - I've also included some optional mods and voices at the bottom of the list. If you want to activate these optional mods, checkmark their boxes.

- REQUIRED: Download [Grok's Body Health System Redux](https://www.moddb.com/mods/stalker-anomaly/addons/100-groks-body-health-system-redux-for-151) (it might be named differently but that's ok). Once you download it, extract it and look for the folder that starts with "00. Grok's...". Move this folder into the "mods" folder that's inside your MO2 folder. For example if my MO2 folder is named "MO2" then I would move "00. Grok's..." into MO2 -> mods so that the folder structure would look like MO2\mods\00. Grok's...

- REQUIRED: Download [Grok's Balanced Overhaul Of Ballistic System](https://www.moddb.com/mods/stalker-anomaly/addons/100-groks-ballistics-overhaul-eft-like) (it also might be named differently but that's ok). After you download it, extract it and again look for the folder that is named "00. Grok's...". Move this folder into the "mods" folder that's inside your MO2 folder. So for example if my MO2 folder is named "MO2" then I would move "Grok's Craft and Repair Overhaul - Complete" into MO2 -> mods so that the folder structure would look like MO2\mods\Grok's Craft...

- REQUIRED: Download [Grok's Craft and Repair Overhaul](https://www.moddb.com/mods/stalker-anomaly/addons/groks-craft-and-repair-overhaul) (it might be named differently but that's ok). Once you download it, extract it and look for the folder that starts with "Grok's Craft and Repair Overhaul - Complete". Move this folder into the "mods" folder that's inside your MO2 folder. For example if my MO2 folder is named "MO2" then I would move "00. Grok's..." into MO2 -> mods so that the folder structure would look like MO2\mods\00. Grok's...

- Restart MO2, and you will find the three mods you just added at the bottom of the list. Move these mods to the top of the list and place them directly underneath the separator that says "-- Grok Mods Go Here --". Checkmark the boxes next to these three mods so that they are activated.
   - If you can't find these three mods at the bottom, press the button that says "Priority" near the top of MO2 until the priority number '0' is at the top (if you can't find the priority tab, make the MO2 window bigger and expand the left-panel by dragging the divider in the center).

- OPTIONAL: Download [Dynamic NOCTURNAL Mutants](https://www.moddb.com/mods/stalker-anomaly/addons/dynamic-nocturnal-mutants-v09b-for-all-anomaly-versions) (it might be named differently but that's ok). Create an empty folder on your desktop and name this folder "Dynamic Nocturnal Mutants". Extract the file you downloaded and look inside for a "gamedata" folder. Place this gamedata folder into the "Dynamic Nocturnal Mutants" folder you just created. Finally place this "Dynamic Nocturnal Mutants" folder you created into the "mods" folder that's inside your MO2 folder. For example the folder structure should look like MO2\mods\Dynamic Nocturnal Mutants\gamedata.

- OPTIONAL: Download [Dynamic Stalkers](https://www.moddb.com/mods/stalker-anomaly/addons/dynamic-stalkers-guards-v10-for-anomaly-151) (it might be named differently but that's ok). Create an empty folder on your desktop and name this folder "Dynamic Stalkers". Extract the file you downloaded and look inside for a "gamedata" folder. Place this gamedata folder into the "Dynamic Stalkers" folder you just created. Finally place this "Dynamic Stalkers" folder you created into the "mods" folder that's inside your MO2 folder. For example the folder structure should look like MO2\mods\Dynamic Stalkers\gamedata.

- Restart MO2 again. If you've added any of the 2 OPTIONAL mods above, you will find these mods at the bottom of the list. Move these mods to the top of the list and place them directly underneath the separator that says "-- Dynamic Mods Go Here --". Checkmark the boxes next to these mods so that they are activated.
   - If you can't find these mods at the bottom, press the button that says "Priority" near the top of MO2 until the priority number '0' is at the top (if you can't find the priority tab, make the MO2 window bigger and expand the left-panel by dragging the divider in the center).

- Restart MO2 one last time, and at the top-right of the window there will be a "Run" button. **DO NOT CLICK THE BUTTON YET**. Make sure that the box next to the Run button has the name of the version of Anomaly you want to launch, for example "Anomaly (DX11-AVX)" if you want to play with DX11 and have an AVX-compatible CPU.
   - This pack was meant for DX10 and DX11, but you can also choose to play in DX8 and DX9 if you have a weaker PC. If you choose to play DX8 or DX9 then you will be losing some graphical features.
   - If your CPU was made after 2016 then pick the AVX version of whatever DirectX you choose. If your CPU was made before 2016, then look up your CPU model online to see if it supports AVX.

- Once you have selected the proper game version, click the "Run" button.

### (Step 7.)

- After the game loads to the main menu for the first time, quit the game immediately. Then go back into ModOrganizer and change the box next to the Run button from the previous step to "Anomaly Launcher". Once you've set it to "Anomaly Launcher", press "Run" again.
   - This is how you should start the game from now on, by opening Mod Organizer and selecting the Anomaly Launcher and pressing Run. You cannot start the game any other way or else the EFP mods will not get loaded correctly.

- The Anomaly Launcher will open. It might take a second or two before you can click anything inside the launcher since it is recognizing the files that Mod Organizer has loaded. After the Anomaly Launcher responds, look on the left-side and select the DirectX version you chose in the previous step. Also select "Support for AVX CPU" if you chose AVX in the previous step.

- On the left-side of the launcher, MAKE SURE TO TURN OFF DEBUG MODE IF YOU'RE GOING TO MAKE A NEW GAME. You can enable debug mode after you've started a new game and made your first in-game save.

- On the right-side of the Launcher, select "Delete Shader Cache".

- Finally you can click "Play S.T.A.L.K.E.R Anomaly".

**YOU CANNOT RUN EFP FROM YOUR REGULAR ANOMALY FOLDER**
- Any time you want to play Escape From Pripyat, you need to open 'ModOrganizer.exe' then select 'Anomaly Launcher' and press 'Run'.**
- Mod Organizer does not install mods into your Anomaly folder. This is not like your normal modpacks or modded games.

### (Step 8.)

After you reach the main menu of the game, go to "Settings". I will walk you through the most important settings

- Visuals:

   - In the Visuals -> Basic tab, select your screen resolution. You MUST play at a 16:9 or 21:9 resolution or else your game will crash because of the mods we use. I recommend playing in 'Fullscreen' mode to increase your FPS. Set your 'FOV' to '70' and set your 'HUD FOV' to '0.6'.

   - In the Visuals -> Advanced tab, change your settings how you'd like. If you have trouble with FPS, here is a list of the Biggest FPS Killers:
            'Rendering Distance -> World', 'Grass Shadows'/'Grass Size'/'Grass Density'/'Grass Rendering Distance', 'Sun Rays', 'SSAO Mode' (the reshade applies its own AO so you can turn off game SSAO to save some fps), 'Volumetric Smoke'.

        In Visuals -> UI/HUD, turn on 'Show HUD'. This modpack removes most HUD elements but you must still enable this option in order to see the bleeding overlay and the status icons. Set your 'Ironsights zoom factor' to '1'.

        In Visuals -> Player, turn on 'Item usage animations', 'Item swap animations', and 'Enhanced recoil effects'. You can turn off 'Radiation effect', 'Bleeding effect', and 'Low health blur' if you'd like.

- Gameplay:

   - In Gameplay -> General, turn on 'Hardcore AI aim'.

   - In Gameplay -> Stealth kills, turn on 'Enable silent kills' and 'All melee weapons are valid for silent kills'

   - In Gameplay -> Fast travel, set 'Fast travel state' to EITHER 'Disabled' OR 'Show all'. DO NOT set to 'Visited only' because this will break Warfare in many cases.

- The Zone:

   - In The Zone -> General, lower 'Mutants Population Factor' and 'Stalkers Population Factor' to 0.5. After you start the game and play around for a bit, you can raise this to 0.75 to test performance impact. If this hurts your fps, you can turn it back down to 0.5 but it will only take effect after you travel to a new map.
   - These population factors are the Biggest Causes of Poor Performance, even if you have good hardware. Anomaly is single-threaded, and each NPC in every map is simulated at the same time, so unless your CPU specifically has good single-thread performance, keep these settings low. The zone will still be very populated because of the NPC mods we use.

   - In The Zone -> General, lower 'Dynamic Mutant - Target Numbers Limit' to 500. This only has effect if you installed any of the Dynamic optional mods in Step 6, otherwise this setting won't do anything. You can lower this even more to gain more performance.

   - In The Zone -> General, change 'Offline Combat' to 'Smart Terrains Only'. NPCs will still battle around all the game maps.

   - In The Zone -> Events, change 'Warning' under the 'Emissions' section to 'Siren only'. This allows crows to make noises before emissions, which will warn you a few seconds ahead of time that an emission will occur soon.

   - In The Zone -> Warfare -> General, look at the top-right for a dropdown menu and set 'Preset' to 'Alife Overhaul'.

   - In The Zone -> Warfare -> General, scroll down the settings to find "Enable mutant offline combat". Turn this OFF.

- From the main menu go to Mod Configuration Menu -> Sorting Plus, then scroll down and enable 'Use sortingplus.ltx'

You can now change all other settings as you'd like, but do not touch the settings listed above unless absolutely necessary.

### (Step 9.)

- Select 'New Game'. In the New Game screen I recommend turning on Story Mode so that you get the full Anomaly experience. If you are an Anomaly veteran, I recommend also turning on Warfare mode, since the two modes can be used together in EFP.
   - This modpack is balanced around having both enabled, but if you are new to Anomaly or don't know how to respawn story-npcs's if they die, then I recommend only Story Mode.

- Choose your loadout and change any other settings as you wish.
   - Note that 'Azazel mode' and 'Survival mode' are not compatible with 'Story mode'.

- Start the game. If you crash on start, go back into Settings -> Visual -> Advanced, and turn off 'Motion blur'.

- If you still crash when trying to start a new game, then it is probably because you still have debug mode enabled. Disable debug mode using the option in the Anomaly Launcher.

### (Step 10.)

- After you start a new game, open Settings -> Gameplay -> Progression diff, and turn ON 'Full-percentage system for parts'.

**Done, enjoy the modpack.**

In Escape from Pripyat (EFP), lots of things were changed from Vanilla Anomaly.

- If you need any help understanding how gameplay mechanics work, then look at the Guide to Features page and you will probably find your answer. This page is thorough, and you can use Ctrl+F to look for explanations about specific features.

If you still have questions, you can reach me and other players on the Discord by following the invite link on the Introduction page of this wiki.

### Post-Install Notes:

- The default keybind for 'quickmelee' is '='. If you want to change this, close out of the game and find the "Quickmelee Edit" mod in the left-pane of MO2. Right-click "Quickmelee Edit" and select 'Open in Explorer'. This will open the mod's folder.
   - Go to gamedata -> scripts and open "quickdraw.script" using notepad or notepad++. Find the line that says "if (key == 13) then --V" (line 47 if using notepad++) and change the "13" to another keycode from this page https://geck.bethsoft.com/index.php?title=Template:DirectX_Scancodes . Save and close the folder.

- The default keybind for "shout in Russian" is 'M'. To change this keybind, find the "Scream At Them Base" mod in the left-pane of MO2, right-click it and select "Open in Explorer". This opens the mod's folder.
   - Go to gamedata -> scripts and open "screamback.script" using notepad or notepad++. Find the line that says "if dik == DIK_keys.DIK_M then" (line 2) and change "DIK_M" to another keycode from this page https://community.bistudio.com/wiki/DIK_KeyCodes. Save and close the folder.

- The default keybind to toggle minimap is the Slash key (/). To change this keybind, find the "Minimap Toggle" mod in the left-pane of MO2, right-click it and select "Open in Explorer". This opens the mod's folder. Go to gamedata -> scripts and open "mini_map_toggle.script" using notepad or notepad++. Find the line that says "if (key ~= DIK_keys.DIK_SLASH)" (line 9) and change "DIK_SLASH" to another keycode from this page https://community.bistudio.com/wiki/DIK_KeyCodes. Save and close the folder.

- If you don't like the way the default grass looks or if you want to replace it with another grass mod, you can remove the default grass by disabling the "Agressor - Grass Edit" mod in the lef-pane of MO2. To disable it, click the checkmark next to the mod so that the checkbox is empty. You can also disable the "Agressor - Ground Edit" the same way if you want vanilla ground textures. Disabling these mods will save some fps. Links to optimized grass-replacement mods are found in the Discord channel.

- The "First Person Death" mod is disabled by default because you cannot use it with Ironman mode enabled. If you're not going to play Ironman, you can enable this mod by finding the "First Person Death" mod in the left-pane of MO2 at the bottom of the list in the "-- Optional Included Mods --" section. Clicking the checkbox next to this mod so that a checkmark appears.

- The other optional mods in "-- Optional Included Mods --" section can also be enabled by clicking on their checkboxes. If you don't know what these optional mods do, then you can ask on the Discord and someone can explain.
