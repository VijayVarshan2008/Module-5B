# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program
```
import numpy as np

# 1. Get Input: 2D array and new column from the user
rows = int(input("Enter the number of rows: "))
cols = int(input("Enter the number of columns: "))

print(f"Enter the elements of the {rows}x{cols} array row by row (space-separated):")
matrix = []
for _ in range(rows):
    row = list(map(int, input().split()))
    matrix.append(row)
arr = np.array(matrix)

print(f"Enter {rows} elements for the new column (space-separated):")
new_col = np.array(list(map(int, input().split())))

# 2. Delete Column: Remove the second column (index 1, axis=1)
arr_deleted = np.delete(arr, 1, axis=1)

# 3. Insert Column: Insert the new column at index 1 (axis=1)
arr_updated = np.insert(arr_deleted, 1, new_col, axis=1)

# 4. Display Result: Print the updated array
print("\nOriginal Array:")
print(arr)

print("\nUpdated Array:")
print(arr_updated)
```

## Output
<img width="720" height="531" alt="image" src="https://github.com/user-attachments/assets/c6845ab0-a966-45ae-b801-320ffbbeec74" />

## Result
Thus, To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position has been successfully executed.
