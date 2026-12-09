
# **EXPERIMENT NO. 5**
# **Calculate and Visualize Line Integrals**

### **1. Aim**

To evaluate the line integral of a vector field along a given parameterized curve using Python and visualize the vector field and the corresponding curve in three-dimensional space.

### **2. Theory**

A line integral is an integral in which a function or vector field is integrated along a curve. It is used in various applications such as calculating work done by a force field, circulation of a vector field and energy flow along a path.

Consider a vector field:

$$
\vec{F}(x,y,z)=P(x,y,z)\hat{i}+Q(x,y,z)\hat{j}+R(x,y,z)\hat{k}
$$

Let the curve $C$ be parameterized by:

$$
\vec{r}(t)=x(t)\hat{i}+y(t)\hat{j}+z(t)\hat{k},
\quad a\leq t\leq b
$$

The derivative of the position vector is:

```math
\frac{d\vec{r}}{dt}
=
\frac{dx}{dt}\hat{i}
+
\frac{dy}{dt}\hat{j}
+
\frac{dz}{dt}\hat{k}
```

The line integral of the vector field along the curve is defined as:

```math
\int_C \vec{F}\cdot d\vec{r}
=
\int_a^b
\vec{F}(\vec{r}(t))\cdot
\frac{d\vec{r}}{dt}\,dt
```

Expanding the dot product,

```math
\int_C \vec{F}\cdot d\vec{r}
=
\int_a^b
\left[
P\frac{dx}{dt}
+Q\frac{dy}{dt}
+R\frac{dz}{dt}
\right]dt
```

The line integral represents the work done by a force field when a particle moves along a specified path.

**Python Libraries Used**

- **SymPy:** Used for symbolic mathematical computations, differentiation and integration.
- **NumPy:** Used for numerical computations and generating points for visualization.
- **Matplotlib:** Used for plotting three-dimensional vector fields and parameterized curves.

### **3. Algorithm**

**Part I – Evaluating the Line Integral**

1. Import the required libraries: SymPy, NumPy and Matplotlib.
2. Define the parameter $t$ and the variables $x$, $y$ and $z$.
3. Define the vector field $\vec{F}(x,y,z)$.
4. Define the parameterized curve $\vec{r}(t)$.
5. Substitute the parametric equations into the vector field.
6. Differentiate the position vector with respect to $t$.
7. Calculate the dot product $\vec{F}(\vec{r}(t))\cdot \frac{d\vec{r}}{dt}$.
8. Specify the lower and upper limits of the parameter.
9. Evaluate the definite integral using SymPy.
10. Generate a three-dimensional grid of points using NumPy.
11. Evaluate the vector field at the grid points.
12. Plot the vector field using a three-dimensional quiver plot.
13. Plot the parameterized curve on the same graph using Matplotlib.

**Part II – Application: Work Done by a Force Field**

1. Define the force field $\vec{F}(x,y,z)=(2xy,x^2-y^2,z)$.
2. Define the particle's path as $\vec{r}(t)=(t,t^2,t^3)$ for $0\leq t\leq 1$.
3. Substitute the parametric equations into the force field.
4. Differentiate the position vector.
5. Calculate the dot product of the force field and the derivative of the position vector.
6. Evaluate the line integral over the given interval to determine the work done.
7. Visualize the force field and the particle's path in three-dimensional space.

**Part III – Application: Electromagnetic Field and Signal Trajectory**

1. Define the vector field $\vec{F}(x,y,z)=(y,x,xy)$.
2. Define the signal trajectory as $\vec{r}(t)=(\cos t,\sin t,t^2)$ for $0\leq t\leq 1$.
3. Substitute the parametric equations into the vector field.
4. Differentiate the position vector with respect to $t$.
5. Calculate the dot product and evaluate the line integral.
6. Generate a three-dimensional grid in the specified region.
7. Evaluate the vector field at the grid points.
8. Plot the vector field and the signal trajectory on the same three-dimensional graph.

### **4. Case**

Evaluate the line integral of the vector field

$$
\vec{F}(x,y,z)=(xy,yz,zx)
$$

along the curve

$$
\vec{r}(t)=(\sin t,\cos t,t)
$$

for $0\leq t\leq \pi$.

#### **Evaluating the Line Integral**

**Python Program**

