# Ehrenfest Model Simulation — Wiki

A desktop GUI to explore the Ehrenfest model of diffusion  built with CustomTkinter and Matplotlib.

<img width="710" height="440" alt="Ehrenfest GUI" src="https://github.com/user-attachments/assets/7b7f0f46-bdc6-4706-8ab4-34a88b410bae" />

## Quick Links
- Getting Started: [[Getting-Started]]
- Usage Guide: [[Usage]]
- Concepts: [[Concepts-Ehrenfest-Model]]
- Architecture: [[Architecture]]
- Modules API: [[Modules]]
- Troubleshooting: [[Troubleshooting]]
- FAQ: [[FAQ]]
- Contributing: [[Contributing]]
- Roadmap: [[Roadmap]]
- Release Notes: [[Release-Notes]]

## What is the Ehrenfest model?
- A discrete-time Markov chain on states $0\dots N$, where $X_i$ is the number of balls in Box A at step $i$.
- At each step, a ball is chosen uniformly at random and moved to the other box, so
  - $p_{up} = (N − X_i)/N$
  - $p_{down} = X_i/N$.
- Stationary distribution is $\mathbb{B}(N, \frac{1}{2})$, with mean $N/2$.

See: [[Concepts-Ehrenfest-Model]] for math background.
