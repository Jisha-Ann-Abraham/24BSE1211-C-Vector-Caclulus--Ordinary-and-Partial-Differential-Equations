
# **EXPERIMENT 2**
## **Introduction to Python Libraries for Computational Mathematics**

### **1. Aim**

To explore and implement the basic functionalities of Python libraries such as NumPy, SymPy, and Matplotlib for numerical computations, symbolic mathematical operations, and graphical visualization.

### **2. Theory**

Python provides several libraries that simplify mathematical computations and scientific problem-solving. This experiment introduces three important libraries used in computational mathematics.

**1. NumPy (Numerical Python)**

NumPy is a Python library used for numerical computations and efficient manipulation of multidimensional arrays.

Important functionalities include:

- Creating one-dimensional and multidimensional arrays using `np.array()`.
- Creating arrays of zeros and ones using `np.zeros()` and `np.ones()`.
- Generating sequences using `np.arange()` and `np.linspace()`.
- Performing element-wise arithmetic operations.
- Accessing and slicing array elements.
- Performing aggregation operations such as sum, mean, maximum, and minimum.
- Applying mathematical functions such as sine, exponential, and square root.
- Performing array reshaping and broadcasting.

**2. SymPy (Symbolic Python)**

SymPy is a Python library used for symbolic mathematical computations. It allows mathematical expressions to be manipulated and evaluated algebraically.

Important functionalities include:

- Defining symbolic variables using `sp.symbols()`.
- Simplifying expressions using `sp.simplify()`.
- Expanding algebraic expressions using `sp.expand()`.
- Solving algebraic equations using `sp.solve()`.
- Computing derivatives using `sp.diff()`.
- Evaluating indefinite integrals using `sp.integrate()`.
- Finding limits using `sp.limit()`.
- Obtaining series expansions using `sp.series()`.

**3. Matplotlib**

Matplotlib is a Python library used for creating graphical representations of mathematical and numerical data.

Important functionalities include:

- Creating line plots using `plt.plot()`.
- Creating bar charts using `plt.bar()`.
- Creating histograms using `plt.hist()`.
- Customizing plot titles, axis labels, colours, and markers.
- Displaying multiple plots using `plt.subplots()`.
- Displaying graphical outputs using `plt.show()`.

These libraries provide an effective computational environment for solving mathematical problems and visualizing results.

### **3. Algorithm**

1. Start the program.
2. Import NumPy, SymPy, and Matplotlib libraries.
3. Initialize the student identification seed using the last two digits of the roll number.

**Part I – NumPy**

4. Create one-dimensional and two-dimensional arrays using NumPy.
5. Generate arrays containing zeros, ones, and equally spaced values.
6. Perform element-wise arithmetic operations on arrays.
7. Evaluate mathematical functions such as sine, exponential, and square root.
8. Demonstrate array indexing, slicing, and reshaping.
9. Calculate aggregate values such as sum, mean, maximum, and minimum.
10. Demonstrate array broadcasting.

**Part II – SymPy**

11. Define symbolic variables and mathematical expressions.
12. Simplify and expand algebraic expressions.
13. Solve an algebraic equation.
14. Compute the derivative and indefinite integral of a function.
15. Evaluate the limit of a mathematical expression.
16. Find the Taylor series expansion of an exponential function.

**Part III – Matplotlib**

17. Define the datasets required for graphical representation.
18. Initialize the random number generator using the student identification seed.
19. Create a line plot, bar chart, and histogram using Matplotlib.
20. Customize the plots with appropriate titles, axis labels, markers, and grid lines.
21. Display all three plots in a single figure.
22. Stop the program.

### **4. Questions**

Write a Python program using NumPy, SymPy, and Matplotlib to perform numerical array operations, symbolic mathematical computations (simplification, expansion, solving equations, differentiation, integration, limits, and series expansion), and graphical visualization using line plots, bar charts, and histograms.

### **5. Python Program**

