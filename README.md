<p align="center"><img src="icon.png" width="96" alt="Suikoden V Native icon: a golden sun"></p>

# Suikoden V Native

Play **Suikoden V** (PS2) as a native Windows program, made on your own PC from **your own disc**. No game files are shared here: the download holds only source code and scripts, and the build turns your disc image into the program. It is built on [ps2-native-recomp](https://github.com/exoteric33/ps2-native-recomp) by exoteric33, with a launcher and fixes for this game.

<p align="center">
  <img src="images/launcher-disc.png" width="440" alt="The launcher's Disc page: the disc's region, the disc folder, and the Build for this disc button">
  &nbsp;
  <img src="images/launcher-picture.png" width="440" alt="The launcher's Picture page: 16:9 or 4:3, window or full screen, inner resolution and picture look">
</p>

## Download

**[⬇ Latest release](https://github.com/Ozmao/SuikodenV-Native-releases/releases/latest)**

Download `SuikodenV-Native-<version>.zip` (about 5 MB: source code, scripts and the setup program, no game files).

- You need Windows 10 or 11 (64-bit), a graphics card with Direct3D 12 or Vulkan, about 8 GB of free space and **your own copy of the game** as a disc image.
- Unzip it to a short folder path, such as `D:\Games`. You get a folder `SuikodenV-Native-<version>`. Choose its place before the first build: moving the folder afterwards has not been tested.
- Run `Setup Suikoden V.exe`. It downloads the build tools (about 300 MB, about 1 GB once unpacked, from their official release pages) into the folder's `tools\portable` and builds the launcher. Nothing is installed on your system. The setup program is not signed, so Windows may warn about it: choose **More info → Run anyway** (or **Run**).
- Start `Suikoden V Launcher.exe`, put your disc image in `Discs\US`, `Discs\EU` or `Discs\Asia`, and press **Build for this disc** on the Disc page. The first build takes a long time.
- **It updates itself.** The launcher asks GitHub for a newer release when it starts, and the button on the About page lights up as **Update to ...** when one is out. Nothing is downloaded until you press it. Your memory cards, settings and disc images stay as they are.

Step by step, with every page of the launcher: **[HOW-TO.md](HOW-TO.md)**.

## What you get

- **16:9 widescreen** by default, with the menus, text boxes and the war board fixed for 16:9. The original 4:3 picture is one click away.
- **Up to 4× the PS2 resolution** (8× with the PCSX2 renderer), 60 fps, several picture looks, window or full screen.
- **Memory card saves**, plus quick save and quick load (F5 / F8) at any moment.
- **Your own controls:** keyboard, mouse and gamepad, a controller test, and your own button layout.
- **Your own picture** as the launcher's background.
- **A quick menu in the game** (F1, or the Guide button or Select + Start on a controller): resolution, picture look, widescreen, keys, volume, reverb and more without leaving the game.
- **Cheats** on the launcher's Cheats page or in the F1 menu: experience, potch and SP multipliers, items that never run out, big stacks, Viki early, the Blinking Mirror once your castle is taken, and your own codes. The built-in cheats are for the US disc.
- **A randomizer** on the launcher's Randomizer page: pick a seed and shuffle what chests hold, enemy drops, enemy strength, prices, spell power, and your people's stats, magic talent, skills, weapons and rune slots. The same seed gives the same game, so two players can race the same shuffle. For the US disc.
- **Loading ahead:** at launch the game loads its data into memory in the background, so there are fewer load hitches while you play. On by default; switch it off on the launcher's Game page.
- **A problem report** on F9: a picture, the log and the machine's state, to help find bugs.
- **Experimental: AI upscaling** of the game's textures with Real-ESRGAN, downloaded only when you ask for it. The textures come straight from your disc, and the upscaled ones load in the background while you play.

## Regions

| Disc | Serial | State |
|---|---|---|
| North America | SLUS-21291 | Played from start to the true ending. Widescreen, menu fix and war-board fix work. |
| Europe (PAL) | SLES-54087 | Builds in 16:9 and 4:3. 16:9 was checked from the start up to Sol-Falena (films, menus, field) with PCSX2's patch; the launcher's own patch, new in 0.5.0, gave the same picture on the start screen, but has not been played further. Not played through; the war board in 16:9 is untested. |
| Asia / Japan | | Not tested yet. |

16:9 uses the launcher's own widescreen patches for the North American and the European disc, which come with the download. For another disc the launcher can look for a patch on PCSX2's patch list, only when you ask.

## Known issues

- In 16:9 the opening scenes on the ship, up to the arrival at Sol-Falena, show as a 4:3 picture with black sides, on the North American and the European disc alike. The picture is not stretched. Seen so far only on the ship.

## A closer look

**Controls.** Press a button on your controller to give it a new job; a button that is already taken swaps places. The controller test shows what the game receives.

<p align="center"><img src="images/launcher-controls.png" width="760" alt="The launcher's Controls page: the controller test with a controller holding a few buttons, and the list of controller buttons to change"></p>

**AI upscaling.** Get the textures from your disc in about a minute, upscale them, then play with them. You no longer have to play through the game first to collect them. The upscaler is a separate download of about 43 MB, fetched only when you press the button.

<p align="center"><img src="images/launcher-upscaling.png" width="760" alt="The launcher's Upscaling page: getting the textures from your disc, saving them while you play, and the upscaler's style and size"></p>

<sub>The screenshots show the launcher before a disc was added. Its pictures are its own art, not from the game.</sub>

## Credits and thanks

- **Konami and the original developers of Suikoden V**, for a great game to build on.
- [ps2-native-recomp](https://github.com/exoteric33/ps2-native-recomp) by **exoteric33** and contributors, which started as [ps2-web-recomp](https://github.com/snuri00/ps2-web-recomp) by **Samir Nuri** (MIT).
- [PCSX2](https://github.com/PCSX2/pcsx2) by the **PCSX2 Dev Team** (GPL-3.0), for the graphics code of the PCSX2 renderer.
- The widescreen patches on [PCSX2's patch list](https://github.com/PCSX2/pcsx2_patches): **nemesis2000** (North American disc), **El_Patas** and **sergx12** (European disc), used up to version 0.4.0. Since 0.5.0 the launcher has its own patches, written for this project.
- [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) by **Xintao Wang** (models, BSD 3-clause) and [Real-ESRGAN ncnn Vulkan](https://github.com/xinntao/Real-ESRGAN-ncnn-vulkan) (MIT), which includes realsr-ncnn-vulkan by **nihui** (MIT).
- Smaller parts: puff by **Mark Adler** (zlib), MPEG tables from Play! by **Jean-Philip Desjardins** (BSD 2-clause), the CHD format after MAME by **Aaron Giles** and MAMEdev (BSD 3-clause), and the memory card format after mymc by **Ross Ridge** (public domain). The full list is in [NOTICE.txt](NOTICE.txt).

## Licence

GPL-3.0-or-later, the same as ps2-native-recomp: see [LICENSE](LICENSE) and [NOTICE.txt](NOTICE.txt). Every release zip holds the complete source code.

## Legal

You need your own copy of the game. Do not share disc images, the built program or the files in `games\` and `generated\`: they hold the game's code. Suikoden is a trademark of Konami; this project is not made by or connected to Konami.

## Feedback

Found a bug, or tried a European or Asian disc? [Open an issue](https://github.com/Ozmao/SuikodenV-Native-releases/issues). HOW-TO.md says which files help.
