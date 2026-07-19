# Linux Text Editors Cheat Sheet: Vim, Nano, and Emacs

This guide provides a quick reference for the three most common command-line text editors in Linux.

## Quick Comparison
- **Nano**: Simplest, easiest for beginners. Uses `Ctrl` key combinations.
- **Vim**: Powerful, fast, installed everywhere. Uses different "modes".
- **Emacs**: Highly extensible, powerful. Uses `Ctrl` and `Meta` (Alt) key chords.

---

## 1. Nano (Beginner Friendly)
Nano is straightforward and modeless. You just start typing, and commands are visible at the bottom of the screen.

| Action | Command / Shortcut |
| :--- | :--- |
| **Open a file** | `nano filename.txt` |
| **Modes** | None (always ready to type) |
| **Save (Write Out)** | `Ctrl + O`, then press `Enter` |
| **Delete character** | `Backspace` or `Delete` |
| **Delete entire line** | `Ctrl + K` (Cut text) |
| **Exit (no save)** | `Ctrl + X`, then press `N` if prompted |
| **Save and Exit** | `Ctrl + X`, press `Y` (Yes), then press `Enter` |

---

## 2. Vim / Vi (Intermediate to Advanced)
Vim is highly efficient but relies on different "modes". You start in **Normal Mode** (used for navigation and commands) and must switch to **Insert Mode** to type text.

| Action | Command / Shortcut |
| :--- | :--- |
| **Open a file** | `vim filename.txt` |
| **Enter Insert Mode** | `i` (insert before cursor) or `a` (append after cursor) |
| **Return to Normal Mode**| `Esc` |
| **Save** | `Esc` then `:w` then `Enter` |
| **Delete character** | `x` (in Normal Mode) |
| **Delete entire line** | `dd` (in Normal Mode) |
| **Exit (no save)** | `Esc` then `:q!` then `Enter` (forces quit without saving) |
| **Save and Exit** | `Esc` then `:wq` then `Enter` (or simply `ZZ` in Normal Mode) |

> [!TIP]
> Always press `Esc` a couple of times if you are unsure which mode you are in Vim. This guarantees you are back in Normal Mode, allowing you to save or exit.

---

## 3. Emacs (Advanced)
Emacs uses complex key chords. `C-` stands for `Ctrl`, and `M-` stands for `Meta` (usually the `Alt` key or `Esc` key).

| Action | Command / Shortcut |
| :--- | :--- |
| **Open a file** | `emacs filename.txt` |
| **Modes** | Modeless for typing, uses key chords for commands |
| **Save** | `Ctrl + X` then `Ctrl + S` (`C-x C-s`) |
| **Delete character** | `Backspace` or `Ctrl + D` |
| **Delete entire line** | `Ctrl + K` (Kills line from cursor to end) |
| **Exit (no save)** | `Ctrl + X` then `Ctrl + C` (`C-x C-c`) (type `no` if asked to save) |
| **Save and Exit** | `Ctrl + X` then `Ctrl + S`, followed by `Ctrl + X` then `Ctrl + C` |

> [!NOTE]
> In Emacs notation, `C-x C-s` means "Hold Ctrl and press X, then hold Ctrl and press S".
