![SEBANNER](Resources/surreal-engine-banner.png)

# Welcome to Surreal Engine!

Surreal Engine is a project that aims to reimplement Unreal Engine 1; currently focused on making Unreal (Gold) and Unreal Tournament (UT99) playable. The scope of this project might expand to cover more UE1 games in the future.

## Current Status

Please refer to [Status.md](Docs/Status.md) for the current status of Surreal Engine!

## Changes in This Fork

This fork follows [dpjudas/SurrealEngine](https://github.com/dpjudas/SurrealEngine) and adds the following changes:

* **Correct native resolution (Linux/X11):** the video options no longer show a size that is a few pixels off, such as 2558x1439 on a 2560x1440 screen. With several monitors, windowed mode uses the size of the primary one.
* **More than one resolution to choose from:** the video options list common resolutions up to the native one.
* **Fullscreen resolutions take effect (Vulkan):** the game renders at the selected resolution and is scaled to fit the screen, with black bars if the aspect ratio differs. The display mode of the monitor is never changed. The other render devices only offer the native resolution in fullscreen.
* **Working fullscreen on X11:** `StartupFullscreen=True` and the `togglefullscreen` command now ask the window manager for fullscreen in the way it expects, instead of leaving the game in a window.
* **Detail Textures and Show Decals work:** the video options show the saved state of these settings, and turning them off now removes detail textures and decals from the picture.

The selected resolution is not saved between sessions yet. Building on Linux now also requires the XRandR development package (see [Building.md](Docs/Building.md)).

The nightly builds linked under Downloads come from the original project and do not include these changes.

## System Requirements

* Original copies of the UE1 games you want to run
* Windows 10+, macOS 15+ or a modern Linux distro
* A Direct3D 11, OpenGL 3.2 or Vulkan capable graphics card (macOS requires a Metal 2+ GPU)

## Building Surreal Engine

Please refer to [Building.md](Docs/Building.md) for details!

## Downloads

[Nightly builds are available on the Releases section](https://github.com/dpjudas/SurrealEngine/releases/tag/nightly).

Additionally, Surreal Engine is available on following Linux distributions:

* Arch: [AUR](https://aur.archlinux.org/packages/surrealengine-git)
* Nix: [Package Search](https://search.nixos.org/packages?channel=unstable&show=surreal-engine) | [Quickstart](https://github.com/NixOS/nixpkgs/pull/337069)

## How to Play

* Run the `SurrealEngine` executable.
* Add the UE1 games you want in the Folders tab.
* Select the game you want to play in Games tab.
* Click "Play"!

## Discord Server

Visit us on Discord at https://discord.gg/5AEry4s

## Command Line Parameters

`SurrealEngine [--url=<mapname>] [--engineversion=X] [Path to game folder]`

If no game folder is specified, and the executable isn't in a System folder, the engine will search the registry (Windows only) for the registry keys Epic originally set.

If no URL is specified it will use the default URL in the ini file (per default the intro map).

The `--engineversion` argument overrides the internal version detected by the engine and should only be used for debugging purposes.
