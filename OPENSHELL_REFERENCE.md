# OpenShell Reference (NVIDIA)

> Source: `C:\dev\oss\OpenShell` — analyzed March 2026.
> Purpose: understand the state-of-art agent sandbox to inform our own strategy.

---

## What It Is

NVIDIA's open-source sandbox runtime for autonomous AI agents. Built in Rust. Defense-in-depth isolation using four kernel-level mechanisms + a userspace policy engine. First-class Claude Code support.

---

## Architecture

```
openshell CLI (mTLS)
  -> Gateway (gRPC server, K3s, Kubernetes CRDs)
    -> Sandbox Pod (per-agent isolated container)
      ├── Landlock LSM   (filesystem allowlist, kernel-enforced)
      ├── seccomp BPF     (syscall filtering, kernel-enforced)
      ├── Network Namespace + veth pair (network isolation)
      ├── HTTP CONNECT Proxy (L4/L7 inspection, OPA policy)
      ├── UID/GID drop + no-new-privs
      └── Agent process (Claude Code, etc.)
```

---

## Isolation Layers

### 1. Filesystem — Landlock LSM

**File:** `crates/openshell-sandbox/src/sandbox/linux/landlock.rs`

- Linux Landlock ABI V2 (kernel >= 5.19)
- Applied in pre-exec closure (after fork, before exec) — **immutable for process lifetime**
- Allowlist model: `read_only: [...]` + `read_write: [...]`
- `best_effort` mode: skips missing paths. `hard_requirement`: aborts if any path missing
- Read-write paths are auto-created and chowned to sandbox user
- Zero valid paths → abort (fail closed)

### 2. Syscalls — seccomp BPF

**File:** `crates/openshell-sandbox/src/sandbox/linux/seccomp.rs`

- BPF filter applied in pre-exec closure
- `PR_SET_NO_NEW_PRIVS` set first (prevents privilege escalation)
- Blocks socket families:
  - Always blocked: `AF_PACKET`, `AF_BLUETOOTH`, `AF_VSOCK`
  - "Block" mode: also blocks `AF_INET`, `AF_INET6` (no network at all)
  - "Proxy" mode: allows `AF_INET`/`AF_INET6` but blocks `AF_NETLINK` (forces traffic through proxy)

### 3. Network — Namespace + veth

**File:** `crates/openshell-sandbox/src/sandbox/linux/netns.rs`

- Isolated network namespace per sandbox: `sandbox-{uuid}`
- veth pair: host `10.200.0.1` ↔ sandbox `10.200.0.2`
- Default route in sandbox → host (forces all traffic through proxy)
- Namespace auto-cleaned on termination

### 4. HTTP Proxy — OPA Policy Engine

**File:** `crates/openshell-sandbox/src/proxy.rs` (104K lines)

Per-connection flow:
```
TCP accept → resolve client binary via /proc/net/tcp
  → SHA256 binary identity (TOFU model)
  → Walk process ancestry chain
  → OPA evaluation: (binary, endpoint, method, path) → allow/deny/route
```

Three outcomes:
- **Allow** — connection proceeds
- **Deny** — blocked, logged
- **Route for inference** — strip caller creds, inject backend creds, forward to managed model

**L7 inspection capabilities:**
- HTTP: method + path matching (`GET /repos/**` allowed, `DELETE` denied)
- SQL: command-level filtering
- TLS: MITM cert generation for inspection

### 5. OPA/Rego Engine

**File:** `crates/openshell-sandbox/src/opa.rs` (97K lines)

- `regorus` crate (pure-Rust, no external daemon)
- Rules baked into binary via `include_str!`
- Input: `{ exec: { path, ancestors, cmdline_paths }, network: { host, port } }`
- Hot-reloadable: atomic engine swap for network policy changes on running sandboxes

---

## Policy Schema

### Static (locked at creation, cannot change)

```yaml
version: 1
filesystem_policy:
  include_workdir: true
  read_only: [/usr, /lib, /proc, /dev/urandom, /etc]
  read_write: [/sandbox, /tmp, /dev/null]
landlock:
  compatibility: best_effort | hard_requirement
process:
  run_as_user: sandbox
  run_as_group: sandbox
```

### Dynamic (hot-reloadable on running sandbox)

```yaml
network_policies:
  anthropic_api:
    name: anthropic-api
    endpoints:
      - host: api.anthropic.com
        port: 443
        protocol: rest
        enforcement: enforce
        access: full-access         # or read-only, read-write
    binaries:
      - { path: /usr/local/bin/claude }
      - { path: /usr/bin/curl }
```

Access presets: `read-only` (GET/HEAD/OPTIONS), `read-write` (all methods), `full-access` (all).

---

## Claude Code Integration

Out-of-box support. Default workflow:

```bash
openshell provider create --type claude --from-existing  # discovers ANTHROPIC_API_KEY
openshell sandbox create --policy policy.yaml -- claude  # sandboxed session
openshell policy set <name> --policy new.yaml --wait     # hot-reload network rules
```

Credentials: never written to sandbox filesystem. Injected as env vars at runtime, rewritten dynamically in proxy.

---

## Key Crates

| Crate | Size | Purpose |
|-------|------|---------|
| `openshell-sandbox` | 500K LOC | Core isolation (Landlock, seccomp, netns, proxy, OPA) |
| `openshell-server` | 90K LOC | Gateway control plane (gRPC, K8s CRDs, SSH tunnel) |
| `openshell-cli` | 117K LOC | CLI interface |
| `openshell-core` | - | Proto definitions, inference profiles |
| `openshell-policy` | - | Policy validation |
| `openshell-providers` | - | Provider plugins (Claude, GitHub, GitLab) |
| `openshell-router` | - | Inference routing engine |

---

## What OpenShell Does That CC's Built-in Sandbox Cannot

| Capability | OpenShell | CC Built-in |
|------------|-----------|-------------|
| Kernel-enforced filesystem | Landlock LSM | macOS sandbox-exec (limited) |
| Syscall filtering | seccomp BPF | None |
| Network namespace isolation | Full (veth pair) | None (app-level domain list) |
| Per-binary network policy | Yes (OPA + /proc identity) | No |
| Process ancestry tracking | Yes (/proc walk) | No |
| Credential injection without filesystem | Yes (proxy rewrite) | No (env var or keychain) |
| L7 HTTP/SQL inspection | Yes | No |
| Hot-reload policies | Yes (network rules) | No (restart required) |
| Immutable static policy | Yes (post-fork, pre-exec) | No (`dangerouslyDisableSandbox`) |
