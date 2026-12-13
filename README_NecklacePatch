# Necklace Patch

The Necklace Patch enables the previously unused necklace treasure type (ID = 6) and adds three optional visual variants: red, green and purple.

## Installation

### Crazy Hook 1.4.5.4 and newer

1. Extract the ZIP into the game's `Plugins` folder.
2. Copy the included `Assets` folder into the game's root directory (the same folder containing the game executable).

This will install the three additional variants into the appropriate `GAME` and `STATES` folders.

### Crazy Hook versions prior to 1.4.5.4 (deprecated)

These versions do not have a `Plugins` folder, so the patch must be loaded manually:

1. Place `CANecklacePatch.lua` in the same folder as the game executable.
2. Open `CrazyHook.lua`.
3. Add the following line at the bottom of the file:

```lua
require("CANecklacePatch")
```

The patch will then work in the same way as it does on newer versions.

## For Custom Level Creators

The patch exposes a global variable named `IsNecklacePatchInstalled`. You can use this variable to check whether the player already has the patch installed.

If your level requires the patch, create a `main.lua` file in the level's logic folder and add the following code:

```lua
if IsNecklacePatchInstalled then
    return
else
    require("Custom/MAP_NAME/LOGICS/CANecklacePatch")
end
```

This prevents conflicts with an already installed version of the patch. If the player does not have it installed, the level will load it for the current game session. The patch will remain active until the game is closed.

To use the additional variants in your custom level, make sure their corresponding images are present in `CUSTOM_IMAGES_TREASURE_NECKLACE_*`.

**Note:** Loading the patch through a custom level does not modify the end-level shower animation. That animation will continue to use the vanilla necklace sprite.

## Using the New Variants

Dropped necklaces (treasure ID = 6) are automatically assigned random sprites from the available necklace variants. The three additional variants do not have separate treasure IDs.

The level editor can access the three new variants through the `GAME` folder, allowing you to place them directly using WapMap.

For example, create a `TreasurePowerup` and assign it the `GAME_TREASURE_NECKLACE_RED` image. It will count as a regular necklace when collected.

## Important Notes

- If the patch is installed, but some or all of the additional variants are missing, the missing sprites will fall back to the vanilla necklace sprite.
- If the patch is not installed, custom-level treasures using the additional variant images will not resolve correctly and will not have pickup behavior. Make sure your level loads the patch when necessary.
- The additional variants are optional for players who only want the necklace treasure functionality; the patch also works with the vanilla assets.
