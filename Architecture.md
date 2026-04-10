# Python Environment Tools (PET) — Architecture & Codebase Guide

## What Is This Project?

**Python Environment Tools (PET)** is a high-performance tool written in **Rust** that discovers every Python installation on your computer — fast, without actually running Python. It exists because the **VS Code Python extension** needs to know about all available Python environments, and previously it had to spawn Python processes repeatedly (which is slow). PET replaces that with filesystem scanning and intelligent heuristics.

PET has three operation modes. Its primary mode is as a **JSON-RPC server** over stdin/stdout so VS Code can talk to it continuously, asking "what Python environments exist?" and getting streaming results back in real-time. It also supports a **one-shot JSON CLI mode** (`pet find --json`) that scans and prints all results as a single JSON blob — used directly from the terminal or as a fallback by the VS Code extension when the server process fails. A third **resolve mode** (`pet resolve <exe> --json`) deep-resolves a single Python executable by spawning it and returning its full environment details.

---

## The Big Picture Architecture

```
┌─────────────────────────────────────────────────────┐
│                VS Code Python Extension              │
│            (sends JSON-RPC requests)                 │
└──────────────────────┬──────────────────────────────┘
                       │ stdio
                       ▼
┌─────────────────────────────────────────────────────┐
│                   PET Binary (pet)                   │
│  CLI modes: find | resolve | server                  │
│                                                      │
│  ┌─────────────┐  ┌────────────┐  ┌──────────────┐ │
│  │  JSON-RPC   │  │  Discovery  │  │  Resolution  │ │
│  │  Server     │  │  Engine     │  │  (spawn      │ │
│  │  (jsonrpc)  │  │  (find.rs)  │  │   Python)    │ │
│  └──────┬──────┘  └──────┬─────┘  └──────┬───────┘ │
│         │                │                │          │
│         ▼                ▼                ▼          │
│  ┌──────────────────────────────────────────────┐   │
│  │            Locator Chain (Priority Order)     │   │
│  │                                               │   │
│  │  1. Windows Store    9. Pipenv               │   │
│  │  2. Windows Registry 10. VirtualEnvWrapper   │   │
│  │  3. WinPython       11. Venv                 │   │
│  │  4. PyEnv           12. VirtualEnv           │   │
│  │  5. Pixi            13. Homebrew             │   │
│  │  6. Conda           14. macOS (CLT/Xcode/Org)│   │
│  │  7. UV              15. Linux Global          │   │
│  │  8. Poetry                                    │   │
│  └──────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

---

## How Discovery Works (The Core Algorithm)

When VS Code asks "find me all Python environments," PET runs **four parallel phases**:

### Phase 1: Locator-Specific Discovery

Each locator (Conda, PyEnv, Poetry, etc.) independently searches its own known locations:

- Conda reads `~/.conda/environments.txt` and `.condarc` files
- PyEnv scans `~/.pyenv/versions/`
- Poetry checks `pypoetry/virtualenvs/` cache directories
- Windows Registry reads `HKLM\Software\Python`
- Homebrew checks `/opt/homebrew/bin/` and `/usr/local/bin/`

### Phase 2: PATH Variable Scan

Scans every directory in the system `PATH` for Python executables.

### Phase 3: Global Virtual Environment Directories

Searches well-known virtualenv storage locations: `~/.virtualenvs`, `~/.local/share/virtualenvs`, `WORKON_HOME`, etc.

### Phase 4: Workspace Search

Recursively searches the currently open project folders, prioritizing `.venv`, `.conda`, and `.pixi/envs` directories.

All four phases run concurrently. As each environment is found, it's **reported immediately** to VS Code via JSON-RPC notification — no waiting for the full scan to finish.

---

## The Three Operation Modes

PET has three distinct modes, all sharing the same underlying discovery and identification engine. The mode is chosen by the subcommand passed on the command line.

```
pet find   [PATHS…] [FLAGS]    ← CLI / one-shot mode (JSON or human-readable)
pet resolve <EXE>   [FLAGS]    ← Single-environment resolution
pet server                     ← Long-running JSON-RPC server
```

---

## Mode 1: Server Mode (`pet server`)

This is the primary mode used by VS Code. The process **stays alive indefinitely** and communicates by reading JSON-RPC messages from stdin and writing replies/notifications to stdout.

### Startup

When `pet server` runs, `start_jsonrpc_server()` (in `crates/pet/src/jsonrpc.rs`) initialises a single, shared **locator chain** and a **configuration state** protected by a `RwLock`. These objects live for the entire lifetime of the server process. A `RefreshCoordinator` is also created to serialise concurrent refresh requests.

```
start_jsonrpc_server()
  │
  ├── create_locators(...)         → Arc<Vec<Arc<dyn Locator>>>  (shared, long-lived)
  ├── ConfigurationState (RwLock)  → generation counter + Configuration
  ├── RefreshCoordinator           → serialises concurrent refresh requests
  │
  └── start_server(&handlers)     → infinite stdin read loop
        routes each message to handle_configure / handle_refresh / handle_resolve / ...
