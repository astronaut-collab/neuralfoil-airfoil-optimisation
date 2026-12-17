# Benchmarking airfoil optimisation frameworks using NeuralFoil

Paper, extended abstract and figures from *Benchmarking Airfoil Optimisation Frameworks Using NeuralFoil: CST, Genetic Algorithm, and Gradient-Based Comparison*, presented at the Symposium on Applied Aerodynamics and Design of Aerospace Vehicles (SAROD 2026), Bengaluru, 25-27 November 2026.

Bharathi Senthilkumar, Christlin Jebamalar, Nila R.
Department of Aerospace Engineering, Madras Institute of Technology, Anna University, Chennai.

## The question

Low-Reynolds-number airfoil design lives inside an optimisation loop, and the usual analysis engine for it, XFOIL, is slow and fragile there: polar sweeps drop out at awkward angles and the optimiser sees a discontinuous objective. NeuralFoil is a neural surrogate trained on XFOIL output that answers a polar in about 11 ms and reports a confidence score for each prediction.

So: does a surrogate-driven framework actually reach an expert-designed airfoil, which optimisation method gets there cheapest, and does the answer survive a change of starting geometry?

## Method

Three pipelines, all run against the same benchmark airfoil (DAE-11) at the operating points used in the NeuralFoil paper: Mach 0.03, N_crit 9, Reynolds number 500,000 x (CL/1.25)^-0.5, minimising a weighted mean of CD at six lift coefficients from 0.8 to 1.6 with weights 5:6:7:8:9:10.

1. **CST + IPOPT + NeuralFoil.** An 18-parameter Kulfan CST representation (8 upper weights, 8 lower weights, leading-edge weight, trailing-edge thickness) in NeuralFoil's own parameter space, with analytic gradients through the surrogate using AeroSandbox's CasADi/IPOPT backend.
2. **CST + GA + NeuralFoil.** The same parameterisation driven by a real-valued genetic algorithm in pymoo (population 80, up to 150 generations, simulated binary crossover, polynomial mutation), with constraint handling by violation aggregation.
3. **CST + Nelder-Mead + XFoil.** A derivative-free reference that never touches the surrogate, so it shares no error with the other two.

The validated gradient framework is then applied to a UAV wing-section problem: minimise profile drag at CL = 1.2 and Re = 2.93e6, subject to CLmax > 1.7 at Re = 4.28e6, -0.35 <= CM <= 0, t/c >= 0.15 and a blunt leading edge, starting from two different seeds (GW19 and NACA 2315).

## Results

DAE-11 benchmark, Table 1 of the paper:

| Method | CD,mean achieved | Target | Wall time |
|---|---|---|---|
| NACA 0012 seed, no optimisation | 0.0522 | - | - |
| CST + IPOPT + NeuralFoil | 0.0101 | <= 0.0102 | about 11 s |
| CST + GA + NeuralFoil | 0.01049 | <= 0.0102 | about 1.5 min |
| CST + Nelder-Mead + XFoil | about 0.0095, read off the polar | <= 0.0102 | higher |
| DAE-11, expert reference | 0.0102 | - | - |

The gradient pipeline lands within 1 percent of the expert airfoil and about 81 percent below the symmetric NACA 0012 seed, in eleven seconds. The genetic algorithm reaches within 3 percent of the gradient result at roughly eight times the wall time.

Applied study:

| Seed | CD at design point, seed | CD optimised | Change | Time | Constraints after optimisation |
|---|---|---|---|---|---|
| GW19 | 0.005658 | 0.004994 | -11.7% | about 19.6 s | CLmax 1.806, CM -0.209, t/c 0.160, confidence 0.901 |
| NACA 2315 | 0.012791 | 0.004980 | -61.1% | about 51.4 s | CLmax 1.753, CM -0.198, t/c 0.160, LE weight 0.953, confidence 0.902 |

Both seeds converge to the same drag to three significant figures. That is the useful result: the framework's answer depends on how far the seed was from a good shape, not much on which seed it was.

## What this does not show

- Every aerodynamic number here comes from a surrogate or a panel method. There is no RANS case and no wind-tunnel data, so the drag values are only as good as NeuralFoil's training distribution. A confidence score of 0.90 says the surrogate considers the design in-range. It does not say the design was measured.
- The XFoil reference is weaker than it looks. The Nelder-Mead + XFoil drag is read off a polar plot because the XFoil sweeps did not converge cleanly at negative angles. Treat it as an independent check on shape, not as a precise number.
- The genetic algorithm is stochastic. Runs are not exactly reproducible without a fixed seed, and constraint satisfaction is approximate rather than exact.
- One surrogate, one Mach number, one Reynolds-number family. Nothing here says anything about transonic or high-Reynolds-number flow.

## Files

- `paper/SAROD2026_Bharathi_et_al.pdf`, the conference paper.
- `paper/sarod_extended_abstract_final.pdf`, the extended abstract accepted for the talk.
- `figures/dae11_result.png`, DAE-11 benchmark geometry and polars.
- `figures/xf7e_plot.png`, the XFoil Nelder-Mead reference.
- `figures/gw19_optimisation_result.png`, the GW19 single-objective result: shapes, CL against CD, CM against alpha, CL against alpha.
- `figures/naca2315_optimisation_result-1.png`, the NACA 2315 result in the same four panels.
- `figures/nsga2_pareto_naca2315.png`, the multi-objective Pareto front for the two-flight-condition problem, with the champion shapes, thickness distributions and polars for each end of the front.

## Code

The Python that produced these numbers is not in this repository. The work was done jointly with my co-authors and our guide at the Aeronautical Development Establishment, so the code is theirs as much as mine, and I have kept it private rather than publish it on my own judgement. Available on request.

## Citing

B. Senthilkumar, C. Jebamalar, N. R., "Benchmarking Airfoil Optimisation Frameworks Using NeuralFoil: CST, Genetic Algorithm, and Gradient-Based Comparison", Symposium on Applied Aerodynamics and Design of Aerospace Vehicles (SAROD 2026), Bengaluru, India, 25-27 November 2026.

Built on NeuralFoil (P. Sharpe and R. J. Hansman, https://github.com/peterdsharpe/NeuralFoil), AeroSandbox, pymoo and XFoil.
