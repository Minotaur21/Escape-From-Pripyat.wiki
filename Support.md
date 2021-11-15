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
   - Find your `quickdraw.script` and open it using **notepad** ([How To Find A File](https://github.com/Minotaur21/Escape-From-Pripyat/wiki/Support/_edit#how-to-find-an-efp-file-with-mod-organizer))
   - Find the line that says `if (key == 46)` (Press `Ctrl+F` to search)
   - The number `46` is the **INTEGER** for the `C` key. To change it to a new key, find that key's **INTEGER** from [this website](https://community.bistudio.com/wiki/DIK_KeyCodes) and replace `46`
   - Once you change the key number, save and close.
- To change your Shout / Taunt key
   - Find your `screamback.script` and open it using **notepad** ([How To Find A File](https://github.com/Minotaur21/Escape-From-Pripyat/wiki/Support/_edit#how-to-find-an-efp-file-with-mod-organizer))
   - Find the line that says `if dik == DIK_keys.DIK_M` (Press `Ctrl+F` to search)
   - `DIK_M` is the **DIK ID** for the `M` key. To change it to a new key, you need to find that key's **DIK ID** from [this website](https://community.bistudio.com/wiki/DIK_KeyCodes) and replace `DIK_M`
   - Once you change the key code, save and close.
- To change your Minimap Toggle key
   - Find your `mini_map_toggle.script` and open it using **notepad** ([How To Find A File](https://github.com/Minotaur21/Escape-From-Pripyat/wiki/Support/_edit#how-to-find-an-efp-file-with-mod-organizer))
   - Find the line that says `if (key ~= DIK_keys.DIK_SLASH)` (Press `Ctrl+F` to search)
   - `DIK_SLASH` is the **DIK ID** for the `/` key. To change it to a new key, you need to find that key's **DIK ID** from [this website](https://community.bistudio.com/wiki/DIK_KeyCodes) and replace `DIK_SLASH`
   - Once you change the key code, save and close.
- To change your Health Screen Toggle key
   - Find your `zzz_player_injuries.script` and open it using **notepad** ([How To Find A File](https://github.com/Minotaur21/Escape-From-Pripyat/wiki/Support/_edit#how-to-find-an-efp-file-with-mod-organizer))
   - Find the line that says `if dik == DIK_keys.DIK_H` (Press `Ctrl+F` to search)
   - `DIK_H` is the **DIK ID** for the `H` key. To change it to a new key, you need to find that key's **DIK ID** from [this website](https://community.bistudio.com/wiki/DIK_KeyCodes) and replace `DIK_H`
   - Once you change the key code, save and close.
***
### Notes About Performance
- All tips and patches to raise performance are posted on the EFP Discord. Be sure to check there every so often to get the latest improvements.
***
### How To Find An EFP File With Mod Organizer
- See the picture below. This example shows a script file, but you can follow the same steps to search for any EFP mod file.
- **The file you're looking for will be in the GAMEDATA FOLDER, NOT THE MODS FOLDER**
- ![Finding EFP File](https://imgur.com/YT4yNyK.png)