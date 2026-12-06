# Changelog

## 1.4.1

- Published for Linux arm64 (Raspberry Pi, AWS Graviton, Asahi Linux, arm64
  cloud machines), as the extension and as the standalone server archive
  `turf-lsp-linux-arm64-1.4.1.tar.gz`. It needs glibc 2.35 or newer. The
  server and the bundled standard library are otherwise those of 1.4.0
  (TurfLang 2.4.0).

## 1.4.0

- The language server embeds the TurfLang 2.4.0 compiler front end, and the
  extension bundles its standard library, so diagnostics, quick fixes and
  completion follow 2.4.0: every independent mistake in a file at once,
  diagnostics with notes that show the related code, and lambdas and closures.
- `fn(` in an expression highlights as a lambda, and a lambda's hidden
  function is not listed in the outline.
- Hover and the type shown for a variable read the type as the program writes
  it; a type the compiler could not decide reads `unknown`.

## 1.3.0

- The language server embeds the TurfLang 2.3.0 compiler front end, and the
  extension bundles its standard library, so diagnostics, quick fixes and
  completion follow 2.3.0, including its reworded messages and its new
  warnings.
- A diagnostic's labelled spans show as related information, the primary
  span's label first.
- In the Testing view a `@test(skip: ...)` test shows as skipped, and a test
  with `levels:` counts as one test however many levels it runs at.
- `function` highlights like `fn` in a declaration, as in `function f(...)` and
  `function T.m(...)`.

## 1.2.0

- The language server embeds the TurfLang 2.2.0 compiler front end, and the
  extension bundles its standard library, so diagnostics, quick fixes and
  completion follow 2.2.0.
- The Testing view lists each `@test` function under its file, and the `@test`
  functions in a project's `src/` files too, each marked passed or failed on
  its own. Before, the results of such tests were dropped and their file was
  shown as skipped.

## 1.1.0

- The language server embeds the TurfLang 2.1.0 compiler front end, and the
  extension bundles its standard library, so diagnostics, quick fixes and
  completion follow 2.1.0.

## 1.0.2

- `.tr` files show TurfLang's logo as their file icon, in light and dark
  variants, wherever the file icon theme has none of its own for Turf.

## 1.0.1

- Linux: the bundled server runs on glibc 2.35 and newer (Ubuntu 22.04,
  Debian 12 and later). 1.0.0's needed glibc 2.38 and did not start on them.
- The extension's icon is TurfLang's logo.

## 1.0.0

First release. The extension is self-contained: the language server and the
standard library are bundled, per platform, so there is nothing to install or
configure.

- Diagnostics (with lint warnings), completion (scope-aware, `module::` members,
  import names, keywords and templates, auto-import), signature help, inlay
  hints (parameter names), hover, go to definition, references, rename, document
  highlight, outline, workspace symbol search, document links, folding, semantic
  highlighting.
- Quick fixes: add a missing import, organize imports, prefix an unused variable.
- Formatting (whole document or selection), changing only the lines that differ.
- Projects: imports resolve through the project's package graph (`turf graph`):
  own modules under `src/`, path and git dependencies, `tests/`. The server
  never uses the network, so a git dependency resolves once `turf fetch` or a
  build has fetched it.
- Unsaved edits to one file are seen by files that import it.
- Run, Build, Check and Run Tests as tasks, commands and code lenses; tests in
  the Testing view. These need the Turf toolchain, and say so when it is missing.
- Workspace Trust: analysis works in untrusted workspaces; running code does not.

Minimum language-server version: 1.0.0.
