<div align="center">

<img src="https://github.com/azurepagegd/snaptic-widescreen/blob/main/icon.png" alt="Widescreen logo" width="128">

# Widescreen

**Play SNAPTIC without the black bars.**

A [GDPatch](https://gdpatch.dev/) mod by **notazurerl**

</div>

SNAPTIC locks its picture to 4:3. This mod lets it fill your whole window at any shape: 16:9, 16:10, 21:9 and so on. Nothing is stretched. You see more of the world on the sides instead.

## Features

- **Fills the window** at any aspect ratio, and adjusts when you resize it
- **No stretching**, because the game renders a wider view
- **Cutscenes stay in 4:3**, then the game goes back to widescreen
- **Main menu fixed up**, with a backdrop that reaches the edges and a logo that keeps its normal size

## Install

1. Install the [GDPatch](https://gdpatch.dev/) mod loader.
2. Download this mod: **Code > Download ZIP**.
3. In the game's GDPatch mods folder, make a folder called `widescreen`.
4. Put the files from the ZIP in it, so `gdpatch_mod.toml` sits directly inside:

   ```
   widescreen/
   ├── data/
   ├── gdpatch_mod.toml
   └── patcher.lua
   ```

5. Start SNAPTIC and go fullscreen, or resize the window.

There is nothing to set up. To uninstall, delete the `widescreen` folder.

[SnapticBase](https://github.com/xNasuni/SnapticBase) is optional. If you have it, Widescreen shows up in its mod list.

## Something looks wrong?

Open an issue with:

- your SNAPTIC version and window size
- a screenshot
- any log lines that start with `[widescreen]`

## Credits

Made by notazurerl. This is an unofficial fan mod.