```

Every incoming message is dispatched into a **new thread**, so individual requests never block the read loop.

### The `configure` Request

Must be sent before any `refresh` or `resolve`. It tells the server:

- **`workspaceDirectories`** — the open project folders (glob patterns allowed)
- **`environmentDirectories`** — extra directories to search for virtual environments (glob patterns allowed)
- **`condaExecutable`**, **`pipenvExecutable`**, **`poetryExecutable`** — known tool paths
- **`cacheDirectory`** — where to store Python spawn results (written once, never changed)

The handler expands all glob patterns (off the write lock to avoid blocking readers), then acquires the write lock, stores the values in `ConfigurationState`, and **increments the generation counter**. Each configure gives the world a new generation number. The server sends `configure_locators()` which calls `locator.configure(config)` on every locator in the chain so they can update their internal paths.

> **Why the generation counter?** Each `refresh` takes a snapshot of the configuration at the moment it starts. If a new `configure` arrives while a refresh is in progress, the refresh was started with stale data. The `GenerationGuardedReporter` checks the generation before forwarding each notification — stale ones are silently dropped. This prevents VS Code from receiving environment notifications that no longer match the current workspace.

### The `refresh` Request

This is the core environment-discovery operation. It accepts two optional filters:

- **`searchKind`** — return only environments of one type (e.g., `Conda`)
- **`searchPaths`** — search only specific directories or executables (glob patterns allowed)

**Request deduplication via `RefreshCoordinator`**

The coordinator prevents the same scan from running twice at the same time. It tracks the currently executing refresh using a `RefreshKey` (formed from the options + the current configuration generation). When a new request arrives:

| Coordinator state                  | Action                                                                                           |
| ---------------------------------- | ------------------------------------------------------------------------------------------------ |
| `Idle`                             | This thread wins — it becomes the runner → `Start`                                               |
| `Running` with the **same key**    | Join the existing run; share its reply → `Joined`                                                |
| `Running` with a **different key** | Wait on a `Condvar` until the coordinator goes `Idle` again → `Wait` (then loop and re-register) |
| `Completing` with the **same key** | Join the finishing run; receive its result → `Joined`                                            |

This means if VS Code sends 5 identical refresh requests while a scan already runs, only one scan actually executes and all 5 callers receive the same result.

**`execute_refresh` — the actual scan**

The runner thread calls `execute_refresh()`:

1. Creates a **fresh, transient locator chain** — separate from the long-lived one — to avoid cross-contamination between concurrent refreshes with different scopes.
2. Wraps the reporter in `GenerationGuardedReporter` to discard stale notifications.
3. Calls `build_refresh_config()` which translates `RefreshOptions` into a `Configuration` + `SearchScope`:
   - `searchPaths` provided → replaces workspace dirs with those paths, scope = `Workspace` (only workspace-specific phases run)
   - `searchKind` provided → keeps workspace dirs, scope = `Global(kind)` (all phases run but only matching environments are forwarded)
   - Neither provided → full scan, no scope restriction
4. Calls `find_and_report_envs()` — the four-phase parallel discovery engine (see above).
5. After the scan completes, **merges state back** from the transient locator chain into the long-lived one (only if the generation hasn't changed — i.e., no `configure` arrived during the scan).

**Reply delivery**

After `execute_refresh` returns, the coordinator transitions to `Completing` and calls `finish_refresh_replies()`:

- Sends a final `{ "duration": <ms> }` reply to the original requester and any callers that joined mid-run.
- Loops until no more request IDs are pending (handles the race where a caller joins during the transition).

**Post-scan: missing environment discovery**

After the reply is sent, the server kicks off a background thread to spawn `conda` and `poetry` and check for environments that the filesystem scan missed (e.g., conda environments not listed in `environments.txt`). This only runs **once per configuration generation** — if the workspace changes (new `configure`), the atomic flag `MISSING_ENVS_REPORTING_STATE` is reset so the next full refresh can trigger it again.

### The `resolve` Request

Resolves a single Python executable to its full environment info. Unlike `refresh`, this runs in a dedicated thread, **bypasses the scheduler**, and can run concurrently with other resolves.

Steps:

1. Calls `resolve_environment(executable, locators, environment)` which runs all locators' `try_from()` in priority order to identify the environment type.
2. If identified, **spawns the Python executable** (`python -c "import json, sys; ..."`) to get the authoritative `sys.prefix`, `sys.version`, and architecture — the only guaranteed-accurate source.
3. Compares the spawned result against the discovered result and sends a `telemetry` notification if they differ (accuracy tracking).
4. Sends the merged result as a `send_reply`.

On failure (executable not found or identification fails), sends a JSON-RPC error.

**Result caching**: `ResolvedPythonEnv::add_to_cache()` writes the spawn result to a JSON file in the cache directory (keyed by path hash + mtime/ctime). Subsequent resolves for the same unchanged executable skip the spawn.

### The `find` Request (single-path, server-side)

A lightweight variant that searches **one specific path** using the long-lived locator chain (not a transient copy). Results are collected synchronously and returned as a single reply containing an array of environments. Used by VS Code to check one specific folder quickly.

### Notifications Streamed During `refresh`

As environments are found during `find_and_report_envs`, the `JsonRpcReporter` immediately sends one notification per object:

```jsonc
// Sent as the manager (e.g., conda installation) is found
{ "jsonrpc": "2.0", "method": "manager", "params": { "tool": "Conda", "executable": "/usr/bin/conda", "version": "24.1.0" } }

// Sent for each environment as it is discovered (before refresh reply)
{ "jsonrpc": "2.0", "method": "environment", "params": { "executable": "/home/user/.venv/bin/python", "kind": "Venv", ... } }