```python
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D

# Define the parameters
t = sp.symbols('t')

# Define the vector field F(x, y, z) = (P, Q, R)
x, y, z = sp.symbols('x y z')
P = x * y
Q = y * z
R = z * x

# Define the parameterized curve r(t) = (x(t), y(t), z(t))
x_t = sp.sin(t)
y_t = sp.cos(t)
z_t = t

# Define the vector field as a function of t along the curve
F = sp.Matrix([P, Q, R])
r_t = sp.Matrix([x_t, y_t, z_t])
F_r_t = F.subs({x: x_t, y: y_t, z: z_t})

# Compute the derivative of r(t) with respect to t
dr_t = sp.diff(r_t, t)

# Compute the dot product F(r(t)) · dr(t)
integrand = F_r_t.dot(dr_t)

# Define the limits of the parameter t
a = 0  # Start of the parameter range
b = sp.pi  # End of the parameter range

# Compute the line integral
line_integral = sp.integrate(integrand, (t, a, b))

# Display the result
line_integral
```

#### **Plotting the Vector Field and the Parameterized Curve**

**Python Program**

```python
# Compute the vector field at specific points
F_x, F_y, F_z = F
F_func = sp.lambdify((x, y, z), (F_x, F_y, F_z), 'numpy')

# Generate a grid of points
X, Y, Z = np.meshgrid(np.linspace(-1, 1, 10),
                      np.linspace(-1, 1, 10),
                      np.linspace(0, np.pi, 10))

# Compute the vector field at the grid points
U, V, W = F_func(X, Y, Z)

# Generate points on the curve
t_vals = np.linspace(0, np.pi, 100)
x_curve = np.sin(t_vals)
y_curve = np.cos(t_vals)
z_curve = t_vals

# Plot the vector field
fig = plt.figure(figsize=(10, 7))
ax = fig.add_subplot(111, projection='3d')
ax.quiver(X, Y, Z, U, V, W, length=0.1, normalize=True,
          color='blue', alpha=0.5)

# Plot the curve
ax.plot(x_curve, y_curve, z_curve, color='red',
        linewidth=2, label='Curve r(t)')

# Add labels and legend
ax.set_xlabel('X')
ax.set_ylabel('Y')
ax.set_zlabel('Z')
ax.set_title('Vector Field and Parameterized Curve')
ax.legend()

plt.show()
```

### **5. Applications**

#### **5.1 Application Problem: Work Done by a Force Field**

Consider a particle moving along a curve $C$ in a force field $\vec{F}$.

The force field is given by:

$$
\vec{F}(x,y,z)=(2xy,x^2-y^2,z)
$$

The particle moves along the curve $C$ parameterized by:

$$
\vec{r}(t)=(t,t^2,t^3),\quad 0\leq t\leq 1
$$

Determine the work done by the force field on the particle as it moves along the curve $C$.

**Python Program**

```python
# Define the parameters
t = sp.symbols('t')

# Define the vector field F(x, y, z) = (P, Q, R)
x, y, z = sp.symbols('x y z')
P = 2*x * y
Q = x**2-y**2
R = z

# Define the parameterized curve r(t) = (x(t), y(t), z(t))
x_t = t
y_t = t**2
z_t = t**3

# Define the vector field as a function of t along the curve
F = sp.Matrix([P, Q, R])
r_t = sp.Matrix([x_t, y_t, z_t])
F_r_t = F.subs({x: x_t, y: y_t, z: z_t})

# Compute the derivative of r(t) with respect to t
dr_t = sp.diff(r_t, t)

# Compute the dot product F(r(t)) · dr(t)
integrand = F_r_t.dot(dr_t)

# Define the limits of the parameter t
a = 0  # Start of the parameter range
b = 1  # End of the parameter range

# Compute the work done
work_done = sp.integrate(integrand, (t, a, b))

# Display the result
work_done
```

#### **Plotting**

**Python Program**

```python
# Compute the vector field at specific points
F_x, F_y, F_z = F
F_func = sp.lambdify((x, y, z), (F_x, F_y, F_z), 'numpy')

# Generate a grid of points
X, Y, Z = np.meshgrid(np.linspace(-1, 1, 10),
                      np.linspace(-1, 1, 10),
                      np.linspace(-1, 1, 10))

# Compute the vector field at the grid points
U, V, W = F_func(X, Y, Z)

# Generate points on the curve
t_vals = np.linspace(0, 1, 100)
x_curve = t_vals
y_curve = t_vals**2
z_curve = t_vals**3

# Plot the vector field
fig = plt.figure(figsize=(10, 7))
ax = fig.add_subplot(111, projection='3d')
ax.quiver(X, Y, Z, U, V, W, length=0.1, normalize=True,
          color='blue', alpha=0.5)

# Plot the curve
ax.plot(x_curve, y_curve, z_curve, color='red', linewidth=2,
        label='Curve r(t)')

# Add labels and legend
ax.set_xlabel('X')
ax.set_ylabel('Y')
ax.set_zlabel('Z')
ax.set_title('Vector Field and Parameterized Curve')
ax.legend()

plt.show()
```

