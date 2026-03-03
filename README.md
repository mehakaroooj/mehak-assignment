# Product of Two Decimal Digits – 8086 Assembly Program

## Program Overview

This program calculates the **product of two decimal digits** entered by the user. It is written in **8086 Assembly language** and is designed to run on the **EMU8086 emulator** using **DOS interrupts (INT 21H)**.

---

## Features

- Displays a prompt `?` asking the user to enter two digits.
- Accepts **two single-digit decimal numbers** from the keyboard.
- Multiplies the digits using the **MUL instruction**.
- Displays the product along with the original digits in the format:

```

THE PRODUCT OF 3 AND 7 IS 21

```

- Handles **single-digit and double-digit results** (0–81).

---

## Registers Used

| Register | Purpose |
|----------|---------|
| AX       | Accumulator – arithmetic operations and DOS functions |
| AL       | Accumulator Low – stores input and multiplication result |
| AH       | Accumulator High – DOS function number |
| BX       | Base register – stores the product |
| CL       | Counter Low – stores first digit (numeric) |
| CH       | Counter High – stores second digit (numeric) |
| DX       | Data register – stores string address or character for display |
| DL       | Data Low – holds character for output |
| DS       | Data Segment Register – points to data segment |

---

## DOS Interrupts Used

| AH Value | Function |
|----------|---------|
| 01H      | Input single character from keyboard (returned in AL) |
| 02H      | Display single character (in DL) |
| 09H      | Display string (address in DX, terminated with `$`) |
| 4CH      | Terminate program and return control to DOS |

---

## Program Flow

1. **Prompt User** – Display `?` for input.
2. **Read First Digit** – Convert ASCII to numeric.
3. **Read Second Digit** – Convert ASCII to numeric.
4. **Multiply Digits** – Use `MUL` instruction; store result in BX.
5. **Display Output** – Show message `"THE PRODUCT OF X AND Y IS Z"`:
   - Handles single-digit and double-digit products.
6. **Terminate Program** – Use `INT 21H` function 4CH.

---

## Example Run

```

?37
THE PRODUCT OF 3 AND 7 IS 21

```

---

## Usage Instructions

1. Open **EMU8086**.
2. Create a new project or open a new file.
3. Copy the code from `product.asm` into the editor.
4. Assemble and run the program.
5. Enter two single-digit numbers when prompted.
6. Observe the product displayed on the screen.

---

## Notes

- The program works only for **single-digit decimal numbers (0–9)**.
- If the product exceeds 9, it correctly handles and displays **double-digit results**.
- Written for educational purposes to demonstrate **basic arithmetic, ASCII conversion, and DOS interrupts** in 8086 Assembly.

---

## Author

- Developed by: [Your Name]  
- Language: 8086 Assembly  
- Emulator: EMU8086  
```

---