// Sent when the scan is done
{ "jsonrpc": "2.0", "method": "result", "id": 1, "result": { "duration": 312 } }
```

The `CacheReporter` layer deduplicates: if the same environment is found by two different phases (e.g., workspace scan and PATH scan), only the first notification is sent.

---

## Mode 2: JSON CLI Mode (`pet find --json`)

This is a **one-shot** mode. The process starts, scans, prints everything, and exits. There is no persistent state, no locator chain kept alive, no concurrent-request handling.

### When is it used?

- Directly from the terminal (`pet find --json /path/to/project`)
- As a **fallback** by the VS Code Python Environments extension when the server process fails to start or crashes repeatedly — in that case, the extension spawns this command as a subprocess and parses its output

### How it works

`find_and_report_envs_stdio()` (in `crates/pet/src/lib.rs`) handles both JSON and human-readable output. The `--json` flag switches the reporter:

| Flag        | Reporter used     | Output                                             |
| ----------- | ----------------- | -------------------------------------------------- |
| _(omitted)_ | `StdioReporter`   | Human-readable text to stdout, summary at end      |
| `--json`    | `CollectReporter` | All results buffered then printed as one JSON blob |

With `--json`:

1. A `CollectReporter` accumulates every manager and environment into in-memory `Vec`s (no output during discovery).
2. The same `find_and_report_envs()` engine runs the four-phase parallel scan.
3. When the scan is complete, all results are serialised as a single `JsonOutput` struct and printed with `println!`.
4. The process exits. Total wall time is the full scan duration.

**There is no text mixed with the JSON.** When `--json` is set, the code deliberately skips the human-readable "Completed in Xms" line so the output can be fed directly into `JSON.parse()`.

### Output format

```json
{
  "managers": [
    { "executable": "/usr/bin/conda", "tool": "Conda", "version": "24.1.0" }
  ],
  "environments": [
    {
      "displayName": null,
      "name": null,
      "executable": "/usr/bin/python3",
      "kind": "LinuxGlobal",
      "version": "3.12.1",
      "prefix": "/usr",
      "manager": null,
      "project": null,
      "arch": "x64",
      "symlinks": ["/usr/bin/python3", "/usr/bin/python3.12"],
      "error": null
    }
  ]
}
```

The shapes here are byte-for-byte identical to the JSON-RPC `environment` and `manager` notification payloads, because both modes serialise the same Rust structs (`PythonEnvironment`, `EnvManager`) with the same `#[serde(rename_all = "camelCase")]` attribute.

### CLI flags for `pet find`

| Flag                        | Type                      | Notes                                                                |
| --------------------------- | ------------------------- | -------------------------------------------------------------------- |
| `[SEARCH_PATHS…]`           | Positional `Vec<PathBuf>` | Dirs/files to search. Uses `cwd` if none provided                    |
| `--json` / `-j`             | bool                      | Output as JSON (suppresses all other stdout text)                    |
| `--kind` / `-k`             | `PythonEnvironmentKind`   | Search only this kind; conflicts with `--workspace`                  |
| `--workspace` / `-w`        | bool                      | Exclude global environments; conflicts with `--kind`                 |
| `--cache-directory` / `-c`  | `PathBuf`                 | Cache dir for Python spawn results                                   |
| `--conda-executable`        | `PathBuf`                 | Path to conda/mamba (also `PET_CONDA_EXECUTABLE`)                    |
| `--pipenv-executable`       | `PathBuf`                 | Path to pipenv (also `PET_PIPENV_EXECUTABLE`)                        |
| `--poetry-executable`       | `PathBuf`                 | Path to poetry (also `PET_POETRY_EXECUTABLE`)                        |
| `--environment-directories` | `Vec<PathBuf>`            | Comma-separated extra venv dirs (also `PET_ENVIRONMENT_DIRECTORIES`) |
| `-v` / `--verbose`          | bool                      | Enable debug tracing to stderr                                       |
| `--report-missing`          | bool                      | After scan, spawn conda/poetry to find missed environments           |

### Key differences from server mode

| Property                  | Server mode                                                                                  | JSON CLI mode                                                                                            |
| ------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **Lifetime**              | Long-lived process, persists across VS Code sessions                                         | One-shot process, exits after scan                                                                       |
| **Locator chain**         | Created once at startup, reused and configured per `configure` call                          | Created once per invocation, configured from CLI flags                                                   |
| **Configuration**         | Sent as a `configure` RPC request (supports hot reconfiguration)                             | Passed as CLI flags at process start (immutable)                                                         |
| **Output delivery**       | Streams `environment`/`manager` notifications immediately as found                           | Buffers everything, prints one JSON blob at the end                                                      |
| **Deduplication**         | `CacheReporter` per refresh + `GenerationGuardedReporter` for staleness                      | `CacheReporter` deduplicates within the single run                                                       |
| **Missing env discovery** | Background thread after first full refresh per generation                                    | Only if `--report-missing` flag is passed                                                                |
| **Request concurrency**   | Multiple `refresh`/`resolve` requests can overlap; `RefreshCoordinator` serialises refreshes | No concurrency — sequential single scan                                                                  |
| **Resolve during scan**   | VS Code can call `resolve` on incomplete environments as they stream in                      | Results are complete when printed; caller resolves incomplete ones via a second `pet resolve` invocation |
| **Glob expansion**        | Done inside `handle_configure` / `canonicalize_refresh_options`                              | Done inside `create_config` via `expand_glob_patterns`                                                   |

---

## Mode 3: Resolve Mode (`pet resolve <EXE> --json`)

A focused one-shot that identifies and deep-resolves a single Python executable.

### How it works

`resolve_report_stdio()` (in `crates/pet/src/lib.rs`):

