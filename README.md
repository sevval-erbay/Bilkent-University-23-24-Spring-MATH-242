# MATH 242 · Engineering Mathematics II

**Şevval Erbay · Bilkent University · Spring 2024**

These four assignments cover ordinary differential equations, Taylor approximations and numerical integration. I solved initial value problems by hand, compared selected solutions with MATLAB’s symbolic solver and implemented the fourth-order Runge–Kutta method (RK4).

## Assignments

| Solutions | Handwritten work | MATLAB code and plots |
| --- | --- | --- |
| [Homework 1](HW%201.pdf) | Classified differential equations by order and linearity, used integrating factors and solved Bernoulli equations by substitution. | **Q5, pp. 8–9** · Compared plots of two hand-derived solutions with the results from `dsolve`. |
| [Homework 2](HW2.pdf) | Solved separable and exact equations, found integrating factors for non-exact equations and examined intervals of validity. | **Q4, p. 6** · Solved and plotted two nonlinear initial value problems. |
| [Homework 3](HW3.pdf) | Tested linear independence using the Wronskian and solved both constant-coefficient and Cauchy–Euler equations. | **Q4, pp. 9–10** · Applied initial conditions to three equations and plotted their symbolic solutions. |
| [Homework 4](HW4.pdf) | Derived Taylor expansions in one and two variables and examined bounds on the approximation error. | **Q4, pp. 5–6** · Implemented RK4 for two initial value problems over 1,000 steps. |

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

## Running the MATLAB examples

The code is embedded in the PDFs. Copy each example into a MATLAB script and run it separately. The symbolic examples in Homeworks 1–3 use Symbolic Math Toolbox for `syms` and `dsolve`. The RK4 loops in Homework 4 use base MATLAB.

## License

[CC0 1.0 Universal](LICENSE)
