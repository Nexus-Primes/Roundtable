# Smithbox in Roundtable

[Back to the main page](../README.md)

[Smithbox](https://github.com/vawser/Smithbox) edits game files (params, maps, text, models and more). Roundtable installs it and opens it with a project for your mod ready.

**What you get**

- Install and update Smithbox from Roundtable.
- **Open in Smithbox (project ready)...** on a mod's **More** menu.
- If you switch it on, Smithbox inside Roundtable (very experimental).

![The Programs tab: modding tools with Install buttons](images/p-programs.png)

---

## 1. Install it

1. On **Add-ons → Programs**, press **Install...** next to **Smithbox**.
2. Press **Install from GitHub** and confirm. Roundtable downloads the newest release and unpacks it into a `Tools` folder next to your Mods folder. Nothing is run.
3. **Check for updates** offers **Update...** when there is a newer version. The old copy is kept as `.previous`.

Already have it? Press **Add a program you have...**. The **More** menu entry in section 2 appears only for a copy installed from the list.

## 2. Open it on a mod, project ready

![A mod's More menu with Open in Smithbox (project ready)](images/g-smithbox-menu.png)

1. On the mod's page, press **More**, then **Open in Smithbox (project ready)...**.
2. Pick the folder if the mod has several. If there is no project yet, press **Set up and open**: Roundtable adds one project file to Smithbox (delete it to remove the project).
3. In Smithbox, pick the project in its list.

## 3. Open it on its own

On **Add-ons → Programs**, press **Open** on Smithbox's line.

## 4. Smithbox inside Roundtable

Smithbox opens in its own window unless you switch on **Settings → Mods and safety → Show Smithbox inside Roundtable (very experimental)**. It then opens on a page of Roundtable, if Windows display scaling is 100%.

- **Back to Add-ons** leaves it running.
- **Open in its own window** moves it back to the desktop.
- **Close Smithbox** asks first, because unsaved work is lost. Closing Roundtable asks too.

**Limits.** Smithbox draws with the graphics card, so inside Roundtable it may look wrong or ignore the keyboard. In testing, the mouse worked but text boxes did not take typing. If that happens, press **Open in its own window**, or switch the setting off.

## 5. Other tools

**Nuxe** and **Yapped** (the Rune Bear SE and Dark Souls III versions) also open inside Roundtable; the setting **Show Nuxe and Yapped inside Roundtable (experimental)** is on by default. **WitchyBND** does not. Once installed from the list, use **Unpack or repack with WitchyBND...** on a mod's **More** menu. It works on copies and shows what it made before anything goes into the mod.

## If something goes wrong

- **A tool says .NET must be installed:** install the .NET runtime it names, from Microsoft.
- **No Smithbox entry on the More menu:** install Smithbox from the list, and check that Smithbox supports the game you are on.

## What was and wasn't tested

These checks are from before 0.107.0. Tested: installing Smithbox, the project file, Smithbox inside Roundtable with the mouse, and moving it back to its own window. Typing in it inside Roundtable did not work. **Not tested:** display scaling above 100%.

[Back to the main page](../README.md) · [Convergence](CONVERGENCE.md) · [Randomizer](RANDOMIZER.md) · [Save editor](SAVE-EDITOR.md)
