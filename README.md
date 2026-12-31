# ft_printf

My own version of the C function `printf`.

```c
int	ft_printf(const char *s, ...);
```

Like `printf`, it returns the number of characters printed.

## What it can print

| Format | Prints |
|---|---|
| `%c` | A character |
| `%s` | A string |
| `%p` | A pointer address |
| `%d`, `%i` | A whole number |
| `%u` | A positive whole number |
| `%x`, `%X` | A number in hexadecimal, in small or capital letters |
| `%%` | The `%` sign |

It does not support options such as width or precision (`%5d`, `%.2f`).

## How to use it

```bash
make
```

This creates `libftprintf.a`. Example:

```c
#include "ft_printf.h"

int	main(void)
{
	ft_printf("%s has %d projects, or %x in hexadecimal\n", "Halima", 12, 12);
	return (0);
}
```

```bash
cc main.c libftprintf.a
./a.out
```

```
Halima has 12 projects, or c in hexadecimal
```

## How it works

The function reads the text one character at a time. When it finds `%`, it looks at the next letter and calls the right function. The values come from a variable list of arguments (`va_list`).
