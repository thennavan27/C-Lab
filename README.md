# PSCP – C Programming Experiments

This repository contains the 10 C programming experiments from the PSCP practical record.

## Experiments

1. **Operators and Expressions** – Arithmetic operations using a menu and `switch`.
2. **Bitwise Operations** – AND, OR, XOR, NOT, left shift and right shift.
3. **Branching Statements** – Positive/negative/zero, even/odd, largest number and divisibility checks.
4. **Looping Statements** – `for`, `while` and `do-while` loops; sum and factorial.
5. **Arrays** – Operations using one-dimensional and two-dimensional arrays.
6. **Functions and Recursion** – Square using a function and factorial using recursion.
7. **Strings and String Functions** – `strlen`, `strcpy`, `strcmp` and `strcat`.
8. **Pointers and Dynamic Memory Allocation** – Pointer demonstration, parameter passing and `malloc`.
9. **File Handling, Structures and Unions** – Store and read student details using a file.
10. **Mini Project: Attendance System** – Record student attendance and save an attendance report.

## Compile and run

Using GCC:

```bash
gcc Experiment-01-Operators-and-Expressions.c -o experiment
./experiment
```

Replace the source filename with the experiment you want to run. On Windows, run the compiled program as `experiment.exe`.

## Notes

- Each experiment is stored in its own `.c` file.
- Experiments 9 and 10 create `student.txt` and `attendance.txt` respectively in the program's working directory.
- The programs are based on the supplied PSCP practical-record PDF. A few input bounds and file-reading details have been made safer while keeping the exercises' intended behaviour.
