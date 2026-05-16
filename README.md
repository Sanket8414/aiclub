
# CVM++
### A Custom Scripting Language with a Bytecode Compiler and Stack-Based Virtual Machine

CVM++ is a fully hand-built programming language implemented from scratch in **C++17**. It includes every layer of a real language runtime: a lexer, a recursive-descent parser, an AST-based bytecode compiler, and a stack-based virtual machine that executes the compiled bytecode. No external libraries. No language frameworks. Pure C++.

---

## Table of Contents

- [Overview](#overview)
- [Language Features](#language-features)
- [Syntax Reference](#syntax-reference)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Building](#building)
- [Running](#running)
- [Example Programs](#example-programs)
- [Architecture Deep Dive](#architecture-deep-dive)

---

## Overview

Most developers use high-level languages without understanding how source code becomes executable instructions. CVM++ demystifies that process by building the entire pipeline from scratch:

```
Source Code (.cvm file)
        │
        ▼
    ┌────────┐
    │  Lexer │  ← breaks raw text into tokens
    └────────┘
        │  stream of tokens
        ▼
   ┌─────────┐
   │  Parser │  ← builds an Abstract Syntax Tree (AST)
   └─────────┘
        │  tree of AST nodes
        ▼
  ┌──────────┐
  │ Compiler │  ← walks AST and emits bytecode
  └──────────┘
        │  flat array of opcodes
        ▼
┌──────────────┐
│ Virtual      │  ← executes bytecode on a stack machine
│ Machine (VM) │
└──────────────┘
        │
        ▼
     Output
```

---

## Language Features

- **Data types:** Numbers (64-bit double), Booleans (`true` / `false`)
- **Arithmetic:** `+`, `-`, `*`, `/`
- **Comparison:** `==`, `!=`, `<`, `>`, `<=`, `>=`
- **Logical:** `!` (unary not)
- **Variables:** Declaration with `let`, reassignment
- **Control flow:** `if / else`, `while` loops
- **Scoping:** Lexical block scoping with `{ }`
- **I/O:** `print` statement, `input` expression
- **Comments:** `//` single-line comments

---

## Syntax Reference

### Variables
```
let x = 10
let y = 3.14
let flag = true
x = x + 1
```

### Arithmetic & Comparison
```
let result = (10 + 3) * 2
let isEqual = result == 26
let isLess = result < 100
```

### Print & Input
```
print result
let n = input
print n
```

### If / Else
```
let score = 85
if score >= 90 {
    print 1
} else {
    print 0
}
```

### While Loop
```
let i = 0
while i < 5 {
    print i
    i = i + 1
}
```

### Block Scoping
```
let x = 1
{
    let x = 2
    print x    // prints 2
}
print x        // prints 1
```

### Comments
```
// this is a comment and will be ignored
let y = 10    // inline comment
```

---

## How It Works

### Stage 1 — Lexer (`lexer.h` / `lexer.cpp`)

The lexer reads the source code string character by character and groups them into **tokens** — the smallest meaningful units of the language. It handles whitespace, comments, multi-character operators (`==`, `!=`, `<=`), number literals, identifiers, and keywords.

```
"let x = 5 + 3"
→ [LET] [IDENTIFIER:x] [EQUAL] [NUMBER:5] [PLUS] [NUMBER:3] [EOF]
```

### Stage 2 — Parser (`parser.h` / `parser.cpp`)

The parser consumes the token stream and constructs an **Abstract Syntax Tree (AST)** using recursive descent parsing. Each grammar rule maps to a function. Operator precedence is enforced through the call hierarchy — lower-precedence operators call higher-precedence ones, naturally producing the correct tree structure.

```
"5 + 3 * 2"
→   BinaryExpr(+)
      left:  NumberExpr(5)
      right: BinaryExpr(*)
               left:  NumberExpr(3)
               right: NumberExpr(2)
```

### Stage 3 — Compiler (`compiler.h` / `compiler.cpp`)

The compiler walks the AST using `dynamic_cast` and emits a flat sequence of **bytecode instructions**. Each instruction is a single byte (`OpCode`), sometimes followed by operand bytes. Jump instructions use **backpatching**: a placeholder offset is emitted first, then filled in once the jump destination is known.

```
"let x = 5 + 3"
→  OP_CONSTANT  0  ('5')
   OP_CONSTANT  1  ('3')
   OP_ADD
   OP_DEFINE_GLOBAL  0  ('x')
```

### Stage 4 — Virtual Machine (`vm.h` / `vm.cpp`)

The VM executes the bytecode through a `switch`-dispatched loop. It maintains a **value stack** — instructions push operands and pop results. Local variables are stored directly on the stack by slot index for maximum performance. Global variables are stored in a hash map. Control flow is implemented by modifying the **instruction pointer** (`ip`) directly.

```
OP_CONSTANT 5  → stack: [5]
OP_CONSTANT 3  → stack: [5, 3]
OP_ADD         → stack: [8]
OP_PRINT       → prints "8", stack: []
```

---

## Project Structure

```
CVM++/
├── src/
│   ├── token.h          # Token types enum + Token struct
│   ├── lexer.h          # Lexer class declaration
│   ├── lexer.cpp        # Lexer implementation
│   ├── ast.h            # All AST node types (Expr + Stmt hierarchy)
│   ├── parser.h         # Parser class declaration
│   ├── parser.cpp       # Recursive descent parser implementation
│   ├── value.h          # Runtime Value type (double | bool | string)
│   ├── chunk.h          # Chunk struct + OpCode enum
│   ├── chunk.cpp        # Chunk implementation
│   ├── compiler.h       # Compiler class declaration
│   ├── compiler.cpp     # AST → bytecode compiler
│   ├── vm.h             # VM class declaration
│   ├── vm.cpp           # Stack-based VM execution loop
│   └── main.cpp         # Entry point — wires pipeline together
├── script.cvm           # Sample CVM++ program (Fibonacci)
├── CMakeLists.txt       # CMake build configuration
├── Makefile             # Convenience build + run targets
└── README.md
```

---

## Building

### Prerequisites
- C++17 compatible compiler (GCC 8+, Clang 7+, MSVC 2019+)
- CMake 3.10+

### Linux / macOS

**Using Make (recommended):**
```bash
make build
```

**Manual CMake:**
```bash
mkdir -p build
cd build
cmake ..
cmake --build .
```

**Direct g++ (no CMake needed):**
```bash
g++ -std=c++17 -O2 src/*.cpp -o cvm++
```

### Windows

**Using CMake:**
```bash
mkdir build
cd build
cmake ..
cmake --build . --config Debug
```

The executable will be at `build/Debug/cvm++.exe`.

---

## Running

CVM++ runs `.cvm` script files directly:

```bash
# Linux / macOS
./cvm++ script.cvm

# Windows
.\build\Debug\cvm++.exe script.cvm
```

**Using Make:**
```bash
make run     # builds and runs script.cvm automatically
```

---

## Example Programs

### Fibonacci Sequence
```
let n = input
let a = 0
let b = 1
let i = 0

while i < n {
    print a
    let temp = a + b
    a = b
    b = temp
    i = i + 1
}
```

### FizzBuzz
```
let i = 1
while i <= 20 {
    if i == 15 {
        print 0
    } else {
        if i == 3 {
            print 1
        } else {
            if i == 5 {
                print 2
            } else {
                print i
            }
        }
    }
    i = i + 1
}
```

### Sum of 1 to N
```
let n = input
let sum = 0
let i = 1
while i <= n {
    sum = sum + i
    i = i + 1
}
print sum
```

---

## Architecture Deep Dive

### OpCode Instruction Set

| Opcode | Operand | Description |
|---|---|---|
| `OP_CONSTANT` | 1-byte index | Push constant from pool |
| `OP_TRUE` / `OP_FALSE` | — | Push boolean literal |
| `OP_ADD` / `OP_SUBTRACT` / `OP_MULTIPLY` / `OP_DIVIDE` | — | Binary arithmetic |
| `OP_NEGATE` / `OP_NOT` | — | Unary operations |
| `OP_EQUAL` / `OP_NOT_EQUAL` / `OP_LESS` etc. | — | Comparison, pushes bool |
| `OP_DEFINE_GLOBAL` | 1-byte name index | Create global variable |
| `OP_GET_GLOBAL` / `OP_SET_GLOBAL` | 1-byte name index | Read / write global |
| `OP_GET_LOCAL` / `OP_SET_LOCAL` | 1-byte stack slot | Read / write local |
| `OP_JUMP` | 2-byte offset | Unconditional forward jump |
| `OP_JUMP_IF_FALSE` | 2-byte offset | Conditional forward jump |
| `OP_LOOP` | 2-byte offset | Backward jump (while loops) |
| `OP_PRINT` | — | Pop and print top of stack |
| `OP_INPUT` | — | Read number from stdin, push |
| `OP_POP` | — | Discard top of stack |
| `OP_RETURN` | — | End execution |

### Local vs Global Variables

**Globals** are stored in a `std::unordered_map<string, Value>` and looked up by name at runtime.

**Locals** are stored directly on the VM's value stack. The compiler tracks their stack slot index at compile time — no runtime lookup needed. When a scope ends, `OP_POP` instructions discard the locals from the stack automatically.

### Jump Backpatching

When compiling `if` and `while`, the jump destination isn't known yet at the point of emission. The compiler emits a placeholder (`0xff 0xff`) and records the offset. After compiling the branch body, it calculates the correct distance and writes it back into the bytecode — this is **backpatching**.

### Value Representation

Runtime values use `std::variant<double, bool, std::string>`, a type-safe tagged union. This avoids unsafe C-style unions while cleanly supporting multiple types in the same variable slot.

---

## Implementation Reference

This project was built following the architecture described in **Crafting Interpreters** by Robert Nystrom (Part III — A Bytecode Virtual Machine), translated from C to C++17 with an explicit AST intermediate representation.

> Free online: [craftinginterpreters.com](https://craftinginterpreters.com)
