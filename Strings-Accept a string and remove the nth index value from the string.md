# Remove Character at Specified Index

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## 💻 Program
```python
def remove(string):
    n = int(input("Enter the index of the character to remove: "))
    a = ""
    for i in range(len(string)):
        if i != n:
            a += string[i]
    return a

text = input("Enter a string: ")
modified_text = remove(text)
print("Modified string:", modified_text)
```

## 🖥️ Output
```text
Enter a string: Python
Enter the index of the character to remove: 2
Modified string: Pyhon
```

## ✅ Result
Thus, the Python program to remove the character at a specified index from a given string was executed successfully, and the desired output was obtained.
