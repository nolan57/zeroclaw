# ZeroClaw — QWEN.md Context File

## Project Overview

**ZeroClaw** is a zero-overhead, zero-compromise AI agent runtime framework written in 100% Rust. It is designed for high performance, high efficiency, high stability, high extensibility, high sustainability, and high security.

### Key Characteristics

- **Lean Runtime**: Release builds run in <5MB RAM, ~8.8MB binary size
- **Fast Cold Starts**: Sub-10ms startup on 0.8GHz cores
- **Portable Architecture**: Single binary across ARM, x86, and RISC-V
- **Trait-Driven Design**: All core systems (providers, channels, tools, memory, observers) are swappable via trait implementations
- **Secure by Default**: Sandboxed execution, explicit allowlists, workspace scoping, pairing-based authentication
- **No Lock-in**: OpenAI-compatible provider support + pluggable custom endpoints

### Primary Use Cases

- CLI AI assistant with persistent memory
- Autonomous daemon runtime with gateway/webhook server
- Multi-channel messaging bot (Telegram, Discord, Slack, WhatsApp, GitHub, Matrix, email)
- Hardware peripheral integration (STM32, Raspberry Pi GPIO)
- Custom tool/skill execution with capability-based sandboxing

---

## Repository Structure

```
zeroclaw/
├── src/                      # Main Rust source code
│   ├── agent/                # Agent orchestration loop
│   ├── auth/                 # OAuth/authentication profiles (OpenAI, Gemini, Anthropic)
│   ├── channels/             # Messaging channel implementations (trait + concrete)
│   ├── config/               # Schema, loading, merging, secret management
│   ├── cron/                 # Scheduled task engine
│   ├── daemon/               # Long-running runtime orchestration
│   ├── gateway/              # HTTP/WebSocket gateway server (Axum-based)
│   ├── hardware/             # USB/device discovery (probe-rs, ST-Link)
│   ├── memory/               # Memory backends (SQLite, Markdown) + embeddings
│   ├── observability/        # Observability traits + Prometheus/OpenTelemetry
│   ├── peripherals/          # Hardware peripherals (STM32, RPi GPIO)
│   ├── providers/            # LLM provider implementations (OpenRouter, OpenAI, Anthropic, etc.)
│   ├── rag/                  # Retrieval-augmented generation
│   ├── runtime/              # Runtime adapters (native, WASM plugin host)
│   ├── security/             # Security policies, sandboxing, secret store, estop
│   ├── service/              # OS service management (systemd, launchd)
│   ├── skills/               # User-defined skill/tool system
│   ├── tools/                # Built-in tools (shell, file, browser, web search, etc.)
│   └── tunnel/               # Secure tunneling (Cloudflare, frp, localtunnel)
├── crates/
│   └── robot-kit/            # Workspace member crate
├── tests/                    # Integration tests
├── benches/                  # Criterion benchmarks
├── docs/                     # Documentation hub (multilingual)
│   ├── i18n/                 # Localized docs (zh-CN, ja, ru, fr, vi, el)
│   ├── reference/            # Command/provider/channel/config references
│   ├── operations/           # Deployment/runbook docs
│   ├── security/             # Security proposals/guides
│   └── hardware/             # Hardware peripheral docs
├── .github/                  # CI workflows, templates, automation
├── scripts/                  # Build, install, CI, release scripts
├── dev/                      # Development tooling (ci.sh, etc.)
└── Cargo.toml                # Workspace + package manifest
```

---

## Building and Running

### Prerequisites

- **Rust**: 1.87+ (see `rust-version` in `Cargo.toml`)
- **Optional**: Docker (for CI parity via `dev/ci.sh`)
- **Optional**: probe-rs, arduino-cli (for hardware peripheral flashing)

### Quick Start

```bash
# Clone and bootstrap
git clone https://github.com/zeroclaw-labs/zeroclaw.git
cd zeroclaw
./bootstrap.sh

# Or install via Cargo
cargo install zeroclaw

# Or use Homebrew (macOS/Linuxbrew)
brew install zeroclaw
```

### Build Commands