1. Builds a minimal `Configuration` with the CWD as the workspace directory (so workspace-type locators like Poetry can match project environments).
2. Creates a full locator chain and calls `resolve_environment()`.
3. `resolve_environment()` (in `crates/pet/src/resolve.rs`):
   - If the path is a directory, searches it for a Python executable first.
   - Runs all locators' `try_from()` in priority order to identify the environment type (same as server-side identification).
   - If identified, **spawns the Python executable** to get authoritative `sys.prefix`, `sys.version`, and architecture.
   - Returns both the `discovered` (filesystem-identified) result and the `resolved` (spawn-confirmed) result.
4. With `--json`: prints the resolved environment as a JSON object, or the literal string `null` if nothing was found.
5. Without `--json`: prints human-readable text + a "Resolve completed in Xms" line.

### Output format

**Success:**

```json
{
  "executable": "/home/user/.venv/bin/python",
  "kind": "Venv",
  "version": "3.12.0",
  "prefix": "/home/user/.venv",
  "arch": "x64",
  "symlinks": ["/home/user/.venv/bin/python", "/home/user/.venv/bin/python3"],
  "manager": null,
  "project": null,
  "displayName": null,
  "name": null,
  "error": null
}
```

**Not found:**

```
null
```

> The literal `null` is valid JSON and is intentional — callers can use `JSON.parse("null") === null` to detect "not found" without a separate error path.

---

## Reporter Stack — How Results Flow

All three modes use the same `Reporter` trait but wire up different implementations:

```
                       ┌─────────────────────────────────────┐
                       │           find_and_report_envs()     │
                       │   (calls reporter.report_* as found) │
                       └──────────────┬──────────────────────┘
                                      │
                         ┌────────────▼────────────┐
                         │       CacheReporter      │  ← deduplication layer
                         │  (drops duplicates by    │    (all modes)
                         │   path/prefix key)       │
                         └────────────┬─────────────┘
                                      │
              ┌───────────────────────┼─────────────────────┐
              │ Server mode           │ JSON CLI mode        │ Resolve mode
              ▼                       ▼                      ▼
 GenerationGuardedReporter    CollectReporter          StdioReporter
   (drops stale-generation    (accumulates into        (prints each
    notifications)             Vec, printed as one      env as found)
              │                JSON blob at end)
              ▼
     JsonRpcReporter
   (send_message("environment", …)
    send_message("manager", …)
    → stdout JSON-RPC notifications)
```

---

## Configuration and Glob Expansion

Both modes support **glob patterns** in directory paths. PET uses the `pet-fs` crate's `expand_glob_patterns()` which handles:

- Standard glob wildcards (`*`, `**`, `?`)
- Brace expansion (`{a,b,c}`)
- Capped at 1024 results to prevent denial-of-service from overly broad patterns

In server mode, glob expansion happens **off the write lock** inside `handle_configure` — the expansion can be slow (filesystem traversal), so it's deliberately done before acquiring the lock to avoid blocking concurrent readers.

In JSON CLI mode, expansion happens inside `create_config()` at startup, before any scanning begins.

---

## The 26 Crates (Modules) Explained

### Core Infrastructure (6 crates)

| Crate                | Purpose                                                                                                                                                                               |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **pet**              | Main binary — CLI entry point, JSON-RPC server, discovery orchestration, locator chain management                                                                                     |
| **pet-core**         | Shared traits and types — the `Locator` trait, `PythonEnvironment` struct, `Reporter` trait, `Configuration`, caching abstractions, telemetry events                                  |
| **pet-fs**           | Filesystem utilities — path normalization (Windows case-insensitive), glob expansion, symlink resolution, tilde/env-var expansion                                                     |
| **pet-python-utils** | Python-specific utilities — spawning Python for info, dual-layer caching (memory + JSON files), version extraction from `pyvenv.cfg` and `patchlevel.h` headers, executable discovery |
| **pet-jsonrpc**      | JSON-RPC 2.0 protocol implementation — message parsing, request/notification routing over stdin/stdout with Content-Length headers                                                    |
| **pet-reporter**     | Reporter implementations — `CacheReporter` (deduplication), `JsonRpcReporter` (streaming to VS Code), `StdioReporter` (console output), `CollectReporter` (tests)                     |

#### pet (Main Binary)

The main entry point providing three modes:

- **`pet find`** — Lists environments in specified directories or workspace. Supports `--json` output, `--kind` filtering, and glob patterns in search paths.
- **`pet resolve <executable>`** — Deep-resolves a single Python executable by spawning it and returning full details.
- **`pet server`** — Starts the JSON-RPC server for continuous communication with VS Code.

Key source files:

- `crates/pet/src/main.rs` — CLI argument parsing via `clap`
- `crates/pet/src/lib.rs` — Library facade, tracing initialization, CLI wrappers
- `crates/pet/src/find.rs` — Multi-threaded discovery coordination with 4 parallel phases
- `crates/pet/src/jsonrpc.rs` — JSON-RPC server with request deduplication, generation-based staleness detection, and atomic missing-env reporting
- `crates/pet/src/locators.rs` — Ordered locator chain creation and unified identification logic
- `crates/pet/src/resolve.rs` — Single-executable resolution by spawning Python and merging results

#### pet-core (Shared Foundation)

Defines the fundamental abstractions used by every other crate:

