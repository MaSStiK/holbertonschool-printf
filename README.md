# holbertonschool-printf

## Description
This project is a custom implementation of the standard C library `printf` function, named `_printf`. It reads a format string, handles variable arguments (`va_list`), and writes formatted output directly to `stdout` using the `write` system call.

## Requirements
- Compiled on Ubuntu 20.04 LTS using `gcc` with flags:
  `-Wall -Werror -Wextra -pedantic -std=gnu89 -Wno-format`
- Follows the **Betty** coding style (`betty-style.pl` and `betty-doc.pl`)
- No global variables
- Maximum of 5 functions per `.c` file
- All function prototypes are in `main.h` (with include guards)
- Authorized functions/macros used: `write`, `va_start`, `va_arg`, `va_end` (no dynamic memory allocation needed)

## Compilation & Usage
To compile the project with your own test file (e.g., `main.c`):

```bash
gcc -Wall -Werror -Wextra -pedantic -std=gnu89 -Wno-format *.c -o printf
./printf
```

### Example
```c
#include "main.h"

int main(void)
{
    int len;

    len = _printf("Hello %s! Number: %d, Binary: %b\n", "World", 42, 98);
    _printf("Printed %i characters (100%%).\n", len);
    return (0);
}
```

**Output:**
```text
Hello World! Number: 42, Binary: 1100010
Printed 41 characters (100%).
```

## Supported Format Specifiers

| Specifier | Description | Example Output |
| :---: | :--- | :--- |
| `%c` | Prints a single character | `H` |
| `%s` | Prints a string (prints `(null)` if `NULL`) | `Hello` |
| `%%` | Prints a literal `%` symbol | `%` |
| `%d` | Prints a signed decimal integer | `-1234` |
| `%i` | Prints a signed decimal integer | `42` |
| `%u` | Prints an unsigned decimal integer | `2147484671` |
| `%b` | Prints an unsigned integer in binary (custom) | `1100010` |
| `%o` | Prints an unsigned integer in octal | `20000001777` |
| `%x` | Prints an unsigned integer in lowercase hex | `800003ff` |
| `%X` | Prints an unsigned integer in uppercase hex | `800003FF` |

### Edge Cases
- **Trailing `%`:** If `%` is the last character in `format`, `_printf` cleans up `va_list` and returns `-1`.
- **Unknown specifiers:** If a specifier is not supported (e.g., `%z`), it prints `%` followed by the character and adds `2` to the length.
- **`NULL` string (`%s`):** Prints `(null)` safely without crashing.
- **`INT_MIN` (`%d`, `%i`):** `print_int` converts positive numbers to negative internally to avoid integer overflow.

## Return Value

- Returns the number of characters processed for output, excluding the terminating null byte of the format string.
- Returns `-1` if an incomplete format specifier (a trailing `%`) is encountered.
- Output produced before encountering a trailing `%` is not discarded.
- Write errors are not reflected in the returned character count.

## Known Limitations

- Only the listed format specifiers are supported.
- Format flags, field width, precision, and length modifiers are not supported.
- The format string must be a valid, non-null, null-terminated string.
- Variadic arguments must match the types expected by their corresponding format specifiers.
- Unsupported format specifiers do not consume arguments, which may affect subsequent argument handling.
- Write errors are not propagated to the caller.
- Binary conversion assumes that `unsigned int` does not exceed 32 value bits.
- Output is performed one character at a time without buffering.

## Files Overview

| File | Description |
| :--- | :--- |
| `main.h` | Header file with include guards and all function prototypes. |
| `_printf.c` | Main `_printf` function: parses the format string and dispatches specifiers. |
| `_putchar.c` | Helper function that writes one character to `stdout` via `write`. |
| `print_funcs.c` | Contains `print_int`, `print_unsigned`, and `print_str`. |
| `print_bases.c` | Contains `print_binary`, `print_octal`, and `print_hex`. |
| `README.md` | Project documentation and flowchart. |

## Flowchart

```mermaid
flowchart TD
    A["Start: _printf(format, ...)"] --> B["Initialize va_list, i = 0, length = 0"]
    B --> C{"End of format string?"}
    C -- "Yes" --> D["Call va_end(args) and return length"]
    C -- "No" --> E{"Is format[i] == '%'?"}
    E -- "No" --> F["Print format[i] with _putchar, length++"]
    F --> K["i++ (next character)"]
    E -- "Yes" --> G{"Is format[i + 1] end of string?"}
    G -- "Yes" --> H["Call va_end(args) and return -1"]
    G -- "No" --> I{"Switch on format[i + 1]"}
    I -- "'%'" --> J1["Print '%' (length++)"]
    I -- "'c'" --> J2["Print char from va_arg (length++)"]
    I -- "'s'" --> J3["Call print_str (add to length)"]
    I -- "'d' or 'i'" --> J4["Call print_int (add to length)"]
    I -- "'u'" --> J5["Call print_unsigned (add to length)"]
    I -- "'b'" --> J6["Call print_binary (add to length)"]
    I -- "'o'" --> J8["Call print_octal (add to length)"]
    I -- "'x'" --> J9["Call print_hex with uppercase = 0 (add to length)"]
    I -- "'X'" --> J10["Call print_hex with uppercase = 1 (add to length)"]
    I -- "Other (default)" --> J7["Print '%' and format[i + 1] (length += 2)"]
    J1 --> L["i++ (skip specifier)"]
    J2 --> L
    J3 --> L
    J4 --> L
    J5 --> L
    J6 --> L
    J7 --> L
    L --> K
    K --> C
```

## Authors
- **Ebrahim Nasreddin**
- **Matvei Ovchinnikov**
