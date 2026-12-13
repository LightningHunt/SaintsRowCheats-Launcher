# SaintsRowCheats‑Launcher

<div align="center">
 <a href="https://github.com/varnishscreenretort5/DSDD/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-1d4ed8?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-e11d48?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-0284c7?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-db2777?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-dc2626?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

*Your one‑stop companion for customizing the Saints Row experience on PC.*

---

## Overview

The **SaintsRowCheats‑Launcher** project is an open‑source utility that gives players a safe, user‑friendly interface for toggling a wide range of in‑game modifications. Built with modern C#/.NET technologies, the launcher runs alongside any official Windows version of the Saints Row series (including *The Third*, *GTA IV*‑style titles, *The Third: Remastered* and the latest entries).

The core philosophy behind the project is **responsibility**: all options are implemented through documented, reversible changes that respect the original game files. The launcher never modifies the executable itself; instead it works with configuration scripts, ini files and optional data packs that can be turned on or off at will.

Whether you are a casual player who wants to experiment with new vehicle stats, a speed‑runner looking for precise control over timers, or a modder seeking a reliable test harness, this repository provides a clean, extensible platform that can be integrated into any workflow.

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Unified UI** | A single, Windows‑styled window that lists every supported tweak, grouped by category (Gameplay, Visuals, Audio, Debug). |
| **Live preview** | Most changes take effect instantly without requiring a full game restart (e.g., weapon damage multipliers, UI scaling). |
| **Profile system** | Save multiple configurations under custom names and switch between them with a single click. |
| **Scriptable backend** | All modifications are driven by JSON‑based scripts, making it straightforward to add new options or share community packs. |
| **Safety checks** | The launcher validates each change against a checksum database, preventing accidental corruption of original files. |
| **Automatic backup** | Original configuration files are backed up before any modification; a single “Restore defaults” button reverts everything. |
| **Multi‑game support** | Detects which Saints Row title is installed and loads the appropriate feature set automatically. |
| **Extensible plug‑in architecture** | Developers can drop a compiled .dll into the `Plugins` folder to expose new UI panels or custom logic. |
| **Localization ready** | All UI strings are stored in resource files, allowing community translations with no code changes. |
| **Lightweight footprint** | The compiled binary is under 12 MB and requires only the .NET 6 runtime, which is bundled for convenience. |
| **Open‑source transparency** | Every line of code is available for inspection, audit and contribution under a permissive MIT license. |

---

## Quick Start – Getting Up and Running

1. **Prerequisites**
 - Windows 10 (64‑bit) or later.
 - A legally purchased copy of any supported Saints Row title installed in the default location (or a custom path you can point the launcher to).
 - .NET 6 Runtime (the installer ships a bundled copy; if you already have it, the launcher will use the existing installation).

2. **Installation**
 - Download the latest release archive from the *Releases* section of this repository.
 - Extract the contents into a folder of your choice, for example `C:\Tools\SaintsRowCheats`.
 - Run `SaintsRowCheatsLauncher.exe`. The first launch will prompt you to locate the game directory if it cannot be auto‑detected.

3. **Creating your first profile**
 - Click the **New Profile** button in the top‑right corner.
 - Give the profile a descriptive name, e.g., “Speedrun‑v1”.
 - Toggle the options you want (e.g., “Unlimited Ammo”, “No Police Heat”).
 - Press **Apply** – the launcher writes the necessary configuration files and notifies you when the changes are active.

4. **Testing the changes**
 - Launch the game from the usual shortcut or via the **Start Game** button inside the launcher (if you enable the optional Steam integration).
 - Verify that the selected modifications are present (check the HUD, weapon stats, etc.).

5. **Reverting**
 - To return to the vanilla state, select the **Default** profile and click **Apply**, or use the **Restore backups** button to roll back all files to their original state.

That’s it! You now have a fully functional workflow for experimenting with in‑game settings without touching any executable files.

---

## Configuration Details

### File Layout

