# Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program
```
x = ("a", "n", 3, 8, "p", 12)

has_n = "n" in x

has_8 = 8 in x

print("Does 'n' exist in tuple?", has_n)
print("Does 8 exist in tuple?", has_8)
```
## Output
```
Does 'n' exist in tuple? True
Does 8 exist in tuple? True
```
## Result
The program uses the in operator to check whether 'n' and 8 are present in the tuple x and prints True for each matching element.
