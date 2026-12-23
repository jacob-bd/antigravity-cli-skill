---
name: antigravity-cli
description: "Use when an AI agent or user invokes Google's Antigravity CLI (agy), delegates plan reviews, code reviews, second-opinion audits, or coding tasks to agy or Gemini, checks agy quota or models, configures agy MCP servers, plugins, hooks, or custom agents, migrates from Gemini CLI, or automates agy in scripts, CI/CD, ACP editors, run_workflow, or swarms."
metadata:
  version: "1.6.3"
  author: jacob-bd
---
<!-- Version: 1.6.3 -->

# Antigravity CLI (`agy`) Skill

Targets `agy` **v1.6.3** (`~/.local/bin/agy`; override: `ANTIGRAVITY_CLI_ALIAS`). Shares the Go harness with Antigravity IDE (embedded `ripgrep`, zero npm deps). Run `agy --version` to verify (auto-updates; set `AGY_CLI_DISABLE_AUTO_UPDATE=1` to pin in CI).

## Host-Agent Execution Contract (Codex, Claude Code, OpenCode)

### 1. Resolve Binary & Host Sandbox
```bash
AGY=$(command -v agy || echo "$HOME/.local/bin/agy")
```
`agy` needs write access to `~/.gemini/antigravity-cli/`, outbound API network, and auth/keychain access (on macOS over SSH, `agy` reuses an unlocked login Keychain automatically). Escalate `agy` calls out of any outer host sandbox (Codex Seatbelt / Landlock); never nest `agy --sandbox`.

### 2. Pre-Flight Quota Check (0 Turns, 0 Tokens)
Skip quota checks under `GEMINI_API_KEY` (API-key auth has no account quota; `agy usage`, `/usage`, `/quota`, `/credits` exit `2`). Never probe `"/credits"` unconditionally (exits `1` without AI credits).
```bash
"$AGY" usage --json          # v1.5.22+ (fallback on older versions: "$AGY" -p "/usage" --output-format json)
```
Read `.command.data.groups[].buckets[]` (`id`, `name`, `remaining_fraction`, `reset_time`). `remaining_fraction` is share **left** (`1` = 100% left, `0` = used up). Gemini Pro, Gemini Flash, and Claude/GPT use separate pools (`groups[].description`). Since `v1.5.28`, buckets may **omit** `remaining_fraction` (and `reset_time` — live `3p-5h` does) when data is missing: treat absent `remaining_fraction` as "quota info unavailable", never as 0, and print a reset only when `reset_time` is present and not the epoch placeholder.

| `remaining_fraction` | Action & Exact Output |
| :--- | :--- |
| `>= 0.20` | Omit quota from output and proceed. |
| `> 0` and `< 0.20` | Warn: `<model>: <round(remaining_fraction*100)>% left`, adding `(resets <reset_time>)` only if `reset_time` is present and `!= "1970-01-01T00:00:00Z"`. Absent `remaining_fraction`: report "quota info unavailable" and do not switch pools on it alone. |
| `== 0` | Report `<model>: 0% left`; stop or switch `--model` to another pool (`"$AGY" models`). |

`1970-01-01T00:00:00Z` means no active reset window (never print as a date). Never call non-zero quota "full" or "exhausted".

### 3. Pick Model & Effort
Run `"$AGY" models` for live `<model>-<effort>` slugs on *this* account (rejects `--output-format`):
- **Gemini 4 Neon & Gemini Helium**: **Neon** (`gemini-4-neon-{low,medium,high,xhigh}`, default `High`) runs up to `xhigh` across Google sign-in, `GEMINI_API_KEY`, `AGY_ADC_AUTH`, and enterprise gateways. **Gemini Helium** (`gemini-helium-{low,medium,high,xhigh}`, default `High`, 512K context) is the fast all-plan model, default for Free/Plus/trial accounts, and default Orchestrator executor (Hydrogen is the fallback). Under `GEMINI_API_KEY`, the default model is the top recommended Gemini model (`v1.6.2`).
- **Other Gemini families & subagents**: Carbon, Hydrogen, and others vary by account/server config — always trust live `agy models` over a fixed ceiling table. A base model name without `--effort` picks the family server-configured default effort (`v1.5.31`). On personal Google Accounts using a Gemini main model, subagents can run on any enabled Gemini model (`v1.6.2`).
- **Orchestrator, Claude & Custom Models**: `gemini-pro-orchestrator` where enabled (configurable `orchestrator` planner/executor in `--settings`, default Neon planner / Helium executor at `high`); `max` effort is Claude-only on built-in models (custom `customModels` / `gemini-api://` entries also accept `xhigh` and `max`). Unavailable `--effort` fails fast (exit `1`, 0 turns) with `(available: ...)`.

