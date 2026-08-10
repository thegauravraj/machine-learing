import pandas as pd

# Create DataFrames A and B
data_A = {'C1': [1, 4, 7], 'C2': [2, 5, 8], 'C3': [3, 6, 9]}
data_B = {'C1': [9, 6, 3], 'C2': [8, 5, 2], 'C3': [7, 4, 1]}

index_labels = ['R1', 'R2', 'R3']

# Define DataFrames
df_A = pd.DataFrame(data_A, index=index_labels)
df_B = pd.DataFrame(data_B, index=index_labels)

# Perform arithmetic operations
# 1. DataFrame Addition
addition_result = df_A + df_B

# 2. DataFrame Subtraction
subtraction_result = df_A - df_B

# 3. Element-wise Multiplication
elementwise_multiplication_result = df_A * df_B

# 4. Matrix Multiplication (dot product)
matrix_multiplication_result = df_A.dot(df_B.T)

# Print Results
print("DataFrame A:\n", df_A)
print("\nDataFrame B:\n", df_B)
print("\nAddition Result:\n", addition_result)
print("\nSubtraction Result:\n", subtraction_result)
print("\nElement-wise Multiplication Result:\n", elementwise_multiplication_result)
print("\nMatrix Multiplication Result:\n", matrix_multiplication_result)
