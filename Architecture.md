# Architecture

This app is a small, modular GUI that separates the simulation core from the visualization and UI controls.

## Overview
- main entry: `main.py`
- app orchestration: `ehrenfest_app/ui.py` (`EhrenfestApp`)
- simulation core: `ehrenfest_app/ehrenfestModel.py` (`EhrenfestModel`)
- panels:
  - `ehrenfest_app/ballsPanel.py` (`BallsPanel`): boxes and balls, optional animation
  - `ehrenfest_app/stateDiagram.py` (`StateDiagram`): 3-state local view and probabilities
  - `ehrenfest_app/plotPanel.py` (`PlotPanel`): time-series of X_i (real-time and timelapse)

## Data Flow
1. UI starts `EhrenfestModel` with `N` (default 20).
2. On each step, `EhrenfestModel.step()` updates X and returns `(X, (p_up, p_down))`.
3. `EhrenfestApp` updates all panels: balls layout, state diagram probabilities, and plot.
4. Timelapse runs a separate model instance in a background thread, then updates plot with condensed data.

## Threading
- Main Tk loop runs on the UI thread.
- Timelapse uses a background thread to avoid freezing the UI; results are marshaled back to the UI via `after()`.

## Performance knobs
- Animation disabled automatically for `N > 200`.
- Max supported `N` in UI is 10,000.
- Max supported timelapse iterations is 1,000,000.
- Plot dynamically scales x-ticks and y-limits for readability.
