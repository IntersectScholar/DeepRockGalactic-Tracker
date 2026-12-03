# DeepRockGalactic-Tracker

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0d9488?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0891b2?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-0284c7?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-db2777?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-9333ea?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

**A lightweight, cross‑platform companion that logs every mission, resource haul and player stat while you dive into the caves of Hoxxes.**
[![Latest release](https://img.shields.io/github/v/release/IntersectScholar/DeepRockGalactic-Tracker?style=for-the-badge&color=blue)](https://github.com/IntersectScholar/DeepRockGalactic-Tracker/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Platforms: Windows · Linux](https://img.shields.io/badge/Platforms-Windows%20%7C%20Linux-orange?style=for-the-badge)](https://github.com/IntersectScholar/DeepRockGalactic-Tracker)

---

## 1️⃣ Get Started in a Blink

| Step | What to do |
|------|------------|
| **1** | Download the latest zip from the **[Releases page](https://github.com/IntersectScholar/DeepRockGalactic-Tracker/releases)** (Windows `.exe` or Linux binary). |
| **2** | Extract to a folder of your choice. No installer, no admin rights required. |
| **3** | Launch `DRGTracker` and point it to your game’s data folder (the UI will prompt you). |
| **4** | Play – the tracker runs silently in the background, saving JSON logs under `~/DRGTracker/logs`. |

> **Tip:** The first launch creates a `config.toml` with sensible defaults; you can edit it later to change the log retention period or enable per‑mission CSV export.

---

## 2️⃣ What It Actually Records

- **Mission metadata** – map, difficulty, duration, squad composition.
- **Resource tallies** – total nitra, gold, ruby, and any special finds.
- **Player performance** – kills, deaths, revives, and personal XP gain.
- **Session summary** – a concise CSV ready for spreadsheets or community leaderboards.

All data is stored locally; nothing is sent to the internet unless you manually share the files.

---

## 3️⃣ Command‑Line Quick‑Controls

> The tool ships with a tiny CLI for power users. Run `drgtracker --help` to see the full list.

```bash
# Show the most recent mission in the console
drgtracker view --last

# Export the last 10 missions to CSV
drgtracker export --count 10 --format csv

# Purge logs older than 30 days
drgtracker clean --days 30
```

These commands are optional – the graphical overlay works perfectly on its own.

---

## 4️⃣ Extending the Tracker (Developer Corner)

If you want to plug your own analytics or integrate with a Discord bot, the project provides:

- A **Rust‑based core** exposing a `drg_tracker` crate (see `Cargo.toml`).
- A **WebSocket endpoint** (`ws://localhost:4242`) that streams live updates.
- Example scripts in the `examples/` folder (Python, Bash) that demonstrate how to consume the stream.

Pull requests adding new output formats or UI skins are welcome!

---

## 5️⃣ Known Limits & Roadmap

| Current limitation | Planned improvement |
|--------------------|----------------------|
| No native macOS binary (community build in progress) | Official macOS support (Q3 2025) |
| Only JSON and CSV exports | Add SQLite backend for query‑able history |
| No in‑game overlay on Linux (requires X11) | Wayland‑compatible overlay (later 2025) |

We track issues on the **[GitHub Issues]** page; feel free to up‑vote the features that matter most to you.

---

## 6️⃣ Frequently Asked Bits

**Q: Does the tracker affect game performance?**
A: It runs in a separate thread and uses < 5 ms of CPU on a typical session – negligible impact.

**Q: Can I sync logs between machines?**
A: The tool does not include a sync feature, but you can copy the `logs/` folder to any cloud storage service you prefer.

**Q: Is utility possible with this tool?**
A: No. It only reads local game files and never writes to them. All data is read‑only.

---

## 7️⃣ Join the Cave‑Crew

- **Report bugs / request features:** Open an issue with a short description and, if possible, a log excerpt.
- **Contribute code:** Fork, commit, and submit a PR; we run CI on Windows and Linux automatically.
- **Show off your stats:** Share screenshots of your CSV or UI overlay on the **#drg‑tracker** Discord channel (link in the repo Wiki).

---

*DeepRockGalactic‑Tracker* is built for miners who love data as much as they love blasting alien bugs.
Whether you’re on Windows or Linux, the tool stays out of the way and lets you focus on the haul.

---

© DeepRockGalactic-Tracker, 2026. All rights reserved.