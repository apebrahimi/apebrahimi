### Building deterministic developer infrastructure and supply-chain security tools for AI coding agents.

Focused on fast, single-binary Rust and Go tooling that enforces safety and provenance boundaries at the OS, package-manager, and MCP protocol layers.

#### Open-Source Projects

| Project | Language | Summary |
| --- | :---: | --- |
| [**pkgvouch**](https://github.com/apebrahimi/pkgvouch) | Rust | Polyglot pre-install package integrity, cryptographic provenance (`npm` SLSA, `PyPI` PEP 740, `Go` sumdb), and slopsquatting firewall for Claude Code, Antigravity, Cursor, Codex, and CI. |
| [**homebrew-tap**](https://github.com/apebrahimi/homebrew-tap) | Ruby | Official Homebrew formulae (`brew install apebrahimi/tap/pkgvouch`) backed by GitHub SLSA Build Provenance and SHA-256 verification. |

#### Design Principles

- **Deterministic & fail-closed**: zero-eval parsers, explicit exit codes / structured deny decisions, and reproducible adversarial test suites.
- **Zero-token provenance**: releases published via OIDC Trusted Publishing across GitHub Releases (SLSA), npm, PyPI (PEP 740), crates.io, and the Official MCP Registry.
- **Minimal runtime footprint**: single static binaries with bounded memory and millisecond-level passthrough latency.

#### Registries

[crates.io](https://crates.io/crates/pkgvouch) · [PyPI](https://pypi.org/project/pkgvouch/) · [npm](https://www.npmjs.com/package/pkgvouch) · [Glama MCP](https://glama.ai/mcp/servers/apebrahimi/pkgvouch)