```bash
# Debug build
cargo build

# Release build (optimized for size)
cargo build --release

# Build with specific features
cargo build --release --features hardware
cargo build --release --features channel-matrix
cargo build --release --features whatsapp-web
cargo build --release --features runtime-wasm

# Run tests
cargo test --locked

# Run specific test subset
cargo test --locked memory
cargo test --locked provider

# Run benchmarks
cargo bench

# Format and lint
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings

# Full CI parity (Docker)
./dev/ci.sh all
```

### Running ZeroClaw

```bash
# Interactive onboarding (first run)
zeroclaw onboard

# Start agent loop
zeroclaw agent
zeroclaw agent -m "Summarize today's logs"  # Single message mode

# Start gateway server (webhooks, websockets, web dashboard)
zeroclaw gateway
zeroclaw gateway -p 8080

# Start full daemon runtime (gateway + channels + cron + heartbeat)
zeroclaw daemon

# Manage OS service (systemd/launchd)
zeroclaw service install
zeroclaw service start
zeroclaw service status

# Diagnostics
zeroclaw doctor
zeroclaw doctor models
zeroclaw status

# Self-update
zeroclaw update
zeroclaw update --check
```

### Configuration

Config is stored at `~/.zeroclaw/config.toml`. Manage via CLI:

```bash
# Show effective config (secrets masked)
zeroclaw config show

# Get/set values
zeroclaw config get gateway.port
zeroclaw config set gateway.port 8080

# Print JSON Schema
zeroclaw config schema
```

### Secret Management

Secrets are layered (highest priority first):

1. Explicit key from config/CLI
2. Provider-specific env vars (`OPENROUTER_API_KEY`, `ANTHROPIC_API_KEY`, etc.)
3. Generic fallback (`API_KEY`, `ZEROCLAW_API_KEY`)

Use `.env` file for local development (Git-ignored):

```bash
cp .env.example .env
# Edit .env with your API keys
```

---

## Development Conventions

### Code Style

- **Casing**: modules/files `snake_case`, types/traits `PascalCase`, functions `snake_case`, constants `SCREAMING_SNAKE_CASE`
- **Domain-first naming**: `DiscordChannel`, `SecurityPolicy`, `SqliteMemory` (avoid `Manager`, `Helper`)
- **Trait implementers**: `<Name>Provider`, `<Name>Channel`, `<Name>Tool`, `<Name>Memory`
- **No `unwrap()` in production code**: use `?`, `anyhow`, or `thiserror`
- **Inline tests**: `#[cfg(test)] mod tests {}` at bottom of each file
- **Security by default**: deny-by-default, allowlist-only, never log secrets

### Architecture Principles

1. **Trait + factory architecture**: Extend via trait implementation + factory registration
2. **KISS/YAGNI/DRY (rule-of-three)**: Prefer simplicity; extract shared abstractions only after repeated stable patterns
3. **SRP + ISP**: Single responsibility per module; narrow trait interfaces
4. **Fail fast + explicit errors**: `bail!()` for unsupported/unsafe states
5. **Determinism + reproducibility**: No flaky tests; locked dependencies in CI
6. **Rollback-first thinking**: Define rollback path before merge for risky changes

### Risk Tiers by Path

| Risk Level | Paths |
|---|---|
| **Low** | docs, tests, chore, isolated refactors |
| **Medium** | `src/**` behavior changes (non-security) |
| **High** | `src/security/**`, `src/runtime/**`, `src/gateway/**`, `src/tools/**`, `.github/workflows/**` |

### Pre-Commit/Pre-Push Hygiene

```bash
# Enable pre-push hook (runs fmt, clippy, tests)
git config core.hooksPath .githooks

# Optional strict lint pass
ZEROCLAW_STRICT_LINT=1 git push

# Optional docs quality gate
ZEROCLAW_DOCS_LINT=1 git push
```

### Pull Request Workflow

1. **One concern per PR**: Avoid mixing feature + refactor + infra
2. **Complete PR template**: All sections in `.github/pull_request_template.md`
3. **Validation evidence**: Run `cargo fmt`, `cargo clippy`, `cargo test`
4. **Security impact**: Describe permissions, network calls, secrets, FS access changes
5. **Rollback plan**: Define fast rollback command/path
6. **i18n follow-through**: Update locale navigation for supported locales (`en`, `zh-CN`, `ja`, `ru`, `fr`, `vi`, `el`) when docs/user-facing wording changes

