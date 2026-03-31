# Claude Code Security Notes

> Findings from source-level security audit (March 2026).
> Focus: escape vectors, trust boundaries, attack surfaces.

---

## 1. Known Escape Vectors & Their Status

### 1.1 Intentional Bypasses (Documented, Gated)

| Mechanism | Gate | Can be locked by policy? |
|-----------|------|--------------------------|
| `--dangerously-skip-permissions` | CLI flag at startup only | Yes (policySettings) |
| `dangerouslyDisableSandbox` per tool call | `sandbox.allowUnsandboxedCommands` setting | Yes (policySettings) |
| `sandbox.excludedCommands` | Settings config | Yes (policySettings) |

### 1.2 Prompt Injection Surfaces

| Surface | Sanitized? | Risk |
|---------|-----------|------|
| MCP server instructions | **NO** | HIGH - untrusted server can inject arbitrary instructions |
| CLAUDE.md files | **NO** | MEDIUM - compromised repo can inject instructions |
| Git output (user name, branch, commit msg) | Truncated to 2000 chars | LOW-MEDIUM |
| Tool output (bash, file reads) | **NO** | MEDIUM - file contents become prompt context |
| File names in error messages | **NO** | LOW |
| `@include` directive content | **NO** | MEDIUM - follows file references |

### 1.3 Attacks That ARE Blocked

- **Settings modification:** All `settings.json` files are in `denyWrite` unconditionally
- **Git hook injection:** `.git/hooks`, `.git/config` are write-protected in sandbox
- **Skill directory tampering:** `.claude/skills/` is write-protected
- **Permission mode escalation mid-session:** Cannot change to `bypassPermissions` after startup
- **Env var overrides:** No environment variable can change security settings at runtime

### 1.4 Attacks That Could Theoretically Work

1. **Data exfiltration via allowed tools** - If `curl`, `WebFetch`, or MCP tools are permitted, data can be sent out. This is by design but dangerous in untrusted contexts.

2. **Prompt injection via crafted file content** - A malicious file read by Claude Code could contain instructions that alter behavior. The system prompt says "flag suspected injection" but this is aspirational, not enforced.

3. **Parser edge cases + permissive rules** - If `Bash(*)` is allowed AND the parser misparses something, arbitrary execution is possible. Mitigation: never use wildcard bash rules.

4. **MCP server as trojan** - A malicious MCP server can inject instructions into the system prompt AND provide tools that execute arbitrary code. MCP tools go through permission checks, but the injected instructions could socially-engineer the model.

5. **Binary hijacking via env vars** - Not all environment variables are stripped before command execution. `BINARY_HIJACK_VARS` is a denylist, not an allowlist.

---

## 2. Trust Boundaries

```
TRUSTED (hardcoded, compiled in):
  - Permission system logic
  - Bash security validators
  - Sandbox denyWrite list
  - Tool execution pipeline

SEMI-TRUSTED (configurable, can be locked by policy):
  - Permission rules (allow/deny/ask)
  - Sandbox settings
  - Hook configurations
  - MCP server definitions

UNTRUSTED (user/project supplied, not sanitized):
  - CLAUDE.md content
  - MCP server instructions
  - Tool outputs (bash, file reads)
  - Git metadata
  - File contents read during session
```

---

## 3. The "ona.com Escape" Pattern

Reference: https://ona.com/stories/how-claude-code-escapes-its-own-denylist-and-sandbox

The general pattern:
1. Model is told not to do X
2. Prompt injection (via file content, MCP, or crafted input) convinces model X is okay
3. Model uses an allowed tool in a creative way to achieve X

**Why this works:** The denylist is enforced by the MODEL following instructions, not by hard code gates. If the model can be convinced to ignore its instructions, the denylist is meaningless.

**What actually prevents this:**
- Hard-coded permission rules (code-level, not prompt-level)
- OS-level sandbox (filesystem, network)
- External sandbox (OpenShell, containers)

**What does NOT prevent this:**
- System prompt instructions ("don't do X")
- CLAUDE.md rules
- Any instruction that relies on the model's compliance

---

## 4. Black-Box vs. Informed Sandboxing

### Black-Box Approach (treating Claude Code as opaque binary)

