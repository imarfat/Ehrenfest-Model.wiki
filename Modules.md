## Modules — API Quick Reference

### EhrenfestModel (ehrenfest_app/ehrenfestModel.py)

- `__init__(N=20, initial=None, rng=None)`  
  Create the model with `N` balls; optional initial `X` and RNG.
- `step() -> (X, (p_up, p_down))`  
  Advance one step; returns new `X` and transition probabilities.
- `reset(N=None, initial=None)`  
  Reset simulation; optionally change `N` and/or starting `X`.
- `setN(N)`  
  Set `N`, clamp current `X` into `[0, N]`, reset history.
- `getState() -> int`  
  Current state `X`.
- `getHistory() -> list[int]`  
  Copy of the trajectory so far.
- `getTransitionProbabilities() -> (p_up, p_down)`  
  Transition probabilities from the current state.

### EhrenfestApp (ehrenfest_app/ui.py)

High-level CustomTkinter application: owns the figure layout (balls, state diagram, plot), controls, scheduling, language, and panel updates.

- Key actions: `start()`, `pause()`, `reset()`, `on_timelapse()`.  
- Advanced UI: `toggle_advanced_controls()`, `adjust_n(delta)`, `on_speed_change(val=None)`, `toggle_language()`.

### BallsPanel (ehrenfest_app/ballsPanel.py)

- `__init__(ax, N=20, scheduler=None)`  
  Manage left/right boxes in a Matplotlib `Axes`; optional Tk scheduler for animations.
- `update(X, N=None) -> bool`  
  Update ball positions; returns whether a one-ball animation started.
- `set_animation_enabled(enabled: bool)`  
  User toggle for ball animation (effective only if `N <= 200`).
- `set_animation_complete_callback(callback)`  
  Callback invoked when a one-ball animation finishes.
- `cancel_animation()`  
  Stop any running animation and sync scatter to final positions.
- `set_texts(texts: dict)`  
  Update title, subtitle, and box labels.
- `force_redraw()`  
  Rebuild static geometry to match the current layout/settings.

### StateDiagram (ehrenfest_app/stateDiagram.py)

- `__init__(ax, N=20)`  
  Prepare a 3‑state local Markov-chain view in a Matplotlib `Axes`.
- `update(X, N=None, probs=None)`  
  Refresh circles, arrows, and probability labels based on current `X` and `N`.
- `set_texts(texts: dict)`  
  Update title and subtitle (used for localization).

### PlotPanel (ehrenfest_app/plotPanel.py)

- `__init__(ax, N=20)`  
  Prepare axes and artists for real-time and condensed trajectory views.
- `update(history, N=None)`  
  Real-time mode: plot the full history and current point.
- `show_condensed_time(history, N, target_points=800)`  
  Timelapse/condensed mode: downsample long histories into a band (min/max) + mean.
- `set_texts(texts: dict)`  
  Update titles, axis labels, legend labels, and mean label (supports localization).

### Translator (ehrenfest_app/translator.py)

- `Translator(language='en')`  
  Manage UI language (`'en'` or `'hr'`).
- `set_language(lang) -> bool`  
  Set language if supported; returns `True` on change.
- `toggle_language() -> str`  
  Toggle between English and Croatian; returns new language code.
- `translate(key, **kwargs) -> str`  
  Look up and format localized strings from `LANGUAGE_TEXT`.

### SimulationController (ehrenfest_app/simulationController.py)

- `SimulationController(*, scheduler, model, animate_step, apply_panel_updates, redraw_canvas, update_status, speed_ms=500)`  
  Glue between the Tk scheduler, `EhrenfestModel`, and the three panels.
- `is_running` (property)  
  `True` when the main simulation loop is active.
- `set_speed(speed_ms)`  
  Update delay between simulation steps (ms).
- `start()` / `pause()`  
  Start or pause the main simulation loop.
- `clear_pending_updates()`  
  Drop any queued panel updates (used before timelapse).
- `handle_animation_cancelled()`  
  Resume stepping if a panel cancelled mid-animation.
- `on_animation_complete()`  
  Called by `BallsPanel` when a one-ball animation finishes; applies queued update and schedules next step.

### UI Helpers (ehrenfest_app/uiHelpers.py)

- `create_grain_image(size, seed=0) -> PIL.Image | None`  
  Generate a subtle grain texture image.
- `load_translate_icon(base_dir) -> ctk.CTkImage | None`  
  Load and size the translate button icon from `assets/translate.png`.
- `GrainBackground(base_image)`  
  Attach a resizable grainy background to a frame via `attach(frame)`.
- `HoverAnimationManager(steps=20, delay_ms=10)`  
  Smooth hover-color animations for CTk buttons:
  - `apply(widget, color_start, color_end)`  
    Register widget and enable hover animation.
  - `set_enabled(enabled)`  
    Enable/disable hover animations for all registered widgets.

### Entry Point (main.py)

- `main()`  
  Configure CustomTkinter theme, create the root `CTk` window, instantiate `EhrenfestApp`, and start the Tk event loop.