# Convergence in Roundtable

[Back to the main page](../README.md)

Convergence installs, updates and repairs itself through its own launcher. Roundtable leaves its files alone and works with the launcher.

**What you get**

- **PLAY** opens the Convergence launcher, inside Roundtable.
- **Add Seamless Co-op** puts the Seamless files where Convergence looks for them, with a save file of their own.
- **Add DLL preset**, once you allow it for this mod.
- Roundtable offers to move ReShade and mod-loader files aside while you play, and puts them back.

![A mod made like Convergence: its launcher is on the Setup steps card, PLAY is set to open it, and the health check shows the co-op profile waiting for Seamless](images/g-conv-overview.png)

*A made-up mod set up the way Convergence is.*

---

## 1. Install it

1. Get Convergence from Nexus Mods (mod 3419) and install it with **its own launcher**. Use the current 3.x version.
2. Let the launcher finish. It puts the mod in a folder inside your Mods folder, for example `Mods\The Convergence\ConvergenceER`.
3. If Roundtable doesn't show it, choose **Tools → Rescan Mods folder**.

Old 2.x versions use ModEngine2 and have no `.me3` profile, so the **Components** tab stays empty. If the folder has `modengine2_launcher.exe` and `config_eldenring.toml`, reinstall with the current launcher.

> You can also run the launcher's `.exe` from **Install a mod**. Roundtable says it is a program, runs it only if you press **Run it**, and rescans when the install is done.

## 2. Attach the launcher

- On the mod's **About** tab, **Setup steps** suggests `ConvergenceLauncher.exe` when it finds it in the mod's folder, **Downloads**, **Desktop** or the folder that holds your Mods folder. Press **Use it to launch**.
- Or press **Add a launcher...** and choose it. Keep the file name: Roundtable recognises the launcher by it.

This puts three entries in the mod's **Play list**:

| Entry | What it does |
|---|---|
| **Convergence Launcher (its own window)** | Opens the full launcher. It becomes the PLAY default. |
| **Convergence - launch** | Starts the game without checking for updates. It is the default instead if you have switched off the setting in section 3. |
| **Convergence - update, then launch** | Checks for a new Convergence version, then starts it. |

## 3. Play

Press **PLAY**. The launcher appears on a page in Roundtable, with **Back**, **Open in its own window** and **Close launcher** at the top. Update or repair there, then start the game with the launcher's own button.

- The launcher opens in its own window if Windows display scaling isn't 100%, or if you switch off **Settings → Mods and safety → Show a mod's own launcher (Convergence's) inside Roundtable (experimental)**.
- It keeps running if you go to another page. Closing it does not close the game.
- You can pick another entry in the Play list; Roundtable remembers it.
- If ReShade or mod-loader files are in the game folder, Roundtable asks first (**A clean game folder**). Nothing is deleted.

## 4. Add your own DLLs

1. On the mod's **Components** tab, press **Add DLL preset**.
2. The first time, press **Allow it for this mod**.
3. Pick a preset. Its DLLs go into an `extra dll mods` folder in the mod and are listed in its profiles. Each profile is backed up, and **Tools → Undo last add-on install** reverses it.

- An update or repair by the launcher may replace the profiles, and your DLLs stop loading. Add the preset again.
- Convergence changes the game's data, so some DLLs don't suit it. If the game starts crashing, untick DLLs on the **Components** tab until you find the one.

## 5. Co-op with Seamless Co-op

![The Components tab with Add Seamless Co-op and Add DLL preset](images/g-conv-components.png)

Convergence has its own co-op profile, but you download Seamless Co-op yourself.

1. While that profile's Seamless files are missing, the **Health check** says *Missing mod file: ersc.dll* and the **Components** tab shows **Add Seamless Co-op...**.
2. Press it. It copies `ersc.dll`, `ersc_settings.ini` and the `locale` folder from the newest Seamless on your PC into the `SeamlessCoop` folder.
3. Enter a session password (your friends use the same one). Check the save file ending, `cnv.co2` for Convergence, then press **Add Seamless**.
4. To reverse it, go to the **Seamless Co-op** card on the Elden Ring page and press **Undo last add** under **Mods with Seamless Co-op**.

![The Add Seamless Co-op window with the save ending and the session password filled in](images/g-conv-addseamless.png)

For the checklist and invite, choose **Friends → Ready to play? + invite for friends...** on the mod's page.

## 6. Your saves

| Save file | Used by |
|---|---|
| `ER0000.cnv` | Convergence, solo |
| `ER0000.cnv.co2` | Convergence with Seamless |

Roundtable backs them up with your other saves: before every launch, and when you press **Back up now** on the **Characters** page.

## 7. If something goes wrong

- **Fix problems...** only gives advice for Convergence, because the mod manages itself. Use **Add Seamless Co-op...** or the launcher's repair option.
- **Roundtable shows two installs.** The launcher installed into a folder and later into a sub-folder. Move the one you don't use out of the Mods folder.
- **Seamless asks for a session password or can't read its settings.** Edit `ersc_settings.ini` on the mod's **Configuration** tab, or undo the add and run **Add Seamless Co-op...** again.
- **It crashes while loading.** Press **Why did it crash?** by the mod's **Health check**. If you added DLLs, switch them off and add them back one at a time.
- **After reinstalling Convergence with its launcher,** run **Add DLL preset** and **Add Seamless Co-op...** again. Your saves are not in the mod folder, so they stay.

## What was and wasn't tested

These checks are from before 0.107.0, which has not been tried with the game. Tested: the launcher inside Roundtable (it draws and takes clicks), the PLAY default, the DLL preset permission step, and Add Seamless on a Convergence-like test mod. **Not tested:** the launcher's own start button from inside Roundtable, and most DLL combinations with Convergence.

[Back to the main page](../README.md) · [Randomizer](RANDOMIZER.md) · [Save editor](SAVE-EDITOR.md) · [Smithbox](SMITHBOX.md)