### 4. Select Flags & Run a Verified Recipe
Always pass `--add-dir .` (`cd` alone does not scope workspace) and set `--mode` or `--settings` explicitly (unconfigured sessions default to `auto` where available; `/config` labels `""` as `request review` since `v1.6.2`). Ephemeral `--settings '<json>'` overrides **only** specified keys — bare `{"agentMode":""}` inherits saved `"toolPermission":"always-proceed"` and allows writes, while `"toolPermission":"strict"` blocks even `read_file` in `-p`. Permission precedence is **`deny > ask > allow`** (`v1.6.2`): a saved `shared` `ask` rule overrides `--settings` `permissions.allow` and soft-denies in `-p`.

| Task | Required Mode / `--settings` | Notes |
| :--- | :--- | :--- |
| Pure read-only critique | `--settings '{"agentMode":"","toolPermission":"request-review","permissions":{"allow":[]}}'` | Allows workspace reads, blocks edits/shell, clears saved `global` allowlist. Not `--mode plan` (drafts `plan.md` & pauses). |
| Read-only Git diff review | `--settings '{"agentMode":"","toolPermission":"request-review","permissions":{"allow":[...]}}'` | Honors `permissions.allow`, blocks edits & other cmds. **`cd` into target repo first**. |
| Scoped coding & tests | `--mode accept-edits --settings '{"toolPermission":"always-proceed","artifactReviewPolicy":"always-proceed"}'` | Works across Personal, Pro/Ultra, and Enterprise without touching `settings.json`. |
| Interactive plan drafting | `--mode plan` | Drafts `plan.md`; add `"artifactReviewPolicy":"always-proceed"` to skip approval pause. |
| Bidirectional NDJSON | `agy --input-format stream-json --output-format stream-json` | Omit bare `-p` (or `-p ""`); send `{"event":"user","message":{"content":"..."}}` on stdin. |

```bash
# 1. Pure read-only plan / architecture critique (reads allowed, edits & shell blocked)
"$AGY" --print="Review plan.md for gaps, edge cases, and risks. Max 6 findings ranked by severity, ending with a verdict." \
  --add-dir . --disable-slash-commands \
  --settings '{"agentMode":"","toolPermission":"request-review","permissions":{"allow":[]}}' \
  --output-format json --print-timeout 10m > out.json 2> err.log

# 2. Read-only Git diff / code review (CWD must be inside target repo)
(cd /path/to/repo && "$AGY" --print="Review uncommitted git diff for bugs, races, and security issues. Max 8 findings." \
  --add-dir . --disable-slash-commands \
  --settings '{"agentMode":"","toolPermission":"request-review","permissions":{"allow":["command(git status)","command(git diff)","command(git log)","command(git show)"]}}' \
  --output-format json --print-timeout 8m) > out.json 2> err.log

# 3. Scoped implementation & tests
"$AGY" --print="Fix the timeout bug in src/payment/processor.py and run pytest tests/test_payment.py. Keep changes minimal." \
  --add-dir . --disable-slash-commands --mode accept-edits \
  --settings '{"toolPermission":"always-proceed","artifactReviewPolicy":"always-proceed"}' \
  --output-format json --print-timeout 10m > out.json 2> err.log
```

**Prompt, timeout & session-hygiene rules:**
- Pass `--disable-slash-commands` for arbitrary/path-prefixed prompts (omit only for `/<skill>` or `/usage`). Use `--print="..."` (or argv array) for programmatic/dash-prefixed prompts.
- **Never pipe `git diff | agy -p "..."`**: `-p` ignores stdin and drops piped data. Let `agy` read files/git natively or pass files via `--add-dir`.
- Set `--print-timeout 8m`–`15m` (`0s` waits forever, including background tasks) and size host timeouts `+60s` above it (`agy` executes up to 16 parallel-safe tool calls per turn since `v1.6.2`, retries rate limits up to 4m, and honors `--print-timeout` on `-p` slash commands since `v1.6.2`; the model stream idle timeout is **5m** since `v1.5.26`; OAuth tokens refresh on >1h turns). Since `v1.6.1`–`v1.6.2`, headless modes skip `/dev/tty`/`tmux` probes, fast/errored `-p` turns exit cleanly without hanging, and cancelled/errored `-p` runs terminate background/daemon tasks. Tune compaction with `AGY_CLI_AUTO_COMPACT_OVERRIDE` (`800K` or `80%`).
- **Headless visibility (`v1.6.0`)**: `-p`/`stream-json` sessions are excluded from Remote Control conversation lists, notifications, and search until interactively resumed — find them via `agy conversations list`, `-r <id>`, or Agent View instead of the browser view.
- **Disk hygiene for frequent harness runs**: Since `v1.5.15`, `agy` keeps all saved conversations indefinitely (no 500-session auto-prune). Periodically run `agy conversations clean --older-than 30d --yes` or `agy conversations compact --yes` (preview with `--dry-run`).

