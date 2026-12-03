# 🎮 ConsoleDeck

> **[🇺🇦 Українська версія (Ukrainian)](README.uk.md)**

**ConsoleDeck** is a DIY 9-key hardware macro pad & application launcher powered by **Arduino** (USB Serial at `9600 baud`) and **Python** (`Pygame` GUI configurator + headless background listener).

---

## ✨ Key Features

- **9 Configurable Hardware Buttons:** Map each physical key on your Arduino deck to an action stored in `config.json`.
- **Supported Action Types:**
  - 🌐 **Websites:** Open any URL in your default browser (with automatic favicon fetching in the GUI).
  - 🚀 **Apps & Scripts:** Launch executable files or scripts (with built-in file picker).
  - ⌨️ **Keyboard Macros & Hotkeys:** Send key combinations (`CTRL`, `SHIFT`, `ALT`, `WIN`, `F1–F12`, `0–9`, `A–Z`, arrows, `ENTER`, `ESC`, etc.) via WinAPI on Windows or `xdotool` on Linux.
- **Auto-Discovery of Arduino Port:** Automatically scans serial ports for `arduino`, `ch340`, `ch341`, `ftdi`, or `usb-serial` devices.
- **Two Modes:**
  - **GUI Mode (`--gui`):** Resizable `Pygame` interface with custom button labels, type shortcuts, validation, and live config saving.
  - **Headless / Background Mode:** Lightweight serial listener (`main.py`, `no_ui.bat`, `run_hidden.vbs`) with zero UI overhead.

---

## 📁 Project Structure

- `main.py` — entry point, CLI flags (`--gui`), serial listener thread, and config saving.
- `gui.py` — `Pygame` visual editor, icon cache, and `tkinter` file/text dialogs.
- `logic.py` — Arduino port auto-detection, config validation, logging, and macro/action execution.
- `console_deck_v2_arduino_code/console_deck_v2.ino` — Arduino firmware for the 9-button hardware deck.
- `no_ui.bat` / `run_hidden.vbs` — Windows scripts for running silently in the background.
- `AUTOSTART_TUTORIAL_EN.md` / `AUTOSTART_TUTORIAL_UA.md` — autostart setup guides.

---

## ✅ Requirements & Installation

- **Windows** or **Linux** PC, **Python 3.11+**

```bash
pip install pygame pyperclip pyserial
```

On **Linux** (required for keyboard macros):
```bash
sudo apt install xdotool
```

---

## ▶️ Usage

**Open visual editor (GUI):**
```bash
python main.py --gui
```

**Run background listener only (headless):**
```bash
python main.py
```

---
> 🌐 **[Перейти до українського опису →](README.uk.md)**
