# Antigravity CLI (`agy`) Reference & Cheat Sheet (v1.6.3)

Single authoritative reference for `agy` flags, subcommands, `--settings` keys, models, sandbox/admin rules, environment variables, exit codes, and Gemini CLI migration. For the host-agent execution contract, quota decision table, and core copy-pasteable delegation recipes, see [../SKILL.md](../SKILL.md) and [delegation_playbook.md](delegation_playbook.md).

## Contents

- [Command-Line Flags](#command-line-flags)
- [Subcommands](#subcommands)
- [Ephemeral `--settings` Schema & Enums](#ephemeral---settings-schema--enums)
- [Models & Reasoning Effort](#models--reasoning-effort)
- [Security, Sandbox, Auto Mode & Admin Controls](#security-sandbox-auto-mode--admin-controls)
- [Environment Variables](#environment-variables)
- [Exit Codes & Headless Failure Semantics](#exit-codes--headless-failure-semantics)
- [Gemini CLI to Antigravity CLI Migration](#gemini-cli-to-antigravity-cli-migration)

---

## Command-Line Flags

Usage: `agy [flags] [prompt]`

### Headless, Output & Streaming

| Flag | Short | Description |
| :--- | :--- | :--- |
| `--print <prompt>` | `-p`, `--prompt` | Run a single prompt non-interactively and print the response. **Takes a string argument**; use `--print='...'` for dash-prefixed text and never write bare `-p --<flag>`. |
| `--output-format <fmt>` | | Print mode output format: `text` (default), `json`, or `stream-json` (NDJSON events). Invalid values silently fall back to `text`. |
| `--input-format <fmt>` | | Print mode input format: `text` (default) or `stream-json` (reads one `{"event":"user","message":{"content":"..."}}` NDJSON line per turn from stdin; `content` accepts a string or `[{"type":"text","text":"..."}]`; requires `--output-format stream-json`; unrecognized `event` names log a warning and skip; `control_request`/`control_response` and CLI-answered slash commands like `/usage` exit `2`). |
| `--json-schema <schema>` | | Inline JSON schema string, `.json` file path, or primitive type (`string`, `number`, `integer`, `boolean`) to enforce structured output. Requires `--output-format json` or `stream-json` (else exit `1`). |
| `--print-timeout <dur>` | | Optional wall-clock limit for print mode (default `0s` = unlimited, waits for background tasks). Exits `3` if terminating active background tasks, or `0` with `finished_reason: "print_timeout"` mid-turn. |
| `--disable-slash-commands` | | Send leading `/` prompts as literal text in print mode instead of expanding slash commands or skills. |

### Model, Effort & Agent

| Flag | Short | Description |
| :--- | :--- | :--- |
| `--model <slug>` | | Model slug for the session (list available slugs with `agy models`). Base names work without `--effort`. Unknown models fail loudly in `-p` (exit `1`). |
| `--effort <level>` | | Reasoning effort: `low`, `medium`, `high`, `xhigh`, `max`. `--help` lists the enum as `none\|low\|medium\|high\|xhigh\|max`, but per-model availability governs (`none` is rejected for Gemini 4 Neon). A base model name without `--effort` uses the family server-configured default effort (`v1.5.31`). Fails fast with exit `1` if the selected model or sign-in does not offer `<level>`. |
| `--agent <name>` | | Custom Markdown or built-in agent for the session. Unknown name exits `1` in print mode. |

### Permissions, Mode & Workspace Scope

| Flag | Short | Description |
| :--- | :--- | :--- |
| `--settings <json\|path>` | | Session-only `settings.json` overrides (never saved to disk; requires `agy` v1.5.7+). Values starting with `{` parse as inline JSON; other values load from a file path. |
| `--mode <mode>` | | Execution mode: `accept-edits`, `auto`, or `plan`. Unconfigured sessions default to `auto` where available (prints fallback reason if sandbox is unavailable). `--mode default` is invalid (warns and continues with default mode). |
| `--add-dir <path>` | | Add a directory to workspace scope (repeatable). Always pass in automation; `cd` alone does not add a directory to workspace scope. Relative and `~`-prefixed paths resolve against the launch CWD with warnings for missing/non-directory entries (`v1.6.1`); extra folders that sort earlier no longer displace the launch directory as primary workspace (`v1.5.32`). |
| `--sandbox` | | Enable OS terminal containment (no-op if host lacks sandbox support). Do not nest inside an outer host-agent sandbox (Seatbelt/Landlock). |
| `--dangerously-skip-permissions` | | Broad tool auto-approval (still blocked by protected-command denylist and Enterprise admin-enforced review; does not auto-approve `/plan` artifacts). Avoid in host-agent wrappers unless the user explicitly asks for it. |

### Session, Remote, Interactive & Diagnostics

| Flag | Short | Description |
| :--- | :--- | :--- |
| `--continue` | `-c` | Continue the most recent conversation in the workspace (with parent/child directory fallback). |
| `--conversation <id>` | `-r`, `--resume` | Resume a specific conversation by ID (`-r` / `--resume` added in `v1.5.16`). In headless `-p` and `stream-json` (`v1.5.20+`), unknown IDs exit non-zero immediately instead of starting a new session. |
| `--prompt-interactive <prompt>` | `-i` | Run an initial prompt in the TUI and keep the session open. Conflicts with `-p` (exit `2`). |
| `--remote-agent` | | Run conversations on cloud Remote Agents (`--project` names a remote project by ID or name; supports `default`, `accept-edits`, and `plan` modes). Exits `2` under `GEMINI_API_KEY`. Per-file inline attachments are capped at **8 MiB** since `v1.5.29` (voice clips exempt) — distinct from the Remote Control browser view's 20 MB uploads. `/btw` is single-shot with no tool calls after the first message on consumer accounts (`v1.6.0`); supports `/rewind` (`/undo`) & double-`Esc` rewind (`v1.6.2`) and `/diff` (`All Changes` + `Per Turn`, without waking stopped environments, `Commit Tree` hidden) plus remote Git `vcs` in custom status lines (`v1.6.3`). The `/config` Remote Agent `Permission Preset` offers `proceed-in-sandbox` and `always-proceed (turbo)` (`v1.5.26`, separate from `--mode`) and immediately overrides `--dangerously-skip-permissions` and `--sandbox` (`v1.6.3`). |
| `--project <id\|name>` | | Explicitly set a local or remote project ID or name. |
| `--new-project` | | Create a new isolated project context for this session. |
| `--remote-control` | | Create a Remote Control tunnel on startup. Unsupported with `AGY_ADC_AUTH` (`agy remote-control start` rejects ADC up front, `v1.5.32`) and exits `2` under `GEMINI_API_KEY`. |
| `--hub` | | Serve the embedded Web UI on a local port instead of the terminal UI (`v1.6.0`; honors `--add-dir`, combines with `--remote-control`). |
| `--hub-port <port>` | | Hub port (`--hub` mode; `0` uses 4400). Prints a local-only/`ssh -L` hint; warns when bound to `0.0.0.0` outside managed cloud environments. |
| `--server` | | Attach to the shared local CLI server (fail if none is running, `v1.6.0`). |
| `--no-server` | | Run with an embedded language server instead of attaching to/starting a shared server (`v1.6.0`). Bare `agy` stays standalone by default (`sharedServer` defaults to `off`). |
| `--log-file <path>` | | Override the CLI log file path. |

---

## Subcommands

### `agy usage` (Account Quota Usage, `v1.5.22+`)

Prints account model quota directly without `-p "/usage"` (0 turns, 0 tokens). Exits `2` when `GEMINI_API_KEY` is active. Since `v1.5.28`, JSON omits `remaining_fraction`/`remaining_amount` when a bucket's data is missing (text prints `quota info unavailable`), and `reset_time` may be absent entirely (not just the epoch placeholder) — guard both in scripts. Counted buckets report `<N> remaining` (`v1.5.29`).

```bash
agy usage                          # Human-readable quota table
agy usage --json                   # Shorthand for --output-format json (.command.data.groups[].buckets[])
agy usage --output-format stream-json
```

### `agy conversations` (Saved Conversation Management, `v1.5.19`–`v1.5.20`)

Since `v1.5.15`, `agy` keeps all saved conversations under `~/.gemini/antigravity-cli/conversations` indefinitely (no 500-conversation auto-prune). Use `agy conversations` to inspect disk footprint, prune old headless sessions, or shrink idle databases while preserving artifacts and active sessions. Non-interactive shells require `--yes` (`-y`) or `--dry-run`.

```bash
# List saved conversations (default: 20 largest; read-only, shows active vs idle and backup disk usage)
agy conversations list [--sort size|age] [--limit 0]

# Preview or delete old/large conversation subtrees (cannot mix explicit IDs with rule filters)
agy conversations clean --older-than 30d --keep-recent 10 --dry-run
agy conversations clean --min-size 100MB --yes
agy conversations clean <id-or-prefix> --yes

# Shrink idle SQLite conversations >= 10 MB (10+ min idle), saving restorable backups in conversations_precompact/
agy conversations compact --dry-run
agy conversations compact --yes
agy conversations compact --undo <id> --yes
agy conversations compact --delete-backups [id...] --yes
```

### `agy acp` (Agent Client Protocol Server)

Runs `agy` as a stdio JSON-RPC ACP server (`--stdio` default) for editors and IDEs, supporting images, embedded/unsaved editor file context, mid-turn steering, `default`/`accept-edits`/`auto`/`plan` modes, `session/resume`, per-session models, live context-window usage updates, MCP tool and file-read outputs in tool-call updates, forwarded subagent/workflow permission prompts and questions, full history replay before `session/load` completes, turns staying open across non-daemon background tasks/subagents, silent model-request retries, and automatic cleanup on cancel or session close. `session/list` hides other apps' sessions and `session/load`/`session/resume` return JSON-RPC `-32002` for unknown or other-app IDs; unknown sessions on `session/prompt`/`set_model`/`set_mode`/`set_config_option` return `-32602` (`v1.5.23`), and `session/list` honors the optional `cwd` filter (malformed/non-absolute → `-32602`, `v1.5.32`). Post-1.5.22 additions: standard `session/fork` (`v1.5.23`) and per-turn forking via step-keyed `messageId` + `_meta.jetbrains.air.fork` (`v1.5.28`); `autoReview` metadata on auto-approved vs escalated tool calls (`v1.5.25`); HTTP MCP (`mcpCapabilities.http`) in default single-process mode with client MCP tools loaded **lazily** through `call_mcp_tool` (eager opt-in via `_meta.antigravity.eagerMcpServers`/`forceAllToolsEager`/`alwaysLoad`) (`v1.5.26`); audio/video/PDF prompt support (`promptCapabilities.audio`, malformed/oversized media → `-32602`) (`v1.5.27`); a `/usage` command returning live session context, cumulative tokens (incl. resumed/forked history), and refreshed quota with no model call (`v1.5.31`); honors `AGY_CLI_AUTO_COMPACT_OVERRIDE` per session (`v1.5.32`). `session/load`/`session/resume` run shell commands in the requested `cwd` (`v1.6.1`). Since `v1.6.2`: ADC sessions refresh expired access tokens, clean stream closes no longer hang, `useG1Credits` in `settings.json` is honored, JetBrains Cloud Workstations browser sign-in works, and `PreToolUse` argument rewrites appear in ACP tool notifications.

```bash
agy acp                              # Start stdio ACP server
agy acp --login                      # Terminal Google sign-in (SSH / headless editors; falls back to saved login)
agy acp --process-per-session        # Isolate each session in its own worker process
```

Key flags: `--add-dir`, `--agent`, `--ide-mcp-port <port>` (requires `nc` in `$PATH`), `--sandbox`, `--dangerously-skip-permissions`, `--include-default-customizations`, `--log-file`.

### `agy mcp` (MCP Server Management)

Manages `~/.gemini/config/mcp_config.json` declaratively. Flags must appear before `<name>`; use `--` before commands containing dash flags.

```bash
agy mcp list
agy mcp add fs npx -y @modelcontextprotocol/server-filesystem /path/to/work
agy mcp add --env GITHUB_TOKEN=ghp_xxx gh -- docker run -i ghcr.io/github/mcp
agy mcp add --header "Authorization: Bearer token" remote-api https://mcp.internal.net/mcp
agy mcp enable <name> | agy mcp disable <name> | agy mcp remove <name>
```

- `http://` and `https://` URLs automatically select Streamable HTTP (`--type http`). **Legacy HTTP+SSE (`/sse`, MCP spec 2024-11-05) is not supported**; point `url` at the Streamable HTTP endpoint (typically `/mcp`) or wrap legacy SSE servers with a stdio bridge such as `mcp-remote`.
- Remote MCP OAuth sign-in requests `offline_access` when advertised (`v1.5.17`), validates server-supplied metadata URLs and discovery redirects, and enforces a 20-second sign-in timeout (`v1.6.2`).
- `mcp_config.json` is written owner-only `0600` (`v1.5.29`); since `v1.6.2`, `agy mcp` accepts files containing comments, trailing commas, or a UTF-8 BOM (saving via CLI rewrites without comments), and global MCP tools stay available even when many global skills are installed. Outbound Streamable HTTP/MCP OAuth requests send `User-Agent: antigravity-client/<version>` (`v1.5.30`).
- Local MCP servers in official first-party Marketplace plugins and org-managed plugins fall back to the CLI's bundled Python runtime when no usable `python3`/`python` is on `PATH` (`v1.5.30`); a PATH Python is still preferred.
- Plugin MCP servers auto-namespace as `<plugin>_<server>` and expand header variables like `${TOKEN}`.
- Tools returning `_meta: {"antigravity/alwaysLoad": true}` in `tools/list` load eagerly; `tools/call` forwards `_meta["antigravity.google/root_conversation_id"]` for nested subagents; on-demand tool outputs up to 10 KB return inline.

### `agy plugin` / `agy plugins`

Manages plugins in `~/.gemini/config/plugins/`.

```bash
agy plugin list [--json]
agy plugin install <plugin>@antigravity-plugins-official
agy plugin install github.com/owner/repo/plugins/analyzer@main
agy plugin import gemini | agy plugin import claude
agy plugin enable <name> | agy plugin disable <name> | agy plugin uninstall <name>
agy plugin validate [target] [--strict] [--json]
agy plugin link <marketplace> <target>
```

- `agy plugin validate [target] [--strict] [--json]` accepts a local directory or `plugin.json` (default: `.`), a `.zip` file or `https://` zip URL, a GitHub repo or subfolder URL (`https://github.com/<owner>/<repo>/tree/<branch>/<path>`), or a `marketplace.json` file/URL. Remote targets are fetched to a temp folder and only read (never installed or executed). JSON findings appear under `.findings[]`.
- `agy plugin install <plugin>@<marketplace>` works with `GEMINI_API_KEY` as well as saved sign-in (`v1.5.14`), and Agent Plugins `$schema` manifests read `mcp.json` and `hooks.json` accurately. Validation now also checks Agent Plugins **1.1.0** manifests and portable `hooks.json` (`v1.5.23`), errors/warns on MCP tool-name prefixes (`mcp_<plugin>_<server>_`) that block loading or approach the 64-character limit (`v1.5.25`), and warns when components sit under dot-prefixed or `__pycache__` paths dropped from Marketplace bundles (`v1.5.28`).
- Plugin `auth.json` providers accept `additionalAllowedUnauthenticatedHTTPHosts` (exact/wildcard redirect hosts reachable without credential forwarding, `v1.5.29`). Agent Plugins 1.1.0 portable `hooks.json` files load in local sessions since `v1.6.1` (including `UserPromptSubmit`; not `--remote-agent`), and since `v1.6.2` `/hooks` lists their hooks marked read-only.
- **Install, Review & Exit Codes (`v1.6.2`–`v1.6.3`)**: `/plugin` shows a review step listing a plugin's hooks and commands before installing or enabling, and marks unreviewed hooked plugins `needs review` (kept off until reviewed). `/plugin install` (interactive and `-p`) matches `agy plugin install`, accepting bare names without `@<marketplace>` and `github.com` URLs. `agy plugin uninstall` (uninstalled target) and `agy plugin import` (failed import) now return non-zero exit codes. Plugin listings tolerate comments and trailing commas in `plugin.json`/`mcp_config.json` (`v1.6.3`).
- `agy plugin import claude` converts Claude Code marketplace plugins, remote HTTP MCP servers, `.mcp.json`, manifest `"skills"` arrays, `commands/` into named skills, and `PreToolUse`/`PostToolUse`/`Stop`/`SessionStart` hooks.
- Installs swap atomically with rollback on failure, reject unsafe names/symlink escapes (including symlinked workspaces, `v1.6.2`)/FIFOs/device files, refuse `https://` to `http://` marketplace redirects, send account identity checks only to declared public `https://` hosts (`v1.6.2`), and handle UTF-8 BOM `plugin.json` files.

### Other Subcommands

- `agy login [--no-browser] [--status] | agy logout` — Sign in/out from the shell without the TUI (`v1.5.28`): `--no-browser` prints the URL and accepts a pasted code (SSH/headless fallback); `--status` exits `0` signed-in / `1` otherwise — a zero-turn auth pre-flight for scripts.
- `agy server start|status|stop|restart [--wait|--force]|run` — Manage the shared local CLI server (`v1.6.0`); bare `agy` remains standalone by default (`sharedServer: "off"`). Turns keep running when you detach (`/detach`) from one terminal, and `status`/`restart` count conversations with active background tasks or subagents as active (`v1.6.2`).
- `agy agentview [search] [--needs-you] [--remote-agent]` — Open Agent View: every conversation grouped `Pinned`/`Needs you`/`Working`/`Unread`/`Recent`/`Older` beside the live pane (`v1.6.0`; also `Alt+[` in-session).
- `agy remote-control start [--name <host>] [--session] | status | stop | pair | unpair` — Manage the OS background daemon (`systemd`, `launchd`, or background process fallback in containers); `pair`/`unpair` generate/revoke one-time codes (Business). `agy remote-control start` rejects `AGY_ADC_AUTH` up front (`v1.5.32`).
- `agy mic-serve [--addr 127.0.0.1:4713]` — Forward local microphone over SSH for `/voice`.
- `agy models` — Human-readable list of `<model>-<effort>` slugs available to the current account (rejects `--output-format`).
- `agy agent` / `agy agents` — Human-readable list of custom agents (rejects `--output-format`; use `agy -p "/agents" --output-format json` for JSON).
- `agy install [--dir <path>] [--skip-path] [--skip-aliases]`, `agy update`, `agy changelog` — Install PATH configuration, update binary, or inspect release notes. The binary auto-updates in the background; always check `agy --version` before asserting the installed version.

---

## Ephemeral `--settings` Schema & Enums

Requires `agy` v1.5.7+. Only keys present in `--settings` are overridden; unspecified keys inherit from `~/.gemini/antigravity-cli/settings.json` (add `"$schema": "https://antigravity.google/schemas/v1/settings.json"` in `settings.json` for editor autocomplete/validation; ignored by CLI). Unknown keys fail fast with exit `1`. `Enable Telemetry` in `/config` is stored with your account (not `settings.json`, `v1.6.2`).

| Key | Valid Values | Behavior Notes |
| :--- | :--- | :--- |
| `agentMode` | `""`, `"accept-edits"`, `"auto"`, `"plan"` | `""` selects default request-review mode (labeled **`request review`** in `/config` since `v1.6.2`). `"default"` is rejected (exit `1`). |
| `toolPermission` | `"strict"`, `"request-review"`, `"proceed-in-sandbox"`, `"always-proceed"` | **`"request-review"`** allows workspace file reads (`read_file`/`view_file`) while denying unapproved writes/commands and honoring `permissions.allow` — use with `"permissions":{"allow":[]}` for pure file-read reviews (clears saved `global` allow rules) or explicit `permissions.allow` rules for Git/test reviews. **`"proceed-in-sandbox"`** auto-runs terminal commands inside `--sandbox` while prompting outside it (falls back to `"request-review"` if sandbox is unavailable). **`"strict"`** blocks **every** tool including `read_file` in `-p` mode and prompts for browser downloads even with a saved `allow` rule (`v1.6.2`). **`"always-proceed"`** auto-approves tools even when `agentMode: ""`. Always set `toolPermission` explicitly on read-only runs so a saved `"always-proceed"` setting cannot leak writes. |
| `artifactReviewPolicy` | `"asks-for-review"`, `"always-proceed"`, `"agent-decides"` | Set `"always-proceed"` alongside `toolPermission: "always-proceed"` for unattended coding or `/plan` runs. |
| `permissions` | `{"allow": [...], "deny": [...], "ask": [...]}` | Replaces the `global` permission scope for this session while `shared` scope rules stay active. Precedence is **`deny > ask > allow`** (`v1.6.2`: a saved `allow` rule never overrides an `ask` rule for the same target unless approved for the current session). Actions: `command`, `read_file`, `write_file`, `read_url`, `execute_url`, `mcp`, and `unsandboxed` (Business/Enterprise); prefix match by default or `regex:`. When using `command(git ...)` allowlists, **`cd` into the target repo first** so the model runs `git diff` rather than `cd /repo && git diff`. |
| `disableSlashCommands` | boolean | Sends leading `/` prompts in `-p` as literal text instead of expanding slash commands/skills (same as `--disable-slash-commands`, default `false`). |
| `orchestrator` | object | Configures Orchestrator `Planner` and `Executor` models and thinking effort levels for the session (`v1.5.14+`). |
| `showThinking` | boolean | Streams full model thinking live in the TUI transcript (`/thinking [on|off]`, default `false`). |
| `modelProvider` | `"gemini"`, etc. | Set `"gemini"` with `GEMINI_API_KEY` for direct Gemini API routing without touching `settings.json`. |
| `sharedServer` | `"off"`, `"attach"`, `"auto-start"` | Shared-server mode (`v1.6.0`, default `"off"` — bare `agy` stays standalone). |
| `agentViewOnStart` | boolean | Open Agent View at launch (`v1.6.0`, opt-in; verified live key). |
| `usageIndicators` | array of `"context"`, `"quota"`, `"reset"` | Opt-in prompt/status indicators (`v1.5.28`, default `[]`): context-window divider (rounded % since `v1.5.30`), model-quota bar, quota reset time. `/context` and `statusLine` percentages align to the auto-compaction ceiling; `context_window_size` stays raw capacity. |
| `colorScheme` / `lightColorScheme` / `darkColorScheme` | scheme names, incl. `"adaptive"` | `"adaptive"` auto-switches between the configured Light/Dark schemes (`v1.5.23`); custom schemes live in `~/.gemini/antigravity-cli/themes/` (`v1.6.0`). |

---

## Models & Reasoning Effort

- Run `agy models` to discover exact `<model>-<effort>` slugs available to the active account and sign-in method.
- **Gemini 4 Neon** (`gemini-4-neon-{low,medium,high,xhigh}`, default `High`, 512K context): Flagship reasoning model; supports `xhigh` across Google sign-in, `GEMINI_API_KEY`, `AGY_ADC_AUTH`, and enterprise model gateways (`v1.5.13`).
- **Gemini Helium** (`gemini-helium-{low,medium,high,xhigh}`, default `High`, 512K context): Fast, high-efficiency model available on **all plans** (default on Free, Google AI Plus, and standard Pro trials) and the default Orchestrator executor (falling back to Hydrogen when unavailable). Under `GEMINI_API_KEY`, the default model is the top recommended Gemini model (`v1.6.2`).
- **Other Gemini families & subagents**: Carbon, Hydrogen, Argon, and others vary by account/sign-in — never hardcode a family ceiling; trust `agy models`. Omitting `--effort` uses the selected family's server-configured default effort (`v1.5.31`). On personal Google Accounts using a Gemini main model, subagents can run on **any enabled Gemini model** in the picker (`v1.6.2`).
- **Orchestrator** (`gemini-pro-orchestrator`, plus `gemini-pro-orchestrator-neon` where listed): Available on Google sign-in (where enabled), Gemini Enterprise, Vertex AI pay-as-you-go, and `AGY_ADC_AUTH`, dynamically resolving eligible Planner/Executor roles from the enabled catalog (`v1.5.28`; defaults to Neon planner + **Gemini Helium** executor at `High`, Hydrogen fallback). Consumer and Business/Enterprise local sessions can configure both `Planner` and `Executor` models and effort; selecting the same model and effort for both runs single-agent directly (`v1.5.17`).
- **Gemini 3.x Flash** (`gemini-3.8-flash-{low,medium,high}`, etc.) & **Gemini 3.1 Pro** (`low`/`high`): Fast/separate quota pools.
- **Claude Opus / Sonnet 5.5** (where enabled): Only built-in models that support `--effort max`. Custom models (`customModels` / `gemini-api://...`) also accept `xhigh` and `max` via `--effort` and `thinkingLevel` (`v1.5.20`). Passing `--effort max` on built-in Gemini models fails fast with exit `1`.
- **Quota inspection**: Run `agy usage --json` (`v1.5.22+`) or `agy -p "/usage" --output-format json` (0 turns, 0 tokens). Since `v1.5.28` JSON may omit `remaining_fraction`/`remaining_amount` and `reset_time` when absent — treat as "quota info unavailable", not 0. Under `GEMINI_API_KEY`, `agy usage`, `/usage`, `/quota`, and `/credits` exit `2` (no account quota; skip pre-flight checks when using an API key). `AGY_ADC_AUTH`/Google Cloud PAYG sessions fetch the live model catalog and feature config from the Google Cloud default-config endpoint by default (`v1.5.30`), falling back to built-ins per project when disabled.

---

## Security, Sandbox, Auto Mode & Admin Controls

- **Terminal Sandbox (`--sandbox`)**:
  - Read-only `.git`; read/write `/tmp`, `$TMPDIR`, and the conversation's artifact/scratch directories.
  - Blocks reading `~/.config` (`$XDG_CONFIG_HOME`), Windows `AppData\Roaming`, `~/.git-credentials`, `~/Library/Application Support`, `~/.docker`, `~/.kube`, `~/_netrc`, and sensitive Google origins (`mail`, `drive`, `docs`, `accounts`, `console.cloud`). Common developer tool configs (Git, Go, npm, Python) remain readable; other paths can be allowed explicitly via sandbox rules.
  - Sets `GIT_EDITOR`/`HGEDITOR`/`JJ_EDITOR=false` and `PAGER`/`GIT_PAGER`/`JJ_PAGER=cat`.
  - Network proxy normalizes `%2F`, backslashes, and `..` before checking path rules; HTTP MCP custom headers are never forwarded across cross-origin redirects.
- **Auto Mode (`--mode auto`)**:
  - Default mode for unconfigured sessions where available (macOS, Linux, Windows 11 24H2+, pay-as-you-go `AGY_ADC_AUTH`; unavailable on Business/Enterprise admin-managed accounts). If the sandbox is unavailable, `-p --mode auto` prints the exact reason in its fallback warning (e.g., Linux AppArmor unprivileged user-namespace restrictions, `v1.5.19`).
  - **Outside-workspace policy (`v1.5.14`, `v1.5.16`)**: Allows reading outside-workspace files without asking, and allows creating or editing outside-workspace files inside a VCS repo (Git, Jujutsu, Mercurial) or purely additive edits (new file, append, insert). Overwriting/replacing lines outside a repo, hidden paths, VCS/hook metadata (`.git`, `hooks.json`), protected configs (`mcp_config.json`, `.env`, `config.json`), other projects' conversations, and system/startup folders still require approval, and `ask`/`deny` rules and org policies always apply.
  - `toolPermission: "strict"` takes precedence over `auto` and `accept-edits`.
  - Sandbox-escape reviewer searches conversation/files directly, uses medium thinking on Gemini 4 Hydrogen for faster, lower-timeout approvals, and retries its command safety review after brief rate limits or server errors instead of immediately prompting (`v1.6.2`); allows safe GitHub API/existing-clone/public-SSH-key reads while blocking private keys and unsafe uploads.
  - On consumer accounts, Auto mode auto-approves MCP tool calls whose server advertises `readOnlyHint: true` and not `destructiveHint: true`, still enforcing explicit `Deny`/`Ask` rules (`v1.6.0`); it also skips the safety-gate review when existing grants/allowlists/admin review already decide.
- **Permission Rule Syntax & Precedence**: Rules use `action(target)` (`command`, `read_file`, `write_file`, `read_url`, `execute_url`, `mcp`, `unsandboxed`); prefix match by default, `regex:` for regular expressions, and multi-line rules supported. Precedence is **`deny > ask > allow`** (`v1.6.2`: a saved `allow` rule never overrides an `ask` rule for the same target unless approved for the current session), and `strict` prompts for browser downloads even with a saved `allow` rule (`v1.6.2`). Admin controls and `--remote-agent` permission presets take immediate precedence over `--dangerously-skip-permissions` and `--sandbox` without startup race leaks (`v1.6.3`). When a `PreToolUse` hook rewrites tool arguments, prompts and previews show the rewritten call (`v1.6.2`). Commands that set/export execution-hijacking environment variables (`PATH`, `HOME`, `LD_*`, `DYLD_*`, `BASH_ENV`, `GIT_CONFIG*`, `GIT_SSH_COMMAND`, `NODE_OPTIONS`, `PYTHONPATH`, `LESSOPEN`, `HGMERGE`, `P4*`, `PYTHONUSERBASE`, `RUNFILES_DIR`, `JVM_FLAGS`, …) require an **exact** full-command match instead of a saved prefix rule (`v1.5.30`, expanded `v1.6.1`) — add an exact `command(...)` rule for that invocation instead of widening prefixes. Browser-automation MCP tools declare `execute_url` targets and enterprise `browser_enabled`/`actuation_allowed_urls` policies are enforced as an unoverridable ceiling (`v1.5.29`–`v1.5.30`). `file:///` URIs resolve to real file paths before permission checks (`v1.5.18`), and UNC/device/NT paths on Windows are rejected (`v1.5.14`). On Windows, commands executed via `cmd`/`powershell`/`pwsh` require an exact match. `mcp(server/tool)` deny/ask rules also apply to eager-loaded MCP tools and `/browser` DevTools tools.
- **Retry, Token Refresh & Timeout Guarantees**:
  - Server-requested rate-limit delays retry up to **4 minutes** (spend-cap, empty Enterprise prepaid wallet, weekly quota, and unavailable-model/account-license/GCP-org-policy/billing-region errors stop immediately without retrying, `v1.6.2`–`v1.6.3`). In print mode, timeouts are marked **retryable** while TLS certificate and unavailable-model errors are marked **non-retryable** (`v1.6.3`).
  - The model stream idle timeout is **5 minutes** since `v1.5.26` (restored from 10 minutes; long generations behind 6-minute corporate proxies could stall/retry-loop) — do not size host timeouts assuming a 10-minute silent-thinking wait.
  - OAuth access tokens refresh automatically ahead of 1-hour expiry on long turns (with pre-stream `401` retry, `v1.5.17`), multi-part streaming continuations resume across transient `503` / `MODEL_CAPACITY_EXHAUSTED` (`v1.5.17`), transient connection/wake drops retry automatically, and quiet sessions waiting on active background tasks or subagents self-resume (`v1.5.19`).
  - Corporate proxy `407` and captive-portal HTML responses preserve saved OAuth tokens and report distinct proxy/TLS/network errors (`v1.5.21`).
- **Enterprise / Admin Settings**:
  - `pluginControls.pluginsDisabled` keeps built-in plugins enabled (`v1.5.16`) while blocking installed, workspace, and marketplace plugins pre-login and stopping running plugin MCP/processes immediately if toggled mid-session; `pluginControls.marketplaceDisabled` disables marketplace browsing.
  - Sensitive files (`.git`, `.env`, `config.json`, `hooks.json`, `mcp_config.json`) remain protected on Enterprise/gateway sessions even with non-workspace access allowed (`v1.5.17`), and admin-removed "Always allow" rules cannot re-apply mid-turn (`v1.5.19`).
  - `gateway.routeWebFetch` (blocks web fetches outside `proxy.address`), `featureControls.remoteControlEnabled`, and `models.list[].supportsThoughtCirculation`.
  - Organizations without Gemini Enterprise cloud admin controls can enforce `agentControls`, `browserControls`, `mcpControls`, and `featureControls` from an MDM-deployed `admin_settings.json`; cloud admin controls take precedence where they apply (`v1.5.32`).
  - Remote enterprise model gateways require `https://` (`localhost`/`127.0.0.0/8`/`::1` exempt).

---

## Environment Variables

All variable names below are verified against `agy` v1.6.3:

| Variable | Purpose |
| :--- | :--- |
| `GEMINI_API_KEY` | Direct Gemini API authentication (`modelProvider: "gemini"`) without OAuth. |
| `GOOGLE_GEMINI_BASE_URL` | Custom Gemini API base URL when using `GEMINI_API_KEY`. |
| `AGY_ADC_AUTH` / `USE_ADC=1` | Authenticate with Google Cloud Application Default Credentials (supports Gemini 4 Neon/Carbon/Hydrogen, Gemini Helium, Orchestrator, and PAYG Auto mode). |
| `AGY_LLM_GATEWAY_MODELS` | Additional model entries routed through an enterprise model gateway. |
| `AGY_CLI_DISABLE_AUTO_UPDATE` | Disable background binary auto-updates (`true`, `1`, or `on` since `v1.6.2`; previously ignored unless literally `true`). Recommended for pinned CI/CD runners and agent harnesses. |
| `AGY_CLI_AUTO_COMPACT_OVERRIDE` | Override auto-compaction threshold for any eligible model (`v1.5.15`): token count (`700000`), shorthand (`800K`, `0.5M`), or percentage (`80%`) up to context window. |
| `ANTIGRAVITY_DISABLE_EMBEDDED_RIPGREP=true` | Disable bundled `ripgrep` extraction (avoids endpoint-security blocks; falls back to `PATH` `rg` or built-in search). |
| `AGY_CLI_MAC_OPTION_AS_ALT=0` | Revert native macOS Option-as-Alt shortcuts (`alt+m`, `alt+s`). |
| `AGY_CLI_OSC94=on\|off` | Override OSC 9;4 terminal progress-bar auto-detection (`v1.5.28`); on inside `tmux` by default since `v1.6.1` when tmux `terminal-features` includes `progressbar` (set `off` on iTerm2 <3.6.6 in `tmux -CC` to avoid notifications). |
| `AGY_CLI_OSC7501=on\|off` | Force or disable OSC 7501 terminal tab status reporting. Since `v1.6.1` the conversation title rides in the `title` field on every state (the `working` `msg` is now empty); `AGY_CLI_OSC7501_MESSAGES=brief` still omits it. |
| `AGY_CLI_OSC7501_MESSAGES=brief` | Show OSC 7501 status only without pending-action details. |
| `AGY_CLI_GRAPHICS=kitty\|iterm2\|off` | Force terminal graphics override. Renamed from `CLI_GRAPHICS` in `v1.5.25` — the old name is **no longer read**. Kitty passthrough inside `tmux` also needs `allow-passthrough on` (tmux 3.3+). |
| `AGY_CLI_HIDE_ACCOUNT_INFO=true` | Hide email address and plan tier from the startup header. |
| `AGY_CLI_HIDE_LOGO=true` | Suppress startup ASCII logo art while keeping version and account lines. |
| `AGY_CLI_DISABLE_LATEX=true` | Disable inline LaTeX math rendering. |
| `AGY_CLI_DISABLE_ESCAPE_SEQUENCE_OPTIMIZATIONS=1` | Bypass renderer dirty-rectangle/diffing optimizations. |
| `AGY_CLI_CMD_OUTPUT_PERCENTAGE` | Customize max TUI height of command outputs as a percentage of terminal height. |
| `ANTIGRAVITY_CLI_ALIAS` | Override CLI executable alias detection. |
| `PYTHONUTF8` | Agent-run commands on Windows set `PYTHONUTF8=1` unless already defined. |

---

## Exit Codes & Headless Failure Semantics

Always check exit code AND `[ -s out.json ]` before parsing JSON, then verify `.finished_reason` and `.denied_actions[]`:

| Exit Code | Meaning | Action |
| :--- | :--- | :--- |
| `0` | Clean completion (retried model requests that succeed report `"status": "SUCCESS"` as of `v1.5.13`; slash commands in `-p` honor `--print-timeout` since `v1.6.2`), **or** mid-turn `--print-timeout` partial output, **or** headless tool denial (`status: "SUCCESS"`, `response: ""`, non-empty `.denied_actions[]`; MCP denial hints use `mcp(<server>/<tool>)` since `v1.6.2`). | Check `.finished_reason` (`print_timeout`, `interrupted`, `error` — absent on clean finish) and `.denied_actions[]`. Resume partial timeouts with `-r <id>` / `--conversation <id>`. |
| `1` | Invalid flags/enum/unknown `--settings` key, unknown `--conversation` / `-r` ID (`v1.5.20+`), invalid `--json-schema` (missing `--output-format json\|stream-json`), unknown `--model` or unavailable `--effort`, unknown `--agent`, `PreInvocation` hook termination, `/credits` on accounts without AI credits, or host sandbox blocking `~/.gemini/antigravity-cli/installation_id`. | Fix flags/schema/model/ID, inspect stderr, or escalate out of outer host sandbox. |
| `2` | Usage/mode conflict: `-p` with `-i`, bare `-p --<flag>` (missing prompt string), `--input-format stream-json` without `--output-format stream-json`, `control_request`/`control_response` or CLI-answered slash commands (e.g. `/usage`) inside `--input-format stream-json`, invalid `--input-format`/`--print-timeout`, interactive-only `/clear` in `-p`, `-p --version` (`v1.6.1`: version checks run after flag parsing), or `GEMINI_API_KEY` combined with `agy usage`, `/usage`, `/quota`, `/credits`, `--remote-control`, or `--remote-agent`. | Fix CLI invocation or skip unsupported commands/flags under `GEMINI_API_KEY`. |
| `3` | Fatal API/model error (`AGY_ERROR: {...}` JSON line on stderr, including empty Enterprise prepaid wallet, unavailable model/org policy/billing, TLS error, or timeout) **or** `--print-timeout` terminating active background tasks. Since `v1.6.3`, timeouts are marked **retryable** while TLS certificate and unavailable-model errors are **non-retryable** (stopping without retrying). | Parse `AGY_ERROR` on stderr (`sed -n 's/^AGY_ERROR:[[:space:]]*//p'`); skip retries on non-retryable errors; check `agy usage --json` or resume `-r <id>`. |

**Silent fallbacks to watch for:**
- `--mode default` logs a warning to stderr and **exits `0`** using the saved/default mode.
- Invalid `--output-format` (e.g. `yaml`) **silently falls back to `text` and exits `0`**.
- Default `-p` (`--input-format text`) **silently ignores piped stdin** — never run `git diff | agy -p "review"`.

---

## Gemini CLI to Antigravity CLI Migration

| Gemini CLI | `agy` CLI (v1.6.3) | Notes |
| :--- | :--- | :--- |
| `gemini -p "prompt"` | `agy -p "prompt" --add-dir .` | Auto-expands leading slash commands/skills (add `--disable-slash-commands` for arbitrary text). |
| `gemini --yolo` | `agy --mode accept-edits --settings '{"toolPermission":"always-proceed","artifactReviewPolicy":"always-proceed"}'` | Native ephemeral approval across all account tiers without triggering host approval prompts. |
| `gemini --resume <id>` / `-c` | `agy -r <id>` (`--resume`, `--conversation`) / `agy -c` | Resumes by conversation ID (unknown ID fails fast in `-p`/`stream-json`) or continues latest workspace session. |
| `gemini -o stream-json` | `agy -p "prompt" --output-format stream-json` | Typed NDJSON events (`init`, `step_update` with `step_type: "tool"`, `result` with `finished_reason`). Never pass bare `-p --output-format`. |
| *(no direct equivalent)* | `agy --input-format stream-json --output-format stream-json` | Continuous multi-turn NDJSON runner over stdin/stdout (omit `-p` or pass `-p ""`). |
| `gemini -m <model>` | `agy --model <model>` | Base model name or `<model>-<effort>` slug from `agy models`. |
| `gemini --approval-mode plan` | `agy --settings '{"agentMode":"","toolPermission":"request-review","permissions":{"allow":[]}}'` (critique) / `--mode plan` (interactive draft) | Never use `--mode plan` for headless critiques, and never use `"toolPermission":"strict"` when `agy` must read files (`strict` denies `read_file` in `-p`). Add `command(git ...)` entries to `permissions.allow` when read-only Git commands are needed. |
| `gemini --approval-mode auto_edit` | `agy --mode accept-edits` or `agy --mode auto` | `auto` also runs commands in the sandbox and reviews sandbox escapes. |
| `gemini extensions list\|install` | `agy plugin list\|install` | Migrate existing extensions with `agy plugin import gemini`. |