### 5. `--dangerously-skip-permissions` Guardrail
Pass `--dangerously-skip-permissions` **ONLY** when the user explicitly names that flag. It triggers host approval prompts in Codex/Claude Code and cannot bypass protected-command denylists, Enterprise admin policies, or `--remote-agent` permission presets (startup race fixed in `v1.6.3`: admin controls and remote presets take immediate precedence over `--dangerously-skip-permissions` and `--sandbox`). On denial, add only that rule to `--settings '{"permissions":{"allow":[...]}}'` and retry (unless a `shared` `ask`/`deny` rule blocks it).

### 6. Mandatory Completion & Denial Check
Check exit code and `[ -s out.json ]` **before** parsing JSON (non-zero exits may leave stdout empty). Never treat exit `0` alone as success:
- Inspect `.status`, `.response` (or `.structured_output` with `--json-schema` + `--output-format json`), `.finished_reason` (`print_timeout`, `interrupted`, `error`; omitted when clean), `.denied_actions[]`, and `.conversation_id`. Note `read_file` output carries no `<line>:` prefixes since `v1.6.1` (including `stream-json`) — do not parse tool output assuming them.
- On `print_timeout`, recover via `-r <id>` / `--conversation <id>` ("Stop exploring; summarize collected findings without tools"). Unknown IDs fail fast (non-zero) instead of starting a new session. On non-empty `denied_actions`, add the needed `permissions.allow` rule (with `"toolPermission":"request-review"`) and retry.

## Core Headless Flags & Exit Codes

| Flag | Purpose |
| :--- | :--- |
| `-p`, `--print=<text>` | Single headless prompt (string arg required; never bare `-p --<flag>`). |
| `--settings <json\|path>` | Session-only `settings.json` overrides (`{...}` = inline JSON, else file). |
| `--mode <mode>` | `accept-edits`, `auto`, or `plan` (never `--mode default`). |
| `--model` / `--effort` | Slug from `agy models`; effort `low`, `medium`, `high`, `xhigh`, `max` (`--help` also lists `none`, but per-model availability governs — `none` is rejected for Neon). |
| `--add-dir <path>` | Add directory to workspace scope (repeatable; always pass). |
| `--output-format` / `--input-format` | Output: `text`, `json`, `stream-json`. Input: `text`, `stream-json`. |
| `--json-schema <json\|path>` | Structured output (object schema or primitive; pair with `json`, read `.structured_output`). |
| `--print-timeout <dur>` | Print deadline (`0s` = unlimited, waits for background tasks). |
| `--disable-slash-commands` | Treat leading `/` prompts as literal text in `-p`. |
| `-r`, `--resume`, `--conversation <id>` / `-c` | Resume conversation by ID (unknown ID exits non-zero) or continue latest in workspace. |
| `--agent <name>` | Custom Markdown or built-in agent (unknown exits `1` in `-p`). |

Run `agy --help` / `agy <subcmd> --help` or see [resources/cheat_sheet.md](resources/cheat_sheet.md) for all flags, subcommands (`usage`, `conversations`, `acp`, `mcp`, `plugin`), `--settings` enums, sandbox/auto rules, env vars, and Gemini CLI migration.

