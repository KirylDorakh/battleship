# Battleship (Python CLI)

A terminal-based **Battleship** game written in Python.

This project was created as a learning exercise during a Python course.  
It features ship placement, turn-based shooting, hit/miss logic, and win detection.

---
## Features

- CLI gameplay (player vs AI)
- 6×6 board
- Ship placement validation (no adjacent ships)
- Hit / miss detection
- Win detection
---

## Run Locally

### 1) Clone the repo
```bash
git clone https://github.com/<YOUR_USERNAME>/battleship.git
cd battleship
```

### 2) Create and activate a virtual environment (recommended)

macOS / Linux:
```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows (PowerShell):
```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```
### 3) Run the game
```bash
python -m battleship.main
```
