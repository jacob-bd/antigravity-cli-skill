# `agy` Custom Agents, Workflows, Swarms & Customization (v1.6.3)

Reference for custom Markdown agents, dynamic Python workflows (`run_workflow`), multi-agent swarms, customization manifests, plugin authoring/validation, lifecycle hooks (`hooks.json`), and skill metadata.

## Contents

- [Custom Markdown Agents](#custom-markdown-agents)
- [Dynamic Workflows (`run_workflow`)](#dynamic-workflows-run_workflow)
- [Multi-Agent Swarms & Teamwork](#multi-agent-swarms--teamwork)
- [Customization Discovery, Rules & Manifests](#customization-discovery-rules--manifests)
- [Plugins: Authoring, Import & Validation](#plugins-authoring-import--validation)
- [Lifecycle Hooks (`hooks.json`)](#lifecycle-hooks-hooksjson)
- [Skill Metadata & Live Reload](#skill-metadata--live-reload)

---

## Custom Markdown Agents

Antigravity CLI defines custom primary agents and specialized subagents as Markdown files with YAML frontmatter.

### Storage Locations
- **Project Agents**: `.agents/agents/<name>.md` (auto-discovered walking up to the repository root).
- **Global Agents**: `~/.gemini/config/agents/<name>.md`.

### Complete Agent Schema
```markdown
---
name: backend-architect
description: Senior backend systems engineer specialized in Go and distributed systems
mainAgent: true
subagent: true
hidden: false
model: pro
commandExecutionPolicy: ask
inheritCustomizations: true
excludeDefaultComponents: false
rules:
  - .agents/rules/go-standards.md
agents:
  - database-specialist
  - test-engineer
---

# Backend Architect System Prompt
You are a Staff Software Engineer. Focus on high-throughput architecture, clean concurrency models, and resilient error recovery.
```

### Frontmatter Fields
- `name` *(string)*: Unique identifier.
- `description` *(string)*: Description shown in `/agents` (supports unquoted colons).
- `mainAgent` *(boolean)*: If `true`, launchable directly via `agy --agent <name>`.
- `subagent` *(boolean)*: If `true`, callable as a subagent by other agents.
- `hidden` *(boolean)*: If `true`, hides the agent from `/agents` pickers (built-in `browser` is subagent-only).
- `model` *(string)*: Model tier (`flash`, `pro`, `inherit`) or explicit model slug. On personal Google Accounts where the main conversation uses a Gemini model, subagents can run on **any Gemini model enabled in the model picker** (`v1.6.2`).
- `commandExecutionPolicy` *(string)*: Tool execution policy (`ask`, `allow`). Plugin agents set to `allow` cannot override Enterprise admin-enforced review policies.
- `inheritCustomizations` *(boolean)*: Inherit ambient skills, rules, and plugins.
- `excludeDefaultComponents` *(boolean)*: Opt out of default prompt sections and baseline tools.
- `rules` *(string[])*: Explicit rule file paths applied unconditionally.
- `agents` *(string[])*: Explicit subagent dependencies declared for this agent.

### Subagent Orchestration & Isolation
- **Direct Subagent Messaging**: Type `@<subagent-name> <instruction>` in the prompt to message a running or completed subagent directly (with autocomplete).
- **Roster Auto-Injection**: Custom agents listing `invoke_subagent` in their tools automatically receive the available subagent roster and instructions.
- **Model & Blocked-Tool Display**: Subagent rows above the prompt and `/agents` show each subagent's active model and the exact tool it is waiting on (e.g., `Blocked · AskQuestion`); status-line JSON includes `model` on each `subagents` entry.
- **Built-in Image Generator**: Image generation requests delegate to the built-in `image-generator` subagent (up to 3 attempts, saved to conversation artifacts).
- **Dirty-State Worktrees & Non-VCS Copies**: Subagent, `/swarm`, and `run_workflow` Git worktrees under `<appDataDir>/worktrees/` inherit staged, unstaged, and untracked local changes; since `v1.6.3`, untracked nested Git repositories and other non-regular entries are skipped instead of failing worktree creation (while symlinks and other uncommitted edits are kept). Failed subagent launches automatically clean up their created worktree/copy (`v1.6.2`). Outside version control, agents can receive an isolated directory copy (up to 100,000 entries / 4 GiB).
- **Cross-Subagent Permissions & Compaction**: Approving a permission applies across the entire conversation tree. Compacting a subagent retains the parent's 10 most recent messages.
- **Non-Interactive by Default (`v1.6.0`)**: Subagents, hidden `run_workflow` workers, and `/btw` questions branched from subagents omit interactive prompt tools such as `ask_question` and `update_steps` unless explicitly configured, and `self`/hidden workers time out after 60s on unanswered permission prompts instead of stalling indefinitely — do not design children that wait for user input.

---

## Dynamic Workflows (`run_workflow`)

`run_workflow` is a built-in model tool (not a CLI flag) that executes a Python script using the CLI's bundled Python (no local Python install required) to orchestrate parallel or staged agent work programmatically. Ask for a workflow in your prompt when work splits into loops, fan-out/aggregate passes, or multi-stage pipelines.

### Script Primitives

| Primitive | Behavior |
| :--- | :--- |
| `phase(name)` | Starts a named UI phase grouping subsequent logs and agent cards. |
| `log(*args)` | Appends a line to workflow logs and the UI. |
| `agent(prompt=None, schema=None, role=None, type_name="self", workspace="inherit", model=None)` | Defines a workflow agent (lazy until awaited or called). `schema` (JSON schema dict/string) is required; the agent returns structured data via its `finish` tool. `await agent(...)` runs once; `a = agent(...)` followed by `await a(prompt, schema)` keeps multi-turn context across calls. After an awaited run finishes (or fails post-creation), the read-only `a.conversation_id` holds the child conversation ID (`None` before/in-flight/cancelled, `v1.5.26`). |
| `parallel(items, fn)` | Runs `fn(item)` concurrently and returns results in item order; if one fails, remaining tasks cancel. |
| `pipeline(items, fn)` | Runs and awaits `fn(item)` sequentially in item order. |
| `call_tool(name, **args)` | Invokes allowed tools directly from Python **where the tool description lists `call_tool`** (`ToolError` is injected only then); raises `ToolError` (`.denied` is `True` on permission/hook denial; workflows cannot prompt the user). |
| `trajectory(last=None, types=None, tools=None, min_index=None, max_index=None)` | Reads earlier parent-conversation steps captured before `run_workflow` started. |
| `tokens_used(agent_or_scope=None)` | Token dict (`input_tokens`, `output_tokens`, `cache_read_tokens`, `total_tokens`) for the workflow, an `agent()` handle, or a `with_budget` scope (`v1.6.1`). |
| `with_budget(awaitable_or_callable, max_tokens=None, max_agents=None, max_seconds=None, *, timeout=None)` | Runs work under token/agent/wall-clock caps; raises `BudgetExceeded` (`v1.6.1`, builtin `run-workflow` skill documents it). `max_tokens` includes `cache_read_tokens` and is checked only after a turn completes — pair with `max_agents`/`max_seconds`. |

- **`workspace` values**: `"inherit"` (shared workspace, best for readers), `"share"` (separate working copy sharing the repo), or `"branch"` (isolated clone for parallel editors).
- **`model` tiers**: `"inherit"` (default), `"flash_lite"`, `"flash"`, or `"pro"`.
- **Top-level `return`**: Scripts can end with a top-level `return <value>` statement to return the workflow's final result directly (`v1.5.14+`).
- **Local-file confinement (`v1.5.29`)**: Script paths are canonicalized, sibling `workflow.json` manifests join permission checks, scripts/manifests are verified unchanged between approval and execution, and local reads are bounded to regular files up to 1 MiB. Sandboxed scripts on Windows 11 24H2+ without a system Python get read-only access to the bundled runtime (`v1.6.0`).
- **Example**:
  ```python
  phase("Discover")
  files = await agent(
      "List Go files under pkg/auth that parse JWTs. Paths only.",
      schema={"type": "array", "items": {"type": "string"}},
  )
  phase("Audit")
  findings = await parallel(files, lambda f: agent(
      f"Review {f} for signature bypass bugs. Reply in 3 bullets or 'OK'.",
      schema={"type": "string"},
      role=f"Audit {f}",
      model="flash",
  ))
  for item in findings:
      log(item)
  ```

---

## Multi-Agent Swarms & Teamwork

- **`/swarm <task>` *(Preview & Quota Heavy)***: Turns the current session into a coordinator that spawns parallel worker agents collaborating over a shared message board (`swarm`, `post_message`, `read_board`, `swarm_wait`). Agents never auto-start a swarm unless you explicitly invoke `/swarm` (`v1.5.13`).
  - **Worker sizing & sharding**: Pass `n` (homogeneous copies) or `tasks` (per-worker slices) to `swarm{action:"add"}` to spawn `<name>-1`..`<name>-<k>` in one call.
  - **Context & workspace isolation**: Pass `fork: "<member>"` (or `"coordinator"`) to branch from warm context; pass `workspace: "share"` or `"branch"` for parallel editors (commit/land work before `kill`, which permanently deletes the workspace).
  - **Channels & board paging**: Large swarms can split board traffic into channels (`swarm{action:"channel", op:"create|subscribe|unsubscribe|list|archive"}`) and address whole areas with `@#channel` while keeping `main` for cross-area decisions. `read_board` trims pages to the 10 KB cap without skipping unseen `@mentions` (`v1.5.21`), and board wakeup notifications are attributed to `"system"` (`v1.5.16`).
  - **Quota & stalls**: Workers pause on quota errors instead of looping; switch a waiting worker's model in place via `swarm{action:"model", name, model}` without losing conversation history; `model` updates can target `all` workers or a numbered group prefix and revive stopped workers directly onto the new model (`v1.5.31`). Swarms no longer stall idle when an agent starts waiting for messages in the same step another tool call fails (`v1.6.2`). Optional `monitor` and `narrator` workers watch for stalls and maintain the UI overview.
  - **Headless / Remote Control caveat**: `/swarm board` (`Alt+S`) is interactive-only and cannot open in `-p` runs; since `v1.5.28` it is live in `--remote-agent` CLI sessions (tailing the remote sandbox board without waking stopped sandboxes), but it is still not the Remote Control browser view. Unquoted placeholder mentions (`@mention`) are rejected and unknown/killed member mentions warn instead of stalling (`v1.5.25`).
- **`/teamwork` Run Isolation**: Each `/teamwork` run stores state in its own directory under `<appDataDir>` rather than `.agents/teamwork/`, preventing concurrent workspace runs from colliding.

---

## Customization Discovery, Rules & Manifests

- **Dedicated Rule Budget**: Always-on and global rules (`GEMINI.md`, `AGENTS.md`, `.agents/rules/*.md`) have a **24,000-byte per-file cap** (truncated on line boundaries) and a dedicated **20,000-token aggregate budget** so rules never evict skills, workflows, subagents, or MCP tools (builtin skills no longer count against this budget, `v1.5.30`). Over-budget rules are demoted to file path pointers for on-demand reading; standalone `AGENTS.md`/`GEMINI.md` files may carry YAML frontmatter `description` (or `summary`) so the agent sees those summaries in the pointer list (`v1.5.23`). Workspace rule `@[label](path)` includes cannot traverse outside the workspace (`v1.5.32`); global rules/trusted plugins are unchanged.
- **Hierarchical `.agents/` & `.agent/` Loading**: Manifests (`skills.json`, `plugins.json`, `rules.json`, `agents.json`) merge from every `.agents/` directory between the working directory and the repository root; repo-relative paths inside singular `.agent/` manifests resolve from the repository root matching `.agents/` (`v1.5.21`).
- **One-Level Directory Scanning**: Directory entries in manifests scan only direct children unless nested sub-items are listed in `include_only`:
  ```json
  {
    "entries": [
      {
        "path": "shared_skills",
        "include_only": ["security/vuln-scanner", "compliance/license-check"],
        "exclude": ["experimental-.*"]
      }
    ]
  }
  ```
- **Workspace Confinement & Symlinks**: Workspace `.agents/plugins.json` and `.agents/skills.json` only load paths inside the workspace or repository root; absolute paths, `../`, and symlink escapes are skipped. Symlinked skills/rules under `~/.gemini/config/skills`, `~/.gemini/config/rules`, and `~/.gemini/antigravity-cli/skills` (including symlinked parents) are no longer falsely blocked by the system protection boundary, and symlinked `hooks.json` files prompt instead of hard-denying — permission checks still run on the resolved target (`v1.6.1`). Since `v1.6.2`: global rules symlinked to an already-loaded workspace rule are deduplicated, `GEMINI.md`/`AGENTS.md` files saved by the agent as conversation artifacts are not loaded as rules, and Windows directory junctions (`mklink /J`) are discovered properly for plugins, skills, and customizations.

---

## Plugins: Authoring, Import & Validation

- **Manifest & Layout**: Place `plugin.json` at the plugin root (or `.antigravity-plugin/plugin.json` / `.gemini-plugin/plugin.json`). Put skills in `skills/<skill>/SKILL.md`, agents in `agents/<agent>.md` (or root `agents.json`), rules in `rules/AGENTS.md` (not root `AGENTS.md`), MCP servers in `mcp_config.json` (or `mcp.json` when `plugin.json` declares an Agent Plugins `$schema`, `v1.5.14`), binaries in `bin/`, and persistent data in `PLUGIN_DATA`.
- **Native Plugin `hooks.json` Path**: Native plugins **must** place `hooks.json` directly at the plugin root (`<plugin_dir>/hooks.json`). `hooks/hooks.json` is only staged automatically when importing Claude Code or Gemini CLI extensions.
- **Sidecar Paths & Optional Auth**: `sidecar.json` supports `${HOME}` in `workspaceUris`/`accessGrants`; `auth.json` supports `"optional": true` on API key providers for free-tier unauthenticated use, plus `additionalAllowedUnauthenticatedHTTPHosts` (exact/wildcard hosts sandboxed plugin CLIs may reach without credential forwarding, `v1.5.29`).
- **Agent Plugins 1.1.0 (`v1.6.1`–`v1.6.2`)**: Portable `hooks.json` files load in local sessions, running `SessionStart`, `PreToolUse`, `PostToolUse`, `Stop`, and `UserPromptSubmit` (not `--remote-agent`); since `v1.6.2`, `/hooks` lists their hooks marked read-only.
- **Hook Review Gate & CLI Parity (`v1.6.2`–`v1.6.3`)**: `/plugin` shows a review step listing a plugin's hooks and commands before installing or enabling, and keeps unreviewed hooked plugins disabled with a `needs review` badge. `/plugin install` (interactive and `-p`) accepts bare plugin names without `@<marketplace>` and `github.com` URLs; `agy plugin uninstall` (not installed) and `agy plugin import` (failed import) exit non-zero. Plugin listings and details tolerate comments and trailing commas in `plugin.json` and `mcp_config.json` (`v1.6.3`).
- **Pre-Install & CI Validation (`agy plugin validate [target] [--strict] [--json]`)**:
  - `target` accepts a local directory or `plugin.json` (default `.`), a `.zip` file or `https://` zip URL, a GitHub repo or subfolder URL (`https://github.com/<owner>/<repo>/tree/<branch>/<path>`), or a `marketplace.json` file/URL (fetched to a temp dir, never installed or run).
  - Validates `name` (kebab-case), `category`, `author`/`homepage`/`repository`, `logo`/`iconUri`, skills (including folder-name fallback), agents, rules, `hooks.json` (including Agent Plugins 1.1.0 portable files and `UserPromptSubmit`, `v1.5.23`), sidecars, context providers, and `extensions["com.google.antigravity"]`. Handles UTF-8 BOM in `plugin.json` and `hooks.json`. Errors when an `mcp_<plugin>_<server>_` tool-name prefix blocks tools from loading (64-char/charset limits) and warns when little room remains (`v1.5.25`); warns when components sit under dot-prefixed/`__pycache__` paths dropped from Marketplace bundles (`v1.5.28`).
  - Emits JSON findings under `.findings[]`. Warns if hook commands reference `${PLUGIN_ROOT}` / `$PLUGIN_ROOT` instead of relative paths (fails only with `--strict`).
- **Claude & Gemini Import (`agy plugin import claude|gemini`)**: Converts Claude Code marketplace plugins, remote HTTP MCPs, `.mcp.json`, manifest `"skills"` arrays, `commands/` into named skills, and `PreToolUse`/`PostToolUse`/`Stop`/`SessionStart` hooks (mapping tool matchers such as `Bash` -> `run_command`, 60s default timeout).
- **Atomic Installs & Enterprise Controls**: Installs swap atomically with rollback on failure, work with `GEMINI_API_KEY` for `<plugin>@<marketplace>` installs (`v1.5.14`), reject symlinks escaping the plugin (including symlinked workspaces, `v1.6.2`), FIFOs, and device files, refuse `https://` to `http://` marketplace redirects, and send account identity checks only to declared public `https://` hosts (`v1.6.2`). When managed admin settings set `pluginControls.pluginsDisabled: true`, built-in plugins stay enabled (`v1.5.16`) while installed, workspace, and marketplace plugins are blocked pre-login and running plugin processes stop immediately if disabled mid-session. Organizations without cloud admin controls can enforce `agentControls`/`browserControls`/`mcpControls`/`featureControls` via an MDM-deployed `admin_settings.json` (cloud admin wins where it applies, `v1.5.32`).

---

## Lifecycle Hooks (`hooks.json`)

Hooks intercept the agent lifecycle in `.agents/hooks.json`, `~/.gemini/config/hooks.json`, or `<plugin_dir>/hooks.json`.

**Important JSON conventions (protojson):**
- Every top-level key in `hooks.json` is a **named hook group** (e.g., `"prompt-guard"`, `"test-gate"`), not a bare event name.
- All stdin/stdout JSON keys use **camelCase** (`conversationId`, `hookEventName`, `lastUserInput`, `continuationActive`, `toolCall.id`).
- Hook commands run synchronously (`sh -c` on Unix, `cmd /c` on Windows; default timeout 30s) with the directory containing `hooks.json` as their working directory. On Linux/macOS, timing out or canceling a hook terminates its entire process group (`v1.5.14`). Plugin hooks also receive `PLUGIN_ROOT` and `PLUGIN_DATA` environment variables.

### Structure & Event Types

```json
{
  "safety-gate": {
    "PreToolUse": [
      {
        "matcher": "run_command",
        "hooks": [
          { "type": "command", "command": "./hooks/check-cmd.sh", "timeout": 15 }
        ]
      }
    ],
    "PreInvocation": [
      { "type": "command", "command": "./hooks/screen-prompt.sh" }
    ],
    "Stop": [
      { "type": "command", "command": "./hooks/verify-once.sh" }
    ]
  }
}
```

- **Grouped events (require `matcher` + `hooks` array)**: `PreToolUse`, `PostToolUse` (matcher regex against tool name such as `"*"`, `"run_command"`, `"run_command|view_file"`).
- **Flat events (array of handler objects directly)**: `SessionStart`, `PreInvocation`, `PostInvocation`, `Stop`. Agent Plugins 1.1.0 portable `hooks.json` may also use `UserPromptSubmit` in local sessions (`v1.6.1`).
- **Common stdin fields**: `conversationId`, `workspacePaths`, `transcriptPath`, `artifactDirectoryPath`, `modelName`, `lastUserInput`, `hookEventName`, `cwd` (agent's working directory).

### Event Contracts

1. **`PreToolUse`**:
   - Stdin adds `toolCall: { "id", "name", "args" }` and `stepIdx`.
   - Stdout: `{"decision": "allow" | "deny" | "ask" | "force_ask", "reason": "...", "permissionOverrides": [...], "overwrite": { ... }}`.
   - `overwrite` performs a shallow top-level merge into tool call arguments before execution; permission prompts, previews, and `agy acp` tool notifications show the rewritten call (`v1.6.2`).
   - **Admin precedence**: `PreToolUse` returning `"allow"` cannot bypass organization admin-enforced review policies for unsandboxed commands or out-of-workspace file access.
   - **Fail-open since `v1.5.25`**: user/workspace `PreToolUse` hooks fail **open** on execution errors (missing binary, timeout, invalid JSON, unrecognized decision) instead of blocking every matching call — a safety gate must exit `0` with explicit `{"decision": "deny"}`. Exit `0` with `{}`/no `decision` now defaults to `"allow"` with normal permission checks (`v1.5.30`; explicit legacy deny fields and organization-required hooks remain fail-closed). Returning `ask`/`force_ask`/`deny_unless_prior_grant`/`deny` for a tool without static permission resources prompts interactively and is denied in headless/autonomous runs (`v1.5.27`).
2. **`PostToolUse`**:
   - Stdin adds matching `toolCall` (`id` matches `PreToolUse`), `stepIdx`, and optional `error`.
   - Stdout: `{}` or `{"overwriteResult": ...}` (`v1.5.21`) to replace or redact tool output before the model sees it (Agent Plugins `PostToolUse` hooks returning `additional_context` also take effect as of `v1.5.21`).
3. **`SessionStart` / `PreInvocation` / `PostInvocation`**:
   - To block a prompt before calling the model in `PreInvocation` (causing `-p` to exit `1`), nest `errorMessage` inside `injectSteps` and set `terminationBehavior: "terminate"`:
     ```json
     {
       "injectSteps": [
         {
           "errorMessage": {
             "userMessage": "Blocked: prompt contains sensitive credentials."
           }
         }
       ],
       "terminationBehavior": "terminate"
     }
     ```
   - `PostInvocation` also supports `"terminationBehavior": "force_continue"`.
   - `injectSteps` also supports `{"systemMessage": {"systemMessage": "...", "metadata": {"user_markdown": "..."}}}` and `{"userMessage": "..."}`.
4. **`Stop`**:
   - Stdin adds `executionNum`, `terminationReason` (`NO_TOOL_CALL`, `MAX_INVOCATIONS`, `ERROR`, `USER_CANCELED`, etc.), `fullyIdle`, and **`continuationActive`** (`true` while the agent is already continuing from an earlier `Stop` hook in this turn — check it to prevent infinite loops).
   - Stdout: Return **`{"decision": "continue", "reason": "..."}`** to block stopping and inject `reason` as a system message. Any other `decision` value (or `{}`) allows the agent to stop. See [../examples/usage_patterns.md](../examples/usage_patterns.md) for a complete runnable `Stop` hook script.

---

## Skill Metadata & Live Reload

- **Cross-Tool Global Discovery (`v1.5.16`)**: User-global skills auto-discover from both `~/.gemini/config/skills/` and `~/.agents/skills/` (`~/.gemini` wins on name collisions), so cross-tool Agent Skills work automatically in `/skills`, `/` autocomplete, and agent turns.
- **Versioned Skill Directories (`v1.5.21`)**: For `<package>/<version>/SKILL.md` layouts, `agy` loads only one version (`stable`, or the highest SemVer version) instead of every version subfolder.
- **Folder-Name Fallback**: If a skill's `SKILL.md` omits `name` in frontmatter, `agy` names it after its parent directory instead of colliding as `SKILL`.
- **Visual Branding**: Add `metadata.icon` (e.g., `icon: 🛡️`) in `SKILL.md` frontmatter.
- **Silent Skills**: Set `disable-slash-command: true` to keep a skill model-invocable without listing it in the `/` menu.
- **Live Reload & Compaction Reminders**: Run `/skills reload` inside the TUI to reload local skills without restarting (preserves cloud skills in `--remote-agent` sessions). During context compaction (`v1.6.2`), `agy` lists already-read skills and reminds the agent to re-read them so skill instructions survive long sessions.
