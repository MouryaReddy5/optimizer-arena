# Optimizer Arena

**Live demo: https://mouryareddy5.github.io/optimizer-arena/**

Five optimizers race from the same starting point across classic loss landscapes. Click anywhere on the map to drop a new start.

![Optimizer Arena screenshot](docs/screenshot.jpg)

## Optimizers

| Optimizer | Update |
|---|---|
| SGD | θ ← θ − η∇f |
| Momentum | heavy-ball, β = 0.9 |
| RMSProp | per-coordinate scaling by a running RMS of gradients, ρ = 0.9 |
| Adam | bias-corrected first and second moments, β₁ = 0.9, β₂ = 0.999 |
| Muon | Nesterov momentum (β = 0.95), then orthogonalized with 5 Newton–Schulz iterations (quintic coefficients 3.4445, −4.7750, 2.0315) |

The parameters here form a 1×2 matrix, so Muon's orthogonalization reduces to normalizing the step to roughly unit length. Muon therefore moves at a near-constant speed in the momentum direction regardless of gradient scale, which is the same behaviour it applies to every singular direction of a real weight matrix.

## Landscapes

| Landscape | What it shows |
|---|---|
| Rosenbrock valley | Finding a curved, narrow valley is easy; following it to (1, 1) is hard |
| Ill-conditioned bowl | 100× curvature ratio: SGD zig-zags, adaptive methods don't |
| Saddle escape | Start on a saddle ridge; methods that rescale tiny gradients escape fastest |
| Himmelblau | Four equal minima; optimizers from the same start pick different basins |
| Bumpy bowl | Local minima everywhere; momentum rolls through bumps that trap SGD |

Learning rates were tuned per landscape by simulation so each race tells a clear story in 800 steps. A global "lr ×" slider scales them all.

## Features

- Live log-scale loss curves per optimizer
- Toggle optimizers on and off
- Divergence detection
- Light and dark themes

## Tech

Plain HTML, CSS, JavaScript and Canvas 2D. No dependencies, no build step. Hosted on GitHub Pages.

## Run locally

```bash
python3 -m http.server
```

Then open http://localhost:8000.

## References

- Kingma & Ba, *Adam: A Method for Stochastic Optimization* (2014)
- Jordan et al., *Muon: An optimizer for hidden layers in neural networks* (2024)

Part of [Mourya Reddy's portfolio](https://mouryareddy5.github.io/).
