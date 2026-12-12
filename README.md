*This project has been created as part of the 42 curriculum by kothman.*

# get_next_line

## Description

`get_next_line` is a C function that reads and returns a single line at a time from a given file descriptor (`fd`), including regular files, standard input (`stdin`), and pipes. The primary goal of this project is to introduce and master **static variables** in C, dynamic memory allocation, and buffer management without using `lseek()`, global variables, or `libft`.

Each call to `get_next_line(int fd)` returns the next line ending with a newline character (`\n`), or up to the end of the file (`EOF`) if no trailing newline is present, returning `NULL` when there is nothing left to read or if an error occurs.

---

## Instructions

### Mandatory Files
The repository contains the following files at its root:
* `get_next_line.h`: Function prototype, standard headers (`<stdlib.h>`, `<unistd.h>`), and default `BUFFER_SIZE` definition.
* `get_next_line.c`: Core reading, line extraction, and static stash management logic.
* `get_next_line_utils.c`: Custom string utility functions (`ft_strlen`, `ft_strchr`, `ft_strjoin`, etc.).

### Compilation
Compile the mandatory source files alongside your `main.c` test file using `cc` and the `-D BUFFER_SIZE=n` flag (or omit `-D BUFFER_SIZE` to use the default value defined in `get_next_line.h`):

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c -o gnl
```

### Execution
Run the compiled binary (ensure every returned line is freed by the caller):

```bash
./gnl
```

Example usage in `main.c`:
```c
#include "get_next_line.h"
#include <fcntl.h>
#include <stdio.h>

int	main(void)
{
	int		fd;
	char	*line;

	fd = open("test.txt", O_RDONLY);
	if (fd < 0)
		return (1);
	while ((line = get_next_line(fd)) != NULL)
	{
		printf("%s", line);
		free(line);
	}
	close(fd);
	return (0);
}
```

---

## Algorithm & Technical Justification

To ensure `get_next_line` reads as little as necessary per call without reading the entire file into memory at once, the implementation uses a **Static Stash & Chunked Accumulation** algorithm:

1. **Persistent State via `static char *stash`:**
   Because `read()` operates on fixed byte chunks (`BUFFER_SIZE`) rather than line boundaries, a single `read()` call often captures characters belonging to subsequent lines. Storing unread leftovers in a `static` pointer preserves state across function calls while keeping scope strictly local to `get_next_line`.
2. **Read-Until-Newline Loop:**
   * A heap-allocated temporary buffer of size `BUFFER_SIZE + 1` is used to read chunks from `fd`.
   * Each chunk is appended to `stash` until either a `\n` character is detected in `stash` or `read()` returns `0` (`EOF`).
   * Stopping immediately once `\n` is found guarantees minimal I/O operations and avoids loading entire large files into RAM.
3. **Line Extraction & Stash Trimming:**
   * **Extract:** Characters from the start of `stash` up to and including `\n` (or `\0` at `EOF`) are copied into a newly allocated string to be returned to the caller.
   * **Update:** The remaining characters after `\n` are copied into a new trimmed `stash`, and the old `stash` is immediately freed to prevent memory leaks.
4. **Edge-Case & Memory Safety:**
   * Handles arbitrary `BUFFER_SIZE` values (`1`, `42`, `10000000`), invalid file descriptors (`fd < 0`), empty files, and read failures (`read() == -1`) by freeing `stash` and resetting it to `NULL`.

---

## Resources

### References
* `man 2 read`, `man 3 malloc`, `man 3 free` — Linux Programmer's Manual.
* *The C Programming Language* (Kernighan & Ritchie) — Chapter 4 (Static Variables) & Chapter 8 (UNIX System Interface / File Descriptors).
* 42 School `get_next_line` Subject Documentation (Version 14.3).

### AI Usage
* **Conceptual Clarification:** AI was used to review C memory layout edge cases, static variable lifetime behavior, and Valgrind leak-checking strategies.
* **Documentation:** AI assisted in structuring and formatting this `README.md` to align with the project requirements.
* **Core Implementation:** All C source code, logic, debugging, and Norminette compliance were written and verified independently.

