# FPL19 – NumPy Array Analyzer

## Objective
Write a Python program using NumPy to analyze an array of integers.

## Requirements
- Display maximum and minimum values.
- Calculate the mean with exactly two decimal places.
- Display elements at indices 1, 3, 5, ... using slicing.
- Add 5 to every element using vectorization.

## Python Program
The complete program is provided in `FPL19_NumPy_Array_Analyzer.py`.

## Sample Test Case 1 – Positive Numbers

**Input**
```text
5
10 20 30 40 50
```

**Output**
```text
Maximum: 50
Minimum: 10
Mean: 30.00
Elements at indices 1, 3, 5, ...: [20 40]
Array after adding 5: [15 25 35 45 55]
```

## Sample Test Case 2 – Negative Number and Zero

**Input**
```text
4
-5 0 5 10
```

**Output**
```text
Maximum: 10
Minimum: -5
Mean: 2.50
Elements at indices 1, 3, 5, ...: [ 0 10]
Array after adding 5: [ 0  5 10 15]
```

## Sample Test Case 3 – Mixed Numbers

**Input**
```text
6
-10 -5 0 5 10 15
```

**Output**
```text
Maximum: 15
Minimum: -10
Mean: 2.50
Elements at indices 1, 3, 5, ...: [-5  5 15]
Array after adding 5: [-5  0  5 10 15 20]
```

## Conclusion
The program successfully performs NumPy array operations, calculates statistical values, uses slicing, and applies vectorized addition.