# C-Minus Compiler

A fully functioning compiler for the **C– language** (a simplified subset of C), implemented in Python.  
This project parses C– source code, performs syntax and semantic analysis, generates intermediate code (three‑address style), and can execute the code using a custom **virtual machine**.

## 📜 Overview

This repository implements the main stages of compilation:

1. **Lexical Analysis** – Tokenizes the source using a hand‑written scanner.
2. **Syntax Analysis (Parser)** – Uses an LL(1) predictive parsing table built from `first` and `follow` sets.
3. **Semantic Analysis** – Checks type rules, scope handling, and reports semantic errors.
4. **Intermediate Code Generation** – Produces three‑address code instructions (`ADD`, `JP`, `JPF`, `ASSIGN`, etc.).
5. **Virtual Machine Execution** – Executes generated instructions with a custom VM.

The repository is structured for educational purposes, showing how a language can be compiled and executed end‑to‑end.

---

## 🗂 Project Structure

```plaintext
C-Minus-master/
├── compiler.py              # Entry point to run full compilation process
├── scanner.py               # Lexical analyzer
├── parser.py                # Syntax analyzer + semantic actions triggering codegen
├── codegen.py               # Intermediate code generator
├── vm.py                    # Virtual Machine to execute generated code
├── inputs/
│   ├── first.txt             # FIRST sets for grammar terminals/non-terminals
│   ├── follow.txt            # FOLLOW sets
│   ├── grammar_rules.txt     # Grammar rules (BNF-like)
│   ├── predict_dict.txt      # Predictive parse table hints
├── input.txt                 # Sample C– program input
├── output.txt                # Generated intermediate code output
├── syntax_errors.txt         # Syntax error logs
├── semantic_errors.txt       # Semantic error logs
├── parse_tree.txt            # Parse tree output
├── action_symbols.txt        # Maps grammar symbols to semantic actions
└── SS.py                     # Possibly helper / test script for symbol stack
```

---

## ⚙️ How It Works

### 1. **Scanning**
`scanner.py` reads `input.txt` and converts the code into tokens.  
Keywords, identifiers, numbers, and symbols are recognized based on language rules.

### 2. **Parsing**
`parser.py`:
- Builds the parsing table using `first.txt` and `follow.txt`.
- Applies LL(1) parsing rules from `grammar_rules.txt`.
- Invokes **semantic actions** from `codegen.py` when needed.

### 3. **Semantic Actions**
`codegen.py` manages symbol tables, temporary variables, scopes, and generates three‑address code in `program_block`.

### 4. **Intermediate Code**
Instructions look like:
```
0   (ASSIGN, #0, 500, )
1   (ADD, 500, 504, 508)
...
```

### 5. **Execution**
`vm.py` interprets the generated intermediate code, using an internal memory model, and supports opcodes:
- `ADD`, `SUB`, `MULT`, `DIV`
- `JP`, `JPF`, `EQ`, `LT`, `AND`
- `ASSIGN`, `PRINT`, `NOT`
  
---

## 🚀 Running the Compiler

### **Requirements**
- Python 3.9+
- No external dependencies except [`anytree`](https://pypi.org/project/anytree/) (for parse tree printing).

### **Steps**
1. **Run Compilation**
```bash
python compiler.py
```
Reads `input.txt` and produces:
- `parse_tree.txt` – hierarchical parse tree
- `syntax_errors.txt` – syntax error report
- `semantic_errors.txt` – semantic error report
- `output.txt` – intermediate code

2. **Execute Generated Code**
```bash
python vm.py output.txt
```
Runs the intermediate code with the custom VM.

---

## 📖 Language Features

The implemented **C–** supports:
- **Data types**: `int`, `void`
- **Control flow**: `if`, `else`, `while`, `break`, `return`
- **Operators**: `+`, `-`, `*`, `/`, `<`, `==`
- **Functions** and **parameter passing**
- **Arrays**

---

## 🧪 Example

**Input (`input.txt`):**
```c
int main() {
    int a;
    a = 5;
    output(a);
}
```

**Generated (`output.txt`):**
```
0   (ASSIGN, #0, 500, )
1   (ASSIGN, #5, 500, )
2   (PRINT, 500, , )
```

---

## 📌 Notes
- **Scoping** is implemented to handle variable lifetimes and function frames.
- Break and loop handling is done via jump placeholders (`Break_stack`).
- Semantic errors prevent code generation (`output.txt` will contain a message instead).
- Grammar is extensible via `inputs/grammar_rules.txt`.

---

# 👩‍💻 Authors
- Dorsa Sharifi Ghombavani 

---
## 📜 License

[![Language](https://img.shields.io/badge/language-Python-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Category](https://img.shields.io/badge/category-Compiler%20Design-FF6F00)]()
[![VM](https://img.shields.io/badge/Virtual%20Machine-C--%20Intermediate%20Code-blue)]()
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
