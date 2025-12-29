# nar_base - Numeral Systems Conversion Library

The `nar_base` library provides tools for converting numbers between numeral systems (base 2 to 62), performing arithmetic operations in arbitrary numeral systems, and working with colors in HEX and RGB formats.

## ⚙️ Dependencies

This library requires the **nar_error** error handler, available from:  
https://github.com/niktar177/nar_error

Choose a language implementation from the available files in the repository and import the `nar_error` function.

## 📦 General Features

- Supports numeral systems with bases from **2 to 62**
- Uses characters: `0-9`, `A-Z`, `a-z`
- For bases ≤36, case is ignored (automatically converted to uppercase)
- Works only with **positive integers and 0**
- All functions have the `nar_` prefix

## 📚 Basic Conversion Functions

### `nar_to10(a, base)`
Converts number `a` from numeral system with base `base` to decimal system.  
**Input:** number (string or integer), base (2-62)  
**Output:** integer decimal number

### `nar_from10(a, base, L=None)`
Converts decimal number `a` to numeral system with base `base`.  
**Input:** decimal number, base (2-62), optional length `L`  
**Output:** string in specified system (with leading zeros to length `L` if specified)

### `nar_conv(code, base1=2, base2=10, L=None)`
Converts number `code` from system `base1` to system `base2`.  
**Input:** number, source base, target base, optional length  
**Output:** string in target system

## 🧮 Arithmetic Operations

All operations are performed in the specified numeral system and return results in the same system.

### `nar_add(a, b, base)`
Addition of two numbers in system with base `base`.

### `nar_sub(a, b, base)`
Subtraction of number `b` from number `a` in system with base `base`.

### `nar_mul(a, b, base)`
Multiplication of two numbers in system with base `base`.

### `nar_div(a, b, base, rem=False)`
Division of number `a` by number `b` in system with base `base`.  
When `rem=True`, returns a tuple (quotient, remainder).

### `nar_pow(a, exp, base, L=None)`
Raises number `a` to power `exp` in system with base `base`.

## 🎨 Color Functions

### `nar_hex(c1, c2, op='add', prop=50)`
Blends two HEX colors (format `RRGGBB`, 6 characters) with specified operation and proportion.  
**Input:** two colors, operation (`'add'` or `'sub'`), proportion (0-100)  
**Output:** color in HEX format

### `nar_rgb(r1, g1, b1, r2, g2, b2, op='add', prop=50)`
Blends two RGB colors with specified operation and proportion.  
**Input:** color components of two colors (0-255), operation, proportion  
**Output:** tuple (r, g, b)

### `nar_hex2rgb(h)`
Converts HEX color to RGB.  
**Input:** HEX string (6 characters)  
**Output:** tuple (r, g, b)

### `nar_rgb2hex(r, g, b)`
Converts RGB color to HEX.  
**Input:** color components (0-255)  
**Output:** HEX string

### `nar_gray(hex_color)`
Converts color to grayscale.  
**Input:** HEX string (6 characters)  
**Output:** color in HEX format (all channels equal)

## 🔧 Utilities

### `nar_rand(base, length)`
Generates a random number in the specified numeral system with given length.  
**Input:** base, length  
**Output:** number string

### `nar_pad(num, base, length)`
Pads a number with leading zeros to specified length.  
**Input:** number, base, target length  
**Output:** number string of specified length

### `nar_validate(num, base)`
Validates if a number is correct for the specified numeral system.  
**Input:** number, base  
**Output:** `True` or `False`

## ⚠️ Error Handling

The library uses a unified error code system passed to the `nar_error` function. All functions call `nar_error(code)` with appropriate code on error:

| Code | Description |
|------|-------------|
| 1 | Invalid syntax |
| 2 | Invalid digit for the given numeral system |
| 3 | Division by zero |
| 4 | Negative subtraction result |
| 5 | Unknown operation |
| 6 | Invalid proportion (0-100) |
| 7 | Invalid format |
| 8 | Invalid color component value (0-255) |

## 🌐 nar_ Ecosystem

The `nar_base` library is part of the expanding `nar_` ecosystem, which includes various tools for solving specific tasks. All ecosystem components follow unified naming and error handling principles, ensuring consistent operation between modules.

---
📌 **Note**: Ensure that the `nar_error` function is imported and available before using the `nar_base` library.# nar_base - Numeral Systems Conversion Library

