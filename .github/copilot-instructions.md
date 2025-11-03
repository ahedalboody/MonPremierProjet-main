## Quick guide for AI code helpers

This repository is a tiny C++ learning project (single-file programs). The goal of these instructions is to give an AI agent the minimal, concrete context required to be productive editing, compiling, and running code here.

Summary (big picture)
- Very small codebase with individual example programs in the repo root: `hello.cpp`, `calculatrice.cpp`. `source.cpp` exists but is empty. No build system (no Makefile/CMake). Outputs are placed next to sources or under `output/`.
- Programs are single-file console apps using <iostream> and synchronous console I/O. Messages and prompts are in French (preserve user-facing text).

Key files to inspect
- `hello.cpp` — simplest example printing a greeting.
- `calculatrice.cpp` — reads two integers from stdin and prints sum/product; good example of I/O and user prompts.
- `README.md` — currently empty (safe to update if you add project-level docs).

Build & run (developer workflows)
- VS Code task (observed workspace):
  - Label: `C/C++: gcc.exe build active file`
  - Uses compiler: `C:/msys64/ucrt64/bin/gcc.exe` to compile the active file and place an `.exe` beside it.
  - Behavior: compile a single .cpp file to an executable named `${fileBasenameNoExtension}.exe` in same directory.
- Command-line examples (PowerShell on Windows, matching the task environment):
  - Compile single file (using same gcc executable path as task):
    `C:/msys64/ucrt64/bin/gcc.exe -g "hello.cpp" -o "hello.exe"`
  - Run compiled program in PowerShell:
    `./hello.exe`

Project-specific conventions & patterns
- Keep files small and single-purpose (each `*.cpp` is a standalone program with its own `main`). Don't try to add a complex multi-file build unless the user asks.
- Preserve the French-language prompts and outputs (they are meaningful to repository authors and exercises).
- No external libraries or dependencies are present—use only the C++ standard library headers already in the code.

Editing guidance for AI agents
- Prefer minimal, low-risk edits: fix typos, clarify French prompts, add small comments, or implement simple input validation in-place (e.g., check `std::cin` after reading).
- If adding new files, mirror the project's single-file style and add them to the repo root (do not introduce complex build system changes without user approval).
- When changing I/O messages, keep the intent (student exercise) and language consistent.

Examples (concrete)
- To show how `calculatrice.cpp` behaves, an agent may safely add a non-breaking input validation snippet like:
  - after `std::cin >> a;` check `if(!std::cin) { std::cerr << "Entrée invalide"; return 1; }`
- To compile `calculatrice.cpp` using the observed task's compiler path:
  `C:/msys64/ucrt64/bin/gcc.exe -g "calculatrice.cpp" -o "calculatrice.exe"` then `./calculatrice.exe`

What not to do
- Don't introduce heavy frameworks, package managers, or CI changes (no evidence of them here).
- Don't rename or remove existing files—these are small classroom exercises; keep history stable.

If you need more context
- Tell me if you want a Makefile, CMake, or to consolidate programs into a single multi-file project; I can propose a minimal, reversible plan.

Next steps / feedback request
- I created this short, practical guidance to help AI code agents edit and run this project. Tell me if you'd like:
  - a Makefile or CMakeLists.txt added,
  - example unit tests (gtest) scaffolded,
  - or a small README describing how students should run the exercises.
