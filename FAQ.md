# FAQ

## What values of N are supported?
- 1 to 10,000 via the UI. Animation is available up to N = 200 for clarity and performance.

## Why does the mean line sit at N/2?
- The stationary distribution is $Bin(N, \frac{1}{2})$, so $E[X] = N/2$.

## How do I run many steps quickly?
- Use Timelapse: enter the number of iterations and click Run. It runs off the UI thread and plots a condensed view.

## Can I set a fixed random seed?
- The GUI uses Python’s `random` by default. If you embed `EhrenfestModel` in your own script, pass a seeded RNG to the constructor.

## Will the process leave [0, N]?
- No. The transitions are only to neighboring valid states.
