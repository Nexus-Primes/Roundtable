# The save editor and your characters in Roundtable

[Back to the main page](../README.md)

Roundtable backs up, copies and restores your saves. It can also change your 15 looks presets and read what is in a save. For anything more, it opens a save editor.

> **Credit.** The save editor and the save-reading code come from **[Hapfel's Elden Ring Save Manager](https://github.com/Hapfel1/er-save-manager)**, used with Hapfel's permission. Roundtable reads saves with a small part of his code, unchanged and with his licence. **His editor program is not part of Roundtable**; you download it separately. The community looks come from his [er-character-presets](https://github.com/Hapfel1/er-character-presets) library (MIT).

**What you get**

- **Open save editor**: backs your saves up, then opens the editor.
- **Looks presets**: your 15 mirror presets with pictures. Copy, edit, import, export and delete them, or grab their pictures from the game.
- **Community presets**: looks other players shared, to put into a slot.
- **Inspect saves**: every character with level and stats. Read-only.
- Each change is tried on a copy first, and your saves are backed up before a real file is replaced.

![The Characters page, Looks and editing tab: choose or get a save editor, open it, and the save tools underneath](images/g-save-editing.png)

---

## 1. Get the editor

On the **Characters** page, open **Looks and editing (beta)**.

- **Get a save editor...** opens the tool list. Install **Elden Ring Save File Manager** (Hapfel's) from Nexus Mods or GitHub. It then shows under **Add-ons → Programs**.
- **Choose editor...** points Roundtable at an editor you already have.

## 2. Use the editor

1. Close Elden Ring and play **offline**. Edited saves can get you banned online.
2. Press **Open save editor** and confirm. Your saves are backed up first.
3. Make your changes and **save them in the editor**. Anything not saved is lost when it closes.
4. Close the editor.

With **Elden Ring Save File Manager** and Windows display scaling at 100%, the editor appears inside Roundtable, with **Back to Characters**, **Open in its own window** and **Close editor** at the top. Otherwise it opens in its own window. To always use its own window, switch off **Settings → Mods and safety → Show the save editor inside Roundtable (experimental)**.

- While it is open inside Roundtable, you can't start the game from Roundtable, and closing Roundtable asks first.
- To go back, use **Restore...** on the **Save backups** tab. Your current files are backed up first.

## 3. Your 15 looks presets

On **Looks and editing (beta)**, press **Looks presets...**. Pick a preset, then:

| Button | What it does |
|---|---|
| **Copy to another preset...** / **Copy to another save...** | Duplicate a look in this save, or into another of your save files. |
| **Edit values...** | Change any value: body, face, hair, eyes, makeup and colours. |
| **Export...** / **Import...** | Save a look to a file, or load one into a slot. |
| **Delete** | Empty a slot (backed up first). |
| **Add picture...** / **Remove picture** | Attach your own picture. |
| **Grab from the game...** | Take the 15 pictures from the game's screen. |
| **Community presets...** | Browse and import shared looks. |

A picture belongs to the look, so it follows the preset when you copy or move it.

### Grab the pictures from the game

1. Start Elden Ring, go to the mirror and open **Load Favorite**. Run the game in a window or borderless, at 16:9, and keep it uncovered.
2. In Roundtable, press **Grab from the game...**, check the pictures, then press **Keep these pictures**.
3. Close the game before you change any preset.

The portrait under the cursor glows in the game, so it is left out; move the cursor and grab again. Roundtable never sends the game a key or a click.

## 4. Community presets

![The Community presets window: a list of shared looks, with the picture of the selected one](images/g-save-community.png)

*The looks and their pictures come from Hapfel's er-character-presets library (MIT).*

**Community presets...** lists looks other players shared, with search and pictures. Press **Put in a preset slot...** to use one. You can download all the presets for offline use; a picture is fetched when you view its look.

## 5. Inspect saves

**Inspect saves...** lists every character in every save: level, stats, runes, time played and anything wrong the checks can see, including characters deleted in the game. It only reads copies.

## 6. From the command line

```
Roundtable-cli.exe save-check "C:\path\to\ER0000.sl2"
```

Lists the characters and counts the looks presets. Add `--json` for output a program can read. The exit code is 0, or 1 if the save can't be read.

## If something goes wrong

- **The Save tools card says the save-reading code isn't in this copy:** press **Choose the er-save-manager folder...**, then restart Roundtable.
- **A preset looks wrong after editing:** restore a backup on the **Save backups** tab.
- **A change won't apply:** close Elden Ring first.

## What was and wasn't tested

These checks are from before 0.107.0, which has not been tried with the game. Tested: reading real saves on copies, the preset tools, the pictures (including grabbing from the running game) and the editor inside Roundtable. **Not tested:** how every community look appears in the game, and display scaling above 100%.

[Back to the main page](../README.md) · [Convergence](CONVERGENCE.md) · [Randomizer](RANDOMIZER.md) · [Smithbox](SMITHBOX.md)