- **`Locator` trait** — Core abstraction for environment discovery. Methods: `find()` (discovery), `try_from()` (identification), `configure()`, `supported_categories()`.
- **`Reporter` trait** — Async discovery reporting (`report_environment()`, `report_manager()`, `report_telemetry()`). Send + Sync for thread safety.
- **`PythonEnvironment`** — The main result struct with fields for executable, kind, version, prefix, manager, project, arch, symlinks, and error state. Includes a builder pattern for fluent construction.
- **`PythonEnvironmentKind`** — Enum of 21 environment types (Conda, Pixi, Homebrew, Pyenv, GlobalPaths, etc.).
- **`EnvManager`** — Represents discovered managers (Conda, Mamba, Pipenv, Poetry, Pyenv).
- **`Configuration`** — Runtime configuration passed to locators (workspace directories, executables, cache directory, tool paths).
- **`LocatorCache<K, V>`** — Thread-safe HashMap wrapper with RwLock and double-checked locking for concurrent read-heavy workloads.
- **`PyVenvCfg`** — Parser for `pyvenv.cfg` files to extract version, prompt, and environment metadata.
- **`EnvironmentApi`** — OS abstraction (home directory, PATH, env vars) with platform-specific implementations.
- **Telemetry types** — `RefreshPerformance`, `InaccuratePythonEnvironmentInfo`, `MissingCondaEnvironments`, `MissingPoetryEnvironments`.

#### pet-fs (Filesystem Layer)

Low-level path manipulation used throughout the project:

- `norm_case()` — Windows: normalizes case via `GetLongPathNameW` without resolving junctions. Unix: no-op.
- `expand_glob_patterns()` — Brace expansion + glob matching (capped at 1024 expansions to prevent DOS).
- `resolve_symlink()` — Filtered symlink resolution for Python/Conda executables only.
- `expand_path()` — Expands `~` and environment variables (`${HOME}`, `${USERNAME}`).
- `strip_trailing_separator()` — Removes trailing path separators while preserving roots.

#### pet-python-utils (Python Utilities)

High-level utilities for resolving and caching Python environment information:

- **`ResolvedPythonEnv`** — Represents a fully resolved Python environment (executable, prefix, version, architecture, symlinks). Created by spawning `python -c` with JSON output parsing.
- **Dual-layer caching** — In-memory `Arc<Mutex<>>` + JSON file backing store with SHA256 hash keys and mtime/ctime validation.
- **Version extraction** — From `pyvenv.cfg`, `patchlevel.h` header files, symlink creator tracing, and mtime heuristics.
- **Executable discovery** — `find_executable()`, `find_executables()`, `is_python_executable_name()`, broken symlink detection.
- **Path filtering** — `should_search_for_environments_in_path()` excludes 30+ directories (node_modules, .git, **pycache**, etc.).

#### pet-jsonrpc (Protocol Layer)

JSON-RPC 2.0 server implementation:

- LSP-style Content-Length header protocol over stdin/stdout
- Handler registry for requests (with ID, expects response) and notifications (no ID)
- `send_message()`, `send_reply()`, `send_error()` for outbound communication
- Infinite server loop reading and routing messages

#### pet-reporter (Reporting Layer)

Multiple `Reporter` trait implementations:

- **`CacheReporter`** — Wraps any reporter with deduplication (tracks reported managers/environments by path).
- **`JsonRpcReporter`** — Sends discoveries as JSON-RPC notifications. Supports kind-based filtering.
- **`StdioReporter`** — Human-readable console output with statistics (used by CLI `find` command).
- **`CollectReporter`** — Accumulates results in vectors for testing.

---

### Package Manager Locators (5 crates)

#### pet-conda

Discovers **Conda/Miniconda/Miniforge/Micromamba** environments.

**Discovery Strategy:**

1. Reads `~/.conda/environments.txt` for known environment paths
2. Parses `.condarc` YAML files from 15+ system/user locations for `envs_dirs`
3. Scans hardcoded known locations (platform-specific)
4. For each conda install directory, enumerates `envs/` subdirectories

**Key Techniques:**

- Extracts Python version from `conda-meta/python-*.json` package files (no spawning)
- Traces conda installation from environment's `conda-meta/history` file (`# cmd:` lines)
- Detects Mamba/Micromamba managers alongside Conda
- Multi-threaded scanning with `rayon` for parallel environment processing
- WSL-aware: filters out incompatible `/mnt/<drive>/` paths on Linux subsystem
- Telemetry reports missing environments (found by spawning conda but not by filesystem parsing)

**Files:** `lib.rs`, `conda_info.rs`, `conda_rc.rs`, `env_variables.rs`, `environment_locations.rs`, `environments.rs`, `manager.rs`, `package.rs`, `telemetry.rs`, `utils.rs`

#### pet-pyenv

Discovers **PyEnv** (Unix) and **PyEnv-win** (Windows) managed Python versions.

**Discovery Strategy:**

1. Locates pyenv root via `PYENV_ROOT`/`PYENV` env vars or `~/.pyenv`
2. Scans all subdirectories in `versions/`
3. Distinguishes: regular installs vs. pyenv-virtualenv environments vs. conda-in-pyenv

**Key Techniques:**

- Extracts version from folder names using 4 regex patterns (stable, dev, beta, win32)
- Falls back to `patchlevel.h` header file parsing
- Detects `-win32` suffix for x86 architecture
- Delegates conda environments to the conda locator
- Caches manager info with self-hydrating cache pattern

**Files:** `lib.rs`, `manager.rs`, `environments.rs`, `environment_locations.rs`, `env_variables.rs`

#### pet-poetry

Discovers **Poetry** project environments.

**Discovery Strategy:**

