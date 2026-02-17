# Koala-Jump-Game-Game-Design-Project-
Koala Jumper is a 2D platform-jumping game built with **HTML5 Canvas + Vanilla JavaScript**. Jump upward, avoid hazards, collect power-ups, and try to beat your best score!

---

## How to Run

### Option 1 (Recommended): VS Code + Live Server
1. Open the project folder in **VS Code**
2. Install the extension **Live Server** (Ritwick Dey)
3. Right-click the HTML file → **Open with Live Server**

### Option 2: Open in Browser
- Double-click the `.html` file and open it in Chrome/Safari/Edge.

> If sound doesn’t play at first, click inside the game once (browser audio rules). :contentReference[oaicite:1]{index=1}

---

## Controls
- **← / →**: Move left/right  
- **Space**: Jump (double jump supported)  
- **H**: Revive (only if you have ❤️ hearts)  
- **M**: Back to menu  
- **1**: Start **Finish Mode**  
- **2**: Start **Infinite Mode** :contentReference[oaicite:2]{index=2}

---

## Game Modes
- **Finish Mode**: Reach the 🏁 finish banner to win.
- **Infinite Mode**: Climb as high as possible for the highest score. :contentReference[oaicite:3]{index=3}

---

## Features
- **Platform generation** with normal, split, and moving platforms  
- **Hazards**: platform spikes + moving “car” hazards  
- **Rising bottom spikes** after a short grace period  
- **Power-ups**
  - 🛡️ Invincibility (temporary)
  - 🫧 Float (temporary)
  - ❤️ Hearts (revive)
- **Best score saved** using `localStorage`
- **Compatibility improvements**
  - `ctx.roundRect` polyfill
  - lazy AudioContext init (`ensureAudio()`) :contentReference[oaicite:4]{index=4}

---

## Quick Customization
You can adjust difficulty/feel by editing constants near the top of the script:
- Movement feel: `MOVE_SPEED_GROUND`, `MOVE_SPEED_AIR`, `INFINITE_SPEED_MULT`
- Jump feel: `GRAVITY`, `JUMP_VELOCITY`
- Rising spikes: `SPIKE_GRACE_MS`, `SPIKE_RISE_BASE`, `SPIKE_RISE_MAX`
- Power-up duration: `INVINCIBILITY_DURATION`, `FLOAT_DURATION` :contentReference[oaicite:5]{index=5}

---

## Tech Stack
- HTML5 Canvas
- JavaScript (no frameworks)
- CSS :contentReference[oaicite:6]{index=6}
