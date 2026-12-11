# Convert Temperatures (C++)

A menu-driven unit converter written in 2021. Despite the repo name it converts three
things: Celsius to Fahrenheit and Kelvin, kilograms to grams, pounds and tons, and metres to
centimetres, kilometres and yards. It reads a menu number, reads one value, prints the
converted values and exits.

## Requirements
g++ or any C++11 compiler. No dependencies.

## Build and run
    g++ -std=c++11 -o convert main.cpp
    ./convert

`main.cpp` holds `main()`. Example: choose 1 and enter 30, and it prints 86 Fahrenheit and
303.15 Kelvin.

## What it demonstrates
- Choosing a branch with if / else if on a menu number
- Floating-point arithmetic and unit conversion formulas
- Reading with `cin` and printing with `cout`

## Files
main.cpp, Convert Temperatures.cbp and .layout (Code::Blocks project), bin/Debug and
obj/Debug (old build output, not needed).
