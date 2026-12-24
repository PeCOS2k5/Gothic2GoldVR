<p align="center">
  <img src="assets/gothic-ii-vr-cover.png" alt="Gothic II: Night of the Raven VR cover featuring a raven at a moonlit harbor" width="850">
</p>

# Gothic II Gold VR

Gothic II Gold VR is a PC VR mod by **PeCOS2k5**. It renders Gothic II in native stereo 3D with head tracking and tracked motion controllers. It brings the original campaigns into VR, including their quests, dialogue, combat and progression.

**[Download the official Windows installer](https://github.com/PeCOS2k5/Gothic2GoldVR/releases/latest)** · [Changelog](CHANGELOG.md) · [Report a bug](https://github.com/PeCOS2k5/Gothic2GoldVR/issues) · [Support the project on Ko-fi](https://ko-fi.com/pecos2k5)

## Campaigns

**Archolos 2.0 VR is still a BETA release.** Moving from Archolos 1.x to 2.0 requires a new game. Use **Upgrade to 2.0** in the launcher to keep a backup of your existing VR copy.

| Campaign | What you need |
| --- | --- |
| **Gothic II: Night of the Raven** | A local installation of Gothic II Gold Edition. |
| **Gothic II Classic** | Gothic II Gold with the Classic add-on. The launcher checks for the Classic files. |
| **The Chronicles of Myrtana: Archolos** | A separate Archolos installation. English AI voice-over is optional and can be imported from **Mods**. |

[Gothic II Gold on Steam](https://store.steampowered.com/app/39510/) · [Gothic II Gold on GOG](https://www.gog.com/en/game/gothic_2_gold_edition) · [Archolos on Steam](https://store.steampowered.com/app/1467450/) · [Archolos on GOG](https://www.gog.com/en/game/the_chronicles_of_myrtana_archolos)

## Features

In **Combat**, adjust **Minimum grip travel for swings (cm)** separately from blade travel and speed. A shorter blade may also need a lower swing distance and speed. In the Archolos 2.0 inventory, move the turning stick left or right to switch categories.

- Native stereo 3D with six degrees of freedom for the headset and both controllers.
- Motion-controlled melee, two-handed support grips, bow draw, crossbow aiming, and hand-aimed magic.
- In-headset inventory, journal, dialogue, shops, radial shortcuts, chapter cards, and video playback.
- Smooth or snap turning, walking camera stabilization, a motion vignette, hand calibration, adjustable UI scale and remappable buttons.
- Optional campaign-specific mods in the launcher and an optional PC recording preview for OBS.

## Requirements

- Windows 10 or 11 (64-bit), a PC VR headset, and two tracked controllers. The game uses a 32-bit OpenXR runtime.
- A GPU that supports Direct3D 11 and a CPU with AVX2, required by the supported GD3D11 renderer. Allow enough disk space for a separate copy of each game you prepare.
- An internet connection for the first setup. Setup downloads, verifies, and installs **Union Primary Universal**, **Union 1.0m**, and **GD3D11 17.8 rev. SK9** where needed. [Union downloads](https://worldofplayers.ru/threads/40376/) · [GD3D11 SK9 release](https://github.com/SaiyansKing/GD3D11/releases/tag/v17.8-rev%27SK9)
- A compatible OpenXR runtime. Choose **Virtual Desktop (VDXR)**, **SteamVR**, or **Quest Link / Air Link (SteamVR)** in the launcher. Connect your headset before launching. The Quest Link option uses SteamVR as the OpenXR runtime.

The reference controllers are Meta Quest 3 Touch Plus. The launcher has an OpenXR button mapper for other controllers. Available buttons and axes depend on the controller and runtime.

## Installation

1. Install Gothic II Gold or Archolos through Steam or GOG. Then download and run the Windows installer from the [latest release](https://github.com/PeCOS2k5/Gothic2GoldVR/releases/latest) and choose a destination with room for the VR copies.
2. Click **Install**. Setup detects the installed games, creates their VR copies in `Games`, and downloads and installs the required patches. Approve the Windows prompt for Union if shown. If detection misses your game, use **Locate installed game** to select its folder containing `Data` and `system`.
3. When the launcher opens, select your campaign and **VR Runtime**, then click **Save and Launch**. In the game, look straight ahead and click the **left thumbstick** to recenter.

The original games and their saves stay in place. If you install another campaign later, select it in the launcher and choose **Setup → Prepare VR copy** to copy it and install its requirements. **Repair VR copy** backs up an incomplete copy and transfers its VR saves. Updating or uninstalling the launcher keeps its game copies, settings, and saves. The **Mods** page includes download links for the optional add-ons.

### Upgrade from 1.0, 1.01, 1.02 or 1.03

Close the game and launcher. Run the [1.04 installer](https://github.com/PeCOS2k5/Gothic2GoldVR/releases/tag/v1.04) and select your existing Gothic II VR folder containing `Program` and `Games`. Open the launcher, select your campaign and click **Save and Launch**. The update preserves VR game copies, saves, optional mods, settings and hand calibration. Check the launcher title bar for **v1.04**.

## Default Meta Quest 3 controls

![Diagram of the default Meta Quest 3 Touch Plus controller bindings](assets/quest-touch-controls.png)

Controller illustrations from [Meta Quest Hardware Art](https://developers.meta.com/vr/downloads/package/oculus-controller-art/).

| Input | Default action |
| --- | --- |
| Left thumbstick | Move and strafe. Navigate dialogue, inventory, and menus. |
| Left thumbstick click | Recenter the VR view. |
| Left Menu button | Open the game menu or go back. Left primary (X) is the fallback on profiles without a left Menu input. |
| Y | Open or close inventory. |
| Left trigger, double tap | Use a health potion from inventory. |
| Left grip | Support a two-handed melee weapon or crossbow. |
| Right thumbstick, left/right | Turn. With the radial open, tilt the stick to select a slot. |
| Right thumbstick, up/down | Jump or toggle sneak. While swimming, hold up to surface or down to dive. |
| Right thumbstick click | Open or close the radial. |
| B | Draw or sheathe the weapon. In the radial, change pages. In the loot view, take all. |
| Right trigger | Interact, confirm, or use the equipped ranged weapon or spell. With a bow, hold to grab the string and release to shoot. Also skips the current spoken line. |
| Right grip | Block in melee, cancel trade, leave a chest or go back in a menu. In a video, skip playback. |
| Right grip, double tap | Exit an active animal transformation. |

During NPC conversations, use the right trigger to skip the current line or confirm a choice. Select the conversation's exit option to leave. The cancel grip no longer ends conversations. Left-handed mode mirrors the controls.

## Archolos 2.0 VR guide

**Archolos 2.0 VR is still a BETA release.** This applies to Mod of the Decade. The VR launcher also supports Night of the Raven and Gothic II Classic.

### Installing or upgrading Archolos

1. Install The Chronicles of Myrtana: Archolos separately through Steam or GOG. Launch Gothic II VR, select **Chronicles of Myrtana: Archolos** and open **Setup**.
2. For a first installation, choose **Prepare VR copy** if Setup has not already created one. If you have an Archolos 1.x VR copy, update the original game to 2.0 first, then choose **Upgrade to 2.0**. Leave enough free space for another full copy.
3. **Start a new game when moving from Archolos 1.x to 2.0.** The launcher keeps the old VR copy as a backup. Version 2.0 uses a separate save folder. Updating the VR mod alone on an existing 2.0 playthrough does not require restarting.
4. Choose your **VR Runtime** and click **Save and Launch**. Check **Setup** for the detected Archolos version. At launch the VR mod checks the local game installation for compatible newer 2.0.x patches in the same language.

### Open the Archolos wheel

Click the **right stick**, press **B twice**, tilt the right stick toward an action and squeeze the **right trigger**. In left-handed mode, click the **left stick**, press **Y twice**, tilt the left stick and squeeze the **left trigger**. The highlighted action stays selected when you release the stick. Use the grip on that hand to cancel.

The wheel opens on **Quick slots**. One page press takes you to **Actions** for Inventory, Character, Journal, Map, Magic, Main menu, Quicksave, Recenter, Calibrate hands and Torch. The second press opens **Archolos**. A **Mods** page follows when supported optional plugins are available.

- **Summon attack** orders your active summon to attack the target selected by the game. If nothing happens, check that you have a summon and a valid target.
- **Toggle passive** switches your summon's passive behaviour on or off.
- **Dismiss summon** requires holding the confirm trigger for **0.8 seconds** while that sector is selected. Release early to cancel.
- **Toggle acrobatics** turns the learned ability on or off. You must learn it in the game first.
- **Toggle scenery** shows or hides additional scenery.

### Quest Touch controls

These are the default bindings. If you remap buttons, use the actions shown in **Controls** in your launcher.

| Action | Right-handed | Left-handed |
| --- | --- | --- |
| Move, navigate lists and choose dialogue answers | Left stick | Right stick |
| Turn or select a wheel sector | Right stick | Left stick |
| Open or close the wheel | Click right stick | Click left stick |
| Change wheel page | B | Y |
| Confirm, interact or advance a spoken line | Right trigger | Left trigger |
| Back or cancel | Right grip | Left grip |
| Open or close inventory | Y | B |
| Change personal inventory category | Right stick left/right | Left stick left/right |
| Change crafting tab | Left stick left/right | Right stick left/right |
| Take all in a loot window | B | Y |
| Recenter your view | Click left stick | Click right stick |
| Draw or sheathe weapon | B | Y |
| Jump or toggle sneak | Right stick up or down | Left stick up or down |
| Surface or dive while swimming | Hold right stick up or down | Hold left stick up or down |
| Block in melee | Right grip | Left grip |
| Support a two-handed weapon or crossbow | Left grip | Right grip |
| Use a health potion | Double-tap left trigger | Double-tap right trigger |
| Draw a bowstring and shoot | Hold and release right trigger | Hold and release left trigger |
| Cast an equipped spell | Right trigger | Left trigger |
| Leave animal form | Double-tap right grip | Double-tap left grip |

### Inventory, workshops and quests

- **Inventory.** Use the movement stick to browse items. Flick the turning stick sideways once per category and let it return to centre. The selected category name appears in the headset. Trading and container transfers keep their usual controls.
- **Crafting.** In a workshop with tabs, tilt the movement stick sideways to switch tabs and up or down to highlight a recipe. Confirm with the trigger. Use Back to leave a workshop, writing desk or chest.
- **Conversations and map.** Confirm advances the current line or selects a highlighted reply. Choose the NPC's exit option to end the conversation. On the Archolos map, Confirm closes the map.
- **Text entry.** When a quest asks you to type an answer, choose the text entry option. Move across the virtual keyboard with the movement stick and press Confirm for each key. **Space** inserts a space, **Del** removes the last character, **OK** submits and Back cancels. The keyboard supports basic Latin letters, digits and a period.
- **Summons and arena.** With the summon interface enabled, your summon's health appears above mana. Overheal appears above health. During a tournament, look at the top corners for fighter health and press Confirm to cheer when the quest allows it.
- **Transformations.** Animal form uses a third-person view. Double-tap Back to return to human form.
- **Teleportation.** The game still checks where you can use teleportation runes. Watch for an in-headset message if the rune does not activate.

### Tuning short weapons

Open **Combat → Minimum grip travel for swings (cm)**. This measures how far your controller moves away from its starting point during a swing. Rotating your wrist in place does not count. The slider covers **1–30 cm** and applies to one-handed and two-handed swings. Stabs use separate settings.

For a short knife, try **5 cm** of grip travel first. If hits still require a wide arc, reduce **Minimum swing distance**. If only very fast strikes register, reduce **Minimum one-handed swing speed**. Adjust one setting at a time and click **Save and Launch**. Raising grip travel helps prevent accidental hits from small wrist movements.

## Troubleshooting and bug reports

- **Campaign unavailable** — select it in the launcher and check **Setup** for the missing game files or requirements. Prepare or repair the VR copy before launching.
- **Game starts without VR** — check the selected runtime, verify that the headset is connected, and launch the game from **Gothic II VR**. With Quest Link, start SteamVR and select **Quest Link / Air Link (SteamVR)**.
- **An optional mod causes a crash** — disable it in **Mods** and check whether the same save and action still reproduce the crash.
- **Reporting an issue** — include the version, campaign, store edition, headset/controllers, runtime, optional mods, and the steps to reproduce it. Attach `WorldStereoProbe.log` from that VR copy's `system` folder if it helps diagnose the problem. [Open an issue](https://github.com/PeCOS2k5/Gothic2GoldVR/issues/new)

## Credits and official distribution

**Gothic II Gold VR** was created and is maintained by **PeCOS2k5**. Gothic II and Night of the Raven belong to their respective rights holders. Archolos is the work of The Chronicles of Myrtana Team. Thanks to the authors of Union, GD3D11, OpenXR and the optional plugins.

This repository is the official download page for the mod. The Windows installer is listed under **Assets** on the latest release. The project source is private. The installer includes notices for the OpenXR loader.

Copyright © 2026 PeCOS2k5. All rights reserved for Gothic II Gold VR code and original project assets, subject to applicable law and third-party licenses. Please link here when sharing the project. Rehosting or distributing modified builds, or presenting them as your own work or as official releases, requires permission from the maintainer.
