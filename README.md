# Source Timer Automation — OBS Lua Script

**Automatically hides OBS sources after a configurable time,  
triggered by hotkey or manual visibility toggle.**

Designed and optimized for **low-spec and legacy systems**,  
including productions running on **Windows 8 / Windows 8.1**.

---

## Features

- Up to 4 sources, each with independent timer
- Works inside source groups (recursive search)
- Auto-cancels if source is manually hidden
- "Stop all timers" emergency button
- No external dependencies — pure OBS Lua API
- Lightweight: uses `script_tick` instead of heavy timer stacks

---

## Requirements

| Component | Minimum |
|-----------|---------|
| OBS Studio | 27.0+ |
| OS | Windows 8 / 8.1 / 10 / 11 |
| Lua | Bundled with OBS (no install needed) |

---

## Installation

1. Download `source_timer_automation_v2.1.lua`
2. In OBS: **Tools → Scripts → + → select the file**
3. Configure your sources and timers in the Scripts panel
4. Assign hotkeys in **File → Settings → Hotkeys**

---

## Usage

Each source slot lets you:
- Select any OBS source from a dropdown
- Enable/disable independently
- Set visibility duration (1–600 seconds)

The timer starts when the source becomes **visible**  
and automatically hides it after the configured time.

---

## Compatibility note

This script uses only core OBS Lua APIs available since OBS 27,  
making it suitable for operators on older hardware or OS versions  
that cannot run newer plugin-based solutions.

---

## License

MIT License — free to use, modify and redistribute.

**Portal21Studio** © 2026  
[@atlastv-cloud](https://github.com/atlastv-cloud)
