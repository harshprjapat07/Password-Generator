# Password Generator Program (Python)

## Aim

To create a secure password generator using Python that generates a random password based on user-defined length.

---

## Description

This program uses Python's `secrets` module to generate a strong and secure password. The user enters the desired password length, and the program creates a random password using letters, numbers, and special characters.

The program also checks for invalid input and ensures that the password length is at least 6 characters.

---

## Libraries Used

* `secrets` : Used for generating cryptographically secure random values.
* `string`  : Provides predefined character sets like letters, digits, and symbols.

---

## Code Explanation

### Importing Libraries

```python
import secrets
import string
```

These libraries are required to generate secure random characters and access character sets.

---

### Password Generator Function

```python
def generate_password(length):
    characters = string.ascii_letters + string.digits + string.punctuation
    password = ''.join(secrets.choice(characters) for _ in range(length))
    return password
```

* A function named `generate_password` is created.
* It combines letters, digits, and symbols.
* `secrets.choice()` randomly selects characters securely.
* `return` sends the generated password back to the caller.

---

### User Input and Validation

```python
try:
    length = int(input("Enter password length: "))
    if length < 6:
        print("Password length should be at least 6 characters.")
    else:
        pwd = generate_password(length)
        print("Generated Password:", pwd)
except ValueError:
    print("Please enter a valid number.")
```

* The user enters the password length.
* The program checks if the input is a valid number.
* If the number is less than 6, a warning message is shown.
* Otherwise, a secure password is generated and displayed.

---

## Why Try-Except Is Used

The `try-except` block is used to handle runtime errors.

### Exception Handled

* **ValueError**: This error occurs when the user enters text or symbols instead of a number.

### Benefit

Using `try-except` prevents the program from crashing and shows a clear message to the user when wrong input is given.

---

## Conclusion

* The program generates secure passwords.
* Proper indentation is required in Python.
* The `secrets` module makes the password strong and safe.

---

## End of File
