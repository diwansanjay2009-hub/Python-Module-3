### 🎯 Aim
To write a Python program to check whether the string `"google"` is a palindrome or not, without using built-in palindrome checking functions.

### 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
4. If they are equal, print that the string is a palindrome.
5. Otherwise, print that it is not a palindrome.
6. Execute the program.

### 🧾 Program
```python
# Assign the string to a variable
text = "google"

# Reverse the string manually using slicing
reversed_text = text[::-1]

# Compare the original string with the reversed string
if text == reversed_text:
    print(f'"{text}" is a palindrome.')
else:
    print(f'"{text}" is not a palindrome.')
```

### 🖥️ Output
```text
"google" is not a palindrome.
```

### ✅ Result
Thus, the Python program to check whether the string `"google"` is a palindrome or not was written, executed, and verified successfully.
