# Contributing to mcp-server-git-history

Thanks for helping. New read-only tools, better output for agents, and docs fixes are all welcome. The [good first issues](https://github.com/metraflaxtech-png/mcp-server-git-history/labels/good%20first%20issue) are a concrete starting point.

## Quick start

```bash
git clone https://github.com/metraflaxtech-png/mcp-server-git-history.git
cd mcp-server-git-history
python3 -m pip install -e ".[dev]"
python3 -m pytest
mcp-server-git-history call hot_files '{"top": 5}'
```

Python 3.10+ and git 2.30+ are required. There are **no runtime Python dependencies**; please keep it that way.

## Project layout

```
src/git_history/git.py      # Repo: validated, read-only wrappers around the git CLI (pure-ish, returns data)
src/git_history/server.py   # MCP JSON-RPC over stdio + tool schemas + text formatting
src/git_history/cli.py      # `serve` and `call` commands
tests/conftest.py           # builds a small throwaway repo with known history (2 authors, a rename)
```

## Ground rules

- **Read-only, always.** No tool may run a git command that writes (commit, checkout, reset, fetch, gc, config, ...).
- **No shell.** Build argument lists; never `shell=True`.
- User-supplied revisions go through `Repo.ref()` and paths through `Repo.path()`. Pass free-text filters as a single `--flag=value` argument.
- Disable anything that can run external programs (`--no-ext-diff`, `--no-textconv`, `core.fsmonitor=false`).
- Every tool parameter needs a `description` (CI-style check: `llm-tool-schema-lint --strict --mcp "mcp-server-git-history serve"`).
- Expected failures return an `isError` result; never print to stdout outside the protocol.
- Add tests against the fixture repo in `tests/conftest.py`; extend the fixture if you need more history.

Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).
