
# **EXPERIMENT NO. 3**
# **Evaluating the Gradient of a Scalar Field and Visualizing It**

## **1. Aim**

To evaluate the gradient of a scalar field using Python and visualize the gradient vectors. To apply the concept of gradient in practical problems such as temperature distribution and signal power distribution.

## **2. Theory**

A scalar field is a function that assigns a scalar value to every point in a region of space. Examples include temperature, pressure, and signal power distribution.

The **gradient** of a scalar field is a vector that indicates the direction and rate of the maximum increase of the scalar field at a given point. It is denoted by $\nabla f$ or grad $f$.

For a scalar field $f(x,y,z)$, the gradient is defined as:

$$
\nabla f =
\frac{\partial f}{\partial x}\mathbf{i}
+\frac{\partial f}{\partial y}\mathbf{j}
+\frac{\partial f}{\partial z}\mathbf{k}
$$

The gradient consists of the partial derivatives of the scalar field with respect to each independent variable.

The magnitude of the gradient represents the maximum rate of increase of the scalar field, while its direction indicates the direction of the steepest increase.

**Python Libraries Used**

- **SymPy:** Used to define symbolic variables and calculate partial derivatives.
- **NumPy:** Used to generate numerical grids and store gradient components.
- **Matplotlib:** Used to visualize gradient vectors using vector plots and scalar fields using contour plots.

The `quiver()` function in Matplotlib is used to represent vector fields graphically, while `contourf()` is used to visualize scalar fields through filled contour plots.

## **3. Algorithm**

### Part I – Gradient of a Scalar Field

1. Import the SymPy library.
2. Define the symbolic variables $x$, $y$, and $z$.
3. Define the scalar field $f(x,y,z)=x^2+y^2+z^2$.
4. Compute the gradient by calculating the partial derivatives with respect to $x$, $y$, and $z$.
5. Import NumPy and Matplotlib libraries.
6. Define a grid of points in the $xy$-plane and set $z=0$.
7. Initialize arrays to store the gradient components.
8. Evaluate the gradient at each grid point.
9. Plot the gradient vectors using the `quiver()` function.

### Part II – Application: Temperature Distribution in a Metal Plate

10. Define the temperature distribution function:

$$
T(x,y)=100e^{-(x^2+y^2)/2}
$$

11. Define the symbolic variables $x$ and $y$.
12. Compute the temperature gradient using partial differentiation.
13. Generate a grid of points over the specified region of the plate.
14. Evaluate the temperature distribution at each point.
15. Visualize the temperature distribution using a filled contour plot.
16. Evaluate the gradient components at the grid points.
17. Visualize the temperature gradient using a vector plot.

### Part III – Application: Signal Power Distribution

18. Define the scalar field:

$$
P(x,y,z)=x^2+y^2
$$

19. Compute its gradient with respect to $x$, $y$, and $z$.
20. Define a grid of points in the $xy$-plane by setting $z=0$.
21. Evaluate the gradient components at each grid point.
22. Visualize the gradient vectors using the `quiver()` function.

## **4. Case**

Find the gradient of the scalar field $f=x^2+y^2+z^2$ and plot the gradient field.

### **Evaluating the Gradient of the Scalar Field**

```python
import sympy as sp

# Define the symbols
x, y, z = sp.symbols('x y z')

# Define the scalar field
scalar_field = x**2 + y**2 + z**2  # Example scalar field
scalar_field
```

```python
# Compute the gradient
gradient = sp.Matrix([sp.diff(scalar_field, var) for var in (x, y, z)])
print("The gradient of the scalar field is")
gradient
```

### **Plotting the Gradient of the Scalar Field**

```python
import numpy as np
import matplotlib.pyplot as plt

# Define a grid of points where you want to evaluate the gradient
x_vals = np.linspace(-10, 10, 20)
y_vals = np.linspace(-10, 10, 20)
z_val = 0  # For 2D visualization in the z=0 plane

X, Y = np.meshgrid(x_vals, y_vals)

# Initialize arrays to store gradient components
U = np.zeros_like(X, dtype=float)
V = np.zeros_like(Y, dtype=float)

# Evaluate the gradient at each point
for i in range(X.shape[0]):
    for j in range(X.shape[1]):
        grad_evaluated = gradient.subs({x: X[i, j], y: Y[i, j], z: z_val})
        U[i, j] = float(grad_evaluated[0])
        V[i, j] = float(grad_evaluated[1])

# Plot the gradient vectors using matplotlib
fig, ax = plt.subplots()
ax.quiver(X, Y, U, V)
ax.set_xlabel('X')
ax.set_ylabel('Y')
ax.set_title('Gradient Vectors of the Scalar Field  ')

plt.show()
```

## **5. Application Problems**

### **5.1 Application Problem: Temperature Distribution in a Metal Plate**

Consider a thin metal plate with uniform thickness. The temperature distribution across the plate is described by a scalar field $T(x,y)$, where $T$ is the temperature at the point $(x,y)$ on the plate. The temperature distribution is given by the function:

