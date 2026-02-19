# Copilot Instructions for go_tutorials

Purpose
- Help AI coding agents become immediately productive in this learning-focused Go repo (two modules: `go_basics/` and `go_functions/`).

Quick overview (big picture)
- Two simple standalone modules demonstrating Go basics: 
  - `go_basics/` contains many small example files (variables, loops, arrays, slices, user input, mini-projects).
  - `go_functions/` focuses on functions and return values.
- Each folder is a separate Go module with `module` set in `go.mod` (e.g. `module go_basics`).
- Files typically use `package main` and expose small example functions invoked from `main()` in `main.go` or in the respective file (uncomment a call to run an example).

How to run (developer workflows) 🔧
- Run a single example file:
  - `go run go_basics/main.go` (starts the main demo; many function calls are commented—uncomment the one you want to run).
  - `go run go_functions/functions.go`
- Run the folder as a module: `go run ./go_basics` or `go run ./go_functions` (same effect).
- Note: many examples use `fmt.Scan/Scanln/Scanf` and will block waiting for interactive input — avoid running them in non-interactive CI environments.
- No tests present yet. If adding tests: place `_test.go` files alongside the examples and run `go test ./...` at repo root.

Project-specific patterns & conventions ✅
- Educational/tutorial style: multiple short example functions, often guarded by commented `main()` calls. Keep examples small and self-contained.
- Prefer `package main` for runnable examples (not libraries). If you add reusable code, consider extracting to a package with a descriptive name.
- Keep `go.mod` module names as-is to avoid confusion (they're local module names like `go_basics` and `functions`).
- When modifying demos, keep the examples deterministic when possible — avoid relying on blocking `fmt.Scan*` in examples intended for automated runs.

Key files to reference (examples)
- `go_basics/main.go` — central list of example function calls (comment/uncomment to run).
- `go_basics/calculator.go` — shows interactive CLI input (`fmt.Scan` + `switch`) and basic numeric formatting.
- `go_basics/user_input.go` — demonstrates `Scan`, `Scanln`, `Scanf` differences.
- `go_functions/functions.go` — many examples of functions, returns, named returns, multi-value returns.

Integration & external deps
- No external third-party dependencies found — only standard library (`fmt`).
- No CI or GitHub Actions configured in the repository; be cautious when adding interactive examples to CI.

When editing or adding content (best practices)
- Add a short comment at the top of new example files describing what the example demonstrates and expected inputs/outputs.
- If adding new runnable examples, add an entry to the appropriate `main.go` file (or create a new file with its own `main()`), and prefer to keep interactive examples behind a clearly-named function.
- For any new packages (non-`main`), add module/go mod updates only when necessary and update `go.mod`/`go.sum` accordingly.

What to avoid
- Don't assume non-interactive execution for examples that read user input.
- Avoid adding many global side-effects—examples should be predictable and easy to run individually.

Questions for the maintainer
- Would you like a `Makefile` or scripts for common tasks (`run`, `test`)?
- Do you prefer interactive examples to remain interactive, or should we provide automated, non-blocking variants for CI/demo playback?

If anything here looks incorrect or incomplete, tell me which areas you'd like expanded or changed and I will update this file. 👇

---
_Last updated: Auto-generated guidance by an assistant — please review before relying on it for automation or CI._