### Commit Convention

Conventional Commits format:

```
feat(provider): add Anthropic provider
fix: path traversal edge case with symlinks
docs: update contributing guide
test: add heartbeat unicode parsing tests
refactor: extract common security checks
chore: bump tokio to 1.43
```

Recommended scopes: `provider`, `channel`, `memory`, `security`, `runtime`, `ci`, `docs`, `tests`

---

## Key Extension Points

### Adding a Provider

Implement `Provider` trait in `src/providers/`:

```rust
use async_trait::async_trait;
use anyhow::Result;
use crate::providers::traits::Provider;

pub struct YourProvider {
    api_key: String,
    client: reqwest::Client,
}

#[async_trait]
impl Provider for YourProvider {
    async fn chat(&self, message: &str, model: &str, temperature: f64) -> Result<String> {
        // Implementation
    }
}
```

Register in `src/providers/mod.rs` factory.

### Adding a Channel

Implement `Channel` trait in `src/channels/`:

```rust
use async_trait::async_trait;
use anyhow::Result;
use tokio::sync::mpsc;
use crate::channels::traits::{Channel, ChannelMessage};

#[async_trait]
impl Channel for YourChannel {
    fn name(&self) -> &str { "your_channel" }
    async fn send(&self, message: &str, recipient: &str) -> Result<()> { }
    async fn listen(&self, tx: mpsc::Sender<ChannelMessage>) -> Result<()> { }
    async fn health_check(&self) -> bool { true }
}
```

### Adding a Tool

Implement `Tool` trait in `src/tools/`:

```rust
use async_trait::async_trait;
use anyhow::Result;
use serde_json::{json, Value};
use crate::tools::traits::{Tool, ToolResult};

#[async_trait]
impl Tool for YourTool {
    fn name(&self) -> &str { "your_tool" }
    fn description(&self) -> &str { "Does something useful" }
    fn parameters_schema(&self) -> Value {
        json!({
            "type": "object",
            "properties": {
                "input": { "type": "string" }
            },
            "required": ["input"]
        })
    }
    async fn execute(&self, args: Value) -> Result<ToolResult> {
        // Implementation
    }
}
```

### Adding a Peripheral

Implement `Peripheral` trait in `src/peripherals/`. Peripherals expose `tools()` that delegate to hardware (GPIO, sensors). See `docs/hardware-peripherals-design.md`.

---

## Features (Cargo)

| Feature | Description |
|---|---|
| `hardware` | USB/serial peripheral communication (`nusb`, `tokio-serial`) |
| `channel-matrix` | Matrix E2EE channel support |
| `channel-lark` | Lark/Feishu channel (requires `prost`) |
| `memory-postgres` | PostgreSQL memory backend |
| `observability-otel` | OpenTelemetry OTLP export |
| `peripheral-rpi` | Raspberry Pi GPIO (`rppal`) |
| `browser-native` | Fantoccini browser automation backend |
| `runtime-wasm` | WASM plugin runtime (`wasmi`) |
| `sandbox-landlock` | Linux Landlock sandboxing |
| `probe` | probe-rs for Nucleo memory read |
| `rag-pdf` | PDF extraction for datasheet RAG |
| `wasm-tools` | WASM plugin engine (WASI stdio protocol) |
| `whatsapp-web` | WhatsApp Web client (`wa-rs`) |

---

## Testing Practices

- **Inline tests**: `#[cfg(test)] mod tests {}` in each file
- **Behavior-oriented names**: `allowlist_denies_unknown_user`
- **Neutral fixtures**: Use `zeroclaw_user`, `ZeroClawAgent` (no real identities)
- **No secrets in tests**: Use mock/fake credentials
- **Deterministic**: No flaky timing/network tests without guardrails

```bash
# Run all tests
cargo test --locked

# Run with output
cargo test --locked -- --nocapture

# Run specific module
cargo test --locked memory

# Run with coverage (requires cargo-tarpaulin)
cargo tarpaulin --out Html
```

---

## Documentation System

### Entry Points

- **Main README**: `README.md` (multilingual links)
- **Docs Hub**: `docs/README.md`
- **Unified TOC**: `docs/SUMMARY.md`
- **Contributing**: `CONTRIBUTING.md`
- **Agent Protocol**: `AGENTS.md`

