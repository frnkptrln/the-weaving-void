# Gastronomy

**Gastronomy** is an esoteric programming language modeled after culinary recipes. By mimicking the actions of a chef, programmers write fully functional code.

## Language Specification

Gastronomy uses a Brainfuck-style cyclic tape of 30,000 8-bit cells (0-255). The pointer starts at cell 0 and wraps at both ends, and all cells are initialized to 0. The memory is finite, so the language as implemented is not Turing-complete.

### Ingredients and Actions (Commands)

| Command | Brainfuck Equivalent | Action |
| :--- | :--- | :--- |
| `Take [Name]` | (None) | Syntactic sugar. Often used to declare a variable (e.g., `Take Flour`) |
| `Add` | `+` | Increment the current ingredient cell (+1) |
| `Reduce` | `-` | Decrement the current ingredient cell (-1) |
| `Mix` | `>` | Move to the next ingredient cell (pointer right) |
| `Stir` | `<` | Move to the previous ingredient cell (pointer left) |
| `Taste` | `.` | Output the current ingredient cell as an ASCII character |
| `Substitute` | `,` | Read one ASCII character from input into the current cell |
| `Simmer until reduced` | `[` | Begin a conditional loop. Skip to `Serve` if the current cell is 0 |
| `Serve` | `]` | End a conditional loop. Jump back to `Simmer until reduced` if cell is non-zero |

### Syntax Rules
- Commands are case-insensitive.
- Any word or text that is not a reserved command is treated as a comment and ignored by the interpreter.
- It's common to format Gastronomy code like a recipe list.

## Usage

### Run the Interpreter
```bash
python3 interpreter.py path/to/recipe.gstr
```

## Example: hello_world.gstr
Refer to `examples/hello_world.gstr` for a complete "Hello World" recipe outputting standard ASCII text.

## Example: counting_soup.gstr
A two-course recipe that outputs `0123456789`: the first simmer multiplies
`6 * 8 = 48` into the digit bowl (`'0'`), the second simmer tastes and
sweetens the bowl ten times.