$$
T(x,y)=100e^{-(x^2+y^2)/2}
$$

where the temperature is measured in degrees Celsius and the coordinates $x$ and $y$ are measured in meters.

1. Determine the temperature gradient $\nabla T(x,y)$, which describes the rate and direction of the most rapid temperature increase at any point $(x,y)$ on the plate.
2. Compute and visualize the temperature distribution $T(x,y)$ over a specified region of the plate.
3. Compute and visualize the temperature gradient $\nabla T(x,y)$ over the same region of the plate.

**Python Program**

```python
import sympy as sp

# Define the symbols
x, y = sp.symbols('x y')

# Define the scalar field
scalar_field1 = 100*sp.exp(-(x**2+y**2)/2)  # Example scalar field
scalar_field1
```

```python
# Compute the gradient
grad = sp.Matrix([sp.diff(scalar_field1, var) for var in (x, y)])
print("The gradient of the scalar field is")
grad
```

#### **Compute and Visualize the Temperature Distribution**

```python
import numpy as np
import matplotlib.pyplot as plt

# Define the region of the plate
x_vals = np.linspace(-5, 5, 100)
y_vals = np.linspace(-5, 5, 100)
X, Y = np.meshgrid(x_vals, y_vals)

# Define the temperature distribution function
T = 100*np.exp(-(X**2+Y**2)/2)

# Create a contour plot of the temperature distribution
plt.contourf(X, Y, T, levels=10, cmap='inferno')
plt.colorbar(label='Temperature (°C)')
plt.title('Temperature Distribution T(x, y)')
plt.xlabel('x (meters)')
plt.ylabel('y (meters)')
plt.show()
```

#### **Compute and Visualize the Temperature Gradient**

```python
# Define the region of the plate
x_vals = np.linspace(-5, 5, 20)
y_vals = np.linspace(-5, 5, 20)
X, Y = np.meshgrid(x_vals, y_vals)

# Initialize arrays to store gradient components
U = np.zeros_like(X, dtype=float)
V = np.zeros_like(Y, dtype=float)

# Evaluate the gradient at each point
for i in range(X.shape[0]):
    for j in range(X.shape[1]):
        grad_evaluated = grad.subs({x: X[i, j], y: Y[i, j]})
        U[i, j] = float(grad_evaluated[0])
        V[i, j] = float(grad_evaluated[1])

# Plot the gradient vectors using matplotlib
fig, ax = plt.subplots()
ax.quiver(X, Y, U, V)
ax.set_xlabel('X')
ax.set_ylabel('Y')
ax.set_title('Gradient Vectors of the Scalar Field')

plt.show()
```

### **5.2 Application Problem: Signal Power Distribution in a 2D Region**

Consider a scalar field representing the ground elevation (or pressure potential) at a point $(x,y,z)$:

$$
P(x,y,z)=x^2+y^2
$$

- Compute the gradient of the power distribution.
- Visualize the gradient vectors in the $z=0$ plane.

**Python Program**

```python
import sympy as sp

# Define the symbols
x, y, z = sp.symbols('x y z')

# Define the scalar field (Signal Power Distribution)
scalar_field = x**2+y**2  # Power increases away from the origin

# Compute the gradient
gradient = sp.Matrix([sp.diff(scalar_field, var) for var in (x, y, z)])
print("The gradient of the scalar field is")
gradient
```

```python
import numpy as np
import matplotlib.pyplot as plt

# Define a grid of points where you want to evaluate the gradient
x_vals = np.linspace(-5, 5, 20)
y_vals = np.linspace(-5, 5, 20)
z_val = 0  # For 2D visualization in the z=0 plane

X, Y = np.meshgrid(x_vals, y_vals)

# Initialize arrays to store gradient components
U = np.zeros_like(X, dtype=float)
V = np.zeros_like(Y, dtype=float)

# Evaluate the gradient at each point
for i in range(X.shape[0]):
    for j in range(X.shape[1]):
        grad_evaluated = gradient.subs({x: X[i, j], y: Y[i, j], z: z_val})
        U[i, j] = float(grad_evaluated[0])
        V[i, j] = float(grad_evaluated[1])

# Plot the gradient vectors using matplotlib
fig, ax = plt.subplots()
ax.quiver(X, Y, U, V)
ax.set_xlabel('X')
ax.set_ylabel('Y')
ax.set_title('Gradient of Signal Power Distribution')

plt.show()
```

## **6. Result and Discussion**

The gradient of the given scalar fields was successfully computed using symbolic differentiation in Python. The gradient vector fields were visualized using Matplotlib, and the temperature distribution was represented using a contour plot. The application problems demonstrated how gradients can be used to analyze the direction and rate of change of physical quantities such as temperature and signal power.

Google Colab File: [Colab File](https://colab.research.google.com/drive/13VN5EM-LHVGVBVvnLsbbYsrKGOePRJ1k)
