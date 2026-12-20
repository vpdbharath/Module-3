# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program

s = "google"
rev = s[::-1]

if s == rev:
    print(s, "is a palindrome")
else:
    print(s, "is not a palindrome")
## Output
google is not a palindrome
## Result
The program reversed the string "google" using slicing ([::-1]) and compared it with the original. The reversed string is "elgoog", which is different from "google", so the program printed that it is not a palindrome. Thus, the program was executed successfully and the output was verified.
