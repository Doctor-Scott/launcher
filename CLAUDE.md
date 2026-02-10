# CLAUDE.md

## Project Overview

Launcher is a terminal user interface (TUI) script launcher and workflow manager written in Go. It lets users run scripts from a configurable directory, chain scripts into workflows with piped stdout, and save/load workflows as JSON files.

## Build & Run

```sh
# Build
go build -o launcher

# Run tests
go test ./...

# Install globally
go install github.com/Doctor-Scott/launcher@latest
```

**Go version:** 1.23.2 (minimum 1.23)

## Project Structure

```
cmd/              # CLI commands (Cobra framework)
  root.go         # Root command, config initialization, launches TUI
  list.go         # `launcher list` subcommand
backend/          # Core business logic
  script.go       # Script type, execution, argument parsing
  chain.go        # Chain (workflow) type, recursive execution, save/load
  io.go           # File I/O with mutex, JSON marshal/unmarshal, stdin reading
  utils.go        # Path resolution, launcher commands, vipe integration
  *_test.go       # Tests for backend logic
tui/              # Terminal UI (Bubble Tea framework)
  main.go         # Model, Update, View — the Elm architecture core
  list.go         # Script/workflow list rendering and key handling
  list-commands.go # Keybinding dispatch for scripts and workflows views
  input.go        # Text input view for arguments, commands, chain names
globalConstants/  # Configuration schema and app-wide constants
  constants.go    # Command IDs, file name constants
  defaultConfig.go # Viper defaults, config item types, keybindings schema
live_reload/      # Dev helper scripts for auto-rebuild on file change
vhs/              # VHS tape files for recording terminal demos
main.go           # Entry point — calls cmd.Execute()
```

## Architecture

The app follows the **Elm architecture** via Bubble Tea:

- **Model** (`tui/main.go`): Holds all state — lists, current chain, stdout buffer, view state
- **Update**: Message-driven state transitions. Key presses and custom messages (`updateStructureMsg`, `inputFinishedMsg`, etc.) drive all changes
- **View**: Renders the current view (ScriptsView, WorkflowsView, or InputView)

Key data types in `backend/`:
- `Script` — name, command path, args
- `Chain` (alias `[]Script`) — ordered sequence of scripts executed with piped stdout
- `ChainItem` — named workflow (chain + name) for the workflows list
- `ScriptResult` / `ChainResult` — execution results with stdout capture

Execution model: scripts run via `os/exec`, chains execute recursively (`runChain`) stopping on first failure, stdout pipes between scripts.

## Configuration

Config file: `launcher.toml` (TOML format). Searched in order:
1. Current directory (`./launcher.toml`)
2. `$LAUNCHER_CONFIG_PATH` environment variable
3. `$HOME/.config/launcher.toml`

Override with `--config <file>` flag. Config is managed via Viper with type-safe `ConfigItem` definitions in `globalConstants/defaultConfig.go`.

## Key Conventions

**Naming:**
- Packages: lowercase single word (`backend`, `tui`, `cmd`)
- Exported functions: PascalCase (`GetStructure`, `RunScript`)
- Constants: `UPPER_SNAKE_CASE` (`INPUT_COMMAND_NAME`, `CHAIN_AUTOSAVE_FILE_NAME`)
- Local variables: short camelCase (`m` for model, `cmd` for command)

**Imports:**
- Standard library first, third-party second, local packages third
- Local packages commonly aliased: `C` for `globalConstants`, `backend` explicit

**Patterns:**
- File I/O is mutex-protected (`sync.Mutex` in `io.go`)
- Environment variable expansion via `os.ExpandEnv()` for all paths
- Functions return new model copies (immutable-style state updates)
- Table-driven tests in `backend/*_test.go`
- Error handling: `log.Fatal()` for unrecoverable errors, error returns otherwise

## CI/CD

GitHub Actions (`.github/workflows/go.yml`): runs `go build` and `go test` on pushes/PRs to `master`, using Go 1.23.2 on Ubuntu.

## Development Setup

```sh
# Set up pre-commit hooks (runs go test ./... before each commit)
git config core.hooksPath .githooks
chmod +x .githooks/pre-commit

# Live reload (two terminals)
# Terminal 1:
./live_reload/rebuild.sh
# Terminal 2:
./live_reload/watch.sh
```

## External Dependencies

- `vipe` (from moreutils) — required at runtime for editing command output
- Terminal with ANSI color support

## Testing

Tests live alongside source in `backend/` with `_test.go` suffix. Run all tests with:

```sh
go test ./...
```

The pre-commit hook and CI both enforce passing tests before merge.
