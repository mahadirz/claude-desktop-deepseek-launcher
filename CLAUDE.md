# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project does

A launcher that puts Claude Desktop into Cowork 3P (third-party gateway) mode backed by the DeepSeek Cloud API. It writes Claude Desktop's 3P profile JSON files, starts a small local HTTP compatibility proxy on `127.0.0.1:17631`, and opens/restarts Claude Desktop. No third-party Python dependencies.

The proxy exists because Claude Desktop sends Anthropic-shaped requests that DeepSeek's Anthropic-compatible endpoint validates more strictly: it normalizes `user_id`/`userid` values and rewrites Claude route model names to DeepSeek upstream model names.

Status: experimental. Claude Desktop's Cowork 3P profile format is not a stable public API and can break on Claude Desktop updates. macOS is the tested platform; Windows and Linux paths are implemented but less tested. Linux expects the `claude-desktop` binary on `PATH` and XDG config dirs (`~/.config/Claude`, `~/.config/Claude-3p`, honoring `$XDG_CONFIG_HOME`).

## Commands

```bash
# Configure and launch Claude Desktop pointed at DeepSeek
export DEEPSEEK_API_KEY="sk-..."
python3 launch_claude_desktop_deepseek.py --yes

# Write config without opening/restarting Claude Desktop
python3 launch_claude_desktop_deepseek.py --api-key "sk-..." --no-launch

# Preview all target writes without touching any files
python3 launch_claude_desktop_deepseek.py --api-key "sk-..." --dry-run

# Restore Claude Desktop to normal 1P mode
python3 launch_claude_desktop_deepseek.py --restore --yes

# Custom model labels -> DeepSeek upstream models
python3 launch_claude_desktop_deepseek.py --api-key "sk-..." \
  --model-map "Claude Mythos Flash=deepseek-v4-flash" \
  --model-map "Claude Mythos=deepseek-v4-pro" --yes

# Run the installed package entry point
claude-deepseek-launcher --yes

# Run the package without installing
PYTHONPATH=src python3 -m claude_deepseek_launcher --yes
```

Check and tests (stdlib only, no deps to install):

```bash
python3 -m compileall launch_claude_desktop_deepseek.py src tests
PYTHONPATH=src python3 -m unittest discover -s tests
```

Run a single test:

```bash
PYTHONPATH=src python3 -m unittest tests.test_launcher.LauncherHelpersTest.test_rewrite_model_routes_maps_claude_routes_to_deepseek
```

CI (`.github/workflows/ci.yml`) runs exactly those two commands on macOS/Windows/Ubuntu against Python 3.10–3.12.

## Architecture

### Two identical entry points — edit both

The codebase is duplicated deliberately for zero-dependency use:

- `launch_claude_desktop_deepseek.py` — the standalone single-file launcher in the repo root
- `src/claude_deepseek_launcher/__main__.py` — the packaged version, imported as `claude_deepseek_launcher.__main__`

They are currently byte-for-byte identical (`diff` them to confirm). **Any logic change must be applied to both files.** Tests import from the package version only, so `launch_claude_desktop_deepseek.py` can drift out of sync and CI won't catch it.

### Main flow (`main()`)

1. Argparse; the hidden `--serve-proxy` flag runs only the proxy server and exits (this is how the proxy spawns itself as a subprocess).
2. `config_roots()` resolves the two Claude app-data roots — the normal `Claude/` dir and the `Claude-3p/` third-party dir (macOS `~/Library/Application Support/...`, Windows `%LOCALAPPDATA%\...`).
3. Unless `--restore`, it: starts the proxy (or reuses a running one), sets `deploymentMode: "3p"` on both roots' `claude_desktop_config.json`, enables Cowork auto-mode + managed MCP servers, and writes the gateway profile.
4. `--restore` reverts all of the above to `"1p"` and strips the gateway fields.

`write_json()` never clobbers: it copies the existing file to a timestamped `.bak` first and writes via a temp-file rename. `--dry-run` short-circuits every write to a print.

### The 3P profile it writes

Under `Claude-3p/configLibrary/`:

