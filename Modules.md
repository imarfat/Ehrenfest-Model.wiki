# Modules — API Quick Reference

## `EhrenfestModel` (ehrenfest_app/ehrenfestModel.py)
- `__init__(N=20, initial=None, rng=None)`: Create model with N balls; optional initial X and RNG.
- `step() -> (X, (p_up, p_down))`: Advance one step; returns new X and probabilities.
- `reset(N=None, initial=None)`: Reset model; optionally set N and/or initial X.
- `setN(N)`: Set N; clamps current X into [0, N] and resets history.
- `getState() -> int`: Current X.
- `getHistory() -> list[int]`: Copy of X trajectory so far.
- `getTransitionProbabilities() -> (p_up, p_down)`: From current state.

## `EhrenfestApp` (ehrenfest_app/ui.py)
High-level Tk/CustomTkinter application controlling layout, controls, scheduling, and panel updates.
- Key actions: `start()`, `pause()`, `reset()`, `on_timelapse()`.
- Advanced UI: toggle controls for `N`, speed, and animation.

## `BallsPanel` (ehrenfest_app/ballsPanel.py)
- `__init__(ax, N=20, scheduler=None)`: Matplotlib Axes + optional Tk scheduler for animation.
- `update(X, N=None) -> bool`: Update positions; returns whether an animation started.
- `set_animation_enabled(enabled: bool)`: User toggle for ball animation (effective if `N ≤ 200`).
- `set_animation_complete_callback(callback)`: Notify when a one-ball animation completes.
- `cancel_animation()`: Stop current animation and sync to final positions.

## `StateDiagram` (ehrenfest_app/stateDiagram.py)
- `__init__(ax, N=20)`: Prepare artists for the 3-state local view.
- `update(X, N=None, probs=None)`: Refresh circles, arrows, and probability labels.

## `PlotPanel` (ehrenfest_app/plotPanel.py)
- `__init__(ax, N=20)`: Prepare axes and layers for real-time and condensed views.
- `update(history, N=None)`: Real-time mode using full history.
- `show_condensed_time(history, N, target_points=800)`: Chunking/min-max band for large histories.
