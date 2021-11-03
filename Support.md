### The EFP Discord is the best place to find support quickly: https://discord.gg/vbWwuvMSTN
***
### Remember to install ALL hotfixes in the Hotfixes channel and ALL updates in the Download Links channel of the EFP Discord
***
### Crashes
- If you crash, post your `.log` file to the EFP Discord's Bug Reports channel.
   - Your `.log` file will be in your `EFP\appdata\logs` folder. Attach this file to your Discord post, or if your log is too big then upload it to a file hosting site.
***
### Customizing Your Modlist
- EFP uses Mod Organizer **(MO2)** to manage mods. To open MO2, go to your EFP folder and run ModOrganizer.exe.
   - All mods that are installed will be shown in the left-hand pane.
     - **Search for mods by using the `Filter` searchbar near the bottom-center of Mod Organizer.**
   - The right-hand pane is what gets loaded into your game every time you launch EFP.
     - The stuff in the right-hand pane is based on the order of the mods in the left-hand pane.
- You can add your own mods to EFP or remove mods from EFP without having to reinstall. That's the beauty of Mod Organizer.
   - Keep in mind that many mods have conflicting files, which is why EFP contains so many patches.
   - If you remove a mod from EFP, you must make sure to remove all patches related to the mod
     - EFP mods that have patches use an acronym in their name, for example the `Weapon Parts Overhaul` mod is named `Weapon Parts Overhaul (WPO)`. So to remove Weapon Parts Overhaul correctly you must search for `WPO` and remove all mods/patches that have `WPO` in their name.
   - If you add a mod to EFP, you will need to check for file conflicts. If there are file conflicts then you will need to look up a patch or make one yourself.
     - Detailed guides to patching are found in the EFP Discord. There are also a number of talented people willing to help you build your own patches.
***
### Changing Hardcoded Keybinds
- The reason you can't change these keybinds in-game is because they're written into mod scripts. But you can edit the scripts!
- To change your Quick Melee key
   - Open `EFP\mods\Quickmelee Edit\gamedata\scripts` folder and open `quickdraw.script` using notepad.
   - Find the line that says `if (key == 46)`
   - The number 46 is the **key NUMBER** for the `C` key. To change it to another key you need to find the key number from this website: https://geck.bethsoft.com/index.php?title=Template:DirectX_Scancodes
   - Once you change the number, save and close.
- To change your Shout / Taunt key
   - Open `EFP\mods\Scream At Them Base\gamedata\scripts` folder and open `screamback.script` using notepad.
   - Find the line that says `if dik == DIK_keys.DIK_M`
   - DIK_M is the **key CODE** for the `M` key. To change it to another key you need to find the key code from this other website: https://community.bistudio.com/wiki/DIK_KeyCodes
   - Once you change the key code, save and close.
- To change your Minimap Toggle key
   - Open `EFP\mods\Minimap Toggle\gamedata\scripts` folder and open `mini_map_toggle.script` using notepad.
   - Find the line that says `if (key ~= DIK_keys.DIK_SLASH)`
   - DIK_SLASH is the **key CODE** for the `/` key. To change it to another key you need to find the key code from this same website as above: https://community.bistudio.com/wiki/DIK_KeyCodes
   - Once you change the key code, save and close.
***
### Notes about performance
- All tips and patches to raise performance are posted on the EFP Discord. Be sure to check there every so often to get the latest improvements.





