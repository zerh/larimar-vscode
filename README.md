<p align="center">
  <img src="img/icon.png" width="96" alt="Larimar">
</p>

# Larimar for Visual Studio Code

Everything you need to write [Larimar](https://zerh.github.io/larimar/), a small language that compiles to C with no garbage collector.

![Debugging a Larimar program: its variables, its call stack and a breakpoint in a .lar file](img/debug.gif)

- **Errors as you type**, the same ones the compiler gives, in every file of the project.
- **Completion, hover and go to definition**, also into the standard library.
- **A debugger** that shows your Larimar code and variables, not the generated C.
- **Tests** in the Testing view: run them all, a file or just one.
- **Show Generated C**, to see what your program becomes.

## Get started

1. Install Larimar.

   macOS and Linux:

   ```sh
   curl -fsSL https://zerh.github.io/larimar/install.sh | sh
   ```

   Windows:

   ```powershell
   powershell -c "irm https://zerh.github.io/larimar/install.ps1 | iex"
   ```

2. Install this extension, and restart VS Code if it was open.
3. Create a project with `larimar new hello`, open its folder and press <kbd>F5</kbd>.

New to the language? Start with the [manual](https://zerh.github.io/larimar/manual.html).

## Writing code

The extension runs Larimar's own language server (`larimar lsp`), so the editor knows your code as well as the compiler does:

- Errors underlined in place, also for changes you have not saved.
- Completion of names, modules, fields and methods, and the parameters of a call while you write it.
- Hover to see a type, a signature and the comment above a declaration.
- Go to Definition and Find All References, across the project.
- The outline of each file, and syntax colors for all of Larimar.

## Debugging

Press <kbd>F5</kbd>, or run **Larimar: Debug Project**. It builds the program and stops where you asked:

- Breakpoints in `.lar` files, or at a function by its Larimar name (`Order.total`).
- Step over, into and out, line by line of your code.
- Strings, lists, tables, objects and enums as you wrote them, and expressions such as `order.customer` or `items[2]` in Watch.
- When the program panics (an index out of range, `!` on `null`...), it stops right there, with the message and the line.

The debugger uses LLVM's `lldb-dap`. It comes with recent Xcode tools on macOS and with the `lldb` package on Linux. If it is somewhere else, set `larimar.lldbDap`.

## Tests

<img src="img/tests.gif" width="300" alt="Running a single test from the Testing view">

Every `test function` of your project shows in the **Testing** view and next to its line. A test that fails shows its message right there, such as `expected 5 but got 4`.

## Commands

![Running Show Generated C from the command palette](img/commands.gif)

| Command | What it does |
|---|---|
| **Larimar: Run Project** | Builds the project and runs it |
| **Larimar: Build Project** | Builds the executable in `build/` |
| **Larimar: Debug Project** | Builds it and starts the debugger |
| **Larimar: Check Project** | Looks for errors without compiling; it is fast |
| **Larimar: Show Generated C** | Opens the C of the current file beside it |
| **Larimar: Restart Language Server** | For after updating Larimar, or if the editor stops responding |

## If Larimar is not found

The extension looks for Larimar in the `larimar.home` setting, in `LARIMAR_HOME` and in the `PATH`. If it says that it was not found, open the settings, search for **Larimar: Home** and write the folder that has `bin/larimarc`. The installer uses `~/.larimar`.

Use the latest version of Larimar. `larimar --version` says which one you have.

## Links

[Website](https://zerh.github.io/larimar/) · [Manual](https://zerh.github.io/larimar/manual.html) · [Report a problem](https://github.com/zerh/larimar-vscode/issues) · [MIT License](LICENSE)
