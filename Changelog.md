# Seafoam's Dyeable Blocks v1.4.0  
Added the Dye Sponge, plus a set of new dyeable blocks!  
  
**New Blocks!**  
- Added *Dyed Stripped Log*.  
- Added *Dyed Stripped Wood*.  

**New Items**  
- Added the *Dye Sponge*!  
    - Interact with a dyed block with a Dye Sponge in hand to return it to it's original block!  

**Changes**
- The mod now comes in a combined jar that works for both Fabric and Forge!
    - Fabric API is a required dependency on Fabric!

**Bugfixes**  
- Fixed a bug on Forge where dyed blocks would not have their original blocks assigned correctly.  

# Version v1.3.0 - So Many New Blocks!
Added a huge amount of new dyeable blocks, as well as a new tier of paintbrush!  
  
**New Blocks!**  
- Added *Dyed Carpet*.  
- Added *Dyed Iron Bars*.  
- Added *Dyed Stained Glass* and *Dyed Stained Glass Pane*.  
- Added Stairs and Slabs for the following blocks:  
    - *Dyed Concrete*  
	- *Dyed Wool*  
	- *Dyed Terracotta*  
	- *Dyed Planks*  
	- *Dyed Bricks*  
- For blocks that don't normally have stairs and slabs, craft them by using any type of their block in the respective shaped recipe!  

**New Items**  
- Added *Netherite Paintbrush*!  
    - Upgrade a *Paintbrush* in a *Smithing Table* with a *Netherite Ingot* to upgrade it.  
	- Shift and right click on any block to pick its color!  
	- If the block isn't a dyed block, it'll pick the normal block's map color instead!  

**Changes**  
- Changed dyed blocks to drop the block that was initially dyed instead of the block itself.  
    - For example, if you dyed *Oak Planks* and *Spruce Planks*, each one should drop whatever block it was initially.  
- All paintbrushes can now be repaired with *Color Essence*.  
    - Normal *Paintbrush* durability reduced to 256.  
- Adjusted *Dyed Bricks* to not color the grout between the bricks.  
- Adjusted tooltips on the paintbrushes.  
- Updated the icon image.  
  
**Bugfixes**  
- Fixed a bug where dyed terracotta wasn't mined faster with a pickaxe.  
- Fixed a bug where dyed blocks in the inventory wouldn't show their color formatted correctly.  

# Version 1.2.0 - Now Vanilla+
Adjusted the mod to have a more Vanilla+ style of gameplay, and added in a new dyeable block!

**Changes**
- Added **Dyed Terracotta**! (List of [Supported Blocks](https://github.com/SeafoamWolf/SeafoamsDyeableBlocks/wiki/Supported-Blocks))
- Renamed Dyeable Paintbrush to [Paintbrush](https://github.com/SeafoamWolf/SeafoamsDyeableBlocks/wiki/Paintbrush).
- Dyed blocks are no longer crafted!
	- Just use a [Paintbrush](https://github.com/SeafoamWolf/SeafoamsDyeableBlocks/wiki/Paintbrush) on one of the dyed block's vanilla variant to dye it in the world!
	- For blocks that can already be dyed in vanilla, a [Paintbrush](https://github.com/SeafoamWolf/SeafoamsDyeableBlocks/wiki/Paintbrush) can be used on any color of it.
	- This was done in another effort to make the mod more vanilla-like.
- Adjusted [Color Essence](https://github.com/SeafoamWolf/SeafoamsDyeableBlocks/wiki/Color-Essence).
    - Item is now consumed on crafting, and is now only used in crafting a [Paintbrush](https://github.com/SeafoamWolf/SeafoamsDyeableBlocks/wiki/Paintbrush).
    - Adjusted recipe to use an **Iron Ingot** instead of a **Diamond**.
    - Removed **Master Color Essence**.
- Updated the icon image.

**Bugfixes**
- Using a *Paintbrush* while in Creative Mode no longer damages it.
- Fixed a forge-exclusive bug that made the creative tab text not show correctly.

# Version 1.1.0 - Tweaks for Simplicity
*The goal of this update was to tweak things that were irritating, create better textures, and fix bugs.*

**Changes**
- Replaced Dynamic Dye with a [Dyeable Paintbrush](https://github.com/SeafoamWolf/SeafoamsDyeableBlocks/wiki/Paintbrush).
   - Complete with custom sprite for a better appearance.
- Removed Monochrome, Warm, and Cool Dyes.
   - They complicated the recipes too much.
- Hid vanilla's "Dyed" message on tooltips.
- Adjusted tooltip wording to be more concise.

**Recipes**
- [Dyeable Paintbrush](https://github.com/SeafoamWolf/SeafoamsDyeableBlocks/wiki/Paintbrush)
   - Shaped recipe, starting from the bottom, create a tower of a **Stick**, [Color Essence](https://github.com/SeafoamWolf/SeafoamsDyeableBlocks/wiki/Color-Essence), and a **Feather**.
- [Color Essence](https://github.com/SeafoamWolf/SeafoamsDyeableBlocks/wiki/Color-Essence)
   - Shapeless recipe, put **Red Dye**, **Blue Dye**, **Green Dye**, and a **Diamond** in a crafting table

**Bugfixes**
- Fixed a bug where small hex values would not appear with a full 6 characters
- Fixed a Forge-exclusive bug preventing [Color Essence](https://github.com/SeafoamWolf/SeafoamsDyeableBlocks/wiki/Color-Essence) from taking damage when crafting, instead consuming it every time