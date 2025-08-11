# Libft

## Project Overview
`libft` is a custom implementation of the standard C library functions, developed as part of the 42 School curriculum. This project aims to provide a deeper understanding of low-level programming by recreating essential functions from scratch. It serves as a foundational library for future projects, ensuring a strong grasp of memory management, string manipulation, and other core programming concepts.

---

## Features
- **Custom Standard Library Functions**: Reimplementation of functions like `atoi`, `strlen`, `strchr`, and more.
- **Memory Management**: Functions like `calloc`, `memset`, and `bzero` for efficient memory handling.
- **String Manipulation**: Comprehensive string utilities such as `strjoin`, `strtrim`, and `substr`.
- **Character Checks**: Functions like `isalnum`, `isalpha`, and `isdigit` for character validation.
- **File Descriptor Utilities**: Functions like `putchar_fd`, `putstr_fd`, and `putnbr_fd` for output operations.

---

## Tech Stack
- **Programming Language**: C
- **Build Tool**: Makefile
- **Development Environment**: macOS with `zsh` shell

---

## Architecture
The project follows a modular architecture:
- **Header File ([`libft.h`](libft.h))**: Centralized declarations for all functions.
- **Source Files**: Each function is implemented in its own `.c` file for clarity and maintainability.
- **Makefile**: Automates the compilation process, ensuring efficient builds.

---

## Installation & Setup
- **Clone the repository:**
- git clone <repository-url>
- cd libft

## Build the Library

- **make**  
  Compiles the library and creates the `libft.a` archive file.

- **make re**  
  Cleans all object files and the library, then recompiles everything from scratch.

- **make fclean**  
  Removes all object files and the `libft.a` archive file.


## Usage

To use **libft** in your project:

1. Include the header file:

    ```c
    #include "libft.h"
    ```

2. Example program:

    ```c
    #include "libft.h"

    int main() {
        char *str = "42";
        int num = ft_atoi(str);
        ft_putnbr_fd(num, 1);
        return 0;
    }
    ```

3. Compile with the library:

    ```bash
    gcc -Wall -Wextra -Werror -L. -lft your_file.c
    ```

## Core Functions

### String Functions
- `ft_strlen`
- `ft_strjoin`
- `ft_strtrim`

### Memory Functions
- `ft_memset`
- `ft_memcpy`
- `ft_calloc`

### Character Functions
- `ft_isalpha`
- `ft_isdigit`
- `ft_tolower`

### File Descriptor Functions
- `ft_putchar_fd`
- `ft_putstr_fd`

---

## Testing

1. Compile the library:

    ```bash
    make
    ```

2. Use the provided test cases or integrate with your own test suite.

3. Example test framework: [LibftTester](https://github.com/Tripouille/libftTester.git)


## Configuration
No external configuration is required. The project is self-contained and portable.

---

## Contributing
1. Fork the repository.  
2. Create a new branch for your feature or bug fix.  
3. Submit a pull request with a detailed description.

---

## License
This project is licensed under the MIT License.  
See the [LICENSE](LICENSE) file for details.
