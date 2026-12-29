# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
```
import numpy as np

# Step 1 & 2: Get input from the user to create a 2D NumPy array
rows = int(input("Enter the number of rows: "))
cols = int(input("Enter the number of columns: "))

print("Enter the elements row-wise (separated by spaces):")
elements = []
for i in range(rows):
    row = list(map(int, input().split()))
    elements.append(row)

arr = np.array(elements)

# Step 3 & 4: Sort column-wise (axis=0) and store in a new array
sorted_arr = np.sort(arr, axis=0)

# Step 5: Display the original and sorted arrays
print("\nOriginal 2D Array:")
print(arr)

print("\nColumn-wise Sorted Array:")
print(sorted_arr)
```

## Output
<img width="601" height="527" alt="image" src="https://github.com/user-attachments/assets/df6aebba-9e7d-4557-a8d4-dc8af3ff41d0" />

## Result
Hence, To write a NumPy program that sorts the elements in each column of a given 2D array in ascending order has been successfully executed.
