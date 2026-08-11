# 🧮 Scientific Calculator in C

A simple **menu-driven Scientific Calculator** written in **C**. This project performs basic arithmetic and mathematical operations through an easy-to-use command-line interface.

## 📌 Features

The calculator supports the following operations:

| Option | Operation      |
| ------ | -------------- |
| `1`    | Addition       |
| `2`    | Subtraction    |
| `3`    | Multiplication |
| `4`    | Division       |
| `5`    | Modulus        |
| `6`    | Factorial      |
| `7`    | Power          |
| `8`    | Square         |
| `9`    | Cube           |
| `10`   | Square Root    |
| `0`    | Exit           |

The program uses separate functions for each mathematical operation, making the code organized and easy to understand.

## 🛠️ Technologies Used

* **C Programming Language**
* `stdio.h` — Input and output
* `math.h` — Mathematical functions such as `pow()` and `sqrt()`
* `stdlib.h` — Program termination using `exit()`

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/scientific-calculator.git
cd scientific-calculator
```

### 2. Compile the program

Using GCC:

```bash
gcc "Scientific cal.c" -o calculator -lm
```

> The `-lm` flag links the C math library required for functions such as `pow()` and `sqrt()`.

### 3. Run the calculator

**macOS / Linux:**

```bash
./calculator
```

**Windows:**

```bash
calculator.exe
```

## 💻 How It Works

When the program starts, it displays a menu containing all available operations. The user enters the corresponding number to select an operation.

For example:

```text
Welcome to the Scientific Calculator

** Press 0 to quit the process **
Enter 1 for Addition
Enter 2 for Subtraction
Enter 3 for Multiplication
Enter 4 for Division
Enter 5 for Modulus
Enter 6 for Factorial
Enter 7 for Power
Enter 8 for Square
Enter 9 for Cube
Enter 10 for Square Root

Enter the operation you want to perform:
```

The selected operation is then handled using a `switch` statement, which calls the appropriate function.

## 🔢 Example Operations

### Addition

```text
Enter two numbers: 15 5
The sum of a and b is 20.00
```

### Power

```text
Enter base and exponent: 2 5
2.00 raised to the power 5.00 is 32.00
```

### Square Root

```text
Enter a number: 25
The square root of 25.00 is 5.00
```

## ⚠️ Error Handling

The program includes basic validation for certain operations:

* Division by zero is prevented.
* Modulus by zero is prevented.
* Factorial of negative numbers is rejected.
* Square root of negative numbers is rejected.

## 📂 Project Structure

```text
scientific-calculator/
│
├── Scientific cal.c
└── README.md
```

## 🎯 Learning Objectives

This project demonstrates fundamental C programming concepts, including:

* Functions
* Function prototypes
* `switch` statements
* Loops
* Conditional statements
* User input/output
* Mathematical functions
* Basic error handling
* Modular program structure

## 🔮 Possible Future Improvements

Some possible improvements for future versions include:

* Adding trigonometric functions (`sin`, `cos`, `tan`)
* Adding logarithmic functions
* Adding a graphical user interface
* Improving input validation
* Adding calculation history
* Supporting more advanced scientific operations
* Separating the program into multiple source and header files

## 👩‍💻 Author

Anikah Akbar - @anikaahy
Nafisa Islam - @nafisa9518-rgb
Sabanoor Sania - @Sania325
Nobodipta Naha - @nobodipta10-prog

> A beginner-friendly C programming project created to practice functions, mathematical operations, and menu-driven programming.
