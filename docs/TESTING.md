# Testing a real mod with Roundtable

Roundtable's automatic tests use made-up mods. They can't tell whether a real Nexus mod installs, updates, reinstalls and launches on a real PC.
If you can test one on a clean Windows (a new user account or a virtual machine with the game), the result is worth a lot.

## The steps

Do them in order, for one mod. Write down `pass`, `fail` or `n/a` (and why) for each.

| Step | What to do | A pass looks like |
|---|---|---|
| 1. Install | Install the mod from its Nexus page. With a Premium account Roundtable downloads it; with a free account you press **Manual download** on Nexus and Roundtable picks the file up from Downloads | The mod is installed, has a profile, and its page shows nothing red |
| 2. Install, other account type | Remove it and install again the other way (Premium or free) | The same result as step 1 |
| 3. Update | Install an older file of the mod, then press **Update this mod** on its **Updates** tab | The update is applied and **Undo last update** is offered |
| 4. Reinstall | On the mod's page: **More → Reinstall (a fresh copy)...** with **Fully fresh** ticked | Your old copy is in *Retired > Reinstalled*; the mod is as step 1 left it |
| 5. Undo the reinstall | **More → Undo last reinstall** | The old copy is back as it was |
| 6. Launch | Press **PLAY** | The game reaches the title screen |
| 7. Uninstall | On the mod's page: **More → Delete...** | It moves to *Retired > Deleted mods*; nothing is erased |
| 8. Restore | **Tools → Deleted mods**: put it back | It starts again |

## What to write down

The Roundtable version (bottom right of the window), the mod and its version, the game version, the Mod Engine 3 version, your Windows version, and `pass`, `fail` or `n/a` for each step.
Add a screenshot of anything odd. Then open an issue with the [bug form](https://github.com/Nexus-Primes/Roundtable/issues/new/choose) (it takes results too),
or send the text in a pull request as `docs/verified/<mod>.md`.

Mods most wanted: Reforged, Convergence, Seamless Co-op, Elden Vins, and any single-DLL mod.

## Please don't

Test on your only copy of your saves (back them up first; Roundtable makes its own copies, but a test is a test), post your Nexus key, or share files from a mod's download.