The `nar_base` library provides tools for converting numbers between numeral systems (base 2 to 62), performing arithmetic operations in arbitrary numeral systems, and working with colors in HEX and RGB formats.

## ⚙️ Dependencies

This library requires the **nar_error** error handler, available from:  
https://github.com/niktar177/nar_error

Choose a language implementation from the available files in the repository and import the `nar_error` function.

## 📦 General Features

- Supports numeral systems with bases from **2 to 62**
- Uses characters: `0-9`, `A-Z`, `a-z`
- For bases ≤36, case is ignored (automatically converted to uppercase)
- Works only with **positive integers and 0**
- All functions have the `nar_` prefix

## 📚 Basic Conversion Functions

### `nar_to10(a, base)`
Converts number `a` from numeral system with base `base` to decimal system.  
**Input:** number (string or integer), base (2-62)  
**Output:** integer decimal number

### `nar_from10(a, base, L=None)`
Converts decimal number `a` to numeral system with base `base`.  
**Input:** decimal number, base (2-62), optional length `L`  
**Output:** string in specified system (with leading zeros to length `L` if specified)

### `nar_conv(code, base1=2, base2=10, L=None)`
Converts number `code` from system `base1` to system `base2`.  
**Input:** number, source base, target base, optional length  
**Output:** string in target system

## 🧮 Arithmetic Operations

All operations are performed in the specified numeral system and return results in the same system.

### `nar_add(a, b, base)`
Addition of two numbers in system with base `base`.

### `nar_sub(a, b, base)`
Subtraction of number `b` from number `a` in system with base `base`.

### `nar_mul(a, b, base)`
Multiplication of two numbers in system with base `base`.

### `nar_div(a, b, base, rem=False)`
Division of number `a` by number `b` in system with base `base`.  
When `rem=True`, returns a tuple (quotient, remainder).

### `nar_pow(a, exp, base, L=None)`
Raises number `a` to power `exp` in system with base `base`.

## 🎨 Color Functions

### `nar_hex(c1, c2, op='add', prop=50)`
Blends two HEX colors (format `RRGGBB`, 6 characters) with specified operation and proportion.  
**Input:** two colors, operation (`'add'` or `'sub'`), proportion (0-100)  
**Output:** color in HEX format

### `nar_rgb(r1, g1, b1, r2, g2, b2, op='add', prop=50)`
Blends two RGB colors with specified operation and proportion.  
**Input:** color components of two colors (0-255), operation, proportion  
**Output:** tuple (r, g, b)

### `nar_hex2rgb(h)`
Converts HEX color to RGB.  
**Input:** HEX string (6 characters)  
**Output:** tuple (r, g, b)

### `nar_rgb2hex(r, g, b)`
Converts RGB color to HEX.  
**Input:** color components (0-255)  
**Output:** HEX string

### `nar_gray(hex_color)`
Converts color to grayscale.  
**Input:** HEX string (6 characters)  
**Output:** color in HEX format (all channels equal)

## 🔧 Utilities

### `nar_rand(base, length)`
Generates a random number in the specified numeral system with given length.  
**Input:** base, length  
**Output:** number string

### `nar_pad(num, base, length)`
Pads a number with leading zeros to specified length.  
**Input:** number, base, target length  
**Output:** number string of specified length

### `nar_validate(num, base)`
Validates if a number is correct for the specified numeral system.  
**Input:** number, base  
**Output:** `True` or `False`

## ⚠️ Error Handling

The library uses a unified error code system passed to the `nar_error` function. All functions call `nar_error(code)` with appropriate code on error:

| Code | Description |
|------|-------------|
| 1 | Invalid syntax |
| 2 | Invalid digit for the given numeral system |
| 3 | Division by zero |
| 4 | Negative subtraction result |
| 5 | Unknown operation |
| 6 | Invalid proportion (0-100) |
| 7 | Invalid format |
| 8 | Invalid color component value (0-255) |

## 🌐 nar_ Ecosystem

The `nar_base` library is part of the expanding `nar_` ecosystem, which includes various tools for solving specific tasks. All ecosystem components follow unified naming and error handling principles, ensuring consistent operation between modules.

---
📌 **Note**: Ensure that the `nar_error` function is imported and available before using the `nar_base` library.