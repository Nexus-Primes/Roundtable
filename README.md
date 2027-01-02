<p align="center"><img src="docs/images/logo.png" alt="Roundtable - Elden Ring mod manager" width="260"></p>

<h1 align="center">Roundtable</h1>

<p align="center"><b>Install a mod, press PLAY, play co-op with your friends.</b><br>A mod manager for Elden Ring on Windows. No digging through folders, no programming.</p>

<p align="center"><a href="https://github.com/Nexus-Primes/Roundtable/releases/latest"><b>Download for Windows</b></a></p>

<p align="center">Guides: <a href="docs/CONVERGENCE.md">Convergence</a> · <a href="docs/RANDOMIZER.md">Randomizer</a> · <a href="docs/SAVE-EDITOR.md">Save editor and characters</a> · <a href="docs/SMITHBOX.md">Smithbox</a> · <a href="docs/FEATURES.md">Everything it can do</a></p>

![A mod's page in Roundtable, with the PLAY button](docs/images/p-modpage.png)

---

## Get started

1. **Download** the file ending in `-windows.zip` from the [latest release](https://github.com/Nexus-Primes/Roundtable/releases/latest).
2. **Extract** it into a simple folder such as `C:\Tools\Roundtable`. Not Downloads, the Desktop, OneDrive or the game folder.
3. **Open `Roundtable.exe`.** If Windows says *Windows protected your PC*, click **More info**, then **Run anyway** (the program isn't signed with a paid certificate).
4. **Follow Guided setup.** It finds the game, helps you install me3 (the program that loads mods) if it is missing, and takes you to your first launch.

You need Elden Ring on Steam. A free [Nexus Mods](https://www.nexusmods.com) key is optional: with it Roundtable can show mod pictures and check for updates.

<details>
<summary><b>Where to find your Nexus key</b></summary>

1. Log in at [nexusmods.com](https://www.nexusmods.com), click your profile picture and open **Site preferences**.
2. Open **API Keys** and scroll to **Personal API Key** at the bottom. Create one if none is shown, and copy it.
3. In Roundtable open **Settings → Online**, paste it into **Nexus API key** and press **Test key**.

Treat it like a password. Roundtable keeps it encrypted on your PC and sends it only to Nexus Mods. With a free account you press Nexus's **Mod Manager Download** button to get a file (turn on **Nexus download buttons** in the same Settings tab). Premium downloads by itself.
</details>

---

## Install and play

Press **Install a mod**: search Nexus, or choose a `.zip` you already have (`.7z` and `.rar` need [7-Zip](https://www.7-zip.org)). Roundtable shows what's inside first, fixes the usual profile mistakes and can undo the install. Then press **PLAY**. It warns you about problems it can see, and tells you if the game started without your mod.

Don't know where to start? **Starter packs** suggest mods by what you want to do.

## Seamless Co-op and friends

The **Elden Ring** page installs, updates and plays Seamless Co-op. Keep co-op profiles with their own password and save, and send a friend a code so their setup matches yours.

![The Elden Ring page with the Seamless Co-op card](docs/images/p-vanilla.png)

On a mod's page, **Friends** checks that you're ready and writes the invite. **Can't connect? Compare with a friend** shows what differs between two PCs.

![The Friends window: a checklist and an invite to copy](docs/images/p-friends.png)

## Add-ons: ReShade, DLLs and programs

- **ReShade presets:** see each preset on pictures of the game before you use it, switch with one button, and undo. ReShade works offline or with Seamless Co-op only. You can install and update ReShade itself from **Add-ons > Programs** (downloaded from [reshade.me](https://reshade.me)).
- **DLL add-ons:** the DLL mods you use, with update checks and reusable DLL presets. A DLL folder keeps a copy of each one, so you can still check it after deleting its mod.
- **Programs:** me3, Smithbox, WitchyBND and other modding tools, installed and updated from one list.

![The ReShade tab: a preset shown on a picture of the game](docs/images/p-reshade.png)

![The Programs tab with install and update buttons](docs/images/p-programs.png)

## Your saves

Your saves are backed up before every launch, with an optional second copy elsewhere and two-way sync between PCs that never picks a winner for you. The **Characters** page shows the characters in your save files. Deleting always makes a backup first.

![The Characters page listing the characters in each save](docs/images/p-characters.png)

## Staying up to date

**Check for updates** looks at your mods, DLL add-ons and programs together. **Update all** (Nexus Premium) does the safe mods, with undo. Roundtable updates itself (signed releases) and can go back to the version you had.

![The Overview page with updates waiting](docs/images/p-overview.png)

## Make it yours

Four colour schemes, four accent colours, interface size from 80% up, and keyboard shortcuts (**Ctrl+K** goes anywhere).

![The four colour schemes: Dark, Midnight, Light and Black](docs/images/themes.png)

---

## Something went wrong?

- **Why did it crash?** lists the likely causes, most likely first.
- **Fix problems...** offers repairs you tick one by one, with undo.
- **Find the cause** narrows a crash down to the one DLL or folder.
- **Copy crash report** gives you text to paste when asking for help, with your Windows user name removed.

![The Fix problems window](docs/images/p-fix.png)

<details>
<summary><b>The game started but my mod isn't there</b></summary>

Press **Why did it crash?** on the mod's page, or open **Tools → PC check**. Then press **Fix problems...**. Make sure the mod, Roundtable and your Mods folder are not inside OneDrive or the game folder.
</details>

<details>
<summary><b>My friend can't join</b></summary>

Use **Friends → Can't connect? Compare with a friend** on both PCs. The usual cause is a different Seamless Co-op version or password.
</details>

<details>
<summary><b>I changed a save-file ending and my character disappeared</b></summary>

It is still in the old save file. Copy it across on the **Characters** page, or accept the copy offered when you change the ending.
</details>

<details>
<summary><b>Do I need Nexus Premium?</b></summary>

No. Free accounts use the **Mod Manager Download** button on Nexus. Premium downloads by itself.
</details>

<details>
<summary><b>Can I get banned?</b></summary>

Playing modded **online** can get an account banned. Roundtable never switches online mode on. Play offline, or use Seamless Co-op, which has its own network.
</details>

<details>
<summary><b>Where is my data, and how do I uninstall?</b></summary>

A new install keeps settings, backups and undo history in `%LOCALAPPDATA%\Roundtable\data`; **Tools → Storage** shows where yours is. To uninstall, close Roundtable and delete its folder (and the data folder if you want it gone too). Your mods and saves are not touched.
</details>

---

## Privacy and safety

- Nothing of yours is uploaded. Your Nexus key and Discord webhook are stored encrypted on your PC.
- Roundtable talks to GitHub and Nexus Mods (updates, mod pages, shared looks), and to Microsoft, Discord or Pastebin only when you ask (installing a runtime, a webhook, a friend's link).
- Changes to your saves and mod files are backed up first. Releases are signed.
- Mods are always downloaded from their author's page. This project doesn't host mod files.

## Credits

An unofficial fan tool, not affiliated with FromSoftware, Bandai Namco, Nexus Mods or the authors of me3 and Seamless Co-op. Thanks to **me3 / ModEngine 3** (garyttierney), **Seamless Co-op** (LukeYui), **Hapfel** (save reading and community looks, used with permission) and **ER-Save-Editor** (ClayAmore, Apache-2.0). Third-party software is listed in `THIRD-PARTY-NOTICES.txt`.

*Elden Ring* is a trademark of FromSoftware / Bandai Namco. The mods in the screenshots are invented. The game pictures in the ReShade screenshot, and those in the Windows download for preset previews, are screenshots of ELDEN RING (© FromSoftware / Bandai Namco).

**Found a bug or have an idea?** Open an [issue](https://github.com/Nexus-Primes/Roundtable/issues), or use **Tools → Report a problem**.
