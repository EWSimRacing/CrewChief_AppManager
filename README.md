<p align="center">
  <img src="CCAM_Logo.png" alt="Crew Chief App Manager logo" width="300">
</p>

# Crew Chief App Manager — Auto-Start Crew Chief for Sim Racing (Windows)

**Crew Chief App Manager (CCAM) automatically starts Crew Chief when you launch your racing sim and closes it when you exit** — no extra clicks, no background clutter, no forgetting your spotter before a race.

![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)

A lightweight, free, open-source automation tool for sim racers, by [Elliott Williams / EWSimRacing](https://www.instagram.com/ewsimracing).

## What it does

- Detects your sim when it launches
- Auto-starts Crew Chief with your sim
- Closes Crew Chief when you exit the sim
- Runs silently in the background via a Windows scheduled task

## Supported sims

Crew Chief App Manager watches for:

- **iRacing**
- **Le Mans Ultimate**
- **Assetto Corsa Competizione**
- **Assetto Corsa** and **Assetto Corsa EVO**
- **Automobilista 2**
- **rFactor 2**
- **RaceRoom Racing Experience**

## Installation

1. Download and unzip this folder anywhere on your PC (for example: `C:\CrewChiefAppManager`).
2. Double-click `Install.bat`.
3. Accept the prompt to allow PowerShell to make changes.
4. A scheduled task will be created that monitors the supported racing sims and launches Crew Chief when needed.

After installation, Crew Chief will automatically start and stop when you race.

## Uninstall

1. Go to the folder where you unzipped the tool.
2. Double-click `Uninstall.bat`.
3. Approve the admin prompt.
4. The scheduled task and log file will be removed automatically.

You can now safely delete the folder.

## FAQ

**How do I make Crew Chief start automatically with iRacing?**
Install Crew Chief App Manager once; it creates a scheduled task that detects iRacing (and the other supported sims) launching and starts Crew Chief for you, then closes it when you exit.

**Is Crew Chief App Manager free?**
Yes — free and open source under GPL v3.

**Does it change my Crew Chief settings?**
No. It only starts and stops the Crew Chief application alongside your sim.

## License

Licensed under the [GNU General Public License v3.0](LICENSE). You are free to use, modify, and share it, but any changes must remain open-source under the same license.

---

Tool by [EWSimRacing](https://www.instagram.com/ewsimracing) — building tools for the sim racing community. More at [ewsimracing.gg](https://ewsimracing.gg).
