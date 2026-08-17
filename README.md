# Stage 0 — C++ Engineering Baseline

## Objective

This project is a Stage 0 engineering baseline created to practice working with a native C++ development environment outside the Arduino IDE.

The project demonstrates manual C++ compilation, execution of a native program, and inspection of the main stages of the C++ build process.

## Development Environment

- macOS
- VS Code
- Apple Clang
- C++

Compile the program:

```bash
clang++ main.cpp -o baseline
```

Run the executable:

```bash
./baseline
```
## Build Process

The build process explored in this project is:

```text
main.cpp
    ↓ preprocessing
main.i
    ↓ compilation
main.s
    ↓ assembling
main.o
    ↓ linking
baseline
```

The generated `.i`, `.s`, `.o`, and executable files are excluded from version control using `.gitignore`.

## Learning Notes

- A C++ source file is not directly executable.
- The compiler toolchain transforms source code through several stages before producing an executable.
- Compiler errors can identify problems in source code before an executable is produced.
- Generated build artifacts generally do not need to be stored in version control because they can be recreated from the source.
- `.gitignore` defines files or patterns that Git should not track.

- Remote GitHub edit test.
- 
