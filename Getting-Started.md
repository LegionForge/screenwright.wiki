# Getting Started

## Install

```bash
pip install screenwright
playwright install chromium
```

Or use the bundled scripts for an isolated (pipx-based) install/uninstall/upgrade:

```bash
curl -fsSL https://raw.githubusercontent.com/LegionForge/screenwright/main/scripts/install.sh | bash
```

(Read the script first if you're wary of curl-pipe-bash — it's short and does exactly three
things: `pipx install screenwright`, `playwright install chromium`, and an ffmpeg PATH check.)

## Vision model (optional)

Screenwright can auto-describe every screenshot. The base install has no vision provider SDK —
pick one as an extra (calling `describe()` without the matching extra installed raises a clear
`ImportError` telling you which one to add):

```bash
pip install "screenwright[anthropic]"   # + export ANTHROPIC_API_KEY=...  (Claude Haiku, cloud)
pip install "screenwright[openai]"      # + export OPENAI_API_KEY=...     (GPT-4o-mini, cloud)
pip install "screenwright[ollama]"      # + ollama pull moondream          (fully local, no key)
pip install "screenwright[vision]"      # all three
```

See **[Vision Providers](Vision-Providers)** for the tradeoffs.

## Your first flow

Create `basic.toml`:

```toml
[screenwright]
output_dir = "docs/screenshots"
base_url   = "https://example.com"

[[flows]]
name = "homepage"

  [[flows.steps]]
  action = "navigate"
  url    = "/"

  [[flows.steps]]
  action = "capture"
  name   = "homepage-full"
```

```bash
screenwright run basic.toml
```

Output lands in `docs/screenshots/homepage/` — a PNG, a JSON metadata sidecar (if vision is
enabled), and an `index.md`, plus a root `README.md` indexing every flow.

Run multiple flows concurrently instead of one at a time (default `--concurrency 1` is today's
sequential behavior — opt in explicitly):

```bash
screenwright run flow.toml --concurrency 4
```

Each flow launches its own browser, so raise this cautiously.

Fail the run (exit 1) if any screenshot's bytes changed since the last run in the same output
directory — an exact SHA256 diff, useful as a CI gate:

```bash
screenwright run flow.toml --check
```

Pairs with the `animations`/`mask` [deterministic-capture](Flow-Reference#deterministic-captures)
options — `--check` has no pixel tolerance, so fix residual page non-determinism there rather
than expecting it here. A first run with no prior output reports every capture as changed; that's
expected, not an error.

`run` also exits `1` if any flow stops mid-way (a bad selector, a navigation failure that didn't
clear on retry, etc.) — captures from before the failure are still written, but the exit code
reflects that something went wrong, which is what a CI pre-flight check actually gates on.

Check a config for errors without running it (no browser launched, works offline):

```bash
screenwright validate flow.toml
```

Catches TOML syntax errors and schema violations (bad step fields, path-traversal names,
duplicate flow/capture/variant names, `secret = true` without an `${ENV_VAR}` value) in under a
second — `run`
and `flows` report the same kind of clean error too, rather than a raw Python traceback, if a
config is invalid.

Check the installed version:

```bash
screenwright --version
```

## CLI vs MCP

- **CLI** (`screenwright run/flows/validate`) — for scripted, repeatable capture: CI, a Makefile
  target, a pre-release doc-refresh step. Deterministic, no agent/LLM involved at run time.
- **MCP server** (`screenwright-mcp`) — for an AI agent (Claude Code, Codex CLI, VS Code, etc.)
  to drive capture interactively mid-session, or to author/execute flows on your behalf. See
  **[MCP Client Setup](MCP-Client-Setup)**.

Common pattern: explore a new capture with an agent driving the MCP server interactively, then
once you like what it captured, write it down as a TOML flow so it's cheap and deterministic
from then on.

## Next

- **[Flow Reference](Flow-Reference)** for every step type (including `check`/`select` for
  checkbox/dropdown states, and `record`/`record_mp4` for video)
- **[Architecture](Architecture)** if you want to understand or extend the codebase
