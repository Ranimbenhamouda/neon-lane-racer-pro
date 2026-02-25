
## 👩‍💻 Author

Built by Ranim Ben Hamouda 
GitHub: https://github.com/Ranimbenhamouda

---
# 🚗 Neon Lane Racer PRO

A polished top-down arcade lane racing game built with **Python** and **Pygame**.  
This project demonstrates game architecture design, AI behavior logic, visual feedback systems, and modular OOP structure.

---

## 🎮 Overview

Neon Lane Racer PRO is a complete arcade racing experience featuring intelligent traffic AI, multiple atmospheric themes, power-ups, visual effects, persistent high scores, and both desktop and mobile-style controls.

The goal: survive as long as possible, avoid traffic, collect power-ups, and beat your high score.

---

## ✨ Features

### 🧠 Intelligent AI Traffic
- Dynamic braking behavior
- Lane-switching logic (avoidance + aggressive reactions)
- Real-time collision detection

### 🌆 Multiple Tracks & Atmospheres
- Night Neon
- Rain
- Fog  

Each theme modifies the visual style and gameplay ambiance.

### ⚡ Gameplay Mechanics
- Collectible pickups:
  - 🪙 Coins
  - 🚀 Nitro boost
  - 🛡 Shield
- Nitro acceleration system
- Screen shake & particle effects
- Persistent high score storage (`save.json`)

### 🎛 Complete Game Flow
- Main menu
- Options menu
- Pause system
- Fullscreen toggle
- Sound & music support (generated `.wav` files included)

### 📱 Mobile-Friendly Controls
- On-screen buttons
- Swipe (drag) lane change
- Fully playable with mouse (touchscreen compatible)

---

## 🛠 Tech Stack

- Python 3
- Pygame
- Object-Oriented Programming (OOP)
- Modular architecture
- Game loop implementation
- Collision system
- JSON data persistence

---

## 📦 Installation

```bash
pip install pygame
```

---

## ▶ Run the Game

```bash
python main.py
```

---

## 🎮 Controls (Desktop)

| Action | Key |
|--------|------|
| Steer / Lane Change | Arrow Keys / WASD |
| Accelerate / Brake | Up / Down |
| Nitro | Space |
| Pause | P or Esc |
| Toggle Fullscreen | F |
| UI Interaction | Mouse |
| Lane Change (Mobile Style) | Drag Left / Right |

---

## 📁 Project Structure

```
NeonLaneRacer/
│
├── main.py
├── save.json
├── src/
│   ├── game.py        # Core game loop & state management
│   ├── entities.py    # Player, traffic AI, pickups
│   ├── tracks.py      # Theme & environment logic
│   ├── ui.py          # Menus, overlays, buttons
│   ├── audio.py       # Sound & music handling
│   ├── settings.py    # Configuration & constants
│   └── utils.py       # Helper utilities
│
└── assets/
    └── audio/
```

---

## 🧩 Architecture Highlights

The project follows a modular and scalable architecture:

- Clear separation between game logic, UI, entities, and audio
- AI traffic behavior handled independently from rendering
- Centralized settings for easier balancing
- Expandable design for new tracks, power-ups, or game modes

This structure makes the project maintainable and production-oriented.

---

## 🚀 Future Improvements

- Executable packaging (PyInstaller build)
- Online leaderboard
- Additional tracks & difficulty modes
- Performance optimization
- Touch-optimized mobile deployment

---


