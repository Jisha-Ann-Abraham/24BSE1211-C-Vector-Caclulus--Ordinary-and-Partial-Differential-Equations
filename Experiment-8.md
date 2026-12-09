

# Experiment No. 8

# Solve the Non-Homogeneous Linear Differential Equation and Visualize

## 1. Aim

To solve non-homogeneous linear differential equations with constant coefficients using Python, apply the given initial conditions, and visualize the solutions graphically.

## 2. Theory

A non-homogeneous linear differential equation with constant coefficients is generally expressed as:

```math
a_n\frac{d^ny}{dt^n}
+a_{n-1}\frac{d^{n-1}y}{dt^{n-1}}
+\cdots
+a_1\frac{dy}{dt}
+a_0y=f(t)
```

where $a_0,a_1,\ldots,a_n$ are constants and $f(t)$ is a non-zero forcing function.

For a second-order non-homogeneous linear differential equation,

```math
ay''+by'+cy=f(t)
```

the general solution consists of two parts:

```math
y=y_c+y_p
```

where:

- $y_c$ is the complementary function, obtained by solving the associated homogeneous equation.
- $y_p$ is the particular integral, which satisfies the non-homogeneous equation.

The complementary function is obtained by forming the characteristic equation:

```math
ar^2+br+c=0
```

The particular integral depends on the nature of the forcing function $f(t)$.

Initial conditions are used to determine the arbitrary constants in the general solution and obtain the particular solution satisfying the given conditions.

Python libraries such as SymPy are useful for symbolic solutions of differential equations, NumPy for numerical evaluation, and Matplotlib for graphical visualization.

An important engineering application is the forced vibration of a mass-spring-damper system. Its equation of motion is:

```math
m\frac{d^2x}{dt^2}
+c\frac{dx}{dt}
+kx=F(t)
```

where $m$ is the mass, $c$ is the damping coefficient, $k$ is the spring constant, and $F(t)$ is the external force acting on the system.

## 3. Algorithm

1. Import the required Python libraries: SymPy, NumPy and Matplotlib.
2. Define the independent variable and the dependent function using SymPy.
3. Formulate the given non-homogeneous linear differential equation.
4. Solve the differential equation using `sympy.dsolve()` to obtain the general solution.
5. Differentiate the general solution to obtain its first derivative.
6. Substitute the given initial conditions into the general solution and its derivative.
7. Solve the resulting equations to determine the arbitrary constants.
8. Substitute the constants into the general solution to obtain the particular solution.
9. Convert the symbolic solution into a numerical function using `sp.lambdify()`.
10. Generate a range of values for the independent variable using NumPy.
11. Evaluate the solution over the selected range.
12. Plot the solution using Matplotlib with suitable labels, title and grid.
13. Repeat the procedure for the mass-spring-damper application problem.

## 4. Case

Solve the differential equation:

```math
y''+y=\cos t
```

with the initial conditions:

```math
y(0)=1,\qquad y'(0)=1
```

### Python Code

```python
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt

# Define the symbols
t = sp.symbols('t')
y = sp.Function('y')(t)

# Define the differential equation
diff_eq = sp.Eq(y.diff(t, t) + y, sp.cos(t))

# Solve the differential equation
sol = sp.dsolve(diff_eq, y)

print(f"General Solution: {sol}")
```

### Applying Initial Conditions

```python
# Apply initial conditions
c1, c2 = sp.symbols('C1 C2')

y_0 = sol.rhs.subs({t: 0})
eqn1 = sp.Eq(y_0, 1)

y_prime = sol.rhs.diff(t)
y_prime0 = y_prime.subs({t: 0})
eqn2 = sp.Eq(y_prime0, 1)

solution = sp.solve((eqn1, eqn2), (c1, c2))

particular_sol = sol.rhs.subs(solution)
particular_solution = sp.Eq(y, particular_sol)

particular_solution
```

### Visualization

```python
# Convert sympy solution to a numerical function
f = sp.lambdify(t, particular_sol, 'numpy')

# Time range for plotting
t_vals = np.linspace(0, 10, 400)

# Calculate numerical solutions
y_vals = f(t_vals)

# Plot the solution
plt.plot(t_vals, y_vals, label='y(t)')
plt.xlabel('t')
plt.ylabel('y(t)')
plt.title('Solution of y\'\' + y = cos(t)')
plt.legend()
plt.grid(True)
plt.show()
```

## 5. Application Problem

Consider a mass-spring-damper system that is subjected to an external periodic force. The system is described by the second-order non-homogeneous linear differential equation.

The equation of motion for the mass $(m)$ subjected to a spring $(k)$ and a damper $(c)$, along with an external forcing function $F(t)$, is given by:

```math
m\frac{d^2x}{dt^2}
+c\frac{dx}{dt}
+kx=F(t)
```

where $x(t)$ is the displacement of the mass as a function of time $t$.

Given:

```math
m=1,\qquad c=0.5,\qquad k=2,\qquad F(t)=\cos t
```

- Solve the differential equation for the given initial conditions $x(0)=1$ and $x'(0)=0$.
- Plot the displacement over time to understand the system's response under the external force.

### Python Code

```python
# Define the symbols
t = sp.symbols('t')
x = sp.Function('x')(t)

# Give values to the constants
m = 1
c = 0.5
k = 2

# Define the differential equation
diff_eq = sp.Eq(
    m*x.diff(t, t) + c*x.diff(t) + k*x,
    sp.cos(t)
)

# Solve the differential equation
sol = sp.dsolve(diff_eq, x)

print(f"General Solution: {sol}")
```

### Applying Initial Conditions

```python
# Apply initial conditions
c1, c2 = sp.symbols('C1 C2')

x_0 = sol.rhs.subs({t: 0})
eqn1 = sp.Eq(x_0, 1)

x_prime = sol.rhs.diff(t)
x_prime0 = x_prime.subs({t: 0})
eqn2 = sp.Eq(x_prime0, 0)

solution = sp.solve((eqn1, eqn2), (c1, c2))

particular_sol = sol.rhs.subs(solution)
particular_solution = sp.Eq(x, particular_sol)

particular_solution
```

### Visualization

```python
# Convert sympy solution to a numerical function
f = sp.lambdify(t, particular_sol, 'numpy')

# Time range for plotting
t_vals = np.linspace(0, 10, 400)

# Calculate numerical solutions
x_vals = f(t_vals)

# Plot the solution
plt.plot(t_vals, x_vals, label='Displacement x(t)')
plt.xlabel('t')
plt.ylabel('x(t)')
plt.title('Solution of x\'\' + 0.5x\' + 2x = cos t')
plt.legend()
plt.grid(True)
plt.show()
```

## 6. Result and Discussion

The given non-homogeneous linear differential equations were successfully solved using Python by applying the specified initial conditions. The corresponding solutions were visualized graphically, demonstrating the application of computational methods in solving differential equations and analyzing forced vibration systems.

Google Colab File: [Colab File](https://colab.research.google.com/drive/1yey1QDH_qYtVINaNx90BVDJI-e-kb4rH)
