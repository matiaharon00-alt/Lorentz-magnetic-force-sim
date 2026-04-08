# Lorentz Force 3D Simulator

An interactive Python/Pygame simulation of a charged particle moving through a uniform magnetic field, visualised as a 3D helix trajectory.

![Matimatix](../matimatix.png)

---

## Run

```bash
pip install -r requirements.txt
python main.py
```

---

## What It Simulates

A charged particle with velocity **v** travels through a uniform magnetic field **B** (always along +Z). The Lorentz magnetic force **F = q(v × B)** curves the particle into a helical path.

- The **transverse component** of v produces circular motion (cyclotron orbit)
- The **parallel component** (along B) produces straight drift → helix
- Flipping the charge sign reverses the helix rotation direction

The trajectory is precomputed analytically (exact, no integration error) and the particle animates along it in real time.

---

## Physics

| Quantity | Formula |
|---|---|
| Magnetic force | F = q(v × B) |
| Cyclotron radius | r = mv⊥ / (&#124;q&#124;B) |
| Cyclotron frequency | ω = &#124;q&#124;B / m (rad/s) |
| Period | T = 2π / ω |
| Helix pitch | p = v∥ · T |

With **m = 1, &#124;q&#124; = 1** (normalised), so r = v⊥ / B and ω = B.

---

## Controls

| Key | Action |
|---|---|
| `Space` | Play / Pause animation |
| `R` | Reset to start |
| `F11` | Toggle fullscreen |
| `Esc` | Quit |

---

## Panel Controls

| Control | Effect |
|---|---|
| Charge sign (+/−) | Reverses the helix rotation direction |
| v magnitude | Speed of the particle |
| θ (angle from B) | 0° = pure drift; 90° = circle; between = helix |
| B magnitude | Magnetic field strength (cyclotron freq ∝ B) |
| Animation speed | Slow down or speed up playback |

---

## HUD Readout

| Label | Meaning |
|---|---|
| r | Cyclotron radius |
| ω | Cyclotron angular frequency |
| T | Cyclotron period |
| F | Instantaneous Lorentz force magnitude |
| v⊥ / v∥ | Perpendicular / parallel velocity components |

---

## Requirements

- Python 3.9+
- pygame-ce
- pygame_gui
