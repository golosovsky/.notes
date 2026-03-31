# Claude Code Inner Workings

> Reverse-engineered from the source at `C:\dev\cc\src` (March 2026).
> Purpose: inform sandboxing decisions with deep architectural knowledge.

---

## 1. High-Level Architecture

```
CLI Entry (entrypoints/cli.tsx)
  -> main.tsx (bootstrap, feature flags, setup)
    -> query.ts / QueryEngine.ts (core loop: send messages, receive tool calls, execute, repeat)
      -> tools.ts / Tool.ts (tool registry + unified interface)
        -> services/tools/toolExecution.ts (orchestration + permission gates)
          -> Individual tool implementations (tools/*/)
```

**Runtime:** Bun (bundler + runtime). Feature flags compiled out at build time via `bun:bundle`.
**UI:** React/Ink (terminal UI framework).
**State:** Redux-like store in `state/AppState.tsx` + `bootstrap/state.ts` (singleton globals).

---

## 2. Tool Execution Pipeline (The Critical Path)

Every tool call from the LLM flows through this exact sequence:

```
LLM emits ToolUseBlock
  -> runToolUse() [services/tools/toolExecution.ts]
    1. Zod schema validation (input shape)
    2. Tool-specific permission check (tool.checkPermissions())
    3. PreToolUse hooks fire (can allow/deny/modify input)
    4. Permission resolution (rules + classifier + mode)
    5. If denied -> PostToolUseFailure hooks -> error returned to LLM
    6. If allowed -> tool.call(input) executes
    7. PostToolUse hooks fire (can modify output)
    8. Result returned to LLM as tool_result message
```

**Concurrency:** `toolOrchestration.ts` batches tool calls:
- Read-only tools: run in parallel (up to `MAX_TOOL_USE_CONCURRENCY`, default 10)
- Mutating tools: run one at a time (exclusive)

---

## 3. Permission System

### 3.1 Permission Modes

| Mode | Behavior |
|------|----------|
| `default` | Prompt user for each non-allowed action |
| `acceptEdits` | Auto-allow filesystem ops, prompt for others |
| `bypassPermissions` | Skip ALL checks (requires `--dangerously-skip-permissions` at startup) |
| `dontAsk` | Deny anything not pre-approved (no prompting) |
| `plan` | Require approval before executing plans |
| `auto` | AI classifier auto-approves "safe" commands |

### 3.2 Permission Rules

Three behaviors: `allow`, `deny`, `ask`.

Sources (priority order, highest first):
1. `flagSettings` (CLI flags)
2. `policySettings` (org-managed policy - **THIS IS THE ENTERPRISE CONTROL POINT**)
3. `userSettings` (`~/.claude/settings.json`)
4. `projectSettings` (`.claude/settings.json`)
5. `localSettings` (`.claude/settings.local.json`)
6. `cliArg` / `command` / `session`

### 3.3 Bash Permission Flow (bashPermissions.ts - 2621 lines)

The most complex permission gate:

```
1. AST parse (tree-sitter-bash) -> if too complex: ASK user
2. Sandbox auto-allow check
3. Exact match against allow/deny/ask rules
4. Bash classifier (if auto mode)
5. Prefix/wildcard rule matching (e.g., npm run:*)
6. Path constraint validation
7. Sed-specific validation
8. Permission mode check
9. Read-only command detection -> auto-allow
10. Fallback: prompt user
```

### 3.4 Bash Security Checks (bashSecurity.ts - 30+ validators)

Checks for obfuscated/malicious patterns:
- Command substitution: `$()`, backticks, `<()`, `>()`
- Variable injection: `$IFS`, `$PATH` modification
- Unicode whitespace, control characters
- Zsh dangerous builtins: `zmodload`, `sysopen`, `zpty`, `ztcp`
- `/proc/self/environ` access
- Brace expansion abuse, mid-word hash, heredoc tricks

**Fail-safe:** If parser can't handle it (timeout 50ms, max 50k nodes) -> prompt user.

---

## 4. Sandbox Implementation

### 4.1 Built-in Sandbox (sandbox-adapter.ts)

- Linux/macOS/WSL2 only (NOT native Windows)
- Filesystem allowlists: read-only paths + read-write paths
- Network domain allowlists
- **Always denied writes:**
  - All `settings.json` files
  - `.claude/settings.json`, `.claude/settings.local.json`
  - `.claude/skills/` directory
  - `.git/HEAD`, `.git/objects`, `.git/refs`, `.git/hooks`, `.git/config`
  - Managed settings drop-in directory

### 4.2 dangerouslyDisableSandbox Flag

- Per-tool-call opt-out from sandbox
- **Gated by:** `SandboxManager.areUnsandboxedCommandsAllowed()`
- **Controlled by:** `sandbox.allowUnsandboxedCommands` in settings (can be locked by policy)

---

## 5. Hook System (utils/hooks.ts - 18K+ LOC)

