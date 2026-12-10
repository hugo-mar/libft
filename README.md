*This project has been created as part of the 42 curriculum by hugo-mar.*

# Libft

**42 Lisboa · Rank 0 · Individual project**  
**Completed:** 8 May 2024  
**Final grade:** 125% (100% mandatory + 25% bonus)

## Overview

Libft is the first project of the 42 Common Core. It consists of building a reusable static C library by reimplementing standard library functions, developing additional utilities and implementing a generic singly linked list API.

The library contains 43 functions: 34 mandatory functions and nine linked list functions, which formed the bonus part of the project in 2024. The resulting archive, `libft.a`, is intended to provide reusable building blocks for subsequent C projects.

The main learning objectives are pointer manipulation, byte-level memory operations, string processing, dynamic memory management, data structures, function pointers, modular programming and the compilation and linking of static libraries.

## Library contents

### Part I — Libc reimplementations (23 functions)

These functions aim to reproduce the documented behaviour of their original counterparts, using the `ft_` prefix.

| Category | Functions |
| --- | --- |
| Character classification | `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint` |
| Character conversion | `ft_toupper`, `ft_tolower` |
| Memory operations | `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp` |
| String operations | `ft_strlen`, `ft_strlcpy`, `ft_strlcat`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`, `ft_strdup` |
| Numeric conversion and allocation | `ft_atoi`, `ft_calloc` |

### Part II — Additional utilities (11 functions)

| Category | Functions |
| --- | --- |
| String manipulation | `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_split` |
| Numeric conversion | `ft_itoa` |
| Callback-based string operations | `ft_strmapi`, `ft_striteri` |
| File descriptor output | `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd` |

### Bonus — Singly linked lists (9 functions)

The linked list API uses a generic content pointer and a link to the next node:

```c
typedef struct s_list
{
    void            *content;
    struct s_list   *next;
}                   t_list;
```

| Category | Functions |
| --- | --- |
| Node creation | `ft_lstnew` |
| Insertion | `ft_lstadd_front`, `ft_lstadd_back` |
| Traversal | `ft_lstsize`, `ft_lstlast` |
| Resource cleanup | `ft_lstdelone`, `ft_lstclear` |
| Callback-based operations | `ft_lstiter`, `ft_lstmap` |

The `void *` content pointer allows nodes to reference different types of data. Callbacks allow the caller to define how contents are processed, transformed or released. Node allocation and content ownership must be managed separately.

## Implementation highlights

- **Memory operations:** byte-level copying, comparison, searching and initialization, including direction-aware copying in `ft_memmove` to handle overlapping regions.
- **Dynamic memory management:** allocation-size calculation, allocation failure checks and cleanup of partially allocated strings in `ft_split`.
- **Numeric representation:** decimal parsing and formatting, handling integer boundary values in the target environment, and detecting multiplication overflow in `ft_calloc`.
- **Callbacks:** configurable string and list operations using function pointers, including in-place and out-of-place transformations.
- **Unix I/O:** writing characters, strings and integers to caller-supplied file descriptors through `write()`.
- **Modular design:** reusable functions, private `static` helpers, a shared public header and separate compilation into a static archive.

## Repository structure and technical constraints

All source files are located at the root of the repository:

```text
libft/
├── Makefile
├── README.md
├── libft.h
└── ft_*.c
```

The project was developed under 42 constraints: compilation with `-Wall -Wextra -Werror`, adherence to the 42 Norm, no global variables, restrictions on external functions, and the use of `ar` rather than `libtool` to create `libft.a`. Avoiding memory leaks was also an explicit project requirement. Helper functions with file-local scope are declared `static`.

The archive and object files are generated during compilation; they are not required as source files.

## Build and usage

Requirements: a Unix-like development environment with a C compiler (`cc`), Make and `ar`.

```bash
git clone https://github.com/hugo-mar/libft.git
cd libft
make
```

To include the nine bonus functions:

```bash
make bonus
```

| Command | Description |
| --- | --- |
| `make` / `make all` | Build the mandatory library from a clean state. |
| `make bonus` | Build the library with the mandatory and bonus functions. |
| `make clean` | Remove object files, keeping the archive. |
| `make fclean` | Remove object files and the archive. |
| `make re` | Clean and rebuild the mandatory library. |

After building the bonus version, `make all` does not remove the bonus objects from the archive. Use `make re` to rebuild the mandatory-only version.

To use the library in another C program, include `libft.h` and link against `libft.a`. For an example saved as `main.c` in the repository root:

```bash
cc -Wall -Wextra -Werror main.c -I. -L. -lft -o example
./example
```

## Examples

### String handling

```c
#include "libft.h"

