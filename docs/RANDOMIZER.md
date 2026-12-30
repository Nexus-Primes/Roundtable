# The Item & Enemy Randomizer in Roundtable

[Back to the main page](../README.md)

The randomizer makes new game files, and you play them with your other mods. Roundtable runs it as a setup step before the game starts and loads what it makes.

**What you get**

- **PLAY** runs the randomizer first, on a page inside Roundtable.
- The game then starts through me3 with your other mods and DLLs.
- **Fix problems...** makes sure your seed's files are the ones loaded.

![The mod's About tab: the randomizer is listed under Setup steps, set to ask each time, with a Run now button](images/g-rando-step.png)

*The step is added by itself and asks each time. **Run now** runs it without pressing PLAY.*

---

## 1. Install it

1. Get the randomizer from Nexus Mods and install it with **Install a mod**, or unpack it into your Mods folder.
2. Open the mod. On its **About** tab, **Setup steps** adds **Item & Enemy Randomizer** by itself.

## 2. Play with a new seed

1. Press **PLAY** and choose **Run it, then launch**.

![The question PLAY asks: Run it then launch, Skip this time, or Cancel](images/g-rando-play.png)

2. The randomizer opens on a page inside Roundtable. Set your options, and tell it where `eldenring.exe` is if it asks.

![The randomizer drawn on a page inside Roundtable, with the three steps above it](images/g-rando-inside.png)

3. Click **Randomize items and enemies** and wait for it to finish.
4. Press **Close randomizer**. The game starts with your other mods.

> **Do not use the randomizer's own "Launch Elden Ring" button.** It starts the game with its own loader, **without your other mods**.

## 3. Replay your last seed

Press **PLAY** and choose **Skip this time**. The files from your last run are loaded again.

To change what PLAY does, set the step on the **About** tab to **Ask me each time**, **Run before every launch** or **Only when I click Run**.

## 4. Make sure your seed is what loads (Fix problems)

The randomizer writes its files (`regulation.bin`, `map`, `msg` and so on) into its own folder. The game uses them only if the mod's profile loads that folder.

- After you close the randomizer, Roundtable offers to add it (**Randomizer's generated files**). You can also press **Fix problems...** on the mod's page.
- The same fix switches off the randomizer's bundled vanilla files (`diste/Vanilla`), which would replace your seed.
- Every fix is backed up and can be undone.

![Fix problems offering the randomizer's generated files and switching off its bundled vanilla files](images/g-rando-fix.png)

*The health check can say "No problems found" and still offer these two. They aren't mistakes; they make your seed load.*

## 5. Your DLLs

Add your DLL preset on the mod's **Components** tab (**Add DLL preset**). The DLLs load when Roundtable starts the game, so you don't need to add them in the randomizer as well.

## 6. If it isn't randomized

1. Press **Fix problems...** and apply both randomizer changes if they are offered.
2. Start the game with **PLAY** in Roundtable, not from the randomizer or another launcher.
3. Still not? Use **Report a problem** on the **Tools** page.

## Good to know

- The randomizer opens in its own window if Windows display scaling isn't 100%, or if you switch off **Settings → Mods and safety → Show the Item & Enemy Randomizer inside Roundtable (experimental)**. PLAY then waits for you to close it.
- **Back** leaves the randomizer running. Closing Roundtable asks first.
- Spoiler logs are in the randomizer's `spoiler_logs` folder.
- Play **offline**. Modded online play can get your account banned.

## What was and wasn't tested

These checks are from before 0.107.0, which has not been tried with the game. Tested on a real setup: the randomizer inside Roundtable (clicking and typing), the hand-over to the game, and the game starting with a randomized seed. **Not tested:** display scaling above 100%.

[Back to the main page](../README.md) · [Convergence](CONVERGENCE.md) · [Save editor](SAVE-EDITOR.md) · [Smithbox](SMITHBOX.md)
