# 🛡️ Rust-Hardened Security Model

OpenGravity is designed from the ground up to protect your local environment from rogue LLM behavior and unverified code execution. Every action taken by an AI agent is strictly governed by a **native Rust-powered security layer**.

---

## 🔒 1. Native Sandbox Isolation (Hardened)

- **Native Rust Policy Engine:** Unlike simple process-level constraints, OpenGravity performs hardware-accelerated, preemptive policy checks using a high-performance Rust core.
- **Filesystem Constraints:** By default, agent filesystem access is tightly constrained to the user's active workspace. The Rust core uses `std::fs::canonicalize` on every path request to prevent directory traversal and symlink escapes.

## 🗝️ 2. Secrets Management

- **Credentials Storage:** Provider API keys, tokens, and other sensitive materials are securely stored in `~/.opengravity/credentials.json` with strict `600` file permissions.
- **Zero-Knowledge Sandbox:** Secrets are **never** passed into the agent sandbox environment. The agent sandbox communicates solely through a proxied inference endpoint.

## 📜 3. Comprehensive Audit Logging

- **Immutable Logs:** Every single tool call, covering file reads/writes, shell command invocations, and network requests, is immutably appended to `~/.opengravity/audit.jsonl`.
- **Traceability:** Audit log entries consistently capture the precise timestamp, the tool utilized, the input arguments, and the resulting outcome.

## 🚧 4. Execution Validation (Regex-Enforced)

- **Command Guard:** All shell and terminal commands are validated using **Regular Expression pattern matching** within the Rust core *before* execution is authorized.
- **Safe List:** The agent is forced to use an explicit allowlist of safe, development-focused commands (e.g., `git`, `npm`, `python`, `cargo`).

## 🛜 5. Network Egress Policy (Port-Aware)

- **Default Stance:** OpenGravity operates a default-deny network policy. Initially, only `localhost` and Ollama's local inference endpoint are reachable.
- **Port Masking:** The Rust core restricts access to common sensitive ports (e.g., 22, 27017) globally unless explicitly allowlisted in `~/.opengravity/policy.json`.
- **Blocked Request Logging:** All connection attempts that run afoul of the policy are intercepted, blocked, and recorded in the audit log.