1. Scans workspace directories for `pyproject.toml` files
2. Generates project hash matching Poetry's algorithm: `SHA256(normalized_path)` → base64-URL, first 8 chars
3. Lists environments from Poetry's `virtualenvs` cache directory
4. Filters by hash prefix match or in-project `.venv`

**Key Techniques:**

- Reproduces Poetry's exact naming convention: `{sanitized-name}-{8-char-hash}-py{version}`
- Config priority cascade: local `poetry.toml` → env vars → global `config.toml`
- Fallback: spawns `poetry env list --full-path` for completeness
- Telemetry tracks discrepancies between file-based and spawn-based discovery

**Files:** `lib.rs`, `manager.rs`, `config.rs`, `environment.rs`, `environment_locations.rs`, `environment_locations_spawn.rs`, `pyproject_toml.rs`, `env_variables.rs`, `telemetry.rs`

#### pet-pipenv

Discovers **Pipenv** project environments.

**Discovery Strategy — Three-Tier Fallback:**

1. **Centralized directory detection** — Checks if prefix is under a known virtualenv directory with `.project` file
2. **Naming pattern fallback** — Validates directory name matches `{name}-{8-char-hash}` regex (handles corrupted `.project`)
3. **In-project detection** — Walks up from executable looking for `Pipfile` in parent directory

**Key Techniques:**

- Searches 6+ centralized virtualenv directories (WORKON_HOME, XDG_DATA_HOME, ~/.virtualenvs, etc.)
- Reads `.project` file for project directory linking
- Discovers Pipenv manager executable via PATH, pipx, AppData locations
- Robust to deleted projects — still identifies as pipenv even if Pipfile is gone

**Files:** `lib.rs`, `manager.rs`, `env_variables.rs`

#### pet-pixi

Identifies **Pixi** package manager environments.

**Identification Only (no active discovery):**

- Detects `conda-meta/pixi` marker file in environment prefix
- Reuses `CondaPackageInfo` to extract Python version from conda metadata
- Minimal crate (~100 LOC) — Pixi environments are typically found during workspace scanning

**Files:** `lib.rs`

---

### Modern Tool Locators (1 crate)

#### pet-uv

Discovers **UV**-managed Python installations and workspace environments.

**Dual Environment Types:**

- **`Uv`** — Individual project environments or globally-managed Python installs
- **`UvWorkspace`** — Multi-project workspace environments with shared `.venv`

**Discovery Strategy:**

1. Scans `{uv_install_dir}` for managed Python versions (dir pattern: `cpython-X.Y.Z-os-arch-libc`)
2. Identifies virtual environments via `pyvenv.cfg` with `uv`, `version_info`, and `prompt` fields
3. Validates workspace membership using glob pattern matching against `pyproject.toml[tool.uv.workspace]`

**Key Techniques:**

- Skips junction/symlink directories (minor-version aliases) to avoid duplicates
- Workspace member validation: evaluates `members` and `exclude` glob patterns with `require_literal_separator`
- Platform-aware install directory: `%APPDATA%/uv/python` (Windows), `$XDG_DATA_HOME/uv/python` (Unix)

**Files:** `lib.rs`

---

### Virtual Environment Locators (4 crates)

#### pet-venv

Identifies Python `venv` module environments.

- Detects `pyvenv.cfg` file at environment root
- Handles broken symlinks (reports error state) and missing executables
- No active discovery — relies on workspace/PATH scanning to find candidates
- Extracts version and prompt from `pyvenv.cfg`

#### pet-virtualenv

Identifies legacy `virtualenv` package environments.

- Detects activation scripts (`activate`, `activate.bat`, `activate.ps1`, `activate.fish`) in `bin/`/`Scripts/`
- Excludes system paths (`/bin`, `/usr/bin`, `/usr/local/bin`) to prevent false positives
- Version extraction via symlink creator tracing

#### pet-virtualenvwrapper

Identifies `virtualenvwrapper`-managed environments.

- Checks if environment is under `WORKON_HOME` directory (default: `~/.virtualenvs`)
- Reads `.project` file for project directory linking
- Platform-specific defaults: `%USERPROFILE%\Envs` (Windows), `$HOME/.virtualenvs` (Unix)
- Canonicalizes paths to handle symlinked WORKON_HOME directories

#### pet-global-virtualenvs

Aggregator that discovers virtual environments across 10+ well-known locations.

- Searches: `WORKON_HOME`, `XDG_DATA_HOME/virtualenvs`, `~/envs`, `~/.direnv`, `~/.venvs`, `~/.virtualenvs`, `~/.local/share/virtualenvs`, `VIRTUAL_ENV`
- Filters out conda environments (checks for `conda-meta` directory)
- Returns deduplicated, sorted list of discovered paths

---

### Platform-Specific Locators (6 crates)

#### pet-homebrew (macOS/Linux)

Discovers Homebrew-installed Python.

- Scans `/opt/homebrew/bin` (Apple Silicon), `/usr/local/bin` (Intel), `/home/linuxbrew/.linuxbrew/bin` (Linux)
- Resolves through Cellar symlinks to find real executable location
- Builds comprehensive symlink lists across Framework, Cellar, and bin directories
- Verifies all candidate symlinks actually resolve to the target executable

#### pet-mac-commandlinetools (macOS)

Discovers Apple Command Line Tools Python.

- Checks `/Library/Developer/CommandLineTools/usr/bin` and Framework directories
- Resolves symlink chains from `/usr/bin/python3` → CLT Python
- Extracts version from `patchlevel.h` headers or spawns Python as fallback