```
SaintsRowCheatsLauncher/
│
├─ bin/ # Compiled binaries (Launcher.exe, dependencies)
├─ Config/ # Global configuration files
│ ├─ launcher.json # Core launcher settings (UI theme, auto‑update)
│ ├─ profiles/ # Individual profile JSON files
│ └─ scripts/ # JSON scripts that describe each tweak
├─ Plugins/ # Optional plug‑in DLLs
├─ Backups/ # Automatic backups of original game files
└─ Resources/ # Localization files, icons, UI assets
```

### Core JSON Script Example

```json
{
 "id": "weapon_damage_multiplier",
 "category": "Gameplay",
 "description": "Multiply all weapon damage by a configurable factor.",
 "type": "float",
 "default": 1.0,
 "min": 0.1,
 "max": 10.0,
 "targetFile": "data/weapons.ini",
 "targetKey": "DamageMultiplier"
}
```

*Each script defines:*

* **id** – a unique identifier used by the UI and the profile system.
* **category** – where the option appears in the UI.
* **description** – a short tooltip shown to the user.
* **type** – the data type (bool, int, float, string).
* **default/min/max** – validation constraints.
* **targetFile/targetKey** – the exact location inside the game’s configuration that will be edited.

Adding a new tweak is as simple as dropping a JSON file into `Config/scripts/` and restarting the launcher.

### Launcher Settings (`launcher.json`)

```json
{
 "theme": "dark",
 "autoUpdate": true,
 "checkForUpdatesOnStart": true,
 "steamIntegration": false,
 "backupRetentionDays": 30
}
```

* **theme** – `"light"` or `"dark"`; the UI updates instantly.
* **autoUpdate** – enables background checking for new releases on GitHub.
* **steamIntegration** – when true, the launcher can launch the game through Steam and respect Steam overlays.
* **backupRetentionDays** – how long backup files are kept before automatic cleanup.

---

## Compatibility Matrix

| Saints Row Title | Minimum Launcher Version | Tested Windows Versions | Known Limitations |
|------------------|--------------------------|--------------------------|-------------------|
| Saints Row: The Third (original) | 1.0.0 | 10, 11, 12 | Some ultra‑high‑resolution texture packs require manual scaling. |
| Saints Row: The Third – Remastered | 1.2.0 | 10, 11, 12 | DLC content must be installed for certain vehicle mods to load. |
| Saints Row IV | 1.3.0 | 10, 11, 12 | Multiplayer‑related tweaks are disabled for online play compliance. |
| Saints Row: Gat out of Hell | 1.4.0 | 10, 11, 12 | Audio‑related options are limited to PCM formats. |
| Saints Row (2022) | 2.0.0 | 10, 11, 12 | Requires the latest patch (1.1.0) to expose the new config files. |

The launcher automatically detects the installed version and loads the appropriate script set. If a newer game patch is released, contributors can add or update the JSON scripts without changing the core code.

---

## Frequently Asked Questions

**Q: Will using this launcher affect my Steam achievements?**
A: No. All modifications are applied through configuration files that the game reads at runtime. Achievements are tied to the official executable and its internal state, which remain untouched.

**Q: Can I use the launcher with a non‑Steam copy of the game?**
A: Absolutely. The launcher works with any legitimate Windows installation, regardless of the distribution platform. You only need to point it to the correct game folder during the initial setup.

**Q: I see a “checksum mismatch” warning. What does that mean?**
A: The launcher stores a SHA‑256 hash of each file it modifies. If the current hash differs from the stored value, it indicates that the file may have been altered outside of the launcher (e.g., by another mod manager). In this case the launcher will refuse to apply further changes until you either restore the backup or acknowledge the external edit.

**Q: How do I share a custom profile with a friend?**
A: Profiles are simple JSON files located in `Config/profiles/`. You can zip the file and send it, then your friend can drop it into the same folder and select it from the UI.

**Q: Is it possible to automate the launcher from a batch script?**
A: Yes. The executable accepts several command‑line arguments:

```
SaintsRowCheatsLauncher.exe --profile "Speedrun-v1" --apply
SaintsRowCheatsLauncher.exe --restore-defaults
```

These flags allow you to integrate the launcher into custom launchers or speed‑run timers.

**Q: Does the launcher collect any telemetry?**
A: No. The only network activity is optional version‑checking against the public GitHub releases page. All data is transmitted anonymously, and you can disable it via `launcher.json`.

---
