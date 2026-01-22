# GRAVITY-SIMULATOR
# Gravity Simulator

Hi! I built this gravity simulator using Python.

This project simulates how gravity works in space. There is one star in the center and two planets that move around it. Each planet is affected by the gravity of the star **and** the gravity of the other planet, which makes the motion more realistic.

## What this simulator does
- Simulates gravity using physics and math
- Shows planets moving in real time
- Includes planet-to-planet gravity (N-body simulation)
- Draws motion trails to show orbits
- Runs in Python using matplotlib

## How to change values (mass, gravity, speed)

At the top of the code, you can change these values to experiment:

```python
G = 1.0          # Strength of gravity
dt = 0.05        # Simulation speed

star_mass = 80   # Mass of the star
p1_mass = 1.0    # Mass of planet 1
p2_mass = 1.0    # Mass of planet 2

You can also change the starting postion and speed of each planet with this code!!

p1_pos = np.array([3.0, 0.0])
p1_vel = np.array([0.0, 2.2])

p2_pos = np.array([5.0, 0.0])
p2_vel = np.array([0.0, 1.6])

This was a really fun project and worked hard on it so please check it out!
