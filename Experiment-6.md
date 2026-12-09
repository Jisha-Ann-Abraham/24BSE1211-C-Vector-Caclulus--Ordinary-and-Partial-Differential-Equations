

# Experiment 6

# Compute the Potential Function for a Conservative Vector Field

## 1. Aim

To check whether a given vector field is conservative and determine its potential function using Python.

## 2. Theory

A vector field is said to be conservative if it can be expressed as the gradient of a scalar potential function.

For a three-dimensional vector field,

```math
\vec{F}(x,y,z)=P(x,y,z)\hat{i}+Q(x,y,z)\hat{j}+R(x,y,z)\hat{k}
```

the field is conservative if there exists a scalar function $\phi(x,y,z)$ such that:

```math
\vec{F}=\nabla\phi
```

That is,

```math
P=\frac{\partial\phi}{\partial x},\qquad
Q=\frac{\partial\phi}{\partial y},\qquad
R=\frac{\partial\phi}{\partial z}
```

A necessary condition for a vector field to be conservative in a simply connected domain is that its curl must be zero.

```math
\nabla\times\vec{F}=\vec{0}
```

The curl of the vector field is given by:

```math
\nabla\times\vec{F}
=
\begin{vmatrix}
\hat{i}&\hat{j}&\hat{k}\\
\frac{\partial}{\partial x}&
\frac{\partial}{\partial y}&
\frac{\partial}{\partial z}\\
P&Q&R
\end{vmatrix}
```

If the curl is zero, the potential function can be determined by integrating the components of the vector field with respect to their corresponding variables and combining the results.

The potential function is unique up to an additive constant in a connected domain.

## 3. Algorithm

1. Import the SymPy library.
2. Define the symbolic variables $x$, $y$ and $z$.
3. Define the given vector field as a matrix containing its three components.
4. Calculate the curl of the vector field using partial differentiation.
5. Simplify the curl and check whether all its components are zero.
6. If the curl is zero, identify the vector field as conservative.
7. Integrate the first component with respect to $x$.
8. Determine the remaining functions of $y$ and $z$ by comparing the partial derivatives with the other components.
9. Obtain the potential function by combining the integrated terms.
10. Repeat the procedure for the application problem.
11. Display the conservative nature of the vector field and its potential function.

## 4. Case

Given the vector field:

```math
\vec{F}(x,y,z)=(2x,2y,2z)
```

Find the potential function $\phi$.

### Python Code

```python
import sympy as sp

# Define the variables
x, y, z = sp.symbols('x y z')

# Define the vector field components
F = sp.Matrix([2*x, 2*y, 2*z])

# Compute the curl of F to check if the field is conservative
curl_F = sp.Matrix([
    sp.diff(F[2], y) - sp.diff(F[1], z),
    sp.diff(F[0], z) - sp.diff(F[2], x),
    sp.diff(F[1], x) - sp.diff(F[0], y)
])

# Simplify the curl
curl_F_simplified = sp.simplify(curl_F)

# Check if the curl is zero
if curl_F_simplified == sp.Matrix([0, 0, 0]):
    print("The vector field is conservative.")

    # Find the potential function
    phi = sp.integrate(F[0], x)

    # Determine the remaining terms
    phi = phi + sp.integrate(F[1] - sp.diff(phi, y), y)

    phi = phi + sp.integrate(F[2] - sp.diff(phi, z), z)

    # Simplify the potential function
    phi = sp.simplify(phi)

    print("The potential function is:", phi)

else:
    print("The vector field is not conservative.")
```

## 5. Application Problem

Consider the vector field:

```math
\vec{F}(x,y,z)=(yz,xz,xy)
```

- Check whether the vector field is conservative.
- If it is conservative, find the potential function $\phi$.

### Python Code

```python
import sympy as sp

# Define the variables
x, y, z = sp.symbols('x y z')

# Define the vector field
F = sp.Matrix([y*z, x*z, x*y])

# Compute the curl of F
curl_F = sp.Matrix([
    sp.diff(F[2], y) - sp.diff(F[1], z),
    sp.diff(F[0], z) - sp.diff(F[2], x),
    sp.diff(F[1], x) - sp.diff(F[0], y)
])

# Simplify the curl
curl_F_simplified = sp.simplify(curl_F)

# Check if the vector field is conservative
if curl_F_simplified == sp.Matrix([0, 0, 0]):
    print("The vector field is conservative.")

    # Find the potential function
    phi = sp.integrate(F[0], x)

    # Determine the remaining terms
    phi = phi + sp.integrate(F[1] - sp.diff(phi, y), y)

    phi = phi + sp.integrate(F[2] - sp.diff(phi, z), z)

    # Simplify the potential function
    phi = sp.simplify(phi)

    print("The potential function is:", phi)

else:
    print("The vector field is not conservative.")
```

## 6. Result and Discussion

The given vector fields were checked for their conservative nature by computing their curl using SymPy. Since the curl was found to be zero, the potential functions were determined through symbolic integration, demonstrating the use of Python in analyzing conservative vector fields.

Google Colab File: [Colab File](https://colab.research.google.com/drive/1a7DFR5WxlCQ50klfoFAFV488g3-vyeEA)
