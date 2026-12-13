# Changelog

## [1.03](https://github.com/PeCOS2k5/Gothic2GoldVR/releases/tag/v1.03) · 2026-12-13

### Dialogue and interface

- **NPC dialogue.** The cancel grip no longer forces a conversation to end. Press the interact trigger to advance the current spoken line. Choose the NPC's exit option to leave the conversation. The cancel grip still works in trade, chest and workshop interfaces.
- **VR menus and subtitles.** Dialogue, inventory and pause panels stay where they opened as you look around. Subtitles sit lower, and switching between speech and response choices keeps the same viewing direction.
- **Localized names.** NPC and object labels use the font loaded by the game. The radial menu also uses the game font for localized item names, including Cyrillic.
- **In-game messages.** Journal updates, experience gains, level-ups and warnings appear in the language of the game. Compact text wraps across lines to keep the centre of your view clear.

### Archolos

- **Cooking.** Recipe descriptions draw over the panel background. Dish names have extra room on the left from the first time you open the list.
- **Writing desks and workshops.** The cancel grip briefly waits for the script to populate the exit choices.
- **Chests.** The mod checks for a leftover transfer panel after you leave a chest so it cannot cover the next loot or trade window.
- **Teleportation.** The headset shows feedback from the shared teleportation rune, including warnings about low mana or distance from a magic circle.

### Movement and controller input

- **Acrobatics.** Your VR body uses the regular jump animation while the game retains the extra jump distance from Acrobatics.
- **Swing detection.** A swing also requires the controller to move 20% of the configured swing distance, with a minimum of 10 cm and a maximum of 30 cm. Small wrist movements no longer accumulate toward this requirement.
- **VR gestures.** Thrust detection now uses controller movement and tolerates small changes in orientation during vertical gestures.

### Launcher and runtime

- **Version and settings.** The title bar shows the installed version. The game reads live settings from the launcher's configuration file. Release and press a newly assigned button to activate it after remapping.
- **OpenXR and SteamVR.** The mod attempts to reconnect after an OpenXR session loss. The launcher handles multiple SteamVR runtime paths and skips invalid entries.

[Earlier releases](https://github.com/PeCOS2k5/Gothic2GoldVR/releases)
