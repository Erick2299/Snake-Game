# 🐍 Snake Game

A classic Snake game built with Python and Pygame, featuring a retro terminal aesthetic with smooth animations and polished visuals.

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat&logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-2.x-darkgreen?style=flat)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat)

---

## Demo

> *(Add a GIF or screenshot here)*

---

## Features

- Retro terminal green-on-black aesthetic with subtle grid
- Animated food with pulsing glow effect
- Snake head with directional eyes and body gradient
- Input queue — prevents false self-collision from fast key presses
- Score tracker with persistent best score per session
- Start screen and Game Over overlay
- Restart without closing the window

---

## Getting Started

### Prerequisites

- Python 3.8 or higher
- pip

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/snake-game.git
cd snake-game

# Install dependencies
pip install pygame

# Run the game
python snake_game.py
```

---

## Controls

| Key | Action |
|-----|--------|
| `↑` `W` | Move up |
| `↓` `S` | Move down |
| `←` `A` | Move left |
| `→` `D` | Move right |
| `R` | Restart after Game Over |
| `ESC` | Return to main menu |

---

## Project Structure

```
snake-game/
├── snake_game.py   # Main game — all logic and rendering
└── README.md
```

---

## How It Works

The game runs on a 30×30 grid where each cell is 20×20 pixels. The snake is stored as a list of `(column, row)` tuples. Each frame, a new head is inserted at the front and the tail is removed — giving the illusion of movement without updating every segment individually.

Two bugs common in Snake implementations are fixed here:

- **Opposite direction collision** — the check is made against the last queued direction, not the current one, so rapid inputs can't reverse the snake into itself.
- **Tail self-collision** — the tail segment is excluded from the collision check since it vacates its cell the same tick the head would enter it.

---

## Built With

- [Python](https://www.python.org/) — core language
- [Pygame](https://www.pygame.org/) — window, input, and rendering

---

## License

Distributed under the MIT License. See `LICENSE` for more information.