```python
import numpy as np
import sympy as sp
import matplotlib.pyplot as plt

# Student Identification Seed (Enter last 2 digits of your Roll Number)
ROLL_SEED = 42  # Modify this value (e.g., 01 to 99)

# ==========================================
# 1. Basic Usage of NumPy
# ==========================================
array_1d = np.array([1, 2, 3, 4, 5])
array_2d = np.array([[1, 2, 3], [4, 5, 6]])
zeros_arr = np.zeros((2, 3))
ones_arr = np.ones((2, 3))
range_array = np.arange(10)
linspace_array = np.linspace(0, 1, 5)

print("=== 1. NUMPY ARRAYS & OPERATIONS ===")
print("1D Array:", array_1d, "| Linspace Array:", linspace_array)
print("2D Array:\n", array_2d)

a = np.array([1, 2, 3])
b = np.array([4, 5, 6])
print("Element-wise -> Add:", a + b, "| Sub:", a - b, "| Mul:", a * b, "| Div:", np.round(a / b, 3))

angles = np.array([0, np.pi / 2, np.pi])
print("Sine Values:", np.round(np.sin(angles), 4))
print("Exponential e^a:", np.round(np.exp(a), 4), "| Sqrt(a):", np.round(np.sqrt(a), 4))

reshaped_array = np.arange(6).reshape((2, 3))
indices = [0, 2, 4]
print("Element at index 2:", array_1d[2], "| Slice [1:4]:", array_1d[1:4], "| Fancy [0,2,4]:", array_1d[indices])
print(f"Aggregations -> Sum: {np.sum(array_1d)}, Mean: {np.mean(array_1d)}, Max: {np.max(array_1d)}, Min: {np.min(array_1d)}")
print("Broadcasted 2D + 1D:\n", array_2d + np.array([1, 2, 3]))

# ==========================================
# 2. Basic Usage of SymPy
# ==========================================
x, y = sp.symbols('x y')
expr = x**2 + 2*x + 1
eq = sp.Eq(x**2 - 4, 0)
f_calc = sp.sin(x) * sp.exp(x)

print("\n=== 2. SYMPY SYMBOLIC COMPUTATION ===")
print("Simplified:", sp.simplify(expr), "| Expanded (x+1)^2:", sp.expand((x + 1)**2))
print("Solutions of x^2 - 4 = 0:", sp.solve(eq, x))
print("Derivative of sin(x)*e^x:", sp.diff(f_calc, x))
print("Integral of sin(x)*e^x  :", sp.integrate(f_calc, x))
print("Limit of sin(x)/x -> 0  :", sp.limit(sp.sin(x) / x, x, 0))
print("Series of e^x (order 6) :", sp.series(sp.exp(x), x, 0, 6))

# ==========================================
# 3. Basic Usage of Matplotlib
# ==========================================
x_data = [1, 2, 3, 4, 5]
y_data = [2, 3, 5, 7, 11]
categories = ['A', 'B', 'C', 'D']
values = [4, 7, 1, 8]
np.random.seed(ROLL_SEED)
hist_data = np.random.randn(1000)

fig, axes = plt.subplots(1, 3, figsize=(12, 3.5))

axes[0].plot(x_data, y_data, color='green', marker='o', linestyle='dashed', linewidth=2, markersize=8)
axes[0].set_xlabel('x-axis')
axes[0].set_ylabel('y-axis')
axes[0].set_title('Customized Line & Scatter Plot')
axes[0].grid(True, alpha=0.3)

axes[1].bar(categories, values, color=['royalblue', 'teal', 'darkorange', 'crimson'])
axes[1].set_xlabel('Categories')
axes[1].set_ylabel('Values')
axes[1].set_title('Basic Bar Plot')

axes[2].hist(hist_data, bins=30, color='steelblue', edgecolor='white')
axes[2].set_xlabel('Value')
axes[2].set_ylabel('Frequency')
axes[2].set_title('Basic Histogram (N=1000)')

plt.tight_layout()
plt.show()
```

### **6. Result and Discussion**

The basic functionalities of NumPy, SymPy, and Matplotlib were successfully implemented. Numerical array operations, symbolic mathematical computations, and graphical visualizations were performed. The experiment demonstrated how Python libraries can be effectively used for mathematical computation, analysis, and visualization.

Google Colab File: [Colab File](https://colab.research.google.com/drive/1e82FYgHNV3fjBeZmniiGoEqDGGX-bU-z)
