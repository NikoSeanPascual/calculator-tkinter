# Sleek Calc

Sleek Calc is a minimalist desktop calculator built with **Python** and **Tkinter**.  
It features a modern dark UI, responsive layout, and basic arithmetic operations.

## Features

- Clean, dark-themed interface
- Responsive button grid
- Supports basic operations:
  - Addition (+)
  - Subtraction (−)
  - Multiplication (×)
  - Division (÷)
- Clear (`C`) button
- Error handling for invalid expressions
- Right-aligned display for better readability

## Technologies Used

- Python 3
- Tkinter (standard Python GUI library)

## How It Works

- User input is displayed in a Tkinter `Entry` widget.
- Button presses append characters to the display.
- Expressions are evaluated using Python’s `eval()` function.
- Invalid expressions trigger an error state with a red background.

## Installation & Usage

1. Make sure Python 3 is installed.
2. Clone or download this repository.
3. Run the script:

```bash
python calculator.py