#### pet-mac-python-org (macOS)

Discovers python.org installer Python.

- Scans `/Library/Frameworks/Python.framework/Versions/`
- Handles `Current` symlink directory (skips during enumeration)
- Collects symlinks from `/usr/local/bin` and Framework directories

#### pet-mac-xcode (macOS)

Discovers Xcode-bundled Python.

- Identifies executables under `/Applications/Xcode*.app/Contents/Developer/`
- Handles multiple Xcode installations with different version suffixes
- No active discovery — assumes Xcode Python is accessed via `/usr/bin/python3`

#### pet-linux-global-python (Linux)

Discovers system Python installations.

- Searches `/bin`, `/usr/bin`, `/usr/local/bin` with canonicalization
- **Requires spawning Python** to get resolved info (unlike most locators)
- Tracks symlinks within the same directory to avoid duplicates
- Caches discovered environments to prevent reprocessing

#### pet-windows-registry (Windows)

Discovers registry-registered Python.

- Reads `HKLM\Software\Python` and `HKCU\Software\Python` hierarchies
- Extracts InstallPath, ExecutablePath, Version, SysArchitecture, DisplayName
- Filters out Windows Store entries and delegates conda environments to conda locator

### Windows-Only Locators (2 crates)

#### pet-windows-store (Windows)

Discovers Microsoft Store Python.

- Scans `%USERPROFILE%\AppData\Local\Microsoft\WindowsApps` for `PythonSoftwareFoundation.Python.*` directories
- Cross-references AppModel registry for display names and package locations
- Handles ambiguous `python.exe`/`python3.exe` symlinks (only one version gets them if multiple installed)

#### pet-winpython (Windows)

Discovers WinPython portable distributions.

- Detects `.winpython` or `winpython.ini` marker files
- Validates directory naming pattern (`WPy64-31300`, `WPy32-3900`)
- Searches user desktops, downloads, documents, and drive roots (C:, D:, E:)
- Extracts version from python folder names (`python-3.13.0.amd64`)

---

### Utility Crates (2 crates)

#### pet-env-var-path

Processes the PATH environment variable for Python discovery.

- Normalizes paths: Unix resolves symlinks (merged-usr: `/bin` → `/usr/bin`), Windows normalizes case without resolving junctions (preserves Scoop paths)
- Filters out Windows Store `WindowsApps` paths (already handled by dedicated locator)
- Deduplicates via HashSet

#### pet-telemetry

Post-discovery verification and accuracy reporting.

- Compares discovered environment info against resolved (spawned) Python data
- Validates 5 fields: executable, symlinks, prefix, architecture, version
- Canonicalizes paths to handle venv symlinks and junctions
- Reports `InaccuratePythonEnvironmentInfo` events for telemetry

---

## The JSON-RPC Protocol (Server Mode)

The communication between VS Code and PET in server mode follows this flow:

> **Note:** This section describes the server-mode (`pet server`) protocol only. For one-shot JSON output or single-environment resolution, see the [Mode 2: JSON CLI Mode](#mode-2-json-cli-mode-pet-find---json) and [Mode 3: Resolve Mode](#mode-3-resolve-mode-pet-resolve-exe---json) sections above.

### Requests (Client → Server)

1. **`configure`** (must be first) — Sets workspace directories, known tool paths (conda, pipenv, poetry), environment directories, and cache directory. Supports glob patterns. Increments the internal generation counter; any in-progress refresh with an older generation will have its notifications silently dropped.

2. **`refresh`** — Triggers environment discovery. Can be scoped:
   - By `searchKind` — Filter to a specific environment type (e.g., Conda only). Workspace directories are still used so workspace-local environments are found.
   - By `searchPaths` — Search only specific directories/executables with glob support. Replaces the configured workspace directories for this refresh only.
   - No options — Full scan using all configured workspace and environment directories.

3. **`resolve`** — Deep-resolves a single Python executable by spawning it. Caches results to disk. Can run concurrently with `refresh`.

4. **`find`** — Identifies environments in a single specific path using the long-lived locator chain. Returns a synchronous array (no streaming). Lighter-weight than a full `refresh`.

5. **`clear`** — Clears the on-disk cache directory.

6. **`condaInfo`** — Spawns conda to gather telemetry information.

### Notifications (Server → Client)

These are sent as environments are discovered _during_ a `refresh`, before the final `result` reply:

- **`environment`** — A discovered Python environment. Streamed one at a time as found. Contains the same fields as the `pet find --json` output.
- **`manager`** — A discovered environment manager (Conda, Poetry, PyEnv, etc.)
- **`telemetry`** — Internal performance and accuracy events.
- **`log`** — Log messages (info, warning, error, debug, trace).

### Refresh Deduplication

The server has a `RefreshCoordinator` that prevents redundant work:

- **Identical concurrent requests** (same options + same configuration generation) join the same discovery run — one scan, all callers get the result.
- **Different requests** are serialised via a condition variable (`Condvar`): the second request waits until the first finishes, then runs its own scan.
- A **generation counter** on the configuration ensures that if `configure` is called while a scan runs, the scan's notifications are dropped and VS Code only sees results matching the new configuration.
- A `GenerationGuardedReporter` wraps the real reporter and checks the generation on every `report_environment` / `report_manager` call.

---

## Key Design Principles

1. **No Process Spawning** — PET reads filesystem metadata (config files, `pyvenv.cfg`, `conda-meta/*.json`, header files) instead of running `python --version`. Only falls back to spawning as a last resort.

2. **Report Immediately** — Results stream to VS Code as found, not batched at the end. The `Reporter` trait decouples discovery from delivery.

3. **Complete Information in One Pass** — Each locator gathers all available details (version, prefix, manager, symlinks) in a single filesystem scan rather than incrementally.

4. **Locator Priority Order** — More specific locators run first (e.g., Windows Store before Windows Registry, Poetry before generic Venv). First match wins via short-circuit evaluation.

5. **Thread Safety** — All locators, reporters, and caches use `Arc<Mutex<>>` / `Arc<RwLock<>>` for safe concurrent access across discovery threads. The `Locator` trait uses `&self` (not `&mut self`) with interior mutability to enable sharing via `Arc<dyn Locator>`.

6. **Cross-Platform** — Conditional compilation (`#[cfg(windows)]`, `#[cfg(unix)]`, `#[cfg(target_os = "macos")]`) handles platform differences throughout.

7. **Symlink Preservation** — User-facing paths are preserved as-is (not resolved to canonical form). The shortest executable path is selected for user-friendliness.

---

## Build, Test, and CI/CD

### Building

```bash
# Standard build
cargo build

# Release build (optimized: LTO, single codegen unit, opt-level 3)
cargo build --release

# Run JSON-RPC server
./target/debug/pet server
```

### Testing

```bash
# Run all tests
cargo test --all

# Run with CI feature flags
cargo test --features ci
cargo test --features ci-poetry-global
cargo test --features ci-jupyter-container
cargo test --features ci-homebrew-container

# Run a specific test
cargo test <TESTNAME>

# Run tests for a specific package
cargo test -p pet-conda
```

### Required Before Committing

```bash
# Format all code
cargo fmt --all

# Run clippy with warnings as errors
cargo clippy --all -- -D warnings
```

### CI Pipelines (Azure DevOps)

| Pipeline            | Trigger                                  | Signing         | Purpose                                            |
| ------------------- | ---------------------------------------- | --------------- | -------------------------------------------------- |
| **playground.yml**  | Manual                                   | No              | Ad-hoc builds for experimentation                  |
| **pre-release.yml** | Every commit to `main` + weekly schedule | Yes (Microsoft) | Nightly builds with version suffix `dev.{buildId}` |
| **stable.yml**      | Manual from `release/*` branches         | Yes (Microsoft) | Production releases                                |

All pipelines build for **8 platforms**: Linux x64/ARM64/ARMv7, macOS x64/ARM64, Windows x64/ARM64.

---

## Test Strategy

### 6-Layer Verification Pattern (ci_test.rs)

The primary integration test validates every discovered environment through six independent methods:

1. **Spawn Python** → Verify `sys.prefix` and `sys.version` match discovery
2. **`locator.try_from(executable)`** → Same info retrieved without full scan
3. **Symlink identification** → Known symlinks correctly identify the environment
4. **`resolve()` method** → Spawned details consistent with discovery
5. **JSON-RPC `find()`** → JSON output consistent
6. **Field-by-field comparison** → Version, prefix, architecture, manager all match

### Feature-Gated Container Tests

Different test suites run in specialized CI environments:

- `ci` — General CI runner (Windows, Linux, macOS)
- `ci-homebrew-container` — Linuxbrew container
- `ci-jupyter-container` — Codespaces Jupyter environment
- `ci-poetry-*` — Poetry configurations (global, project, custom)
- `ci-perf` — Performance benchmarks

### Performance Testing (e2e_performance.rs)

Measures P50/P95/P99 percentiles across 10 iterations for:

- Server startup (spawn + configure)
- Full machine refresh
- Workspace-scoped refresh
- Kind-specific refresh
- Cold vs. warm resolution (cache effectiveness)
- Concurrent resolve performance

---

## Data Flow Summary

```
Configuration (from VS Code)
        │
        ▼
┌─ Locator Chain ──────────────────────────────┐
│                                              │
│  For each locator (in priority order):       │
│    find() → scans known filesystem locations │
│    try_from() → identifies individual envs   │
│                                              │
│  Parallel phases:                            │
│    Phase 1: Locator-specific discovery       │
│    Phase 2: PATH variable scanning           │
│    Phase 3: Global virtualenv directories    │
│    Phase 4: Workspace recursive search       │
│                                              │
└──────────────┬───────────────────────────────┘
               │
               ▼
        Reporter (streaming)
               │
    ┌──────────┼──────────┐
    │          │          │
    ▼          ▼          ▼
 JSON-RPC   Console   Collector
 (VS Code)  (CLI)     (Tests)
```

---

## Crate Dependency Graph

```
pet-fs (standalone)
  └─→ pet-python-utils (path normalization, symlink resolution)
  └─→ pet-env-var-path (PATH processing)
  └─→ pet-global-virtualenvs (path expansion)

pet-core (standalone)
  └─→ All locator crates (Locator trait, PythonEnvironment, Reporter)

pet-jsonrpc (standalone)
  └─→ pet-reporter (JSON-RPC notification sending)

pet-conda
  └─→ pet-pyenv (conda-in-pyenv delegation)
  └─→ pet-pixi (conda metadata reuse)
  └─→ pet-windows-registry (conda env filtering)

pet-virtualenv
  └─→ pet-venv (virtualenv detection reuse)
  └─→ pet-virtualenvwrapper (is_virtualenv check)
  └─→ pet-pipenv (virtualenv validation)

pet (main binary)
  └─→ All crates (orchestration)
```