### Events
- `PreToolUse` - before execution, can allow/deny/modify
- `PostToolUse` - after execution, can modify output
- `PostToolUseFailure` - after failure
- `PermissionDenied` - classifier denial (can retry)
- `Stop`, `SubagentStop`, `SessionStart`, `SessionEnd`
- `TaskCreated`, `TaskCompleted`, `CwdChanged`, `ConfigChange`, `FileChanged`

### Transports
- **Shell:** spawned subprocess with JSON stdin/stdout
- **HTTP:** POST to endpoint
- **Prompt:** interactive user prompt
- **Function:** sync JS callback
- **Agent:** subagent execution

### Hook Sources (priority order)
1. Registered hooks (programmatic)
2. Settings.json hooks (user config)
3. Frontmatter hooks (in CLAUDE.md)
4. Skill hooks
5. Plugin hooks

---

## 6. System Prompt Construction

Built dynamically in `constants/prompts.ts` -> `getSystemPrompt()`:

```
Static sections (tool guidance, environment info, language, output style)
  -> BOUNDARY MARKER (for prompt caching)
    -> Dynamic sections (memory, MCP instructions, scratchpad, etc.)
```

**Override chain** (`utils/systemPrompt.ts` -> `buildEffectiveSystemPrompt()`):
1. Loop mode override (replaces ALL)
2. Coordinator system prompt
3. Agent system prompt
4. Custom `--system-prompt`
5. Default
+ Always appends `appendSystemPrompt` if set

### Memory/CLAUDE.md Loading (utils/claudemd.ts)

Loading hierarchy (later = higher priority):
1. Managed: `/etc/claude-code/CLAUDE.md` (system-wide)
2. User: `~/.claude/CLAUDE.md` (per-user)
3. Project: `CLAUDE.md`, `.claude/CLAUDE.md`, `.claude/rules/*.md`
4. Local: `CLAUDE.md.local`
5. Team memory (feature-gated)
6. Auto memory (feature-gated)

Supports `@include` directives. **NO sanitization applied** - content injected directly into prompt.

### MCP Instructions

- Loaded from connected MCP servers
- Injected into system prompt as markdown sections
- **NO sanitization** - passed through unfiltered

---

## 7. Configuration System (utils/config.ts - 18K+ LOC)

### Settings Hierarchy
1. Managed settings (global system rules - highest priority)
2. User settings (`~/.claude/`)
3. Project settings (`.claude/`)
4. Session overrides (CLI flags)
5. Feature flags (GrowthBook remote config)

### Key Config Fields
- `allowedTools: string[]` - tool allowlist
- `mcpServers: Record<string, McpServerConfig>` - MCP server definitions
- `sandbox.excludedCommands` - commands exempt from sandbox
- `sandbox.allowUnsandboxedCommands` - global sandbox opt-out toggle
- `permissions.*` - per-tool permission rules

---

## 8. Telemetry & Data Flow

### What Gets Logged
- Event names + metadata (model, permission mode, query source)
- System prompt: **hash + first 20 chars only** (not full content)
- Tool names (sanitized)
- API base URLs
- Error messages (may include file paths)
- Session duration, cost, token counts

### Destinations
- Datadog (Anthropic's observability)
- First-party event logger
- OTel/Datadog tracing spans

### PII Protections
- Type-safe metadata with explicit PII tagging
- `stripProtoFields()` removes internal fields before external fanout
- Secret scanner for team memory uploads (gitleaks patterns)

---

## 9. Agent/Subagent System

- `AgentTool` spawns child agents that inherit parent permission context
- Tools can be restricted per-agent via `tools` (allowlist) or `disallowedTools`
- Subagents do NOT gain elevated permissions
- Worktree isolation available (`isolation: "worktree"`)

---

## 10. MCP (Model Context Protocol)

- External tool servers connected via stdio/SSE/streamable HTTP
- Each MCP tool gets permission rules via `mcp__serverName` prefix
- MCP instructions injected into system prompt **unfiltered**
- Server states: connecting, connected, error, unconfigured

---

## 11. Key Files Reference

| File | Lines | Purpose |
|------|-------|---------|
| `services/tools/toolExecution.ts` | ~1500 | Main tool execution orchestrator |
| `tools/BashTool/bashPermissions.ts` | 2621 | Bash permission logic |
| `tools/BashTool/bashSecurity.ts` | ~800 | 30+ security validators |
| `tools/BashTool/readOnlyValidation.ts` | ~600 | Read-only command detection |
| `tools/BashTool/pathValidation.ts` | ~400 | Filesystem path checks |
| `utils/permissions/permissions.ts` | ~1200 | Core permission resolution |
| `utils/permissions/dangerousPatterns.ts` | ~200 | Dangerous command lists |
| `utils/sandbox/sandbox-adapter.ts` | ~400 | OS-level sandbox |
| `utils/hooks.ts` | 18K+ | Hook infrastructure |
| `utils/claudemd.ts` | 1430+ | CLAUDE.md loading |
| `utils/config.ts` | 18K+ | Configuration system |
| `constants/prompts.ts` | ~600 | System prompt construction |
| `query.ts` | 1729 | Core query loop |
| `QueryEngine.ts` | 1295 | Query execution |
