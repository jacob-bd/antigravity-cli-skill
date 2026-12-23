# `agy` Interactive Interface (TUI) & Remote Control Reference (v1.6.3)

Reference for interactive TUI editing, slash commands, altscreen controls, `/thinking`, transcript mode, `/swarm board`, `--remote-agent` sessions, Remote Control browser view, and OSC 7501 status reporting.

## Contents

- [Modal Vim Editing](#modal-vim-editing)
- [Model, Effort & Mode Switching](#model-effort--mode-switching)
- [Settings, Rendering & Altscreen](#settings-rendering--altscreen)
- [Swarms & Live Board](#swarms--live-board)
- [Local Projects & Remote Agent Sessions](#local-projects--remote-agent-sessions)
- [Quick TUI Commands & Workflows](#quick-tui-commands--workflows)
- [Artifact Viewer & Media Paste](#artifact-viewer--media-paste)
- [Remote Control Browser View](#remote-control-browser-view)
- [Agent View, Shared Server & Hub](#agent-view-shared-server--hub)
- [Terminal Status Reporting (OSC 7501)](#terminal-status-reporting-osc-7501)

---

## Modal Vim Editing

Enable in `/settings` under `Editor Mode` -> `Vim`:
- **Modes**: Normal, Insert, Visual, Visual Line (active mode badge appears in the status line). Mouse selections outside Insert mode in altscreen enter characterwise Visual mode (`v1.5.17`).
- **Motions & Counts**: Numeric counts work across operators, motions, and text objects (`3dw`, `2d3w`, `3dd`, `3x`, `[count]G`, `2di(`), plus `r<space>`, `f<space>`, `df<space>`, and grapheme-cluster-safe Unicode/ZWJ emoji handling across `p`, `f`/`F`/`t`/`T`, and Visual/inclusive operators (`v1.5.21`).
- **Vim-Accurate Undo/Redo**: `u` undoes one command at a time (no time-based grouping); changes entering Insert mode (`cw`, `o`) undo together with everything typed before `Esc`; undoing or redoing an operator (`dd`, `diw`) places the cursor at the start of the changed text.
- **Submission & Shell Mode**: Submit from Normal mode with `Ctrl+S` or `Ctrl+Enter`. Enable `Insert First` to start in Insert mode where `Enter` submits and `Shift+Enter` / `Ctrl+J` inserts newlines. `Enter` executes `!` shell commands directly in Vim mode (`v1.5.13`).
- **Custom Keybindings**: Configure `vim.*` scopes in `keybindings.json`.

---

## Model, Effort & Mode Switching

- **Switch Default Model**: `/model <name>` (base names work without `--effort`; picker supports live fuzzy search).
- **One-Shot Model Turn**: `/model <name> <prompt>` runs a single turn on `<name>` and automatically reverts to the session default on the next turn (queued prompts wait until their turn starts before switching).
- **Orchestrator Planner & Executor Selector**: On consumer plans in local sessions (`v1.5.14`–`v1.5.17`), the single `Orchestrator` row in `/model` lets you pick both `Planner` and `Executor` models and each one's thinking `Effort` (`Tab` / `Shift+Tab` moves between fields, `←`/`→` changes values; default effort `high`; picking the same model and effort for both runs single-agent directly; saved under `"orchestrator"` in `settings.json` / `--settings`).
- **Effort & Modes**: `/effort <level>` adjusts reasoning effort (`low`–`max`, depending on model/account). `Shift+Tab` cycles execution modes.

---

## Settings, Rendering & Altscreen

- **Fast `/config` Navigation & Labels**: Press `←` / `→` on a highlighted setting to cycle and save immediately. Multi-setting groups (`Editor Mode`, `Voice`) collapse into summary rows that open `Settings › <Group>` sub-pages (`Enter`/`→`, `Esc` back), while root search searches nested settings directly (`v1.5.20`). Since `v1.6.2`, `Agent Mode`'s `default` option is labeled **`request review`** (saved `agentMode: ""` and `--mode` unchanged), and `Enable Telemetry` reflects your account setting (disabled with a reason when turned off for the account).
- **Full Screen (`altscreen`) Rendering Mode** (setting key `altScreenMode`):
  - **Prompt Box Mouse & Anchoring**: The prompt bar stays anchored at the bottom on new/short/`Ctrl+L`-cleared sessions (`v1.5.16`). Click to position the cursor or drag/double-click to select text inside the prompt box for typing, paste replacement, `Ctrl+C`, or `Ctrl+X` (`v1.5.17`).
  - **Click-to-Expand & Scroll Pill**: Click tool groups, thoughts, attached images, or multi-line command output to expand/collapse individually; expandable targets highlight on hover. While scrolled up, clicking the `↓ N lines · M turns` scroll indicator jumps straight to the bottom (`v1.5.19`).
  - **Live Step Checklist & Timers**: Multi-step turns using `update_steps` display `N/M steps` and an auto-hiding checklist of up to seven steps above the prompt (`v1.5.16`). The status line times thinking (`Thinking... 12s`) and each running tool (`Running command... 18s`) separately (`v1.5.16`).
  - **Clean Markdown, Widgets & Approvals**: Headings render styled (bold, italic, underline) without raw `##`–`######` markers, wide tables wrap cleanly, dragging inside a Markdown table copies column-aware cells without borders (`v1.5.13`), and mouse-copying wrapped prompts preserves original text without synthetic line breaks. Local HTML `<agent-embed>` widgets render a sibling `.md` file when present, or a clickable link otherwise (`v1.6.2`). Pressing `Tab` to amend when rejecting a file-edit/creation approval preserves expanded-diff inline comments in a 5-row scrolling box (`v1.6.3`). Local auto-titles use short sentence-case summaries in your message's language (skipping bare greetings/pleasantries) and fall back across models on timeout/capacity (`v1.6.3`). `edit_file` rejects missing replacement text and whole-file overwrites preserve CRLF line endings (`v1.6.2`).
- **Live Thinking (`/thinking`)**: `/thinking [on|off]` (saved as `"showThinking"` in `settings.json`, off by default) streams full model thinking live in the transcript and keeps finished thoughts expanded (`v1.5.14`).
- **Queued Messages**: Configure `"queuedMessages": "queue"` (default) or `"send-immediately"` (joins the current turn and is read after the current step). Press `alt+m` to send using the opposite behavior. Native macOS Option shortcuts and non-QWERTY layouts (`v1.5.13`) work out of the box (set `AGY_CLI_MAC_OPTION_AS_ALT=0` to revert Option-as-Alt).
- **Verbosity Modes** (default `medium`): `high` (full tool calls, payloads, thoughts), `medium` (grouped summaries like `Explored 14 files` + command outputs; expanded groups preserve header colors behind a `│` gutter), `low` (minimal output + token metric tables).
- **`GEMINI_API_KEY` TUI Behavior**: Unsupported commands (`/usage`, `/quota`, `/credits`, `/remote-control`, `/voice`, `/record`), the red `AI: Out of credits` badge, and the `Use AI Credits` config row are automatically hidden when connecting with an API key.

---

## Swarms & Live Board

- **`/swarm <task>`**: Starts a coordinator + parallel worker swarm over a shared message board.
- **Active-Items Tray**: Shows `● Swarm(<title>)` with latest post/count while running and `Done` when finished (`Enter` opens board; `alt+x` / `swarm.dismiss` dismisses).
- **`/swarm board` (`alt+s` / `swarm.board`)**: Full-screen view with a live `Overview` section (`Overview · N of M tasks done` plus up to six workstream threads on terminals >= 28 rows tall, `v1.5.14`), `Roster`, `Posts`, and `Message` panes (plus Kitty graphics bee animations / pixel-art queen):
  - `Tab` / `Shift+Tab`: Switch panes
  - `z`: Zoom focused pane
  - `Enter`: Show or hide message
  - `[` / `]`: Step through posts
  - `p`: Filter feed to one member's posts and mentions
  - `o`: Open member subagent details (`Esc` returns to board preserving selection, filter, focus, and zoom)
  - `f`: Follow new posts; `Esc`: Back out

---

## Local Projects & Remote Agent Sessions

- **`/projects`**: List projects (current marked, followed by up to 10 most recently and frequently used projects in both local and `--remote-agent` sessions, `v1.6.2`), create a project from a name and folder paths (absolute, `~`, or relative), rename/edit folders, or switch projects (starts a new conversation).
- **`--remote-agent` Sessions**:
  - Header shows `remote workspace`; `@`-mention searches remote files; `/config` separates `TUI` and `Remote Agent` tabs; `/skills` lists cloud plugin skills under `Remote agent skills`; `/model` marks unsupported models and hides local custom models (`v1.5.14`).
  - **Execution Modes (`default`, `accept-edits`, `plan`)**: `Shift+Tab` cycles between `default` (prompts before remote edits), `accept-edits`, and `plan` (`v1.5.14`) for the session. Set your saved remote default under `Agent Mode` on the `Remote Agent` tab of `/config`. That tab's separate `Permission Preset` offers `proceed-in-sandbox` and `always-proceed (turbo)` (`v1.5.26`) and takes immediate precedence over `--dangerously-skip-permissions` and `--sandbox` (`v1.6.3`).
  - **Remote conveniences**: `!` runs commands in a fresh remote sandbox terminal (`v1.5.23`); `/credentials` (`/creds`) manages cloud credentials in a masked panel without saving secrets to history (`v1.5.26`); `/diff` shows `All Changes` (remote Git repos) and `Per Turn` diffs without waking stopped environments (`Commit Tree` hidden) and custom status lines receive the remote workspace's `vcs` field (`v1.6.3`); `/rewind` (`/undo`) and double-`Esc` rewind work in remote sessions (`v1.6.2`); cloud project create/edit offers an optional `setup.sh` Setup Script step (`v1.5.25`); voice dictation works in remote-agent sessions (`v1.5.24`); per-file inline attachments cap at **8 MiB** (`v1.5.29`) — the Remote Control browser view below keeps its separate 20 MB upload limit.

---

## Quick TUI Commands & Workflows

| Command / Shortcut | Purpose |
| :--- | :--- |
| `!<cmd>` | Run a local shell command inline without burning a model turn (streams stdout/stderr in order). `Esc` exits `!` mode/focused items before interrupting a running turn (`v1.5.32`). |
| `/btw <query>` | Ask a side question in a card with live read-only tool calls (inherits `Orchestrator` config, `v1.5.15`; permission-requiring tools auto-deny; runs until finished or `Esc`). Copy result with `/copy btw`. In `--remote-agent` consumer sessions it is single-shot with **no tool calls** after the first message (`v1.6.0`). |
| `/thinking [on\|off]` | Stream live model thinking in the transcript and keep finished thoughts expanded (`showThinking`, `v1.5.14`). |
| `Esc` `Esc` (empty prompt) | **Transcript mode** in altscreen (`v1.5.19`): browse history, search with `/`, jump prompts with `[`/`]`, press `c` to copy the focused prompt (`v1.5.29`), press `r` for chat-only rewind (leaves files untouched). In inline mode, opens the chat-only rewind picker directly. |
| `/diff` | Interactive diff viewer (local and `--remote-agent`, `v1.6.3`; remote shows `All Changes` + `Per Turn` without waking stopped sandboxes and hides `Commit Tree`) with mouse click, wheel/drag scroll, and clean-code drag-copy (`Shift`+drag for native selection, `v1.5.21`), plus `←`/`→` switch files, `/` search (`n`/`N`, incl. `f:`/`-f:` file-path filters since `v1.5.29`), `[`/`]` Per Turn jump, `Ctrl+O` fold, `f` changes-only, Commit Tree. |
| `/rewind` (`/undo`) | Inspect relative timestamps and rewind conversation state **and** workspace file snapshots (also works in `--remote-agent` alongside double-`Esc` rewind, `v1.6.2`; for local chat-only rewind, use `Esc` `Esc` -> `r`). |
| `/fork` | Branch the current conversation cleanly. Switches immediately without re-loading full history; for large artifact/scratch folders, points the forked agent at the original folder instead of copying (fast, but **deleting the original conversation also deletes those shared files**). |
| `/resume [<id-prefix>]` | Open the conversation picker (`Ctrl+F` toggles directory grouping; searches full text on `GEMINI_API_KEY` too, `v1.5.19`) or jump directly to any unique ID prefix. |
| `/rename <title>` | Rename the active conversation title (also works before your first message by creating an empty named conversation, `v1.5.19`). |
| `/compact [message]` | Summarize conversation history to free context (lists already-read skills and reminds the agent to re-read them in long sessions, `v1.6.2`); if `message` is given, answers it afterward (`Esc` cancels). |
| `/grill-me [task]` | Interactive design interview asking related questions together in rounds, each with a recommended answer (`v1.6.2`). |
| `/context` | Inspect token usage and the active auto-compaction threshold row (including `AGY_CLI_AUTO_COMPACT_OVERRIDE`, `v1.5.15`). |
| `/usage` (`/quota`) | Inspect model quota pools (formats >=24h reset countdowns as `Xd Xh Xm`, `v1.5.17`, and refreshes live during >1m turns, `v1.5.16`). |
| `/copy [n\|btw]` | Copy latest response, `n`-th response, or active `/btw` answer to clipboard (works over SSH). |
| `/skills reload` | Hot-reload discovered skills and slash commands without restarting the session. |
| `/voice` (`F5`) | Voice dictation (auto-finalizes at 3m30s; over SSH without a forwarded mic it stops immediately and explains `agy mic-serve`, `v1.6.2`; unavailable with `GEMINI_API_KEY`). |

---

## Artifact Viewer & Media Paste

- **Inline Kitty Graphics**: Renders LaTeX math and Mermaid flowcharts/sequence diagrams on Kitty-compatible terminals, with Unicode ASCII fallback (`AGY_CLI_GRAPHICS=kitty` forces image mode inside `tmux`/`screen` when passthrough is configured — renamed from `CLI_GRAPHICS` in `v1.5.25`, old name no longer read; tmux 3.3+ needs `allow-passthrough on`).
- **Controls**: `m` cycles display mode (Image, ASCII, Raw); `t` opens outline; `Left`/`Right` pans wide diagrams; `Ctrl+D`/`Ctrl+U` half-page scrolls; `Ctrl+=`/`Ctrl+-` zooms; `Ctrl+G` opens in `$EDITOR`.
- **Image Paste & Drag-and-Drop**: `Cmd+V` / `Ctrl+Shift+V` and file drag-and-drop attach images directly (including over SSH with X11/Wayland forwarding). Image/media-only prompts without text submit and render since `v1.6.1` (recalled queued messages keep their media, labeled `(attached media)`).

---

## Remote Control Browser View

When connected via `--remote-control`, `/remote-control`, or `agy remote-control start`:
- **Split View & Project Picker**: Keep multiple conversations side by side via `Split Right` or `Split Down` (desktop/tablet). The home/new-conversation picker shows a flat recency-sorted list with a `This Computer` / `Remote` filter and `Clone from This Computer` (`v1.5.15`).
- **Overview Panel (`Cmd+Option+O` / `Ctrl+Alt+O`)**: Lists the conversation's artifacts, modified files, subagents (consecutive launches collapse into `Started N subagents`, `v1.5.14`), and background tasks. Side-panel `.md`/`.txt` tabs support an RTL text-direction toggle (`v1.5.14`), persist across reload, and open with their sidebar collapsed.
- **Navigation, Quoting & Mid-Turn Controls**: Hover/click the prompt navigator rail (or press `[` / `]`) to jump between prompts; select response text and click `Quote` (clicking older quotes auto-loads and scrolls); switch models mid-turn for `/btw` or next messages (`v1.5.17`); queued-messages card shows `Waiting on ...` with active subagent/task titles (`v1.5.15`).
- **Subagent Drag-and-Drop & Attachments**: Drag a subagent tab from the side panel into the message box to insert an `@` mention; attach files up to **20 MB** (remote audio/video previews support up to **200 MB**, `v1.5.16`); links open with `Cmd+click` (`Ctrl+click` on Windows/Linux) or middle-click.
- **Permissions, Timers & Scrollback**: Outside-workspace permission prompts suggest the enclosing repo/project folder and bold target paths/commands/domains; active timers show live countdowns (`Waiting for 1h timer · 59m left`); scrolling up shows `Loading older messages…` with `Retry` on failure.

---

## Agent View, Shared Server & Hub

- **Agent View (`agy agentview [search] [--needs-you] [--remote-agent]`, or `Alt+[` in-session, `Alt+[`/`Alt+]` cycle list-only/split/conversation-only layouts, `v1.6.0`)**: Full-screen split view listing conversations under `Pinned`, `Needs you`, `Working`, `Unread`, `Recent`, and `Older` beside the live conversation pane — inline digests, approvals, search, pin/unread/rename/stop/archive/delete, per-conversation model selection, and a needs-you counter in the status line/terminal title. Opt in at launch with the `Agent View on Start` setting (`agentViewOnStart`); keybindings remaps in `keybindings.json` apply immediately, even offline (`v1.6.1`). Since `v1.6.2`–`v1.6.3`: returning to recently viewed conversations renders immediately without reloading, digest `Error` rows show the turn's latest error message, approvals that must be opened name the requesting subagent, and GitHub PR URLs format as `owner/repo#N`. Subagent views show `type: role` labels with the status line pluralizing `1 subagent`/`N subagents` (`v1.6.1`).
- **Shared local server (`agy server …`, `--server`/`--no-server`, `/detach`, `Shared Server` in `/config`, `v1.6.0`)**: Detach from a terminal while active turns keep running; bare `agy` stays standalone by default (`sharedServer: "off"`). `agy server status` and `restart` treat conversations with active background tasks or subagents as active (`v1.6.2`).
- **Web UI hub (`--hub`, default port 4400)**: Serves the embedded browser UI instead of the TUI, honors `--add-dir`, and combines with `--remote-control` in one session (`v1.6.0`). Local-only by default — forward with `ssh -L`. `v1.6.2` fixed idle/SSH WebSocket drops, image/PDF region comment persistence across reloads, non-ASCII/space Markdown links, and Google plugin first-time account chooser.
- **Themes**: `/theme [scheme]` opens the Color Scheme picker with live preview (`v1.5.24`); `adaptive` follows your terminal background via `lightColorScheme`/`darkColorScheme` (`v1.5.23`); user themes live in `~/.gemini/antigravity-cli/themes/` (`/theme import|new|delete`, `v1.6.0`; GitHub imports honor OS proxy settings and `ALL_PROXY`, `v1.6.2`).

---

## Terminal Status Reporting (OSC 7501)

Reports `idle`, `working`, `blocked`, `done`, or `error` state to supporting terminal tabs/windows. Stays in `working` while paused waiting for non-daemon background tasks or subagents to finish (daemon tasks such as dev servers do not hold it in `working`), and reports `blocked` during MCP OAuth sign-in when uncovered (`v1.6.3`). Since `v1.6.1` the conversation title is sent in the `title` field on every state (the earlier `working`-only `msg` is now empty), so titles survive `-c`/`/resume` reconnects; status previews show the first plain-text line of the reply without Markdown, code blocks, or escape sequences (`v1.6.2`). Control with `AGY_CLI_OSC7501=on|off` and `AGY_CLI_OSC7501_MESSAGES=brief` (brief omits the title). OSC 9;4 progress bars (needs-attention state) use `AGY_CLI_OSC94=on|off` (`v1.5.28`, on in tmux by default since `v1.6.1`).
