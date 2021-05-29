### This guide will try to explain some of the game mechanics in EFP that are different than in Vanilla Anomaly.

**Use Ctrl+F to search for specific features if you don't want to read through the whole guide, though I recommend you at least skim the guide for better understanding.**

### We use the [EFT Medic Item Overhaul](https://www.moddb.com/mods/stalker-anomaly/addons/eft-medic-item-overhaul-for-151) mod for our health screen and medical items:
- In EFP you have your normal health, but on top of that each of your limbs (head, torso, arms, legs) now has its own health pool. The health screen can be opened by pressing 'H'. You can also see this screen when you open your inventory.
   - If you're hurt, your skeleton will fill with a red meter, and this is your overall damage meter. If your skeleton becomes completely red, then you die.
- Each individual limb also has its own health meter, green means real health and red means temporary health boost. Limb health will only be restored with specific items or with sleep.
   - If your head or torso meter reaches zero you will die. If you want to repair your head or torso, you will need to use a CMS Kit. The CMS Kit will repair both your head and torso by a significant amount per use.
   - If your arms take damage then you will have trouble keeping steady while aiming. If one of your arms reaches zero you will be unable to equip a weapon that requires two hands. If both arms reach zero then you will be unable to hold any weapon
       - If one or both of your arms reaches zero, you can use a splint to restore a tiny bit of health. Applying a splint if your arms have not reached zero will have no effect.
   - If your legs take damage then you will run and sprint more slowly. If one or both of your legs reaches zero then you will be unable to sprint.
       - If one or both of your legs reaches zero, then you can use an alu splint to restore a tiny bit of health. Applying an alu splint if your legs have not reached zero will have no effect.
   - To repair your arms and legs, you will need to use a Surv12 Kit. Each time you use a Surv12 kit, it will repair both of your legs and both of your arms by a significant amount.
   - Sleep will slowly restore your limb health depending on how long you sleep. Oftentimes you will need to sleep multiple hours over the course of multiple days if you want to restore your limb health completely by sleep alone.
       - Sleep tends to prefer restoring your head first, then your body, then your arms and legs.
   - Using items to heal your limb health will not also heal your overall health. Healing your overall health requires different items.
- IFAKs, CARs, 'cheese kits', Salewas, and various injectables will restore your overall health.
   - Plenty of other new medical items have been added. Some items like painkillers, ibuprofen, and morphine can add a temporary boost to your limb health. They are useful in situations when you don't have enough time or resources to heal your limbs.