int main(void)
{
    char *name;
    char *message;

    name = ft_substr("Hello, world!", 7, 5);
    if (!name)
        return (1);
    message = ft_strjoin("Name: ", name);
    free(name);
    if (!message)
        return (1);
    ft_putendl_fd(message, 1);
    free(message);
    return (0);
}
```

Output: `Name: world`

### Splitting strings

```c
#include "libft.h"

int main(void)
{
    char    **parts;
    size_t  i;

    parts = ft_split("42:Libft:C", ':');
    if (!parts)
        return (1);
    i = 0;
    while (parts[i])
    {
        ft_putendl_fd(parts[i], 1);
        free(parts[i]);
        i++;
    }
    free(parts);
    return (0);
}
```

Each string is printed on a separate line. The caller frees both the individual strings and the array of pointers.

### Callback-based transformation

```c
#include "libft.h"

static char uppercase(unsigned int index, char c)
{
    (void)index;
    return ((char)ft_toupper(c));
}

int main(void)
{
    char *result;

    result = ft_strmapi("Hello, world!", uppercase);
    if (!result)
        return (1);
    ft_putendl_fd(result, 1);
    free(result);
    return (0);
}
```

Output: `HELLO, WORLD!`. The original string is not modified.

### Linked lists (requires `make bonus`)

```c
#include "libft.h"

static void keep_content(void *content)
{
    (void)content;
}

int main(void)
{
    t_list *head;
    t_list *second;

    head = ft_lstnew("first");
    if (!head)
        return (1);
    second = ft_lstnew("second");
    if (!second)
    {
        ft_lstclear(&head, keep_content);
        return (1);
    }
    ft_lstadd_back(&head, second);
    ft_putnbr_fd(ft_lstsize(head), 1);
    ft_putchar_fd('\n', 1);
    ft_lstclear(&head, keep_content);
    return (0);
}
```

Output: `2`. The callback does not free the string literals, which were not dynamically allocated. `ft_lstclear` releases the nodes and sets the head pointer to `NULL`.

## Development and testing

The project was developed on Linux using Visual Studio Code, `cc`, Make and `ar`. I consulted manual pages to understand the expected behaviour of the original functions.

My validation workflow included:

- Small function-specific test programs, including comparisons with original library functions.
- Tests targeting boundary values, truncated strings, overlapping memory regions, delimiters and allocation-size overflow.
- Debugging using `printf`, Valgrind and occasional use of GDB.
- External test suites: libftTester and libft-war-machine. I submitted the project after both test suites passed.
- Norminette to check compliance with the 42 coding standard.
- Submission through the school's Git repository.

The source files retain commented-out test programs in 18 of the 43 implementation files. These are development examples, not an automated test suite. The original test snippets remain in the source files as historical material.

The project received 125% in its original evaluation. This result reflects the academic assessment at the time, rather than a guarantee of exhaustive correctness on every input or platform.

## Official 42 project classification

**Description:** This project is your very first project as a learner at 42. You will need to recode a few functions from the C standard library, as well as some other utility functions that you will use throughout your whole curriculum.

**Keywords:** Unix logic

**Skills:** Algorithms & AI · Imperative programming · Rigor

These are the official curriculum categories, not a claim that the project implements artificial intelligence.

## References and further reading

- 42 Libft project subject.
- Unix manual pages, including `malloc(3)`, `free(3)` and `write(2)`.
- The Open Group POSIX documentation and GNU C Library documentation.
- BSD manual pages for functions such as `strlcpy` and `strlcat` (availability depends on the system and libc version).
- Brian W. Kernighan and Dennis M. Ritchie, *The C Programming Language*.
- Beej's Guide to C Programming.

## AI-assisted learning

During development, I used ChatGPT to clarify C concepts, discuss algorithms and implementation choices, review code, interpret errors and understand diagnostic output, particularly from Valgrind. The tool also helped me explore examples and understand the build process. AI assistance was later used to revise this README.

## Project status

This repository preserves the implementation submitted and evaluated in 2024. It is a foundational academic project intended for learning and reuse within the 42 curriculum, not a production replacement for the C standard library. Further technical improvements are planned separately from the original submission.
