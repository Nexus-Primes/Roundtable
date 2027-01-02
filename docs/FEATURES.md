# Everything Roundtable can do

[Back to the main page](../README.md)

Most of these are on the **Tools** or **Add-ons** page or on a mod's page. **Ctrl+K** finds pages, mods and most tools.

## Installing

- Search Nexus Mods with pictures and descriptions, or install a `.zip` or a folder (`.7z`, `.rar` and self-extracting `.exe` files need 7-Zip); drag a mod onto the window. A plain installer `.exe` runs only if you say so.
- Installing one mod shows a preview first, and any mod can be removed again. Common profile mistakes are fixed as it installs.
- DLL-only mods become **add-ons** attached to the mods you play.
- A step-by-step setup for the Clever's x McKenyu x Gamma merge on The Convergence (you download its files yourself).
- **Nexus download buttons** send files here, free accounts included. **Link my mods to Nexus** matches the mods you track on Nexus to the ones you have.
- One-time setup steps a mod needs (an install script, a zip for the game folder) are offered, never run by themselves.
- Merge modpacks get a guided, resumable install of the mods they are built from.
- **Starter packs** by goal, for people who don't know where to start.
- Installs and updates me3, and adds a missing Visual C++ runtime, from their official sources.

## Playing

- One **PLAY** button. The plain game starts through Steam, mods through me3, and a mod's own launcher (such as Convergence's) can be a PLAY choice.
- The Elden Ring page says **Ready to play**, **Check this** or **Can't start**, with the reason, and has **Play offline** (anti-cheat off, no online play).
- A check before you play: missing files, skipped DLLs, an old Seamless Co-op, a mod that refused this game version.
- After the game starts, Roundtable tells you if your mod didn't load. Playtime and a launch history are kept.
- **Setup steps** (such as a randomizer) run before the game when you say so. **Quick launches** start a chosen mod and profile in one click.
- **Playthroughs:** each remembers its mods, what's switched on, its co-op password and its save, and you switch between them in one step.
- **Clean game folder** moves ReShade and loader files aside while a mod that dislikes them is playing, then puts them back.
- Desktop shortcuts that start a mod directly.

## When something goes wrong

- **Why did it crash?** reads Windows' crash records, the logs and your setup, and lists likely causes first.
- **Fix problems** (undoable), **PC check**, a last-launch report, a conflict check, and a **What this mod needs** checklist on known mods.
- **Find the cause** narrows a crash down by switching half of the DLLs off at a time.
- **Reinstall (a fresh copy)** from the mod's own download, keeping the old copy and an undo.
- **DLL trust:** what each DLL is and can do, and whether it changed since you last looked.
- **Try on a copy of my save:** the mod plays on a copy of your save, not your real one.
- **Full history** for each mod, including what changed since the last launch that worked.
- **Copy crash report** and **Save report as zip** for help requests (your Windows user name removed). **Report a problem** fills in a GitHub issue.
- A warning when a mod is older than your last game patch.

## Updates

- Mods from Nexus or GitHub, with a preview, a backup and undo. The author's update steps are shown first, and **Update from file** handles a download you made yourself.
- **Update all** (Nexus Premium) for the safe cases, with a restore point and undo.
- DLL add-on updates, including DLLs that came inside a mod, or from zip files you drop in.
- me3 and program updates, and a note when a game patch arrives.
- Signed Roundtable updates, with **Go back to an earlier version**.
- An optional tray mode that keeps checking with the window closed and shows a Windows notification.
- Notes about particular mods arrive between releases in a signed file, which you can switch off.

## Seamless Co-op and friends

- One card on the Elden Ring page: install and update Seamless Co-op, profiles with their own password and save ending, game rules, and a co-op code to send or paste.
- Every mod that has Seamless is listed there, with its password, save ending and clashes. **Add Seamless Co-op** puts it into a mod with its own save.
- **Friends:** a ready check and invite, **Can't connect? Compare with a friend**, **Share my setup** and **Install a friend's setup**, and a list of friends' setups with a ready light for each.
- **DLL presets** that never load a DLL twice, exported and imported as one file.
- Optional Discord posts that you approve first.

