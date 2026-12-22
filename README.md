# Python_While_Loop_For_loop_and_Function
Python Assignment 3: While Loop, For loop and Function
# Python Fundamentals – Assignment 3

## Topics
**While Loop, For Loop and Functions**

This assignment focuses on Python loops, control statements, and functions through three practical programs.

---

## 1. While Loop & Control Statements – Number Guessing Game

### Objective
Create a number guessing game where the user has three attempts to guess a randomly generated number between 1 and 10.

### Code

```python
import random

secret_number = random.randint(1, 10)
attempts = 3

while attempts > 0:
    guess = int(input("Guess the number (between 1 and 10): "))

    if guess < 1 or guess > 10:
        print("Your guess is out of range. Please guess a number between 1 and 10.")
        continue

    attempts -= 1

    if guess > secret_number:
        print("Too high. Try again.")

    elif guess < secret_number:
        print("Too low. Try again.")

    else:
        print("Congratulations! You guessed the correct number.")
        break

else:
    print("Better luck next time!")
```

### Concepts Learned
- `random.randint()` – generates a random integer.
- `while` – repeats the guessing process.
- `if`, `elif`, `else` – evaluate different conditions.
- `continue` – skips the remaining loop statements.
- `break` – exits the loop when the correct number is guessed.

---

## 2. For Loop – Multiplication Table Generator

### Objective
Generate a multiplication table from 1 to 10 for a number entered by the user.

### Code

```python
number = int(input("Enter the number for which you want the multiplication table: "))

for i in range(1, 11):
    result = number * i
    print(number, "x", i, "=", result)
```

### Sample Output

```text
Enter the number for which you want the multiplication table: 5

5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50
```

### Concepts Learned
- `for` loop – repeats a block of code.
- `range(1, 11)` – generates numbers from 1 to 10.
- Multiplication and variable assignment.

---

## 3. Functions – BMI Calculator

### Objective
Create a function to calculate Body Mass Index (BMI) using weight and height.

**Formula:**

BMI = Weight (kg) / Height (m)²

### Code

```python
def calculate_bmi(weight, height):
    bmi = weight / (height ** 2)
    return bmi

weight = float(input("Enter your weight in kg: "))
height = float(input("Enter your height in meters: "))

bmi = calculate_bmi(weight, height)

print("Your BMI is:", format(bmi, ".2f"))
```

### Sample Output

```text
Enter your weight in kg: 58
Enter your height in meters: 1.62
Your BMI is: 22.10
```

### Concepts Learned
- `def` – defines a function.
- Parameters – pass values into a function.
- `return` – returns the calculated result.
- `float()` – accepts decimal input.
- `format()` – displays BMI to two decimal places.

---

## Conclusion

Through this assignment, I practised Python loops, conditional statements, control flow, random number generation, and user-defined functions.

These exercises helped strengthen my understanding of Python programming fundamentals and problem-solving techniques.