- This EFT Medic Item Overhaul mod is based on the [Grok's Body Health System Redux](https://www.moddb.com/mods/stalker-anomaly/addons/100-groks-body-health-system-redux-for-151) mod you downloaded during the installation process. **You should not install Grok's Body Health System Redux a second time!**

### This modpack includes [Anomaly Magazines](https://www.moddb.com/mods/stalker-anomaly/addons/anomaly-magazines-for-150-rc):
- This means that you need to fill your magazines with ammo before you can load them into your weapon. Here is an example video https://youtu.be/Mv_HCcmV3F4.
   - If you notice in the video, the player right-clicks his magazines and selects the "add to loadout" option. Your 'Loadout' is like a 'chest rig' that carries magazines. You can only fit a certain number of magazines into your Loadout. The number of magazines in your Loadout slots depends on the outfit you are wearing. In your inventory you can hover over your outfit for detailed info on how many of each magazine size your loadout can hold.
   - In order to use a magazine from your inventory to reload your weapon, you will need to add the magazine to your 'Loadout' by right clicking and selecting the option 'Add to Loadout'. This will put a green circle on your magazine icon, and it will temporarily move it to the bottom of your inventory screen until you reopen your inventory. There are 3 magazine sizes (Small, Medium, Large); you can put a smaller mag into a bigger Loadout slot but you can't place a bigger mag into a smaller slot.
- In order to fill a magazine, you need to drag your ammo onto the magazine icon. This will start to fill your magazine and will continue to fill until (1) the mag is full, (2) you are out of that ammunition type, or (3) you interrupt the process by moving around or by clicking on another item.
   - The bar underneath the magazine icon shows how full the mag is, and it takes a second to update as you fill your mag. When you hover over a mag, the tooltip will tell you how many rounds of each type are in it. If you've just refilled a mag, it also takes a second for the tooltip to update. **Don't worry about the 'Item quality' written on the tooltip**, it doesn't apply to magazines and has no effect. For faster bar/tooltip updates, hover over another item in your inventory or close -> reopen your inventory.
   - If you're trying to fill a specific magazine within a stack, click on the stack to show the individual magazines from that stack at the bottom-center of your inventory screen and drag ammo onto the magazine you want to fill.
   - You can add multiple types of ammo (FMJ, AP, HP, etc) to the same magazine. When you want to change ammunition type for your weapon, the ammo-switcher key/wheel will only show ammo types inside the magazines in your loadout. If a magazine has multiple ammo types inside of it, the ammo-switcher will classify the magazine as having the first type of ammo you filled it with.
- If you want to remove a magazine from a weapon without reloading the weapon, right-click the weapon icon in your inventory and select 'Eject Magazine'.

### Weapon Repairs and Weapon jam mechanics are changed by [Weapon Parts Overhaul](https://www.moddb.com/mods/stalker-anomaly/addons/weapon-parts-overhaul):
- In EFP your weapons will have two types of conditions.
   - The first type of weapon condition is your 'Overall Condition' (the condition that shows on your entire weapon in your inventory). Your Overall Condition is like the cleanliness of your gun. The better your overall condition, the slower the parts of your weapon wear down. **Overall Condition does not cause weapon jams.**
   - The second type of weapon condition is your 'Part Conditions'. Each part of your weapon has a separate condition bar, right-click your weapon and select 'details' to open a window that lists your part conditions. In EFP **your part conditions are what cause jams**. So this means that even if your overall condition is high, you will still jam if you have bad part conditions.
- It is important to keep your part conditions high by repairing them. Before you repair a part you first need to remove it from your weapon.
   - You can remove the parts from your weapon by taking it to a vice/workbench. Or you can remove most of the parts by right-clicking the weapon in your inventory and selecting the 'Field Strip' option. Field stripping the weapon removes all parts except for the barrel. You will need to go to a vice/workbench to remove the barrel.
   - You can repair parts yourself using tools like Ramrods and Files. Or you can take your parts to a mechanic to repair. **You cannot use the mechanic to repair your entire weapon at once!** If you ask your mechanic to repair your entire weapon then he will only improve the overall condition and the condition of your barrel. But he won't repair the other part conditions! To use a mechanic properly you need to remove the other parts from your weapon and ask your mechanic to repair each individual part.
   - You can drag parts that you have removed back onto your gun icon in your inventory. This will put the parts back into your weapon.
   - If you find weapons similar to the one you have as loot, you can use their parts to replace the parts in your own weapon. This is another way to keey your part conditions high.
- **Reloading like in vanilla will not clear your jams!** There are two types of jams, Normal Jams and Super Jams. Super Jams refer to double-feeds IRL.
   - If you get a normal jam, you can unjam by pressing your unjam key (set your unjam key in the keybinds menu of your settings).
   - If doing this does not clear your jam, then it means you have a super jam. This is more tricky, because you first need to eject your magazine before unjamming. To eject your magazine, open your inventory and right-click your weapon then select "Eject Magazine". Now you can close your inventory and press your unjam key to clear your jam. Make sure to reload your weapon
       - If you want to disable the superjam feature, press your Escape key while in-game then select the Mod Configuration Menu -> Weapon Parts Overhaul. Click the option to disable superjam.
       - You can lower the chance of jamming by pressing your Escape key while in-game then selecting the Mod Configuration Menu -> Weapon Parts Overhaul.
- **When you sell your weapon, the vendor now cares about part conditions as well as your overall condition**. So even if your overall condition is high, if any one of the parts in your weapon has poor condition then the vendor will not buy your weapon (it will appear in the trade screen as if your weapon condition was poor).
   - To disable the part condition requirement press your Escape key while in-game then select the Mod Configuration Menu -> Weapon Parts Overhaul. Set the slider for part condition trade to zero.
        
### We use [Grok's Ballistic Overhaul](https://www.moddb.com/mods/stalker-anomaly/addons/100-groks-ballistics-overhaul-eft-like) to change how ammunition works:
   - All ammunitions have an armor penetration stat, just like in vanilla. But Grok's Ballistic Overhaul changes the penetration values for ammo. For example **you can no longer rely on buckshot to take down armored enemies!**
       - When you hover your mouse over ammunition in your inventory, a tooltip will show you the armor penetration statistic. Armor penetration stat uses the Russian BR classification: BR1 - BR2 = penetrate light armors, BR3 - BR4 = penetrate medium armors, BR5 - BR6 = penetrate heavy armors.
   - Grok's Ballistic Overhaul also changes how penetration and damage against enemies works.
       - Enemies now have separate armor pools for each of their body parts. If you want to damage an enemy, you need to either wear down the armor of a body part (by continuing to fire at the body part with non-penetrating ammo) or you can bypass their armor by firing penetrating ammo (see the BR values written above). Since each body part has its own armor pool, it is best if you focus your fire at a specific body part.
vanilla ammo But in EFPAmmo type is now extremely important against armor. Bullets need to break an NPC's armor before you deal damage to them.
   - Bullets can still cause some concussion damage that staggers enemies, but it is nerfed heavily. Also keep in mind that an enemy's legs will usually have less armor than the rest of their body parts.

### Crafting Changes:
   - Ammo crafting has been changed by [Ammo Maker](https://www.moddb.com/mods/stalker-anomaly/addons/ammo-maker-200-boxe).
       - You can only craft ammo if you have the correct caliber bullet and casing, as well as gunpowder and the correct type of primer. It's a good idea to disassemble your old ammunition instead of selling it if you don't intend to use it.
   - Recipes are no longer dropped or sold because all recipes are available from the start. However, finding the proper components to craft high-tier items will be difficult.
   - If you have a toolkit in your inventory, you can use the toolkit directly without needing a workbench; 'Right-Click -> Use' on a toolkit to open up the workbench menu just like if you were using an actual workbench.
   - Workbenches not come with their own crafting kits, meaning you will no longer need to spend a crafting kit each time you want to craft.

### We use the [Outfits Affect Movement Speed](https://www.moddb.com/mods/stalker-anomaly/addons/outfits-affect-movespeed-update-5) mod:
   - Your outfit's weight now affects your movement speed. Lighter armors can get speed boosts. Heavier armors can get speed penalties. You will no longer be an Olympic sprinter while wearing heavy armor. Instead you will be slower and tankier.

### We use the [Powered Exoskeletons](https://www.moddb.com/mods/stalker-anomaly/addons/exo-u5) mod:
- This means that your exoskeletons will require Power Supply Units (backpacks) in order to move normally. The power from these Power Supply Units will drain as you move, and sprinting drains charge quickly.
   - These Power Supply Units are charged by Military Battery Units, in the same way that your electronic devices are charged by regular batteries. To charge your Power Supply unit, open your inventory and drag a Military Battery Unit on top of its icon.
   - You can buy Military Battery Units from some traders, but they are going to be rare and very expensive. Instead you can kill enemies who are wearing exoskeletons for their Military Battery Units. This gives you new incentive to hunt down powerful enemies.
- If you are out of power while wearing an exoskeleton, you will be extremely slow. You can bind a key to check how much power your Power Supply Unit has left in your keybinds settings.
- Overall, this game mechanic means your non-exoskeleton armors will still be very useful, because they are faster and don't require charge.

### We use the [Sorting Plus](https://www.moddb.com/mods/stalker-anomaly/addons/sorting-plus) mod:
   - This will automatically group items in your inventory screen by category. I have also included a personal preset for inventory sorting.
       - In my preset, I moved medical items, explosives, and ammunition to the top of the inventory because they are important in combat situations, and you will not have to spend time searching for these items.
       - Weapons and outfits are placed in the middle of your inventory because many will simply be things you will sell, not use, so they shouldn't clutter the top of your inventory screen.
   - You can 'favorite' items in your inventory by hovering over an item and pressing 'K'. This will move the item to the top of the inventory starting the next time you open your inventory. If there's a weapon, outfit, or attachment etc that you think you'll use in combat, favorite it using 'K' so that it stays at the very top of your inventory while the rest stay out of your way.
   - You can also mark an item as junk by hovering over it and pressing 'J'. This will move that item to the bottom of your inventory, and the game will automatically place those junk items in the "Sell" window the next time you enter the trade screen.
       - The game will also remember which items you've marked as junk, and these items will automatically be marked as junk the next time you pick them up.
   - Don't forget the vanilla feature wher you can use your number keys '1-8' while in your inventory to quickly filter by item type (weapon, outfit, food, etc). Look at the bottom-center of your inventory/trade screen for the filter symbols.