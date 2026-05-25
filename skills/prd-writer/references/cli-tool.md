# CLI Tool PRD Template

Use when the product is a command-line tool run from a terminal — subcommands, flags, stdin/stdout pipelines, exit codes, and packaging via npm/pip/brew/cargo/go install or a binary release.

This file shows what concrete, specific content looks like for a CLI tool — it is not a structural rewrite of SKILL.md.

---

## Common features to consider

Surface these in the Phase 2 interview:

- **Command structure** — flat (single binary, many flags) vs subcommand-style (`tool <verb> <noun>`)
- **Configuration sources & precedence** — flags > env vars > config file > defaults; config file location (XDG, home dir)
- **Authentication** — interactive login flow, stored tokens (keychain, plain file), API keys via env var
- **Interactive vs non-interactive mode** — TTY detection, `--no-input`/`-y` flags for CI, prompts with sensible defaults
- **Output formats** — human-readable default, `--json`/`--yaml`/`--quiet` for scripting; stable schema for `--json`
- **Colors & formatting** — auto-detect TTY, respect `NO_COLOR`, `--no-color` flag
- **Progress indicators** — spinners, progress bars, only when on a TTY
- **Exit codes** — 0 success; non-zero per-failure-class (e.g., 1 generic, 2 usage, 3 network, 4 auth)
- **Distribution & installation** — package manager (npm, pip, brew, cargo, scoop), standalone binary, install script
- **Auto-update** — built-in `tool upgrade`, version check on run, opt-out
- **Shell integration** — completions for bash/zsh/fish, install via `tool completion`
- **Logging & verbosity** — `--verbose`/`-v`, `--debug`, `--quiet`/`-q`; log file location

---

## What "specific" looks like — CLI capabilities

> Bad: "Command to deploy."

> Good: "`tool deploy [--env <name>] [--dry-run] [--yes] [path]` deploys the project at `path` (default: `.`) to the environment named by `--env` (default: `staging`). Without `--yes`, prompts for confirmation showing a diff of what will change. `--dry-run` prints the diff and exits 0 without making changes. Exits 0 on success; 3 on network failure; 4 on auth failure; 5 on validation failure (e.g., missing config). Outputs human-readable progress on stderr; on success, prints the deployment URL to stdout for piping. With `--json`, replaces both with a single JSON object on stdout."

> Bad: "Config file support."

> Good: "Config is read from `./.toolrc.yaml`, then `$XDG_CONFIG_HOME/tool/config.yaml` (falls back to `~/.config/tool/config.yaml`), then env vars `TOOL_*`, then command-line flags. Later sources override earlier ones. Supported keys: `default_env` (string), `api_url` (URL), `timeout_seconds` (int 1-300), `output_format` (one of `human|json|yaml`). Invalid keys cause a warning to stderr; invalid values cause exit code 2 with a clear message. `tool config show` prints the merged effective config; `tool config show --source` prints which source each key came from."

Always specify:
- The full invocation syntax with all flags and positional arguments
- Default values for every flag
- Exact exit codes for each failure class
- Whether output goes to stdout vs stderr (stdout for data, stderr for progress/errors — pipeable)
- The exact JSON schema for `--json` output and its stability guarantee
- Behavior under non-TTY (CI, pipes) vs interactive shells
- Behavior of `--help` (each command and global)

---

## Common Foundation features for CLI tools

Often Foundation in Section 8 Part 2:

- **CLI framework setup** — argument parser (Cobra, Click, oclif, clap, commander), command registry, global flag handling
- **Configuration loader** — config file discovery, env var binding, precedence resolution
- **Output system** — formatter abstraction (human/json/yaml), TTY detection, color handling, NO_COLOR support
- **Logging baseline** — verbosity levels, structured log output, log file location
- **Authentication & credential storage** — keychain integration, token refresh, login command

Sometimes Foundation:
- **Update checker** — if every command may surface "new version available"
- **Telemetry / usage events** — if many commands emit events for analytics (always opt-in by default)

---

## Error Handling — common CLI scenarios

- **Missing required argument or flag** — exit 2, print usage hint pointing at the missing piece and suggest `--help`
- **Invalid flag combination** — exit 2, explain which flags conflict
- **Network failure** — exit 3, distinguish DNS/connect/timeout/server in the message; suggest `--debug` for details
- **Authentication failure** — exit 4, suggest `tool login` or check the credential location
- **File not found / permission denied** — exit 5, print the exact path that failed
- **Interrupted by signal (SIGINT)** — exit 130, ensure no partial state is left on disk (clean up temp files); print a brief "interrupted" message to stderr
- **Unsupported platform** — exit 6, name the platform and the supported list
- **Stdin expected but TTY detected** — for commands that read piped input, fail fast with a clear message instead of hanging

Always exit with a non-zero code on failure — never exit 0 with an error message on stderr.

---

## Cross-Feature Integration — CLI examples

- "Credentials stored via F01 (`tool login`) are read by all authenticated commands F02-FNN without re-prompt"
- "Config file written by F03 (`tool init`) is automatically picked up by F02 (`tool deploy`) on next run"
- "Output of F04 (`tool list --json`) is parseable as the input for F05 (`tool delete --from-stdin`) in a pipe: `tool list --json | jq '.[].id' | tool delete --from-stdin`"
- "Shell completions installed by F06 (`tool completion bash`) tab-complete subcommands and flags for F02-FNN"
- "Verbose flag in F07 (global) increases log detail in every command's execution"
