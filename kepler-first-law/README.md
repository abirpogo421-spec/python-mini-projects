# Kepler's First Law

Simulates Mercury's orbit around the Sun from Newton's law of gravitation alone and animates the result. The path that comes out is an ellipse with the Sun at one focus, which is Kepler's first law.

Mercury starts at perihelion, $r = a(1 - e)$, moving at the speed from the vis-viva equation. Each step uses the gravitational acceleration

$$\vec a = -\frac{GM}{r^3}\vec r$$

to update the velocity and then the position (semi-implicit Euler, 1000 steps over one orbital period $T = 2\pi\sqrt{a^3/GM}$).

## Usage

```bash
jupyter notebook kepler_first_law.ipynb
```

Run the cells in order. Cell 7 builds the animation, which takes a few seconds. Change `a` and `e` in Cell 3 to simulate a different planet.

This is the template notebook from the Brahe Kepler/Newton lesson.
