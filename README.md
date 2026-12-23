# FEER for Windows (unofficial preservation port)

An unofficial Windows port of **FEER – The Game of Running Blind**, the accessible audio endless runner by [MENTAL HOME](https://www.mentalhome.eu/), made so that the game can still be played and remembered.

## Ownership and purpose

**FEER, its name, design, audio, voice recordings, artwork, music and all other game content belong to MENTAL HOME (Vienna, Austria).** This repository is not affiliated with, endorsed by or supported by MENTAL HOME. No rights to the game are claimed here.

FEER won Best Game 2018 from AppleVis and the Futurezone Award. It was one of the first endless runners designed for blind and visually impaired players and sighted players alike. MENTAL HOME still presents the game on its [website](https://www.mentalhome.eu/feer/). The Android version linked from that page is no longer on Google Play (the store link returns "not found"). Without that download, the game would slowly disappear for the Android players who loved it.

This project exists to **keep the memory of the game alive**, to preserve it and keep it playable on a PC. Please support the original creators.

## What this is

The project was rebuilt from the Android release (`eu.mentalhome.feer` 1.1.10, Unity 2020.3.15f2, IL2CPP) into a Unity project that builds for Windows:

- The scenes and assets were recovered with AssetRipper.
- The game code was rewritten in C# from the decompiled IL2CPP binary. It follows the original logic as closely as possible.
- Every change made for the port is marked with a `PORT:` comment in the code.
- Port-only code lives in `Assets/Scripts/Port` and `Assets/Editor/Port`.

### Removed

These features depended on services that no longer exist or have no meaning offline:

- Online leaderboards and friends
- In-app purchases (the Factory theme is unlocked)
- Analytics, including the analytics and crash reports that Unity itself would send
- The update check that earlier versions of this port had; the game no longer looks for new versions
- Sharing
- Google TTS

### Added for PC

- **Screen readers:**
  - Speech goes through Tolk, so it works with NVDA, JAWS and other screen readers.
  - SAPI is used when no screen reader is running.
- **Keyboard, gamepad and mouse** input.
- **Gamepad rumble** when the player dies or stumbles.
  - Xbox/XInput pads use XInput.
  - DualShock 4 and DualSense use HID, over USB or Bluetooth.
- **Esc goes back** to the previous menu. In the pause menu it resumes the game.
- **Run status keys:**
  - S or L3 says the current score.
  - L or R3 says the lights collected in this run and in total.
- **Power-up countdown:**
  - Uses the clock sounds from the start-of-game countdown when the active power-up is about to end.
  - Can be turned off in the settings.
- **Key and button instructions** instead of touch instructions ("tap", "swipe") in all five languages. They name the gamepad buttons when a gamepad is connected.
- **Bug fix:** an obstacle could get stuck behind the player after pausing the tutorial twice.

The recorded tutorial voice is original audio and still talks about swiping.

## Controls

| Action | Keyboard | PlayStation | Xbox |
|---|---|---|---|
| Change lane | Left / Right arrows | Stick or d-pad, L1/L2, R1/R2 | Stick or d-pad, LB/LT, RB/RT |
| Jump | Up arrow | Cross or up | A or up |
| Slide | Down arrow | Circle or down | B or down |
| Shoot (weapon) | Space | Square, Triangle, touchpad | X, Y |
| Pause / skip tutorial | Esc | Options, Share | Start, Back |
| Say score | S | L3 | Left stick click |
| Say lights | L | R3 | Right stick click |
| Menus | Arrows, Enter, Esc | Stick or d-pad, Cross, Circle | Stick or d-pad, A, B |

Mouse: drag to swipe, click to tap.

## Building

Building needs Windows (64-bit), a free Unity account, and about 9 GB of free space: Unity 2020.3.15f2 is a 2.9 GB download and takes about 5.5 GB once installed. That is the Unity version the original game was made with, and the project is built with it.

### 1. Download Unity Hub

Unity Hub is Unity's own free launcher, from [unity.com/download](https://unity.com/download). It holds the licence that Unity needs to build, even from the command line.

### 2. Install Unity Hub

Run the installer you downloaded.

### 3. Sign in to Unity Hub

Open Unity Hub and sign in with your Unity account. If you have none, make one at [id.unity.com](https://id.unity.com); it is free.

### 4. Add a licence

In Unity Hub, add a free Personal licence under Settings, Licenses.

### 5. Download Unity 2020.3.15f2

It is too old for Unity Hub's own list. Download its installer from Unity:

- [UnitySetup64-2020.3.15f2.exe](https://download.unity3d.com/download_unity/6cf78cb77498/Windows64EditorInstaller/UnitySetup64-2020.3.15f2.exe) (2.9 GB), or
- the 2020.3.15f2 entry in [Unity's download archive](https://unity.com/releases/editor/archive), which lists every version.

### 6. Install Unity 2020.3.15f2

Run the installer. It already has everything FEER needs to build for Windows, so no extra parts (modules) have to be chosen. It may be installed in any folder; `build.cmd` asks where it is.

### 7. Run build.cmd

Open `build.cmd` in this folder, or run it from PowerShell in this folder:

```
& '.\build.cmd'
```

### 8. Tell build.cmd where Unity is

`build.cmd` asks where Unity 2020.3.15f2's `Unity.exe` is, and shows a path:

- Press Enter to use that path.
- Or type or paste another one, for example `D:\Tools\Unity 2020.3.15f2\Editor\Unity.exe`. Unity's own folder, or its `Editor` folder, works too.

The path shown is the one used last time, which `build.cmd` keeps in `build-settings.txt`. That file belongs to this PC only, so `.gitignore` leaves it out of the repository; delete it to start again. The first time, the path shown is Unity Hub's own folder for editors. After three paths with no `Unity.exe`, `build.cmd` stops.

### 9. Wait for the build

Unity builds without opening its window. The first build takes longest, because Unity imports every file of the project first; it keeps that work in the `Library` folder, so later builds are quicker. At the end, `build.cmd` says whether it worked.

### Where things end up

- **The game:** `Feer.exe` in `build\Feer`. That whole folder is the game: it can be copied anywhere.
- **Unity's report:** `build\unity.log`. When the build fails, the reason is in it.
- **Unity's working files:** the `Library` folder. It is made again when it is missing.

The `build` folder can be deleted at any time: the next build makes it again.

### Building without build.cmd

`build.cmd` runs the editor method `PortBuild.BuildWindows`. It can also be run by hand, or from Unity's own window, with this folder opened as a project. Make the `build` folder first if it is not there, for Unity's report:

```
Unity.exe -quit -projectPath <this folder> -executeMethod PortBuild.BuildWindows -logFile build\unity.log
```

## Saves

Saves are kept in `%USERPROFILE%\AppData\LocalLow\Hansjoerg Mikesch\Feer`.

## Credits

- **FEER:** © MENTAL HOME. All rights to the original game belong to them.
- **Windows port:** made for personal use and preservation.
- **Tolk:** screen reader abstraction library by Davy Kager (LGPL).
