# gtasapc

An Android port wrapper for the classic PC open-world action game. This repository provides the executable APK only.
Issues are expected, this is the first PUBLIC build.

[Please report issues and request features (super heroes and goofy requests are declined!)](https://github.com/gtasapc/gtasapc/issues)

## Features
* **Seamless Input Switching:** Full support for touch controls, gamepads, and mouse input on the fly with properly mapped controls.
* **Enhanced Visuals:** Improved graphics rendering compared to the original mobile release.
* **Bug Fixes:** Resolves core gameplay and stability issues from the original PC and mobile versions.
* **Modding Support:** Includes limited CLEO5 script support and built-in Modloader functionality for custom assets (`.dff`, `.txd`) and scripts.

## Disclaimer & Legal Notice
* **No Game Assets Included:** This project does not contain copyrighted code, textures, audio, or licensed assets.
* **BYOG (Bring Your Own Game):** You must own a legitimate copy of the original PC version to supply the required game files.
* **Anti-Piracy Policy:** This repository strictly opposes piracy. Requests for copyrighted files, cracks, or illegal downloads will be ignored and deleted.

## Installation & Setup
1. [Download the latest APK from the **Releases** tab (click this text !!!)](https://github.com/gtasapc/gtasapc/releases/latest)
2. Install the APK on your Android device (enable "Install from Unknown Sources" if prompted).
3. Create a folder named `GTASA` in the root of your internal storage (`/storage/emulated/0/GTASA`). This is the default directory, though you can change the path if needed.
4. Copy the required data files from your legal PC installation into your game folder.
5. Launch the app and grant storage permissions if requested.

## Modding
* **CLEO5 (by x87):** Place compatible scripts inside the `cleo` folder within your game directory. Note that support is limited, so complex PC-specific opcodes may not work.
* **Modloader (by Link2012):** Drop custom models (`.dff`), textures (`.txd`), and supported scripts into the `modloader` folder within your game directory.
* **Limited SkyGFX (by TheHero):** We have a built-in SkyGFX but in a slightly limited form. It might miss some features but i believe we have everything we need.

## Customisation and files
* **Touch controls:** The game comes with customcontrols.txd file built-in. If you want to replace it, **do not** replace it inside APK. Only add textures that need to be changed in a standalone **CUSTOMCONTROLS.TXD** file and put it in models/ directory. If it has no, lets say, texture "A", it will be loaded from the TXD inside APK.
* **User Data and Tracks:** "Documents" folder from PC is moved to the "userdata" inside the game files. That's where your save files live. It also supports "User Tracks" a.k.a. MP3 Player, it is gonna be inside "userdata/User Tracks".

## Requirements
* Android 8.0 or higher
* A legal copy of the original PC game (.exe and .dll files are not needed and will do nothing)
* Enough free internal storage space for the original PC game files and mods
* OpenGLES 3.2 only

## Community & Discussion
Join our [Discord Server](https://discord.gg/2MY7W39kBg) to discuss the project, share feedback, or get setup help.
