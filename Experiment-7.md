
# Experiment No. 7

# Solve the Homogeneous Linear Differential Equation and Visualize

## 1. Aim

To solve homogeneous linear differential equations with constant coefficients using Python and visualize the solutions by plotting their corresponding graphs.

## 2. Theory

A homogeneous linear differential equation with constant coefficients is generally expressed as:

```math
a_n\frac{d^ny}{dt^n}
+a_{n-1}\frac{d^{n-1}y}{dt^{n-1}}
+\cdots
+a_1\frac{dy}{dt}
+a_0y=0
```

where $a_0,a_1,\ldots,a_n$ are constants.

For a second-order homogeneous linear differential equation,

```math
ay''+by'+cy=0
```

the solution is obtained by forming the characteristic equation:

```math
ar^2+br+c=0
```

The nature of the roots determines the general solution:

- **Distinct real roots:** The solution is a linear combination of exponential functions.
- **Repeated real roots:** The solution contains an additional factor of $t$.
- **Complex conjugate roots:** The solution involves exponential and trigonometric functions.

Initial conditions are used to determine the arbitrary constants and obtain the particular solution.

Python libraries such as SymPy are used for symbolic solutions, NumPy for numerical evaluation, and Matplotlib for graphical visualization.

A practical application of homogeneous linear differential equations is the mass-spring-damper system. Its equation of motion without external forces is:

```math
m\frac{d^2x}{dt^2}
+c\frac{dx}{dt}
+kx=0
```

where $m$ is the mass, $c$ is the damping coefficient, $k$ is the spring constant, and $x(t)$ represents the displacement.

## 3. Algorithm

1. Import the required Python libraries: SymPy, NumPy and Matplotlib.
2. Define the independent variable and the dependent function using SymPy.
3. Formulate the given homogeneous linear differential equation.
4. Solve the differential equation using `sympy.dsolve()` to obtain the general solution.
5. Define the arbitrary constants in the general solution.
6. Apply the given initial conditions to determine the constants.
7. Substitute the constants into the general solution to obtain the particular solution.
8. Convert the symbolic solution into a numerical function using `sp.lambdify()`.
9. Generate a range of values for the independent variable using NumPy.
10. Evaluate the particular solution over the selected range.
11. Plot the solution using Matplotlib with suitable labels, title and grid.
12. Repeat the procedure for the mass-spring-damper application problem.

## 4. Case

Solve the differential equation:

```math
y''+4y'+4y=0
```

with the initial conditions:

```math
y(0)=1,\qquad y'(0)=-2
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
diff_eq = sp.Eq(y.diff(t, t) + 4*y.diff(t) + 4*y, 0)

# Solve the differential equation
sol = sp.dsolve(diff_eq, y)

print("General Solution:", sol)
```

### Applying Initial Conditions

```python
# Apply initial conditions
c1, c2 = sp.symbols('C1 C2')

y_0 = sol.rhs.subs({t: 0})
eqn1 = sp.Eq(y_0, 1)

y_prime = sol.rhs.diff(t)
y_prime0 = y_prime.subs({t: 0})
eqn2 = sp.Eq(y_prime0, -2)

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
plt.title("Solution of y'' + 4y' + 4y = 0")
plt.legend()
plt.grid(True)
plt.show()
```

## 5. Applications

### 5.1 Application Problem: Mass-Spring-Damper System

Consider a simple mechanical system like a mass-spring-damper system. The mass $m$ is attached to a spring with a spring constant $k$ and a damper with a damping coefficient $c$. The system is subject to initial conditions but no external forces.

The equation of motion for this system is a second-order homogeneous linear differential equation given by:

```math
m\frac{d^2x}{dt^2}
+c\frac{dx}{dt}
+kx=0
```

where $x(t)$ is the displacement of the mass as a function of time $t$.

Given:

```math
m=1,\qquad c=0.5,\qquad k=2
```

- Solve the differential equation for the given initial conditions $x(0)=1$ and $x'(0)=0$.
- Plot the displacement.

### Python Code

```python
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt

# Define the symbols
t = sp.symbols('t')
x = sp.Function('x')(t)

# Give values to the constants
m = 1
c = 0.5
k = 2

# Define the differential equation
diff_eq = sp.Eq(m*x.diff(t, t) + c*x.diff(t) + k*x, 0)

# Solve the differential equation
sol = sp.dsolve(diff_eq, x)

print("General Solution:", sol)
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
plt.title("Solution of x'' + 0.5x' + 2x = 0")
plt.legend()
plt.grid(True)
plt.show()
```

### 5.2 Application Problem

Solve the initial value problem:

```math
y''+6y'+9y=0
```

with the initial conditions:

```math
y(0)=2,\qquad y'(0)=-3
```

Plot the solution using Python.

### Python Code

```python
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt

# Define the symbol
t = sp.symbols('t')
y = sp.Function('y')(t)

# Define the differential equation
diff_eq = sp.Eq(y.diff(t, 2) + 6*y.diff(t) + 9*y, 0)

# Solve the differential equation
sol = sp.dsolve(diff_eq, y)

print("General Solution:", sol)

# Define constants
C1, C2 = sp.symbols('C1 C2')

# Apply first initial condition y(0)=2
y0 = sol.rhs.subs(t, 0)
eq1 = sp.Eq(y0, 2)

# Derivative of solution
y_prime = sol.rhs.diff(t)

# Apply second initial condition y'(0)=-3
yprime0 = y_prime.subs(t, 0)
eq2 = sp.Eq(yprime0, -3)

# Solve for constants
solution = sp.solve((eq1, eq2), (C1, C2))

# Substitute constants into general solution
particular_sol = sol.rhs.subs(solution)

# Display particular solution
particular_solution = sp.Eq(y, particular_sol)
print("Particular Solution:", particular_solution)

# Convert symbolic solution to numerical function
f = sp.lambdify(t, particular_sol, 'numpy')

# Generate values for plotting
t_vals = np.linspace(0, 10, 400)
y_vals = f(t_vals)

# Plot the solution
plt.plot(t_vals, y_vals, label='y(t)')
plt.xlabel('t')
plt.ylabel('y(t)')
plt.title("Solution of y'' + 6y' + 9y = 0")
plt.legend()
plt.grid(True)
plt.show()
```

## 6. Result and Discussion

The given homogeneous linear differential equations were successfully solved using Python by applying the initial conditions. The corresponding solutions were visualized graphically, demonstrating the use of computational tools in solving and analyzing homogeneous differential equations and their practical applications.

Google Colab File: [Colab File](https://colab.research.google.com/drive/16MTYV2GYBStsWNk7JKAhjH1stG0S__qo)
