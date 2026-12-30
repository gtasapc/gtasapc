# gtasapc
A little website if you're not so comfortable reading this document: https://gtasapc.github.io (Running on GitHub Pages)

An Android port wrapper for the classic PC open-world action game. This repository provides the executable APK only.
Issues are expected, this is the first PUBLIC build.

[Please report issues and request features (super heroes and goofy requests are declined!)](https://github.com/gtasapc/gtasapc/issues)
Please read the template issues. If you still constantly spawn EMPTY issues or copy them for no reason, i will just ban you. Please keep it clean, don't make it a dumpster.

## Features
* **Seamless Input Switching:** Full support for touch controls, gamepads, and mouse input on the fly with properly mapped controls.
* **Enhanced Visuals:** Improved graphics rendering compared to the original mobile release.
* **Bug Fixes:** Resolves core gameplay and stability issues from the original PC and mobile versions.
* **Modding Support:** Includes limited CLEO5 script support and built-in Modloader functionality for custom assets (such as `.dff`, `.txd`) and scripts. Limit Adjuster included.
* **"Keyboard" button:** It was added since 1.0.4 but you have to enable it. Head to the "Redefine Controls > Touch Controls". Choose "Custom", click any empty button, "Edit Key". Now you see custom buttons you can add (multiple are possible too!). To add a button that opens keyboard you only need to click "KEYBOARD" at the top. Don't forget to save your changes.
* **Gyroscope & Accelerator:** A full support for gyroscope aiming and a vehicle steering using accelerator.
* **Improvements:** Various gameplay additions to improve your experience! GPS (including 3D routing), visible buttons and widgets in hint messages and many more.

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
* **CLEO5 (by x87):** Place compatible scripts inside the `cleo` folder within your game directory. Note that support is limited, so complex PC-specific opcodes ⚠️ **MAY NOT WORK**!!!
* **Modloader (by Link2012):** Drop custom models (`.dff`), textures (`.txd`), and supported scripts into the `modloader` folder within your game directory.
* **Limited SkyGFX (by TheHero):** We have a built-in SkyGFX but in a slightly limited form. It might miss some features but i believe we have everything we need.
* **Never ASI:** Stop killing my brain cells with this request. It's never gonna happen. Why is it so hard to use Google for this to figure out WHY?
* **Never LUA or some other garbage:** I'm not going to push you at risk of installing some random keylogger garbage from the internet. More importantly it's closed source and I'm not going to add bloatware.

## Customisation and files
* **Touch controls:** The game comes with customcontrols.txd file built-in. If you want to replace it, **do not** replace it inside APK. Only add textures that need to be changed in a standalone **CUSTOMCONTROLS.TXD** file and put it in models/ directory. If it has no, lets say, texture "A", it will be loaded from the TXD inside APK.
* **User Data and Tracks:** "Documents" folder from PC is moved to the "userdata" inside the game files. That's where your save files live. It also supports "User Tracks" a.k.a. MP3 Player, it is gonna be inside "userdata/User Tracks".

## What to expect in the future
* First of all, this is a fan made project **oriented to bring classic game to the new level with fixes and updates**. Modding is not gonna be the main goal and i will not add some junk into this project. **It's free and it's my personal time.** I'm not getting paid, be patient and don't beg for stuff.
* This is gonna be the cleanest garbage-free (a.k.a. goofy ass UI mods changing the whole game visuals) standalone game.
* It does support mods and THEY DO WORK. **If they were made for 1.0 US, that means they will NEVER work**. Be a nice person and stop begging.
* Mods are not priority but fixing them (if it's a little mistake in the CLEO5 implementation) - **possible**. Just create a **correct** issue.

## Requirements
* Android 8.0 or higher, __only 64-bit devices are supported now__
* A legal copy of the original PC game (.exe and .dll files are not needed and will do nothing)
* Enough free internal storage space for the original PC game files and mods
* OpenGLES 3.2 only
* Working hands with a good phone

## Community & Discussion
Join our [Discord Server](https://discord.gg/2MY7W39kBg) to discuss the project, share feedback, or get setup help.

## Preview
<img width="693" height="318" alt="image" src="https://github.com/user-attachments/assets/de6e5e3a-ea5e-4fec-befd-9ae0c12eb3d6" /> <img width="693" height="318" alt="image" src="https://github.com/user-attachments/assets/cc756d75-0d3e-4239-b939-5c4a5db3f82f" /> <img width="693" height="318" alt="image" src="https://github.com/user-attachments/assets/c6a02f85-2f25-4a33-8577-711a829ad366" /> <img width="693" height="318" alt="image" src="https://github.com/user-attachments/assets/90a8b500-e762-4de4-b6a7-a120574687ff" />



