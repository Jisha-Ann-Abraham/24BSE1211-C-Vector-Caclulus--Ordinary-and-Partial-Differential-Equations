# **EXPERIMENT NO. 4**
## **Evaluating Divergence and Curl of a Vector Field and Visualizing Them**

### **1. Aim**

To compute the divergence and curl of a given vector field using Python and visualize the original vector field and its curl in three-dimensional space.

### **2. Theory**

A vector field is a function that assigns a vector to every point in a region of space. It is generally represented as:

$$
\vec{F}=P(x,y,z)\hat{i}+Q(x,y,z)\hat{j}+R(x,y,z)\hat{k}
$$

Two important operations performed on a vector field are divergence and curl.

**1. Divergence**

The divergence of a vector field measures the net outward flow of the vector field from a point. It is a scalar quantity and is denoted by $\nabla \cdot \vec{F}$.

For a vector field

$$
\vec{F}=P\hat{i}+Q\hat{j}+R\hat{k}
$$

the divergence is defined as:

$$
\nabla \cdot \vec{F}=
\frac{\partial P}{\partial x}
+\frac{\partial Q}{\partial y}
+\frac{\partial R}{\partial z}
$$

A positive divergence indicates a source-like behaviour, while a negative divergence indicates a sink-like behaviour. Zero divergence indicates that there is no net outward flow at that point.

**2. Curl**

The curl of a vector field measures the rotational tendency of the field around a point. It is a vector quantity and is denoted by $\nabla \times \vec{F}$.

For a vector field

$$
\vec{F}=P\hat{i}+Q\hat{j}+R\hat{k}
$$

the curl is defined as:

$$
\nabla \times \vec{F}=
\begin{vmatrix}
\hat{i} & \hat{j} & \hat{k}\\
\frac{\partial}{\partial x} &
\frac{\partial}{\partial y} &
\frac{\partial}{\partial z}\\
P & Q & R
\end{vmatrix}
$$

The magnitude of the curl represents the strength of local rotation, and its direction indicates the axis of rotation.

**Python Libraries Used**

- **SymPy:** Used to define vector fields and compute divergence and curl symbolically.
- **NumPy:** Used to generate three-dimensional grids and store vector components.
- **Matplotlib:** Used to visualize vector fields using three-dimensional quiver plots.
- **CoordSys3D:** Used to define a three-dimensional coordinate system in SymPy.

### **3. Algorithm**

**Part I – Divergence and Curl of a Given Vector Field**

1. Import the required libraries: NumPy, SymPy, Matplotlib, and CoordSys3D.
2. Define a three-dimensional coordinate system.
3. Define the vector field $\vec{F}=xy\hat{i}+yz\hat{j}+zx\hat{k}$.
4. Compute the divergence of the vector field using `sp.vector.divergence()`.
5. Compute the curl of the vector field using `sp.vector.curl()`.
6. Define a three-dimensional grid of points using NumPy.
7. Initialize arrays to store the vector field components.
8. Initialize arrays to store the curl components.
9. Evaluate the vector field and curl at each grid point.
10. Plot the original vector field using a three-dimensional quiver plot.
11. Plot the curl of the vector field using a three-dimensional quiver plot.

**Part II – Application: Fluid Flow in a Cylindrical Pipe**

12. Define the three-dimensional velocity field:

$$
\vec{V}(x,y,z)=-y\hat{i}+x\hat{j}+0\hat{k}
$$

13. Compute the divergence of the velocity field.
14. Compute the curl of the velocity field.
15. Generate a three-dimensional grid of points.
16. Evaluate the velocity field and its curl at each grid point.
17. Visualize the velocity field and its curl using three-dimensional vector plots.

**Part III – Application: Electromagnetic Field Distribution in Space**

18. Define the electric field:

$$
\vec{E}(x,y,z)=2x\hat{i}+(x+y)\hat{j}+3z\hat{k}
$$

19. Compute the divergence of the electric field.
20. Compute the curl of the electric field.
21. Generate a three-dimensional grid of points.
22. Evaluate the electric field and its curl at each grid point.
23. Visualize the original electric field and its curl using three-dimensional quiver plots.

### **4. Case**

Find the divergence and curl of the vector field

$$
\vec{F}=xy\hat{i}+yz\hat{j}+zx\hat{k}
$$

and plot the vector fields.

**Python Program**

