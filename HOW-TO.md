# How to set up and play Suikoden V Native

This page takes you from the download to playing, and explains every page of the launcher. You need **your own copy of Suikoden V** for the PS2, as a disc image made from your own disc.

## 1. What you need

- Windows 10 or 11, 64-bit.
- A graphics card with Direct3D 12 or Vulkan. 4× the PS2 resolution needs a strong one; 1× or 2× runs on much less.
- About 8 GB of free space, plus room for your disc image.
- A disc image of the game: `.iso`, `.bin` with `.cue`, `.chd`, `.zip` or `.7z`.
- A keyboard, or a controller. The game uses SDL's controller support, so most controllers work; it was tested with an Xbox One controller.

## 2. Download and set up

1. Download `SuikodenV-Native-<version>.zip` from the [latest release](https://github.com/Ozmao/SuikodenV-Native-releases/releases/latest).
2. Unzip it to a short folder path, such as `D:\Games`. You get a folder `SuikodenV-Native-<version>`. Choose its place now: moving the folder after the first build has not been tested.
3. Open that folder and run `Setup Suikoden V.exe`. It downloads the build tools (about 300 MB, about 1 GB once unpacked, from their official release pages) into `tools\portable`, builds `Suikoden V Launcher.exe` and offers to start it. Nothing is installed on your system. The setup program is not signed, so Windows may warn about it: choose **More info → Run anyway** (or **Run**). If something fails, it says what went wrong and offers **Try again** and **Copy details** (see section 11).

## 3. Add your disc

1. Start `Suikoden V Launcher.exe`. It makes the folders `Discs\US`, `Discs\EU` and `Discs\Asia`.
2. On the **Disc** page, pick your disc's region: North America, Europe or Asia.
3. Press **Open the disc folder** and put your disc image in it. Keep one disc image per region folder.

## 4. Build the game

1. On the Disc page press **Build for this disc**.
2. The launcher asks before it starts. It builds the 4:3 version first, then the 16:9 version. For the North American and the European disc it has its own widescreen patch. For another disc, if no patch is there yet, it offers to look for one:
   - **Yes:** it downloads the patch for your disc from PCSX2's patch list on GitHub (a small text file), then builds 4:3 and 16:9.
   - **No:** it builds only the 4:3 version.
   - **Cancel:** nothing happens.
3. The first build takes a long time: it translates and compiles the whole game. It runs at low priority, so the PC stays usable, and you may close the launcher meanwhile.
4. **Stop the build** stops it; what it has done so far is kept for the next build. **Build log** shows what it is doing.

For another disc the patch can also be fetched later with **Look for a widescreen patch**; press **Build again** afterwards to make the 16:9 version.

Only one region builds at a time.

## 5. Play

Press **▶ PLAY**. The launcher hides while the game runs and comes back when you quit.

Your saves go on the game's own memory card, like on a PS2. Quick saves (F5) are extra and are kept per region.

## 6. Keys while you play

| Key | What it does |
|---|---|
| F1 | Quick menu |
| F2 | Next picture look |
| F5 | Quick save |
| F8 | Quick load |
| F9 | Problem report (see section 12) |
| F11 | Window or full screen |

On a controller, the **Guide** button or **Select + Start** opens the quick menu. In the menu ✕ (A) chooses, ○ (B) goes back; on the keyboard use the arrows, Enter and Esc.

The quick menu has: Resume, Quick save, Quick load, Picture look, Resolution, Text and menus, Overscan crop, Widescreen, Full screen, Show keys, Change keys, **Cheats**, **Sound and mouse** (volume, reverb, sound stretch, notice tone, mouse) and Quit the game.

## 7. The launcher, page by page

The line above **▶ PLAY** sums up your choices: region, screen shape, window or full screen, resolution and picture look.

### Disc

Your disc's region, its folder, the build buttons and the widescreen patch (see sections 3 and 4). Each region is built once and has its own memory card. If a build has no 16:9 version, the page says why. If the 16:9 version was built with an older patch, it says so: press **Build again** to use the new one.

### Picture

- **Screen shape:** 16:9 Widescreen or 4:3 Original. In 16:9 the 3D world is wider, menus and text boxes keep their shape, and films stay 4:3 in the middle.
- **Display:** Window or Full screen. F11 switches between them while you play.
- **Inner resolution:** 1× to 4× the PS2's resolution, up to 8× with the PCSX2 renderer.
- **Picture look:** how the picture is enlarged and how edges are smoothed. F2 goes through them while you play.
- **Text and menus:** Soft, Sharp or Sharpest.
- **Renderer:** Classic is this port's own and the tested one. PCSX2's renderer allows up to 8×, but AI upscaling needs Classic.
- **Widescreen menus:** keeps menus and text boxes at their 4:3 shape in 16:9. Off, they are stretched to the full width. The war-battle board and film fixes are always on.
- **Launcher background:** **Choose picture…** puts your own picture (PNG, JPG, BMP or GIF) behind the launcher. The launcher keeps its own copy, so the original can be moved or deleted. **Restore default** brings the standard picture back.

### Controls

- **Controller test:** press buttons and see what the game receives.
- **Controller buttons:** press **Change**, then the controller button you want for that job. A button that is already taken swaps places. **+** adds a second button for the same job, **✕** leaves it without one. **Restore the original buttons** puts them back. The Guide button and Select + Start always open the quick menu.
- **Keyboard:** **Change** a key, **+** adds a second key for the same button, **✕** takes its keys away. **Restore the original keys** puts them back.
- **Mouse:** clicks only, or let it move the left or right stick, with speed, invert and dead zone.

### Game

- **Sound:** echo in halls and caves (the console's reverb), and keep the sound smooth when the game runs slow for a moment.
- **Notices:** a short tone with notices on screen, such as quick save and quick load.
- **Button recording:** each session saves your button presses and a copy of the memory card (about 8 MB) in the quick-saves folder, so a problem can be played back. Turn it off to save space; old recordings can be deleted by hand.
- **Loading:** load the game's data into memory at launch, for fewer load hitches. On by default.

### Cheats

Experience, potch and SP multipliers, items that never run out, big stacks, Viki early, the Blinking Mirror once your castle is taken, and your own codes (**Add code**). They work on the North American disc. The F1 quick menu has them too.

### Randomizer

- **Seed:** a number; **New seed** picks one. The same seed with the same switches gives the same game, so two players can race the same shuffle.
- **Enemies:** strength (Off, Mild, Wild) and what they drop.
- **Your people:** stats, magic talent, skills, weapons and rune slots, swapped between people so the army as a whole stays as strong.
- **Shops and spells:** prices and spell power (Off, Mild, Wild).
- **Chests:** Off, **Same kind** (a helmet stays a helmet) or **Anything**. Story items stay as they are.

Start a new game with the randomizer on. It works on the North American disc.

### Upscaling

See section 8.

### About

The version, the update button (see section 9), the keys, and buttons that open the game folder, the quick saves, the logs and the disc folders.

## 8. AI upscaling (experimental)

This makes the game's own textures sharper with an AI upscaler (Real-ESRGAN) that runs on your graphics card. It works only on the textures of your own disc, and nothing leaves your PC. It needs the **Classic** renderer.

1. **Get the textures:** press **Get the textures from the disc**. It reads them off your disc image in about a minute, and the disc is only read: the image your game was built from, or, before the first build, an `.iso` in the disc folder of the region chosen on the Disc page. Close the game first, and wait until a build is done. **Stop** keeps what is saved so far: press the button again for the rest.
   A few textures are only put together while the game runs, such as talking faces and some effects. To catch those too, turn on **Also save textures while you play**. Each is saved once, the first time the game shows it. Saving can cost a short moment when a new texture appears, so turn it off when you are not collecting.
2. **Upscale them:** press **Download the upscaler** once (about 43 MB, from its official release page; the launcher checks that it is exactly the expected file), or **Choose upscaler…** if you already have it. Pick a style (Sharp keeps the most detail, Smooth suits drawn art, Fast takes the least time) and a size (4× or 2×), then press **Upscale new textures**. **Stop** stops it.
3. **Play with them:** turn on **Use the upscaled textures**. It takes effect the next time the game starts. The upscaled textures load in the background, so the game does not stop to wait for them: one that is not ready yet shows the original for a moment.

**Start over** deletes the upscaled textures so they can be made again with another style or size; the saved textures and the upscaler stay.

## 9. Updates

The launcher asks GitHub for a newer release once when it starts. The update button on the About page stays dimmed until there is one, then reads **Update to ...**. Nothing is downloaded until you press it. The launcher then puts the new code in place, builds itself again and restarts, and every game you built is built again, one after another. That takes a while, and a game cannot be played until its build is done. If GitHub cannot be reached, the button stays dimmed until the next start.

Version 0.2.0 does not look by itself: there, press **Look for an update** on the About page first.

Your memory cards, quick saves, settings and disc images stay as they are. Replaced files are kept in `update\backup-<version>`.

The button does not update a folder made with `git clone`: update that with git, or see section 13.

## 10. Where your files are

| What | Where |
|---|---|
| Disc images | `Discs\US`, `Discs\EU`, `Discs\Asia` |
| Memory card (your saves) | `games\suikoden5\suikoden5.ps2` (North America), `games\suikoden5-eu\suikoden5-eu.ps2` (Europe), `games\suikoden5-asia\suikoden5-asia.ps2` (Asia) |
| Quick saves and button recordings | `states` next to the memory card |
| Logs | `logs` next to the memory card |
| Problem reports (F9) | `reports` next to the memory card |
| Build log | `build.log` next to the memory card |
| Settings for every region | `games\suikoden5\keys.ini` and `switches.txt` (they can be edited by hand too) |
| AI upscaling | `games\suikoden5\textures` |
| Your launcher background | `games\suikoden5\launcher-background.*` |
| Cheats and randomizer | `cheats.txt` and `randomizer.txt` next to the memory card |

## 11. If something goes wrong

- **The setup program stops with an error:** it says what went wrong. Press **Try again**. If it fails again, press **Copy details** and paste what it copied into a report (section 12).
- **The build stops with an error:** press **Build log** on the Disc page and look at the end. Then try **Build again**: what was done is kept.
- **Menus look wrong in 16:9 (Asian disc):** turn off **Widescreen menus** on the Picture page, or play in 4:3.
- **The picture is slow:** lower the inner resolution on the Picture page.
- **The ship scenes at the start show black sides in 16:9:** this is a known issue, seen on the North American and the European disc. The picture is not stretched, and the rest of the game fills the screen.

## 12. Reporting a problem

Report on the [issues page](https://github.com/Ozmao/SuikodenV-Native-releases/issues). Say which disc you have (North America, Europe or Asia) and where in the game it happened.

- **Setup problems:** press **Copy details** on the setup program's error screen and paste what it copied.
- **Build problems:** attach the build log.
- **In the game:** press **F9** right when it happens. That makes a folder in `reports` next to your memory card. Attach its `info.txt`, `log.txt` and `picture.png`. Do **not** attach `report.state` or `report.state.ps2`: they are a copy of the game's memory and of your memory card.
- **Sound drops or crashes:** attach the newest file from `logs`.

Look through the files first: they can show folder names from your PC.

## 13. Coming from a git copy

If you used a copy made with `git clone`, download the release zip once and set it up in a new folder (sections 2 to 4). Then, with the game closed, copy your memory card from the old folder's `games\suikoden5` (`suikoden5.ps2`) into the same place in the new one. You can copy `keys.ini` and `switches.txt` too, to keep your settings. From then on, the update button keeps it up to date.

## 14. Removing it

Delete the folder. Nothing else was installed. Keep your memory card first if you want your saves.
