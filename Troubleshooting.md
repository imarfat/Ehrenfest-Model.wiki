# Troubleshooting

## App doesn’t start / Tk errors
- Ensure Python 3.8+ and `customtkinter` are installed (`pip install -r requirements.txt`).
- On some systems, Tk libraries may be missing or outdated. Installing Python from python.org typically includes a working Tk.

## Blank or frozen window
- Try disabling animation (toggle off) and/or reduce N.
- Close other apps that may hold the GPU if hardware acceleration is problematic.

## Very slow with large N
- Animation auto-disables for `N > 200`. Keep it off for large N.
- Use Timelapse for long runs; it computes off-screen and plots condensed results.

## Matplotlib backend issues
- The app uses the TkAgg backend by embedding a Matplotlib Figure into Tk. If you run into backend errors, verify that Tk is available in your Python environment.

## Import errors
- Verify: `pip install -r requirements.txt`.
- If you have multiple Python versions, confirm the one running `python main.py` is the same environment where you installed packages.
