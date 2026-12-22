---
section: Security
issues: [#14]
---
- **Patched Rust dependencies replace the crates `cargo audit` was failing on** (#14). The lockfile moves `cookie`, `lettre`, `serde_json`, `url`, `quinn-proto`, and `quinn-udp` to their advisory-fixed releases, and `wasmtime` / `wasmtime-wasi` move to 36.0.25. `curve25519-dalek` 4.1.3 and `zip` 2/8 have no compatible patched release and stay ignored in `.cargo/audit.toml`.
