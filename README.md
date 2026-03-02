# The Andreessen Drywall Principle

An interactive model and visualizer illustrating Marc Andreessen's Drywall Principle — technology-exposed goods get exponentially cheaper and better while technology-sheltered services get more expensive and worse over time.

Built by **Max Ruskowski**.

## Live Demo

> Deployed via GitHub Pages: `https://maxfido.github.io/drywall-principle`

## The Model

The visualizer models two diverging price trajectories:

| Sector | Equation | Mechanism |
|---|---|---|
| Tech goods | P_tech(t) = P₀ · e^{−r·t} | Moore's Law, Wright's Law, TFP growth |
| Services | P_service(t) = P₀ · e^{+β·t} | Baumol's Cost Disease, regulatory capture |
| Crossover year | t* = ln(P₀_tech / P₀_service) / (r + β) | Analytically derived |

### Key Mechanisms

- **TFP Growth** — Total factor productivity compounds as technology improves production processes
- **Wright's Law** — Each doubling of cumulative production reduces unit costs by a fixed learning rate (10–35%)
- **Baumol's Cost Disease** — Service sectors with no tech substitution must match tech-sector wages without productivity gains, forcing price increases
- **Quality Divergence** — Tech goods improve quality exponentially; services stagnate or degrade as cost pressures mount

## Features

- **4 interactive charts**: Price crossover (log scale), value per dollar, real-world sector indices, mechanism decomposition
- **Sector presets**: Flat Screen TV, Solar PV, Smartphone, Hard Disk, LED Lighting, Genome Sequencing vs. Drywall Repair, Hospital Stay, College Tuition, Home Construction, Plumber, Lawyer
- **Animated crossover** — dynamic badge showing exact crossover year
- **Light / dark mode** toggle
- **Black, white, and blue** color palette

## Usage

Open `index.html` directly in any modern browser — no build step, no dependencies beyond Chart.js (loaded from CDN).

## References

- Baumol, W. (1967). Macroeconomics of unbalanced growth. *AER*.
- Wright, T. (1936). Factors affecting the cost of airplanes. *Journal of Aeronautical Sciences*.
- Nordhaus, W. (2007). Two centuries of productivity growth in computing. *Journal of Economic History*.
- Andreessen, M. (2011). Why software is eating the world. *WSJ*.