#### **5.2 Application Problem: Electromagnetic Field and Signal Trajectory**

In an electromagnetic environment, the energy flow in space is represented by the vector field:

$$
\vec{F}(x,y,z)=(y,x,xy)
$$

where:

- $x$ and $y$ denote transverse spatial coordinates.
- $z$ represents the direction of signal propagation.

A signal travels along a curved path defined by the parametric equations:

$$
\vec{r}(t)=(\cos t,\sin t,t^2),
\quad 0\leq t\leq 1
$$

- Visualize the vector field $\vec{F}(x,y,z)$ in the region $-1\leq x\leq 1$, $-1\leq y\leq 1$ and $0\leq z\leq 1$.
- Plot the signal trajectory $\vec{r}(t)$ on the same 3D graph.

**Python Program – Evaluating the Line Integral**

```python
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D

# Define the parameters
t = sp.symbols('t')

# Define the vector field F(x, y, z) = (P, Q, R)
x, y, z = sp.symbols('x y z')
P = y
Q = x
R = x * y

# Define the parameterized curve r(t) = (x(t), y(t), z(t))
x_t = sp.cos(t)
y_t = sp.sin(t)
z_t = t**2

# Define the vector field as a function of t along the curve
F = sp.Matrix([P, Q, R])
r_t = sp.Matrix([x_t, y_t, z_t])
F_r_t = F.subs({x: x_t, y: y_t, z: z_t})

# Compute the derivative of r(t) with respect to t
dr_t = sp.diff(r_t, t)

# Compute the dot product F(r(t)) · dr(t)
integrand = F_r_t.dot(dr_t)

# Define the limits of the parameter t
a = 0  # Start of the parameter range
b = 1  # End of the parameter range

# Compute the line integral
line_integral = sp.integrate(integrand, (t, a, b))

# Display the result
line_integral
```

**Python Program – Visualizing the Electromagnetic Field and Signal Trajectory**

```python
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt

# Define symbols
x, y, z, t = sp.symbols('x y z t')

# Define the vector field
F = sp.Matrix([y, x, x*y])

# Convert symbolic vector field to numerical function
F_func = sp.lambdify((x, y, z), F, 'numpy')

# Generate grid points
X, Y, Z = np.meshgrid(
    np.linspace(-1, 1, 10),
    np.linspace(-1, 1, 10),
    np.linspace(0, 1, 10)
)

# Evaluate vector field at grid points
U, V, W = F_func(X, Y, Z)

# Parameter values for the curve
t_vals = np.linspace(0, 1, 100)

# Parametric curve
x_curve = np.cos(t_vals)
y_curve = np.sin(t_vals)
z_curve = t_vals**2

# Plotting
fig = plt.figure(figsize=(10, 7))
ax = fig.add_subplot(111, projection='3d')

# Plot vector field
ax.quiver(X, Y, Z, U, V, W, length=0.1, normalize=True, alpha=0.6)

# Plot signal path
ax.plot(x_curve, y_curve, z_curve, color='red',
        linewidth=2, label='Signal Path')

# Labels and title
ax.set_xlabel('X (Transverse)')
ax.set_ylabel('Y (Transverse)')
ax.set_zlabel('Z (Propagation)')
ax.set_title('Electromagnetic Field and Signal Trajectory')
ax.legend()

plt.show()
```

### **6. Result and Discussion**

The line integrals of the given vector fields along the specified parameterized curves were successfully evaluated using SymPy. The work done by a force field was determined using the line integral, and the vector fields and corresponding paths were visualized using three-dimensional quiver plots in Matplotlib. The applications demonstrated the use of line integrals in calculating work done and studying energy flow along a signal trajectory.

Google Colab File: [Colab File](https://colab.research.google.com/drive/1BS-lWUbMIaMksn5mrsAidB-6-FMy04xD)