### Supported Locales

`en`, `zh-CN`, `ja`, `ru`, `fr`, `vi`, `el`

### i18n Completion Gate

When changing docs navigation or user-facing wording:

1. Update all supported locale hubs (`docs/i18n/<locale>/README.md`)
2. Sync `docs/SUMMARY.md` locale links
3. Update runtime-contract references (`commands-reference.md`, `config-reference.md`, etc.)
4. Follow `docs/i18n-guide.md` checklist

---

## Security and Privacy

### What Must Never Be Committed

- `.env` files (use `.env.example` only)
- API keys, tokens, passwords, credentials
- OAuth tokens or session identifiers
- `~/.zeroclaw/.secret_key` or similar key files
- Personal identifiers or real user data

### Secret Scanning

```bash
# Install gitleaks/truffleHog for local scanning
# Pre-commit hook runs gitleaks if installed
git config core.hooksPath .githooks
```

### If a Secret Is Committed

1. Revoke/rotate credential immediately
2. Purge history with `git filter-repo` or BFG
3. Force-push cleaned history
4. Ensure removal from PR/issue/comment history

---

## Troubleshooting

### Common Issues

| Symptom | Likely Cause | Fix |
|---|---|---|
| `rustc` version error | Rust < 1.87 | `rustup update` |
| TLS/crypto provider error | Missing Rustls default | Check `rustls::crypto::ring::default_provider().install_default()` |
| Channel not responding | Allowlist missing | `zeroclaw channel bind-telegram <username>` |
| Gateway won't start | Port in use | `zeroclaw gateway -p 0` (random port) |
| Memory backend error | SQLite lock | Check `~/.zeroclaw/memory.db` permissions |

### Diagnostics

```bash
zeroclaw doctor
zeroclaw doctor models
zeroclaw status
zeroclaw memory stats
```

---

## Contributing

### First-Time Contributors

1. Find a [`good first issue`](https://github.com/zeroclaw-labs/zeroclaw/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)
2. Fork → branch → change → test → PR
3. Start with Track A (docs/tests/chore) for fastest merge

### Collaboration Tracks

| Track | Scope | Review Depth |
|---|---|---|
| **A (Low)** | docs/tests/chore, isolated refactors | 1 maintainer + green CI |
| **B (Medium)** | providers/channels/memory/tools behavior | 1 subsystem-aware review |
| **C (High)** | security/runtime/gateway/CI | 2-pass review + rollback plan |

### Maintainer Merge Policy

- Require passing `CI Required Gate`
- Require review approval for non-trivial changes
- Require CODEOWNERS review for protected paths
- Prefer squash merge with conventional commit title
- Revert fast on regressions; re-land with tests

---

## Key Files Reference

| File | Purpose |
|---|---|
| `Cargo.toml` | Workspace + package manifest, dependencies, features, profiles |
| `src/main.rs` | CLI entrypoint, command routing |
| `src/lib.rs` | Module exports, shared command enums |
| `src/config/schema.rs` | Config schema (public contract) |
| `CONTRIBUTING.md` | Contributor contract, development setup |
| `AGENTS.md` | Agent engineering protocol (architecture, principles, workflows) |
| `.github/pull_request_template.md` | PR template (mandatory completion) |
| `.githooks/` | Pre-push/pre-commit hooks |
| `dev/ci.sh` | CI parity script (Docker) |
| `docs/README.md` | Documentation hub |

---

## Contact and Community

- **Website**: [zeroclawlabs.ai](https://zeroclawlabs.ai)
- **GitHub**: [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)
- **X**: [@zeroclawlabs](https://x.com/zeroclawlabs)
- **Telegram**: [@zeroclawlabs](https://t.me/zeroclawlabs)
- **Discord**: [Server](https://zeroclawlabs.cn/group.jpg)
- **Reddit**: [r/zeroclawlabs](https://www.reddit.com/r/zeroclawlabs/)

---

## License

Dual-licensed under **MIT** or **Apache 2.0** (contributor choice). See `LICENSE-MIT`, `LICENSE-APACHE`, `CLA.md`.

---

**ZeroClaw** — Zero overhead. Zero compromise. Deploy anywhere. Swap anything. 🦀
