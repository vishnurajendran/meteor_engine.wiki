
Back to [Home](Home) · Prev: [Physics Guide](Guide-Physics) · Next: [Particles Guide](Guide-Particles)

How packaging works internally: [Player and Publishing](Player-and-Publishing).

## Before you publish
- Make sure `MeteorPlayer.exe` was built (it's next to the editor in `bin/`).
- Fix script errors (they show in the Console).
- Put assets that scripts load **by a path built at runtime** into `assets/resources/` (or another always-pack folder) — see [Only what the game needs](#only-what-the-game-needs).

## Publish
**File → Publish Game…** opens the Publish window. Pick a page on the left:

| Page | What to set |
|---|---|
| **Basic** | Game name (window title and exe name), version, build number, company, **output folder** — relative paths are inside the project (default `Builds`). **The previous build there is replaced.** It can't be the project or engine folder, or inside `assets/` |
| **Scenes** | Tick the scenes to ship and choose the **Startup** scene (the first one the game loads; also saved as the project's startup scene). The Assets column shows how much each scene pulls in |
| **Assets** | Tick the always-pack folders (every folder named `resources` is listed; **Add folder** for others). Engine assets are always included |
| **Packaging** | Max pak size (MB), save the open scene first (recommended — otherwise the last saved version is packed), and *Pack every project file* if you'd rather ship everything |
| **Summary** | Problems to fix, and the lists of what will be packed (and why) and what is left out |

Click **Publish** (it's disabled while the Summary shows errors). A progress window blocks the editor until it finishes (you can **Cancel**). When it's done, **Open folder** shows the result. **Save** stores your choices in the `.mtproj` without publishing; Publish saves them too. **Refresh** picks up files you changed outside the editor.

If the build fails or you cancel, the previous build in the output folder is left untouched.

## Only what the game needs

A build doesn't contain your whole project — only:

- the **ticked scenes** and everything they use (materials, textures, meshes, sounds, prefabs…, followed through the editor's reference map);
- everything in the **always-pack folders**, and what those files use;
- every **script, font, UI file and shader** (the game finds these by name);
- files next to a packed model that the model needs (`.bin`, `.mtl`).

Everything else is left out — check **Summary → Left out** if something seems missing. Two things to watch:

- **Scripts loading assets by path.** `MAssetManager.find("assets/sfx/boom.wav")` with the path written out is fine: the script is packed and the path is seen. A path built at runtime (`"assets/sfx/" .. name .. ".wav"`) isn't — put those assets in an always-pack folder. The editor warns in the Console when a script looks something up outside those folders.
- **Scripts loading other scenes.** A scene is only packed if it's ticked, even if a script names it. The Summary warns about unticked scenes that packed files refer to.

## What you get
```
Builds/
├── MyGame.exe           ← run this
├── *.dll
├── .manifest, 00.pak …  ← your game's data
└── PlayerSettings.xml   ← players can edit this
```

Players can change **resolution, fps and fullscreen** in `PlayerSettings.xml`. The resolution is what the game renders at: resizing the window scales the picture (with black bars if the shape differs) rather than changing it. Physics and rendering settings are baked into the build and can't be changed.

## Warnings you may see
| Message | Meaning |
|---|---|
| `skipped orphaned meta` | A `.meta` whose asset was deleted. Harmless; delete the `.meta` to tidy up |
| `created missing meta for …` | A brand-new file had no `.meta` yet; one was created in your project too |
| `… and … have the same GUID` (error) | You copied an asset together with its `.meta`. Delete one of the two `.meta` files, let the editor recreate it, and re-link anything that pointed at the copy |
| `MeteorPlayer was not found next to the editor` (error) | Build the player target first |
| `packing N of M files (unreferenced project assets left out)` | Normal: how much of the project went in |

## Running the game on another PC
Copy the whole output folder. It includes every DLL the game needs, including the GCC runtime, so it runs without MSYS2.

## Good to know
- The game loads each asset the first time it's needed, so very large assets touched mid-game can cause a brief hitch. Textures and meshes nothing has used for a while are unloaded again.
- Old folders from earlier builds (e.g. `.engine_data/`, `meteor_assets/`) aren't removed automatically; delete them if present.