- `_meta.json` — the profile registry; the launcher sets `appliedId` to the DeepSeek profile and appends/removes its `entries` entry.
- `00000000-0000-4000-8000-00000000d335.json` (the `PROFILE_ID` / `ORG_UUID` constant) — the profile body with `inferenceProvider: "gateway"`, `inferenceGatewayBaseUrl` (pointing at the local proxy by default), `inferenceGatewayApiKey` (the raw DeepSeek key — treated as secret-bearing local state), `inferenceModels`, `autoModeEnabled`, `disableDeploymentModeChooser`.

`apply_cowork_auto_mode_config()` also mirrors existing `mcpServers` into `managedMcpServers` with a `toolPolicy` derived from each server's `alwaysAllow` list (chrome-devtools gets a default allow-list when none is set).

### The proxy (`DeepSeekProxyHandler`)

A stdlib `ThreadingHTTPServer` (via `--serve-proxy`) with three endpoints:

- `GET|HEAD /v1/models` — answered locally from the persisted route map; advertises the Claude route names so Claude Desktop accepts them.
- `POST /v1/messages/count_tokens` — answered locally with a rough `estimate_input_tokens()` heuristic (no real tokenizer).
- `POST /v1/messages` — the real path: sanitize `user_id`/`userid`, rewrite model names, forward to `https://api.deepseek.com/anthropic/v1/messages`, stream the SSE response through unchanged. Credential comes from the incoming `Authorization`/`x-api-key` header, normalized to `Bearer sk-...`.

Proxy process management lives in the launcher process: `start_proxy`/`stop_proxy` spawn/kill `sys.executable ... --serve-proxy`, tracking PID in `proxy.pid` and logs in `proxy.log`, both under `state_dir()` (`Claude-3p/deepseek-launcher/`). `start_proxy` probes `/v1/models` to detect an already-running proxy before spawning.

### The two-layer model scheme

Claude Desktop requires valid Anthropic route names internally, so three distinct names are in play:

1. **Route name** — what Claude Desktop uses (e.g. `claude-sonnet-4-5`, `anthropic/claude-sonnet-4-5`). Must look Anthropic.
2. **Display label** — what the user sees in the picker, via `labelOverride` (e.g. "Claude Mythos Flash"). Only used for display.
3. **Upstream model** — what actually goes to DeepSeek (e.g. `deepseek-v4-flash`).

The route→upstream map is persisted to `state_dir()/model-routes.json` (`write_route_model_map`); the proxy's `rewrite_model_routes_with_map()` reads it on each request, with `DEFAULT_ROUTE_MODEL_MAP` as fallback. Defaults live in the module constants at the top of the file. `canonical_route_model()` strips `anthropic/` and `[1m]` suffixes before lookup.

**Gotcha:** if Claude Desktop rejects a configured model as "not an Anthropic model", rerun the launcher — newer Claude Desktop versions require `inferenceModels` to carry real route names; the proxy maps them to DeepSeek upstream at request time. The model-routes.json + proxy restart happen only when the launcher reruns, not on the discovery handshake.

### OS behavior

Every OS-touching helper branches on `platform.system()`: `config_roots`/`mac_paths`/`windows_paths`/`linux_paths`, `claude_app_exists` (binary on PATH), `is_claude_running`, `quit_claude` (AppleScript / PowerShell `CloseMainWindow` / `wmctrl -c`), `open_claude`. Anything non-darwin/non-windows/non-linux raises `LaunchError`.

On Linux: config roots come from `$XDG_CONFIG_HOME` (default `~/.config`), Claude is detected as the `claude-desktop` process via `pgrep -x`, quit prefers `wmctrl -c "Claude"` with a `pkill -TERM` fallback, and `open_claude` spawns the `claude-desktop` binary detached.

## Conventions worth keeping

- Pure stdlib; `dependencies = []` in `pyproject.toml`. Don't add third-party deps.
- All user-facing failures raise `LaunchError`, caught at the module bottom and printed as `error: ...` with exit code 1.
- JSON file I/O goes through `read_json`/`write_json` (backup + atomic rename), not raw `pathlib` writes.
- Python 3.10+ (`from __future__ import annotations`).
