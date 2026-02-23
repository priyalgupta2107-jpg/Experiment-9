# Aim of Experiment: Tools for EDA- Study of Numpy library
# Theory:
NumPy (Numerical Python) is a fundamental library for scientific computing in Python.   
It provides powerful data structures, primarily the ndarray (n-dimensional array) object, and a rich collection of routines for performing operations on these arrays.   
For Exploratory Data Analysis (EDA), NumPy is indispensable due to its efficiency and capabilities in handling large datasets and complex mathematical operations.

Array Creation: Demonstrates how to create NumPy arrays from Python lists (np.array()).  

Array Attributes: Key attributes to understand the structure of an array:

ndim: The number of dimensions (axes) of the array (e.g., 1 for a vector, 2 for a matrix).  
size: The total number of elements in the array.  
shape: A tuple indicating the size of the array in each dimension.  
dtype: The data type of the elements in the array (e.g., int64, float64).  

In-built Array Creation Functions: NumPy provides convenient functions to create special arrays:  

np.zeros((rows, cols)): Creates an array filled with zeros.  
np.ones((rows, cols)): Creates an array filled with ones.  
np.eye(size): Creates an identity matrix (a square matrix with ones on the main diagonal and zeros elsewhere).  
np.arange(start, stop, step): Generates an array with evenly spaced values within a given interval (similar to Python's range()).  
np.linspace(start, stop, num): Generates an array with a specified number of evenly spaced values over a given interval.   

Basic Array Operations:  
Scalar Multiplication/Addition: Multiplying or adding a scalar to an array applies the operation to every element.  

Descriptive Statistics: NumPy offers various functions to quickly compute statistical properties of arrays, which are crucial for summarizing data in EDA:  

np.mean(): Calculates the arithmetic mean of array elements.  
np.median(): Calculates the median of array elements.  
np.sum(): Calculates the sum of array elements.  
np.max(): Finds the maximum value in the array.  
np.min(): Finds the minimum value in the array.  

## Conclusion:
This experiment provides a foundational understanding of how to use NumPy for basic array manipulation and statistical computations, which are essential first steps in any data analysis workflow.