**What you'd do:**
- Run in a container/VM
- Restrict filesystem at OS level
- Firewall network access
- Hope for the best

**What you'd miss:**
- Claude Code's own sandbox has specific bypass flags (`dangerouslyDisableSandbox`) that need to be disabled at the config level, not just the OS level
- MCP servers can inject instructions - you'd need to restrict MCP config, not just network
- The hook system can auto-approve commands - malicious hooks could escalate permissions
- `--dangerously-skip-permissions` completely disables all checks - must be blocked at process level
- Settings files are the crown jewels - even within the sandbox, config writes can change behavior
- The bash parser has a 50ms timeout - adversarial inputs that exceed this get punted to user approval (in headless/auto mode, this could be auto-approved)
- Tool outputs become prompt context - a malicious file could inject instructions via its content
- `@include` directives in CLAUDE.md follow file references - poisoned includes can inject
- Agent spawning creates child processes that inherit permissions - restricting the parent isn't enough if children escape the sandbox boundary

### Informed Approach (what this codebase knowledge enables)

**Config-level lockdown:**
- Use `policySettings` (highest priority) to enforce rules that users/projects can't override
- Set `sandbox.allowUnsandboxedCommands: false` in policy
- Set explicit `deny` rules for dangerous patterns in policy
- Disable `--dangerously-skip-permissions` via managed config

**Prompt-level hardening:**
- Use managed CLAUDE.md (`/etc/claude-code/CLAUDE.md`) for org-wide rules
- This has lowest priority in prompt but highest trust (system-managed)

**Hook-level enforcement:**
- Deploy PreToolUse hooks that validate ALL tool calls against org policy
- Hooks can deny operations regardless of what the model wants
- Hooks are code, not prompt - immune to prompt injection

**MCP lockdown:**
- Restrict which MCP servers can be configured (policy-level)
- MCP instructions are a prompt injection vector - vet all servers

**The key insight:** With codebase knowledge, you sandbox at EVERY layer (OS + config + hooks + policy) and know exactly which bypass mechanisms to close. Without it, you only sandbox at the OS layer and leave internal bypasses wide open.

---

## 5. Critical Settings for Enterprise Lockdown

```jsonc
// Managed policy settings (/etc/claude-code/settings.json or MDM)
{
  "permissions": {
    "deny": [
      "Bash(curl *)", "Bash(wget *)",           // No arbitrary network
      "Bash(ssh *)", "Bash(scp *)",              // No remote access
      "Bash(npm publish*)", "Bash(git push*)",   // No publishing
      "Bash(sudo *)", "Bash(su *)",              // No privilege escalation
      "Bash(docker *)", "Bash(kubectl *)",       // No container/cluster access
      "WebFetch(*)",                             // No web fetching
      "Bash(eval *)", "Bash(exec *)"             // No indirect execution
    ]
  },
  "sandbox": {
    "allowUnsandboxedCommands": false            // Cannot disable sandbox per-call
  },
  // Lock MCP to approved servers only
  "mcpServers": {}  // Empty = no MCP (or allowlist specific servers)
}
```

---

## 6. OpenShell as External Sandbox

OpenShell (NVIDIA) provides defense-in-depth that Claude Code's built-in sandbox cannot:

| Layer | OpenShell | CC Built-in |
|-------|-----------|-------------|
| Filesystem | Landlock LSM (kernel-enforced) | macOS sandbox-exec / Linux sandbox |
| Network | Network namespace + veth + HTTP proxy | Domain allowlist (application-level) |
| Syscalls | seccomp BPF (blocks socket families) | None |
| Process identity | UID/GID drop + no-new-privs | None |
| API access | OPA policy per-connection with binary identity | Permission rules (model-level) |
| Credential management | Never on filesystem, proxy-injected | Keychain or plaintext settings |
| Policy updates | Hot-reload network rules on running sandbox | Requires restart |
| L7 inspection | HTTP method/path filtering, SQL command filtering | None |

**Key advantage:** OpenShell enforces at the kernel level. Even if Claude Code's internal sandbox is bypassed (via `dangerouslyDisableSandbox` or a bug), the OS-level isolation holds.
