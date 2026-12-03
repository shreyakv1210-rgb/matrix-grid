# MATRIX.SUDOKU

A lightweight, terminal-inspired Sudoku web application built with vanilla HTML, CSS, and JavaScript. Designed with a dark-mode matrix interface, procedural board generation, and zero external dependencies.

## Features

- **Procedural Puzzle Generation:** Dynamically generates valid, solvable 9×9 Sudoku grids using a randomized backtracking algorithm.
- **Difficulty Scaling:** Supports Easy, Medium, and Hard modes by adjusting initial cell density.
- **Smart Grid Highlighting:** Automatically highlights active rows, columns, 3×3 subgrids, and matching digits across the board.
- **Full Keyboard & Mouse Controls:** Navigate seamlessly using arrow keys and number inputs (`1–9`), or use the interactive on-screen keypad.
- **Live Telemetry:** Includes a real-time session timer, mistake tracking (`3-strike` lockout), and an instant single-cell hint system.

## Controls

| Action | Keyboard | Mouse / Touch |
| :--- | :--- | :--- |
| **Navigate Grid** | `Arrow Keys` | Click any cell |
| **Enter Number** | `1` – `9` | Click on-screen numpad |
| **Clear Cell** | `Backspace` / `Delete` / `0` | Click `DEL` button |

## Deployment

This project is a single-file static web app (`index.html`) ready for instant hosting via **GitHub Pages**:

1. Navigate to **Settings** → **Pages** in this repository.
2. Under **Build and deployment**, set the source branch to `main` and folder to `/ (root)`.
3. Save the configuration to publish the live application.