```python
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt
from sympy.vector import CoordSys3D

# Define the coordinate system
N = sp.vector.CoordSys3D('N')

# Define the vector field
F = (N.x * N.y) * N.i + (N.y * N.z) * N.j + (N.z * N.x) * N.k
F

# Compute the divergence
divergence_F = sp.vector.divergence(F)
divergence_F

# Compute the curl
curl_F = sp.vector.curl(F)
curl_F

# Define the grid
x_vals = np.linspace(-3, 3, 10)
y_vals = np.linspace(-3, 3, 10)
z_vals = np.linspace(-3, 3, 10)
X, Y, Z = np.meshgrid(x_vals, y_vals, z_vals)

# Initialize arrays to store the vector field components
U = np.zeros_like(X)
V = np.zeros_like(Y)
W = np.zeros_like(Z)

# Initialize arrays to store the curl components
Curl_U = np.zeros_like(X)
Curl_V = np.zeros_like(Y)
Curl_W = np.zeros_like(Z)

# Evaluate the vector field and curl at each grid point
for i in range(X.shape[0]):
    for j in range(X.shape[1]):
        for k in range(X.shape[2]):
            point = {
                N.x: X[i, j, k],
                N.y: Y[i, j, k],
                N.z: Z[i, j, k]
            }

            F_evaluated = F.subs(point)
            U[i, j, k] = float(F_evaluated.dot(N.i))
            V[i, j, k] = float(F_evaluated.dot(N.j))
            W[i, j, k] = float(F_evaluated.dot(N.k))

            curl_evaluated = curl_F.subs(point)
            Curl_U[i, j, k] = float(curl_evaluated.dot(N.i))
            Curl_V[i, j, k] = float(curl_evaluated.dot(N.j))
            Curl_W[i, j, k] = float(curl_evaluated.dot(N.k))

# Plot the original vector field
fig = plt.figure(figsize=(12, 6))

ax1 = fig.add_subplot(121, projection='3d')
ax1.quiver(X, Y, Z, U, V, W, length=1, normalize=True)
ax1.set_xlabel('X')
ax1.set_ylabel('Y')
ax1.set_zlabel('Z')
ax1.set_title('Original Vector Field')

# Plot the curl of the vector field
ax2 = fig.add_subplot(122, projection='3d')
ax2.quiver(
    X, Y, Z, Curl_U, Curl_V, Curl_W,
    length=1, normalize=True, color='r'
)
ax2.set_xlabel('X')
ax2.set_ylabel('Y')
ax2.set_zlabel('Z')
ax2.set_title('Curl of the Vector Field')

plt.tight_layout()
plt.show()
```

### **5. Applications**

#### **5.1 Application Problem: Fluid Flow in a Cylindrical Pipe**

Consider a cylindrical pipe through which fluid is flowing. The velocity field of the fluid inside the pipe is described by a three-dimensional vector field:

$$
\vec{V}(x,y,z)=-y\hat{i}+x\hat{j}+0\hat{k}
$$

(i) Determine the divergence $\nabla \cdot \vec{V}$, which measures the net rate of fluid flow out of a point, at any point $(x,y,z)$ in the pipe.

(ii) Determine the curl $\nabla \times \vec{V}$, which measures the rotation or swirling strength of the fluid around a point, at any point $(x,y,z)$ in the pipe.

**Python Program**

```python
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt

# Define the coordinate system
N = sp.vector.CoordSys3D('N')

# Define the vector field
F = (-N.y) * N.i + (N.x) * N.j + (0 * N.z) * N.k
F

# Compute the divergence
divergence_F = sp.vector.divergence(F)
divergence_F

# Compute the curl
curl_F = sp.vector.curl(F)
curl_F

# Define the grid
x_vals = np.linspace(-3, 3, 10)
y_vals = np.linspace(-3, 3, 10)
z_vals = np.linspace(-3, 3, 10)
X, Y, Z = np.meshgrid(x_vals, y_vals, z_vals)

# Initialize arrays to store the vector field components
U = np.zeros_like(X)
V = np.zeros_like(Y)
W = np.zeros_like(Z)

# Initialize arrays to store the curl components
Curl_U = np.zeros_like(X)
Curl_V = np.zeros_like(Y)
Curl_W = np.zeros_like(Z)

# Evaluate the vector field and curl at each grid point
for i in range(X.shape[0]):
    for j in range(X.shape[1]):
        for k in range(X.shape[2]):
            point = {
                N.x: X[i, j, k],
                N.y: Y[i, j, k],
                N.z: Z[i, j, k]
            }

            F_evaluated = F.subs(point)
            U[i, j, k] = float(F_evaluated.dot(N.i))
            V[i, j, k] = float(F_evaluated.dot(N.j))
            W[i, j, k] = float(F_evaluated.dot(N.k))

            curl_evaluated = curl_F.subs(point)
            Curl_U[i, j, k] = float(curl_evaluated.dot(N.i))
            Curl_V[i, j, k] = float(curl_evaluated.dot(N.j))
            Curl_W[i, j, k] = float(curl_evaluated.dot(N.k))

# Plot the original vector field
fig = plt.figure(figsize=(12, 6))

ax1 = fig.add_subplot(121, projection='3d')
ax1.quiver(X, Y, Z, U, V, W, length=1, normalize=True)
ax1.set_xlabel('X')
ax1.set_ylabel('Y')
ax1.set_zlabel('Z')
ax1.set_title('Original Vector Field')

# Plot the curl of the vector field
ax2 = fig.add_subplot(122, projection='3d')
ax2.quiver(
    X, Y, Z, Curl_U, Curl_V, Curl_W,
    length=1, normalize=True, color='r'
)
ax2.set_xlabel('X')
ax2.set_ylabel('Y')
ax2.set_zlabel('Z')
ax2.set_title('Curl of the Vector Field')

plt.tight_layout()
plt.show()
```

