# CAFTA
### Captain Claw Advanced Tweaks and Features

CAFTA Addon is a comprehensive plugin for Captain Claw that introduces a variety of quality-of-life improvements, gameplay patches, visual enhancements and customization options. It aims to expand the original game while providing players and custom level creators with additional tools and flexibility.

## Features

CAFTA Addon currently includes the following features:

### Visual Enhancements
- **Enemy Health Bars:** Displays health bars above enemies, with additional information and configurable appearance.
- **Custom Boss Bars:** Provides a dedicated health bar for bosses.
- **Darkness Mode:** An alternative lighting mode used in CAFTA Part 7. Currently a work in progress.
- **Resolution Changer:** Allows changing the game's resolution through the custom menu.

### Map and Navigation
- **Minimap:** Displays surrounding tiles, enemies, platforms and other relevant level elements.
- **Full Map:** Displays a snapshot of the current level, including checkpoints, super checkpoints and special powerups.

### Gameplay and Camera
- **Improved Camera:** Replaces the original rigid camera behavior with a smoother catch-up system, featuring configurable lookahead and real-time smoothing.
- **Difficulty:** A dedicated configuration section for future difficulty-related functionality. Currently not implemented.
- **Lift Patch:** Disables the key combination required to use lifts.
- **Life Loss Prevention:** Prevents losing lives upon death, including deaths caused by death tiles. (doesn't count as a major cheat)
- **Idle Voice Patch:** Introduces a configurable chance for Claw's idle voice lines to play, instead of guaranteeing them with every eligible idle animation.
- **Necklace Patch:** Overhauls the treasure collection system to account for the previously unused necklace treasure type.

### Customization
- **Custom Options Menu:** Provides access to the plugin's settings and features.
- **Keybind Configuration:** Allows configuring controls, including custom keybinds used by CAFTA levels. The mouse scroll wheel can also be assigned to weapon switching.
- **Debug Console:** Provides access to a Windows console for debugging and diagnostic output.
- **Update Checker:** Checks GitHub for newer plugin versions and notifies the user when an update is available.

## Requirements

- Captain Claw.
- Crazy Hook version **1.4.5.4** or newer.

## Installation

1. Download the latest CAFTA release.
2. Extract the contents of the ZIP archive into the game's `Plugins` folder.
3. Make sure the original folder structure is preserved.
4. Launch the game.

### Necklace Variants (Optional)

The Necklace Patch works without any additional assets. However, three additional necklace variants are included in the release:

- Green
- Red
- Purple

To install these variants:

1. Locate the `Assets` folder included in the ZIP archive.
2. Cut or copy this folder.
3. Move it into the same directory as the game's executable.

The assets will automatically be placed into the appropriate directories:

- `GAME/TREASURE/NECKLACE`
- `STATES/BOOTY/TREASURE/NECKLACE`

With these variants installed, dropped necklaces and necklaces displayed during the treasure tally screen can use different appearances.

### Custom Level Creators

The Necklace Patch includes a separate installation and usage guide for custom level creators.

If you intend to use the necklace treasure type in your own levels, including its additional variants, consult the `README_Necklace.txt` file included in the release.

## Configuration

CAFTA Addon includes an in-game options menu where supported features can be enabled, disabled and customized.

The menu provides separate sections for graphics, camera, difficulty, keybinds and gameplay patches.

The menu shortcut can be configured through the Keybinds section. The default shortcut is `ALT + F1`.

Some patches modify executable code and may require a game restart to apply changes. Individual settings indicate when this is necessary.

## Updates

CAFTA includes an automatic update checker that checks the project's GitHub repository when levels are started.

If a newer version is available, a notification will appear with an option to open the corresponding GitHub release page.

An internet connection is required for update checks.

## Troubleshooting and Bug Reports

If you encounter bugs, unexpected behavior or compatibility issues, please report them through the repository's [Issues](https://github.com/Frosty-Lumberjack/CAFTA/issues) page or over Captain Claw's [Discord](https://discord.com/invite/eERu5uF) server.

When reporting a problem, include:
- Your Captain Claw and Crazy Hook versions.
- The CAFTA Addon version you are using.
- A description of the issue and the steps required to reproduce it.
- Relevant console output or error messages, if available.

## Known Issues

There is currently an issue on Crazy Hook 1.4.5.4 where custom levels that have a '-' character in their name won't be saved properly in `CustomSaves.lua` and throw an error when opening the custom level menu; this includes all CAFTA maps. To fix this, open `Assets/GAME/MODULES/lua_utils.lua` and replace the `GEN.EscapeMagicChars` function with this one:

```lua
GEN.EscapeMagicChars = function(str)
    return (str:gsub("([%%^$()%*+%-%?%.%[%]])", "%%%1"))
end
```

I would also suggest adding:
```lua
	collectgarbage("collect")
	collectgarbage("collect")
```
inside `CrazyHook.lua`, at the bottom of the `_ch_reset` function (right after the line `mdl_exe.Camera[0] = nil`). From my testing, this fixes some of the native exception errors caused by opening and exiting a custom level with custom logics. This forces the garbage collection to clear everything that isn't needed and avoid missing references from being accessed (the native exception errors).

## Credits

CAFTA is developed and maintained by Frosty-Lumberjack.