## Saves

- Automatic backups before every launch (and optionally while you play), and a second copy on another drive.
- **Two-way sync** with a cloud folder or another PC. A save changed on both sides is always your choice.
- See the characters in every save, copy one to another save, and delete with a backup made first.
- Looks presets and community looks, save inspection, and opening a save editor with a backup first ([guide](SAVE-EDITOR.md)).

## Organising

- Switch a mod's parts on and off, change load order, save **Loadouts**, and edit settings files as a form.
- Favourites, tags, notes, a list of known mods you can edit, and **Delete** that moves a mod aside (**Tools → Deleted mods** restores it).
- **Restore points** of settings, profiles, saves and small mod files (big files optional), also made before risky changes. New ones never hold your Nexus key, Discord webhook or co-op passwords.
- **Storage** and **Clean up downloads**, with optional automatic limits.
- **Game graphics settings:** screen mode and the picture effects some mods want off, with undo.

## Add-ons

- **ReShade presets** (Elden Ring): previews on pictures of the game, **Use this preset** with undo, and adding presets from a file, zip or folder.
- **DLL add-ons** with updates.
- **DLL folder:** keeps a copy of every DLL your mods load, and checks Nexus or GitHub for newer ones.
- **ReShade:** install it from reshade.me, and update it with a way back.
- **Programs:** Smithbox, WitchyBND, Nuxe, Yapped Rune Bear SE and Elden Ring Save File Manager, installed from Nexus or GitHub, or add your own. Smithbox can open with your mod's project ready ([guide](SMITHBOX.md)); WitchyBND unpacks and repacks on copies.
- Some programs can be shown inside Roundtable (experimental, at 100% Windows display scaling only).

## For mod authors and scripts

**More → For mod authors** checks a mod folder, packs it for Nexus and writes the Requirements text.

`Roundtable-cli.exe` runs checks, backups and launches from a script or scheduled task:

| Command | What it does |
|---|---|
| `status` | Game, me3, Mods folder, and mods that need attention. |
| `list` | Every mod with its health, version and DLLs. |
| `check [mod]` | The PC check, plus that mod's checks. `--anonymize` hides your Windows user name. |
| `launch <mod>` | Starts a mod (`vanilla` starts the plain game). |
| `backup-saves` · `backup-setup [file]` | Back up saves, or Roundtable's own setup (never your Nexus key). |
| `timeline <mod>` | Launches, updates, repairs and crashes of one mod. |
| `lint <mod>` · `package <mod> <zip>` | The mod-author checks and the Nexus zip. |
| `trust <mod>` | What each DLL is and can do, and whether one changed (exit 1). |
| `game-settings` | Show or change screen mode and picture effects (`--screen-mode borderless`, `--off ray-tracing`, `--undo`). |
| `sync-saves` | Compare saves with another folder; `--apply` keeps them in step. |
| `trial <mod>` | Try a mod on a copy of your save (`--start`, `--finish`). |
| `starters [pack]` | The starter packs, and what you have of each. |
| `tools [key]` | The installable programs; `tools KEY --install` gets one. |
| `feed [--refresh]` | The signed list of mod notes. |

Add `--json` for output a program can read and `--game <id>` for another game. Exit codes: `0` fine, `1` problems found, `2` wrong usage, `3` couldn't do it.

## Other games

**Elden Ring Nightreign** and **Dark Souls III** keep their own mods, profiles and save backups; Sekiro and Armored Core VI are set up the same way. Dark Souls 1 and 2 get Play and save backups, and **Bloodborne** (the community Windows port) gets Play, a health check and its launcher settings, without touching the game files.

## Comfort

- Works from the keyboard, with a visible focus outline and named settings for screen readers.
- Four colour schemes and four accents, interface and text size, fonts, corner style, motion levels, high contrast and colour-blind status colours.
- **Guided setup** on a new install, and a short tour of the main buttons.