#### **5.2 Application Problem: Electromagnetic Field Distribution**

In an electromagnetic system, the electric field intensity at a point in space is represented by the vector field:

$$
\vec{E}(x,y,z)=2x\hat{i}+(x+y)\hat{j}+3z\hat{k}
$$

- Compute the divergence of the electric field vector.
- Compute the curl of the electric field to check whether circulating field exists.
- Visualize the vector field and its curl using Python.

**Python Program**

```python
# Import required libraries
import sympy as sp
import numpy as np
import matplotlib.pyplot as plt
from sympy.vector import CoordSys3D

# Define 3D coordinate system
N = CoordSys3D('N')

# Define the electric field
E = (2 * N.x) * N.i + (N.x + N.y) * N.j + (3 * N.z) * N.k
E

# Divergence of electric field
div_E = sp.vector.divergence(E)
div_E

# Curl of electric field
curl_E = sp.vector.curl(E)
curl_E

# Define the grid
x_vals = np.linspace(-2, 2, 6)
y_vals = np.linspace(-2, 2, 6)
z_vals = np.linspace(-2, 2, 6)

X, Y, Z = np.meshgrid(x_vals, y_vals, z_vals)

# Initialize arrays to store the electric field components
U = np.zeros_like(X)
Vv = np.zeros_like(Y)
W = np.zeros_like(Z)

# Initialize arrays to store the curl components
Curl_U = np.zeros_like(X)
Curl_V = np.zeros_like(Y)
Curl_W = np.zeros_like(Z)

# Evaluate the electric field and curl at each grid point
for i in range(X.shape[0]):
    for j in range(X.shape[1]):
        for k in range(X.shape[2]):

            point = {
                N.x: X[i, j, k],
                N.y: Y[i, j, k],
                N.z: Z[i, j, k]
            }

            E_evaluated = E.subs(point)
            U[i, j, k] = float(E_evaluated.dot(N.i))
            Vv[i, j, k] = float(E_evaluated.dot(N.j))
            W[i, j, k] = float(E_evaluated.dot(N.k))

            curl_evaluated = curl_E.subs(point)
            Curl_U[i, j, k] = float(curl_evaluated.dot(N.i))
            Curl_V[i, j, k] = float(curl_evaluated.dot(N.j))
            Curl_W[i, j, k] = float(curl_evaluated.dot(N.k))

# Plot the original electric field
fig = plt.figure(figsize=(12, 6))

ax1 = fig.add_subplot(121, projection='3d')
ax1.quiver(X, Y, Z, U, Vv, W, normalize=True, length=1)
ax1.set_xlabel('X')
ax1.set_ylabel('Y')
ax1.set_zlabel('Z')
ax1.set_title('Electric Field Distribution')

# Plot the curl of the electric field
ax2 = fig.add_subplot(122, projection='3d')
ax2.quiver(
    X, Y, Z, Curl_U, Curl_V, Curl_W,
    normalize=True, length=1
)
ax2.set_xlabel('X')
ax2.set_ylabel('Y')
ax2.set_zlabel('Z')
ax2.set_title('Curl of Electric Field')

plt.tight_layout()
plt.show()
```

### **6. Result and Discussion**

The divergence and curl of the given vector fields were successfully computed using SymPy. Divergence was identified as a scalar quantity, whereas curl was identified as a vector quantity. The original vector fields and their corresponding curl fields were visualized using three-dimensional quiver plots in Matplotlib. The application problems demonstrated the use of divergence and curl in analysing fluid flow and electromagnetic field distributions.


Google Colab File: [Colab File](https://colab.research.google.com/drive/1pLqY2cvz5WbrASRaJE4YsbIO6bvmuI2j)
---
