# PortalDuo

A Skylanders Portal of Power on your second screen.

PortalDuo is a modified build of the [Dolphin](https://dolphin-emu.org) emulator for Android,
made for dual-screen handhelds like the **AYN Thor**. The game runs on the top screen; the
bottom screen becomes the portal. Tap a figure to put it on, tap again to take it off. No menus,
no pausing.

It's an unofficial fan project by **Spymanser**. It isn't made or approved by the Dolphin team,
Activision, Toys for Bob or Nintendo.

<p>
  <img src="docs/portal-screen.png" width="49%" alt="The portal screen: figures by element, with tabs">
  <img src="docs/immersive.png" width="49%" alt="Immersive view: one page per Skylander">
</p>

## What it does

- **Portal on the second screen.** Every figure in your folder as a tile, grouped by game or by
  element, with tabs, search and favourites. Swap screens if you'd rather have the portal on top.
- **Two looks.** *Classic*: portal slots above a grid of figures. *Immersive*: one full page per
  Skylander on the portal: level, XP, gold, upgrades, hat and trinket on the first screen; swipe
  up for stats and bio.
- **Figure editor.** Change level, XP, gold, hat, trinket and nickname, with an automatic backup
  first. Restore points for every figure file.
- **Make new figures.** Figures you don't have a file for can be shown greyed out; tap one to
  create a blank file.
- **Traps and villains.** Items, traps and a Villains tab showing which villain is in which trap.
  A quick-use button for the item or trap you swap most.
- **Controller panel.** A touch pad for the Wii Remote pointer and the Wii Remote buttons, right
  on the bottom screen. A gamepad can also drive the portal screen.
- **Game settings and controls** without leaving the game: resolution, aspect ratio, speed,
  volume, button mapping.
- **RetroAchievements** in casual mode: sign in from the start screen (see below). The trophy on
  the portal screen lists the game's achievements and updates while you play.
- **A start screen** for picking a game, with optional box art from SteamGridDB (bring your own
  API key).
- Themes, fonts, layouts (grid, list, poster, carousel), lock screen, battery info, and an Extras
  menu with tools, checklists and a collection page.

## What you need

- An Android device with **two screens** (built and tested on the AYN Thor). It runs on a single
  screen too, but the portal needs somewhere to go.
- **arm64** (64-bit ARM). Android 7.0 or newer.
- Your own Skylanders game discs (as ISO/RVZ/WBFS files) and your own figure dumps (`.sky`,
  `.bin` or `.dump`). None are included, and none will be.

## Install

1. Download `PortalDuo.apk` from [Releases](../../releases) and open it on the device.
2. Start PortalDuo and follow the four welcome screens: credits, then your games folder, figure
   folder and pictures, then the look of the portal screen, then game options (resolution, the
   on-screen controller and your buttons). They turn on Dolphin's Skylanders portal for you. You
   can open them again from More, or the controller button on a game. To change a button, tap it
   and press the one you want.
3. Put your figure files in a folder called `Skylanders` in Dolphin's folder, or pick any folder
   from the portal screen (folder button, top bar).

PortalDuo installs next to the regular Dolphin app and keeps its own settings.

Android asks you to allow installs from your browser or file manager the first time. Because
PortalDuo is new and not from the Play Store, Google Play Protect may also ask to scan it or say
it doesn't recognise it: choose to install anyway. The APK is signed with PortalDuo's own key,
and every update is signed with the same key, so updates install over the top and keep your
settings.

### Pictures (optional)

PortalDuo doesn't ship figure pictures. On the portal screen, open **Settings › Files & saves ›
Pictures…** (or the welcome screens) and tap **Download from repo**. They come from skylandersnfc's
[Skylanders Image Generator](https://github.com/skylandersnfc/Skylanders-Image-Generator)
repo, only when you tap it. Character bios and stats from
[SkyRipper](https://github.com/AnthonyKalampogias/SkyRipper) can come along with them for
offline use. You can also set a picture for any figure yourself (long-press it › Set picture).

### RetroAchievements (optional)

Tap **RetroAchievements** on the start screen, turn it on and log in with your
[RetroAchievements](https://retroachievements.org) account before you start a game. PortalDuo has
its own sign-in: it doesn't share the one in the regular Dolphin app.

- Achievements unlock in **casual (softcore) mode**. Hardcore is off, because RetroAchievements
  has to approve each fork of an emulator for it, and PortalDuo isn't approved.
- The game needs an achievement set on RetroAchievements, and your disc version has to match it.
  Not every Skylanders game has a set yet.

## Build it yourself

PortalDuo is a patch on top of Dolphin. See [BUILDING.md](BUILDING.md).

## Credits and licence

PortalDuo is built on Dolphin, so it's licensed the same way: **GPL-2.0-or-later** (see
[LICENSE](LICENSE)). The full source is the Dolphin commit named in BUILDING.md plus
[`portalduo.patch`](portalduo.patch).

Made by Spymanser, with AI help (Claude). Everything used from someone else is listed in
[CREDITS.txt](CREDITS.txt): Dolphin, the fonts, the figure database, picture and character-info
sources, and where the control tables came from.

Skylanders and its characters belong to Activision. Wii and Wii Remote belong to Nintendo.
