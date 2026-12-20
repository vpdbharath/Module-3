# Module-3
# 🧹 Strings-Remove Nth Index Character from a String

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
def remove(s):
    n = int(input("Enter the index to remove: "))
    a = ""
    for i in range(len(s)):
        if i != n:
            a = a + s[i]
    return a

text = input("Enter a string: ")
print(remove(text))
## Output
Enter a string: python
Enter the index to remove: 2
pyhon
## Result
Result
The program defined a function remove that reads an index n from the user and builds a new string by copying every character except the one at that index. For the string python and index 2, the character 't' was removed, giving pyhon. Thus, the program was executed successfully and the output was verified.
