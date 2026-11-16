# Pong (Python Turtle Edition)

A classic two-player **Pong** arcade game built in Python with my son, using Python's built-in `turtle` graphics library for real-time 2D rendering, bounding-box collision detection, and keyboard event handling.

---

## Concepts Demonstrated

- **Real-Time Game Loop:** Manual frame synchronization with `wn.tracer(0)` and `wn.update()` paired with deterministic frame pacing (`time.sleep`).
- **2D Kinematics & Reflections:** Coordinate position updates (`xcor()`, `ycor()`) with horizontal/vertical velocity components (`dx`, `dy`) reversed on boundary and paddle impacts.
- **Axis-Aligned Collision Detection:** Boundary checks against window limits (`±290px` vertical, `±390px` horizontal) and dynamic paddle hitbox bounds (`±50px` around each paddle's Y coordinate).
- **Event-Driven Input:** Asynchronous keyboard bindings via `wn.listen()` and `wn.onkeypress(...)` with upper/lower vertical clamping (`±250px`).
- **Asynchronous Audio Feedback:** Non-blocking sound playback on wall and paddle collisions using `winsound.PlaySound("ping.mp3", winsound.SND_ASYNC)`.
- **Score Tracking & Win Condition:** Live HUD score updates via `turtle.Turtle()` writing canvas overlays until either player reaches `5` points.

---

## Controls

| Player | Move Up | Move Down |
| :--- | :---: | :---: |
| **Left Paddle** | `W` | `S` |
| **Right Paddle** | `↑` (Up Arrow) | `↓` (Down Arrow) |

---

## Requirements & Running Locally

- **OS:** Windows (uses Python's Windows-only `winsound` module for sound playback)
- **Python:** Python 3.x (uses standard library modules `turtle`, `winsound`, and `time` — no third-party packages required)

```bash
python Pong1.py
```

Ensure `ping.mp3` remains in the same working directory as `Pong1.py` when running.
