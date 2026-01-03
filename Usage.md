# Usage

## Controls
- Start: Begins the simulation loop.
- Pause: Halts the loop without resetting state.
- Reset: Resets `X` and history, optionally applying `N` from the input.
- Advanced Controls (toggle ▷/◁):
  - Balls (N): Change number of balls (1..10,000). Scroll wheel over the input also adjusts.
  - Speed (non-animated): Delay (ms) between steps when not animating ball transfers.
- Animate ball transfers (N ≤ 200): When enabled and `N ≤ 200`, shows single-ball motion between boxes. For larger N, it disables automatically.
- Timelapse: Run many iterations off-screen in a background thread and plot the condensed result.
- Translate: Toggles the UI language between English and Croatian.

## Panels
- Balls Panel (left): grid layout of balls in Box A and Box B. With animation, balls travel above the boxes and drop into the destination box.
- State Diagram (top-right): shows `X-1`, `X`, `X+1` states (when valid) with arrows and transition probabilities.
- Plot Panel (bottom-right):
  - Real-time mode: trajectory of `X_i` with current value marker and mean line at `N/2`.
  - Timelapsed mode: condensed line plus band showing min/max per chunk.

## Tips
- Performance: For large `N`, disable animation and keep a larger step delay if needed.
- Bounds: The process stays within [0, N]; steps near boundaries reflect appropriately.
- Reproducibility: `EhrenfestModel` can accept a custom RNG if you embed it into your own script (see [[Modules]]).
