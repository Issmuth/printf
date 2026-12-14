# _printf

Our own version of the C standard library's `printf`, built with Victor Muriithi for the ALX Software Engineering programme.

## Supported conversions

| Specifier | Prints |
| --- | --- |
| `%c` | A character |
| `%s` | A string |
| `%d`, `%i` | A signed integer |
| `%%` | A percent sign |

It returns the number of characters printed.

## Example

```c
#include "main.h"

int main(void)
{
	int age = 25;

	_printf("I am %d years old and my initial is %c.\n", age, 'I');
	return (0);
}
```

```bash
gcc -Wall -Werror -Wextra -pedantic *.c -o printf
```
