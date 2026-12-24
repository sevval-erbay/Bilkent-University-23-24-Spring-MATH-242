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

## Homework 5 · Contour integrals

The [problem sheet](Math242_HW5.pdf) contains four questions with two parts each. The handwritten solutions are split across two PDFs.

- **[Questions 1–2](HW5-1-4.pdf)** · Pages 1–2 show how to parametrize a triangle and an open path made of three line segments. Pages 3–4 use the Cauchy–Goursat theorem to replace curved paths with straight segments when integrating $z^{20}$.
- **[Questions 3–4](HW5-5-8.pdf)** · Pages 1–2 compare path dependence for a rational function and an entire function. Pages 3–4 apply Cauchy’s integral formula and its derivative form to poles at $z = \pm i$ inside the circle $|z| = 3$.

## MATLAB examples

The code is printed in the solution PDFs. Copy each example into a MATLAB script and run it separately. The first three assignments use Symbolic Math Toolbox. The RK4 implementation uses base MATLAB.

| Location | Example |
| --- | --- |
| [HW 1](HW%201.pdf) · Q5, pp. 8–9 | Compare plots of two analytical solutions with those obtained using `dsolve`. |
| [HW 2](HW2.pdf) · Q4, p. 6 | Solve and plot two nonlinear initial value problems. |
| [HW 3](HW3.pdf) · Q4, pp. 9–10 | Apply initial conditions to three higher-order equations and plot the solutions. |
| [HW 4](HW4.pdf) · Q4, pp. 5–6 | Implement RK4 for two initial value problems over 1,000 steps. |

## Checking the Runge–Kutta results

[Homework 4](HW4.pdf) uses a step size of $h = 0.01$ on $0 \leq x \leq 10$. Both problems have exact solutions, so the numerical error can be checked at every step.

| Problem | Initial condition | Exact solution |
| --- | --- | --- |
| $y' = 2y - 8x + 4$ | $y(0) = 0$ | $y(x) = 4x$ |
| $y' = y + 5e^{-4x}$ | $y(0) = -1$ | $y(x) = -e^{-4x}$ |

The second solution approaches zero so quickly that a small error can be hard to see on the original plot. After running the MATLAB code on page 6, use this snippet to plot the absolute error on a logarithmic scale.

```matlab
y_exact = -exp(-4*x_range);
abs_error = abs(y - y_exact);

figure
semilogy(x_range, abs_error)
xlabel('x')
ylabel('Absolute error')
title('RK4 absolute error')
grid on
```

For the first problem, run the code on page 5 and use `y_exact = 4*x_range;` instead.

## License

[CC0 1.0 Universal](LICENSE)