- **Exit `0`**: Success (including retried requests), mid-turn `--print-timeout` partial output (check `.finished_reason`), or headless denial (check `.denied_actions`).
- **Exit `1`**: Invalid flags/settings/schema, unknown `--conversation` / `-r` ID, unavailable `--effort`, unknown `--agent`, `/credits` without credits, `PreInvocation` hook block, or host sandbox blocking `~/.gemini/antigravity-cli/`.
- **Exit `2`**: Flag conflict (`-p` + `-i`, bare `-p --<flag>`, bad `--input-format`/`--print-timeout`), interactive-only `/clear` in `-p`, or `GEMINI_API_KEY` with `agy usage`, `/usage`, `/quota`, `/credits`, `--remote-control`, `--remote-agent`, or `-p --version` (`v1.6.1`).
- **Exit `3`**: Fatal API/model error (`AGY_ERROR: {...}` on stderr, including empty Enterprise prepaid wallet, unavailable model/org policy/billing, or TLS errors) or `--print-timeout` killing active background tasks. Since `v1.6.3`, print mode marks **timeouts as retryable** and **TLS certificate / unavailable-model errors as non-retryable** (unavailable models stop immediately without retrying).

## Delegate to `agy` vs. Keep Locally
- **Delegate to `agy`**: Independent cross-model plan/code/security reviews, large-context or PDF/multimodal analysis, isolated worktree edits, and parallel `run_workflow` fan-out.
- **Keep locally**: Trivial single-file edits, tight host-context loops, or steps needing host-only MCP tools/state.
- Full decision guide & orchestration selector: [resources/delegation_playbook.md](resources/delegation_playbook.md).

## Where to Go Next
- **Deep delegation, `stream-json`, `git worktree` coding, parallel fan-out, Python wrapper**: [resources/delegation_playbook.md](resources/delegation_playbook.md)
- **All CLI flags, subcommands (`usage`, `conversations`, `acp`, `mcp`, `plugin`), `--settings` schema, sandbox/auto, env vars, Gemini migration**: [resources/cheat_sheet.md](resources/cheat_sheet.md)
- **Custom agents, swarms, `run_workflow`, plugin authoring, hooks (`overwriteResult`), skill discovery**: [resources/agents_and_customization.md](resources/agents_and_customization.md)
- **Interactive TUI, Vim mode, `/thinking`, transcript mode, `/swarm board`, `/projects`, `/diff`, OSC 7501**: [resources/tui_reference.md](resources/tui_reference.md)
- **Categorized runnable automation recipes**: [examples/usage_patterns.md](examples/usage_patterns.md)

## Troubleshooting
- **`agy: command not found`**: Invoke `$HOME/.local/bin/agy` or prepend `$HOME/.local/bin` to `PATH`.
- **`open ~/.gemini/antigravity-cli/installation_id: operation not permitted`**: Escalate `agy` out of outer host sandbox and omit `--sandbox`.
- **Read-only run edited files (or denied `read_file`)**: Bare `{"agentMode":""}` inherits saved `always-proceed`, while `"strict"` blocks even `read_file` in `-p`; use `"toolPermission":"request-review"` with `"permissions":{"allow":[]}` (or explicit read-only commands).
- **`command(git ...)` or MCP tool still denied when allowlisted**: `cd` into target repo first, use `"toolPermission":"request-review"` (not `"strict"`), and check `/permissions` for a `shared` `ask`/`deny` rule (`deny > ask > allow` since `v1.6.2`, so `ask` overrides `allow`).
- **Review asks to approve a plan**: Passed `--mode plan`; use `--settings '{"agentMode":"","toolPermission":"request-review","permissions":{"allow":[]}}'`.
- **Exit `2` (`-p took "--..." as its prompt`)**: Omit `-p` (or pass `-p ""`) with `--input-format stream-json`.
- **Exit `2` on `agy usage`, `/usage`, `/quota`, `/credits`, `--remote-control`, `--remote-agent`**: Active `GEMINI_API_KEY` disables these; skip quota checks under API-key auth.
- **Exit `1` (`conversation "<id>" not found`)**: Headless `-r`/`--conversation` fails fast on invalid IDs (`v1.5.20+`); verify IDs with `agy conversations list`.
- **Exit `1` (`has no "<level>" effort`)**: Effort unsupported for model/sign-in (`max` is Claude-only on built-in models); pick a slug from `agy models`.
- **Exit `3`**: Parse `sed -n 's/^AGY_ERROR:[[:space:]]*//p' err.log | jq .`; do not retry non-retryable errors (TLS certificate, unavailable model/license/GCP org policy/billing, empty Enterprise prepaid wallet, `v1.6.3`); switch `--model` pool only if `agy usage --json` shows `remaining_fraction == 0` or the model is unavailable for the account.
