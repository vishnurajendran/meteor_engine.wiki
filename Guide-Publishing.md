
Back to [Home](Home) · Prev: [Physics Guide](Guide-Physics) · Next: [Particles Guide](Guide-Particles)

How packaging works internally: [Player and Publishing](Player-and-Publishing).

## Before you publish
- Make sure `MeteorPlayer.exe` was built (it's next to the editor in `bin/`).
- Set your startup scene (you can pick it in the publish dialog).
- Fix script errors (they show in the Console).

## Publish
**File → Publish Game…**

| Field | Meaning |
|---|---|
| Output folder | Where the game goes. Relative paths are inside the project (default `Builds`). **The previous build there is replaced.** It can't be the project or engine folder, or inside `assets/` |
| Game name | Window title and the exe name |
| Version, Publisher | Stored in the build |
| Startup scene | The first scene the game loads (also saved as the project's startup scene) |
| Max pak size (MB) | Split data files at this size |
| Save the open scene first | Recommended — otherwise the last saved version is packed |

Click **Publish**. A progress window blocks the editor until it finishes (you can **Cancel**). When it's done, **Open folder** shows the result. The dialog remembers your values in the `.mtproj`.

If the build fails or you cancel, the previous build in the output folder is left untouched.

## What you get
```
Builds/
├── MyGame.exe           ← run this
├── *.dll
├── .manifest, 00.pak …  ← your game's data
└── PlayerSettings.xml   ← players can edit this
```

Players can change **resolution, fps and fullscreen** in `PlayerSettings.xml`. Physics and rendering settings are baked into the build and can't be changed.

## Warnings you may see
| Message | Meaning |
|---|---|
| `skipped orphaned meta` | A `.meta` whose asset was deleted. Harmless; delete the `.meta` to tidy up |
| `created missing meta for …` | A brand-new file had no `.meta` yet; one was created in your project too |
| `… and … have the same GUID` (error) | You copied an asset together with its `.meta`. Delete one of the two `.meta` files, let the editor recreate it, and re-link anything that pointed at the copy |
| `MeteorPlayer was not found next to the editor` (error) | Build the player target first |

## Running the game on another PC
> **⚠️ Missing runtime DLLs**
>
> Builds don't include the GCC runtime yet. On a machine without MSYS2, copy `libstdc++-6.dll`, `libgcc_s_seh-1.dll` and `libwinpthread-1.dll` from `C:\msys64\ucrt64\bin` next to the exe. See [Known Issues and Tech Debt](Known-Issues-and-Tech-Debt).

## Good to know
- The game loads each asset the first time it's needed, so very large assets touched mid-game can cause a brief hitch.
- Old folders from earlier builds (e.g. `.engine_data/`, `meteor_assets/`) aren't removed automatically; delete them if present.
