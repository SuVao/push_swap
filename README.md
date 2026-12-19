# push_swap

A C implementation of the **push_swap** sorting challenge. The program receives a sequence of integers and emits stack operations intended to sort the values using two stacks.

## How it works

The project models the stacks with a doubly linked structure and implements the operation set:

- **Swap:** `sa`, `sb`, `ss`
- **Push:** `pa`, `pb`
- **Rotate:** `ra`, `rb`, `rr`
- **Reverse rotate:** `rra`, `rrb`, `rrr`

The source is divided into input validation, stack management, operation helpers, move calculation, and sorting routines. Dedicated routines are present for small stack sizes and larger inputs.

## Build

Requirements: a C compiler and GNU Make.

```bash
make
```

This builds the `push_swap` executable and the bundled Libft dependency.

## Run

Pass the values as command-line arguments:

```bash
./push_swap 4 67 3 87 23
```

The program prints the operations to standard output. Input validation and error behaviour are implemented in the source.

## Clean

```bash
make clean
make fclean
make re
```

## Project structure

- `src/`: program entry point, stack operations, validation, move calculation, and sorting routines.
- `includes/push_swap.h`: stack structure and function declarations.
- `libs/Libft/`: bundled utility library.

## Learning goals

Algorithm design under operation constraints, linked data structures, input validation, move-cost calculation, and memory ownership in C.

No performance figures are published here because benchmark results have not been independently recorded in this repository.
