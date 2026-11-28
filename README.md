# Three Suns and a Planet

A Jupyter notebook that simulates a planet moving among three suns using
Newtonian gravity. Two suns orbit each other as a close pair, a third sun
orbits the pair, and the planet interacts gravitationally with all three.
The project studies where a planet can survive and what happens when it
does not, and ends with an interactive 3D viewer.

## What it does
- Integrates the four-body system with `scipy.integrate.solve_ivp`
  (units: AU, years, solar masses).
- Checks the numerics: conservation of energy, momentum and angular
  momentum, and convergence with tolerance and integrator choice.
- Maps planet survival against orbital radius and starting angle, and
  follows the planet's fate (bound to the pair, captured by the third
  sun, or escaped).
- Extends the 2D simulation to 3D, including an optional tilted-orbit
  case where the planet's orbital plane precesses.
- Provides a real-time, interactive 3D visualization: rotate, zoom, play,
  reverse, scrub through time, change speed, toggle trails, and follow the
  planet or the system's centre of mass.

## Run it
```bash
pip install -r requirements.txt
jupyter lab
```
Open `ProjectA-ThreeSuns.ipynb` and run all cells. The full run takes
several minutes. The interactive viewer needs a live Jupyter kernel, so it
works in JupyterLab but not in GitHub's preview of the notebook.

## Requirements
numpy, scipy, matplotlib, ipython, ipywidgets, plotly, anywidget

## Files
- `ProjectA-ThreeSuns.ipynb`: the full project
- `requirements.txt`: Python packages
