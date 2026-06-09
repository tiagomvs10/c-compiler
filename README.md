# ShivAT C Compiler

![ShivAT Logo](docs/images/shivat_logo.png)

## 📖 Introduction
The **ShivAT C Compiler** is a fully functional Subset-C compiler targeting the **gr0040** architecture—a 16-bit RISC softcore processor developed on a Zybo Z7-10 FPGA. Developed within the Embedded Systems Master's program at the University of Minho, this toolchain bridges the gap between high-level C programming and the gr0040 assembly execution. 

Instead of retargeting existing massive toolchains (like GCC or LLVM), ShivAT was built from scratch. This custom approach was required to address specific hardware constraints of the gr0040 ISA: a two-address instruction format, lack of hardware multiply/divide operations, and a strict 16-register limit.

---

## 🏗️ The Compilation Pipeline
The compiler follows a classic multi-pass architecture, ensuring a clean separation of concerns across the Frontend, Middle-end, and Backend.

![Figure 3.1: End-to-end compilation pipeline](docs/images/fig3_1_pipeline.png)

### 1. Frontend: Lexical and Syntax Analysis
* **Lexer (Flex):** Scans the raw C code to produce a token stream. It enforces the *maximal munch* rule to resolve overlapping operators and handles numeric literal conversions on the fly. Preprocessor directives (`#define`, `#include`) are intentionally caught and rejected early to avoid macro-expansion complexity.
* **Parser (Bison):** Implements an LALR(1) bottom-up parsing strategy. The **Abstract Syntax Tree (AST)** is built incrementally during grammar reductions, bypassing the need for a secondary tree-building pass. 
  * The AST relies on a highly efficient *left-child / right-sibling* data structure, granting full structural flexibility without the overhead of dynamic arrays.

![Figure 3.2: Flowcharts for Node Creation and Children addition](docs/images/fig3_2_ast_nodes.png)

### 2. Semantic Analysis
Semantic validation occurs over two distinct passes over the AST, keeping the parser independent from semantic policy:
* **Pass 1 (Symbol Binding):** A preorder traversal that builds scopes and registers identifiers into the Symbol Table immediately. Scopes are modeled as a rooted tree, using an FNV-1a hash table with separate chaining for lightning-fast $O(1)$ symbol lookups.
* **Pass 2 (Type Inference & Constraints):** A hybrid traversal (bottom-up for expressions, top-down for context). It validates lvalues, arithmetic constraints, control-flow bounds (like `break` inside loops), and propagates structural type equalities.

![Figure 3.3: Rooted hierarchy of lexical scopes](docs/images/fig3_3_scopes.png)

---

## ⚙️ Intermediate Representation (IR)
ShivAT leverages a typed, **Three-Address Code (3AC)** organized into a Control-Flow Graph (CFG) of basic blocks. 

* **Design Choice:** The IR resembles GCC's early GIMPLE. We intentionally avoided Static Single Assignment (SSA) form because the subsequent register allocator (Chaitin-Briggs) easily handles non-chordal interference graphs. This keeps the IR human-readable and drastically simplifies compilation.
* **Software Arithmetic:** Because the gr0040 lacks hardware multipliers/dividers, operations like `*`, `/`, and `%` are instantly lowered into IR `CALL` instructions targeting a custom assembly Runtime Library (`__mul`, `__divs`, etc.).

![Figure 3.4: GCC's IR structure / GIMPLE comparison](docs/images/fig3_4_gimple.png)

---

## 🚀 Backend: Register Allocation and Code Generation

### 5-Stage Register Allocator
Given the gr0040's limited register pool ($K=10$ allocatable colors), the compiler implements an advanced **Chaitin-Briggs** graph-coloring allocator augmented with **George's conservative coalescing**:

1. **Liveness Analysis:** Iterative backward dataflow equations compute precise `live_in` and `live_out` sets for every block.
2. **Interference Graph:** Undirected graph modeling simultaneous lifespans of virtual registers.
3. **Pre-coloring:** Pins function arguments and return values to the mandatory physical registers dictated by the ABI (e.g., `a0-a2`).
4. **Coloring & Coalescing:** Eliminates redundant `COPY` moves (George Test) and assigns physical registers based on an established preference order.
5. **Spill Rewriting:** If colors are exhausted, the node with the lowest cost/degree ratio is spilled to stack slots, inserting immediate `LOAD` and `STORE` actions, and the pipeline restarts until convergence.

![Figure 3.5: The five-stage register-allocation pipeline](docs/images/fig3_5_regalloc.png)
![Figure 3.9: Graph Coloring Example](docs/images/fig3_9_graph_coloring.png)

### Code Generator
Translates the allocated 3AC IR into the gr0040 two-address assembly. 
* **The `t3` Reservation:** The physical register `t3` is critically hidden from the allocator. It acts as an exclusive codegen scratchpad to seamlessly materialize immediate values and execute non-commutative 3-to-2 address rewrites without destroying live variables.
* **Parallel-Copy CALL Setup:** Argument shuffling during function calls might create register requirement cycles (e.g., `a0 -> a1` while `a1 -> a0`). The generator uses a topological sort to safely break cycles and thread parameters using `t3`.

![Figure 3.11: Code Generation process](docs/images/fig3_11_codegen.png)

---

## 🛠️ The Assembler Pipeline
Also included in this repository is the custom **Two-Pass Assembler** tailored to the gr0040.

* **Macro Preprocessing (`m4`):** Simplifies stack abstractions (`PUSH`/`POP`) and maps ABI aliases (`sp`, `lr`) directly to physical register IDs.
* **Step 1 (Parsing & Internal IR):** Flex and Bison scan the assembly text, populating a Hash-based Symbol Table with placeholder label addresses.
* **Step 2 (Object Code Emission):** Iterates over the internal representations, resolves all forward references using the populated table, and encodes the exact 16-bit hexadecimal machine words.

![Figure 3.12: Assembler overview](docs/images/fig3_12_assembler.png)

---

## 💻 How to Build and Run (Ubuntu/Linux)

The toolchain is completely reproducible on Linux without heavy external dependencies.

**Prerequisites:**
```bash
sudo apt update
sudo apt install build-essential flex bison make gcc m4

# Clone the repository and build
make

# Example: Compile C to Assembly
./compiler test_files/example.c > output.asm

# Example: Run test suite
./scripts/test_compile_all.sh
