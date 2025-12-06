# Concepts — Ehrenfest Model

The Ehrenfest model is a classic Markov chain model of diffusion.

## Definition
- State space: $\\{0, 1, \dots, N\\}$, where $X_i$ is the number of balls in Box A at step $i$.
- Update rule: pick one of the $N$ balls uniformly at random and move it to the other box.

## Transition probabilities
Write the state at time $i$ as $X_i = x$. Then
- $p_{up} = P(X_{i+1} = x+1 | X_i = x) = (N − x)/N$
- $p_{down} = P(X_{i+1} = x−1 | X_i = x) = x/N$

At the boundaries, the chain only has one valid neighbor (e.g., from 0 you can only go to 1).

## Stationary distribution
- The stationary (long-run) distribution is $Bin(N, \frac{1}{2})$:
  - $E[X] = N/2,\quad Var[X] = N/4$

## Behavior
- Mean reversion: the process tends toward $N/2$.
- Mixing: convergence to stationarity is on the order of $Nlog(N)$ steps (informally).

## References
- [Physics LibreTexts on the Ehrenfest model.](https://phys.libretexts.org/Bookshelves/Mathematical_Physics_and_Pedagogy/Computational_Physics_(Chong)/12%3A_Markov_Chains/12.03%3A_The_Ehrenfest_Model)
