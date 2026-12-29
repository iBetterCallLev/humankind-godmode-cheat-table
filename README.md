# Humankind Cheat Table — God Mode (v1.0.29.4742)

Unofficial update of the Cheat Engine table for **Humankind** (Steam), adapted for game version **1.0.29.4742**.  
Only the **God Mode** feature (player unit immortality in combat) is retained and tested in this table.

---

## 📌 Supported Game Version

| Parameter | Value |
| :--- | :--- |
| **Game** | Humankind |
| **Platform** | Steam (64-bit) |
| **Game Version** | `1.0.29.4742` |
| **Process** | `Humankind.exe` |
| **Required CE Version** | Cheat Engine 7.4 or higher |
| **Mono** | Enabled (the script activates Mono symbols automatically) |

> ⚠️ **Warning:** The table is bound to a specific game version via byte checks (`assert`). If the game updates, the script will fail to activate with the `Failure determining what ... means` error. In that case, offsets/symbols will need to be updated again.

---

## ⚙️ Features

- **[X] God Mode** — units controlled by the player (Human Player Only) take no damage in combat.
  - Works in **Manual turn-based battles** (Manual Battle).
  - Works in **turn-based auto-battles** (step-by-step simulation, including battles lasting 2+ turns).
  - ❌ **Does not work in Instant Resolve battles** — in this mode, the game does not calculate unit health via combat simulation (`ForceHealthRatio`); instead, it compares total army strength.

---

## 🚀 Installation & Usage

1. Launch **Cheat Engine 7.4** (or newer).
2. Launch **Humankind** via Steam and load a save / start a new game.
3. In Cheat Engine, select the `Humankind.exe` process.
4. Load the table file (`.CT`) via `File -> Load` (or drag and drop it into the CE window).
5. Activate the main script:
   - Check the box `[X] <= Humankind v1.0.29.4742 (Steam) Script - God Mode Only`.
6. Activate the cheat:
   - Check the box `[X] <== God Mode`.
7. Return to the game and verify it works in a manual battle or turn-based auto-battle.

> 💡 **Tip:** Save your game before using cheats so you can roll back if needed.

---

## 🛠️ What Was Changed in This Update (compared to v1.13)

The original script by Recifense (v1.13) was written for version `1.0.27.4539`. In version `1.0.29.4742`, Mono namespaces changed, but instruction bytes and internal offsets remained the same:

- `Amplitude.Mercury.AI:AIController:IsControlledByHuman` → `Amplitude.Mercury.AI.AIController:IsControlledByHuman`
- `Amplitude.Mercury.Simulation:DepartmentOfDefense:ForceHealthRatio` → `Amplitude.Mercury.Simulation.DepartmentOfDefense:ForceHealthRatio`

Verified offsets:
- `+0058` in `IsControlledByHuman` — bytes `48 8B C8 83 39 00 0F B6 80 28 02 00 00`
- `+0008` in `ForceHealthRatio` — bytes `48 89 75 F8 48 8B F1 48 89 55 D8 48 85 F6`
- Internal offsets `+228`, `+148`, `+204` confirmed in-game.

---

## ❓ FAQ

**The script won't activate and shows `Failure determining what ... means`. What should I do?**  
Most likely, the game version does not match `1.0.29.4742`. Check the version in the main menu/Steam. For another version, `define(...)` and `assert(...)` will need to be updated.

**Why does my unit die in Instant Resolve?**  
That's by design. Instant Resolve does not use the step-by-step combat simulation, so the `ForceHealthRatio` hook is not triggered. Use manual battle or turn-based auto-battle instead.

**Can I use this online / in multiplayer?**  
No. This table is intended for single-player only. Do not use it in multiplayer to avoid bans.

**My antivirus flags the table or CE.**  
Cheat Engine and its tables often trigger heuristic false positives. Make sure you downloaded the file from this repository, and add an exception if necessary.

---

## 🙏 Credits & License

- **Original script author:** Recifense (Script v1.13 for Humankind `1.0.27.4539`).
- **Update for `1.0.29.4742`:** iBetterCallLev.
- **Tools:** Cheat Engine 7.4+, Mono Dissector / .NET Info.

This project is distributed under the **MIT** license. You are free to use, modify, and redistribute the table provided original authorship is preserved. See the `LICENSE` file.

---

## ⚠️ Disclaimer

The table is provided "as is", without any warranties.  
Using cheats in single-player games may cause instability, crashes, or save corruption. The updater takes no responsibility for any consequences of using this table.
