# MATH 242 · Engineering Mathematics II

**Şevval Erbay · Bilkent University · Spring 2024**

These five assignments cover ordinary differential equations, Taylor approximations, numerical integration and complex analysis. I compared hand-derived solutions with MATLAB’s symbolic solver, implemented the fourth-order Runge–Kutta method (RK4) and evaluated contour integrals along paths in the complex plane.

## Assignments

| Homework | Topics and methods | Solutions |
| --- | --- | --- |
| 1 · First-order equations | Classification by order and linearity, integrating factors, Bernoulli equations and intervals of validity. | [Derivations and MATLAB plots](HW%201.pdf) |
| 2 · Exact and separable equations | Separation of variables, tests for exactness and integrating factors for non-exact equations. | [Derivations and MATLAB plots](HW2.pdf) |
| 3 · Higher-order equations | Linear independence, the Wronskian, characteristic roots and Cauchy–Euler equations. | [Derivations and MATLAB plots](HW3.pdf) |
| 4 · [Taylor expansions and RK4](math242_hw_4.pdf) | Multivariable chain rule, Taylor expansions in one and two variables, error bounds and numerical solutions of initial value problems. | [Derivations and RK4 code](HW4.pdf) |
| 5 · [Complex integration](Math242_HW5.pdf) | Contour parametrization, path independence, the Cauchy–Goursat theorem and Cauchy’s integral formula. | [Q1–2](HW5-1-4.pdf) · [Q3–4](HW5-5-8.pdf) |

## MATLAB examples

The code is printed in the solution PDFs. Copy each example into a MATLAB script and run it separately. The first three assignments use Symbolic Math Toolbox. The RK4 implementation uses base MATLAB.

| Location | Example |
| --- | --- |
| [HW 1](HW%201.pdf) · Q5, pp. 8–9 | Compare plots of two analytical solutions with those obtained using `dsolve`. |
| [HW 2](HW2.pdf) · Q4, p. 6 | Solve and plot two nonlinear initial value problems. |
| [HW 3](HW3.pdf) · Q4, pp. 9–10 | Apply initial conditions to three higher-order equations and plot the solutions. |
| [HW 4](HW4.pdf) · Q4, pp. 5–6 | Implement RK4 for two initial value problems over 1,000 steps. |

## License

[CC0 1.0 Universal](LICENSE)
