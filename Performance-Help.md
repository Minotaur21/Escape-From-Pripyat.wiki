### Please make sure to check the #download-links channel in the [EFP Discord Server](https://discord.gg/vbWwuvMSTN). All Updates and Fixes will be pinned in that channel. Be sure to install those things in order to maximize performance.

## Crashes

- If you crash, please post your .log file to the EFP Discord in the #bug-reports channel. Your .log file will be located in your [Anomaly game folder]\appdata\logs folder. Either attach this file to your Discord post, or if your log is too big to attach then upload it to a file hosting site like mediafire and post the link to your upload. Log files help us figure out what needs fixing.

- If you crash when trying to start the game:
   - It could be because you didn't start with a new Anomaly 1.5.1 installation. A new installation means you take your "Anomaly-1.5.1.2.7z" that you downloaded from ModDB and extract it into an EMPTY folder. YOU CANNOT INSTALL THIS MODPACK ONTO AN EXISTING ANOMALY, even if you have the correct version, even if you removed all mods from your Anomaly folder. EFP needs to be installed to a brand new Anomaly folder.
   - Turn off motion blur in 'Settings' -> 'Visual' -> 'Advanced' -> Turn off motion blur.
   - Make sure that your game resolution is set to a 16:9 or 21:9 aspect ratio.
   - Open your Anomaly Launcher using Mod Organizer and make sure that you've turned off debug mode.

- IRONMAN mode will not work because of the "First Person Death Animations" addon. If you want to play Ironman, remove First Person Death Animations by quitting the game, then finding "First Person Death Animations in the modlist inside the ModOrganizer window and unchecking the box on the left-side of that mod.

## FPS and Graphical Issues

- Biggest fps killers, graphical: The settings below are found in Settings -> Visual -> Advanced. Try turning these settings down.
   - Rendering Distance -> World
   - Grass Shadows / Grass Size / Grass Density / Grass Rendering Distance
   - Sun Rays
   - SSAO Mode (the Reshade applies its own AO so you can turn off game SSAO to save some fps)
   - Volumetric Smoke

- Biggest performance killers, populations: The settings below are found in Settings -> The Zone -> General. Try turning these settings down.
   - Mutants Population Factor
   - Stalkers Population Factor
   - Dynamic Mutant - Target Numbers Limit

- Notes on Reshade:
   - If you have a low-end PC, you can save FPS by turning off Reshade. The default key to toggle Reshade is the Scroll Lock key. You can change this key by pressing the Home key to open the Reshade Menu and going into the Settings tab of the Reshade Menu. There you can change your keybinds.
   - If you want to remove the FPS counter, open the Reshade Menu by pressing the Home key. Then go into the Settings tab of the Reshade Menu and turn off 'Show FPS' near the bottom.
   - If Reshade does not work for you, then it is probably because you are not playing on DirectX10 or DirectX11. Older versions of DirectX will not work with this Reshade.
   - If you are playing on Linux, you must remove the Reshade or you will likely crash. Remove the Reshade by going into your Anomaly folder -> bin folder and delete "d3d9.dll", "dxgi.dll", "Reshade.ini", and the "reshade-shaders" folder.
   - If you don't like the Reshade, remove the Reshade by going into your Anomaly folder -> bin folder and delete "d3d9.dll", "dxgi.dll", "Reshade.ini", and the "reshade-shaders" folder.
       - Once you delete these things, you can now play the game without Reshade or you can install a new Reshade preset. If you decide to use a new Reshade preset, then make sure to follow the instructions provided by that preset.

- Shimmering Grass and Aliasing Issues:
   - If your monitor only goes to 1080p, then you will get noticeable "shimmering" with the grass no matter how high you turn up your antialiasing settings. The best way to solve this is to render at a "higher resolution" using Nvidia's DSR (Dynamic Super Resolution) or AMD's VSR (Virtual Super Resolution), these settings are found in the control panel of your graphics card driver.
   - These settings will make the game first render textures at a high resolution and then your GPU will downsample the textures to fit your monitor resolution, reducing shimmering. It is usually very performance-heavy in Anomaly. If you're still unsatisfied with grass performance/quality then disable the Anomaly Grass Edit mod in Mod Organizer. This will restore the regular Anomaly grass.

- The EFP Discord has more detailed info about performance tweaks to improve your fps and reduce lag. The tweaks are updated frequently and will be found in the #important-notes channel of the Discord. Be sure to check them out. Even potato PCs can run EFP if you make the appropriate tweaks.