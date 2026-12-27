# Tantrh (`github.com/Tantrh`)

**Tantrh** builds local-first, pure-Rust developer tools under `Apache-2.0`.
*(Previously organized as `SharbhDev`; all active repositories now live under `github.com/Tantrh`.)*

- **Company Hub:** [https://tantrh.com](https://tantrh.com) (redirects from `tantrh.dev`)
- **Flagship Product:** [https://sharbh.dev](https://sharbh.dev) — **Sharbh**, a local-first Rust Agentic Development Environment (`ADE`)
- **Investor Thesis (Pre-GA / Pre-Incorporation):** [https://tantrh.com/investors/](https://tantrh.com/investors/) *(transitional copy active until cutover)*
- **Security Contact:** `security@tantrh.com` · [SECURITY.md](https://github.com/Tantrh/.github/blob/main/SECURITY.md)

## Five-Second Architecture Map

Sharbh runs standalone on macOS, Linux, and Windows. It has zero build or runtime dependency on the three independent research tracks.

| Repository | Tier | Domain | Plain-English Role | License |
| :--- | :--- | :--- | :--- | :--- |
| **[`Tantrh/tantrh`](https://github.com/Tantrh/tantrh)** | Company | [tantrh.com](https://tantrh.com) | Company hub, security posture, and investor thesis | `Apache-2.0` |
| **[`Tantrh/sharbh`](https://github.com/Tantrh/sharbh)** | Flagship Product | [sharbh.dev](https://sharbh.dev) | Local-first Rust ADE that isolates code agents and secrets | `Apache-2.0` |
| **[`Tantrh/shulni`](https://github.com/Tantrh/shulni)** | R&D Track | [shulni.dev](https://shulni.dev) | Explicit-effect systems and UI programming language (ISO C11, WASI 0.3) | `Apache-2.0` (`sn-base`: `+ LLVM-exception`) |
| **[`Tantrh/prangri`](https://github.com/Tantrh/prangri)** | R&D Track | [prangri.dev](https://prangri.dev) | Security-hardened Shulni (`.sn`) UI toolkit with 48-state contrast audits for SBC, mobile, desktop, web, and TV | `Apache-2.0` |
| **[`Tantrh/mandrh`](https://github.com/Tantrh/mandrh)** | R&D Track | [mandrh.dev](https://mandrh.dev) | Optional capability-isolated agentic operating system substrate | `Apache-2.0` |

## Platform and Packaging Repositories

| Repository | Role | License |
| :--- | :--- | :--- |
| **[`Tantrh/hub`](https://github.com/Tantrh/hub)** | Signed TUF and DSSE package catalog for Sharbh (`hub.sharbh.dev`, 8 origins) | `Apache-2.0` |
| **[`Tantrh/catalog`](https://github.com/Tantrh/catalog)** | Themes, skills, and Cedar policy packs for Sharbh Hub | `Apache-2.0` |
| **[`Tantrh/gateway`](https://github.com/Tantrh/gateway)** | Blind-streaming pure-Rust inference router | `Apache-2.0` |
| **[`Tantrh/cagebench`](https://github.com/Tantrh/cagebench)** | Open benchmark for ADE confinement and MCP security ([docs](https://tantrh.github.io/cagebench/)) | `Apache-2.0` |
| **[`Tantrh/homebrew-tap`](https://github.com/Tantrh/homebrew-tap)** | Official Homebrew tap for Sharbh | `Apache-2.0` |
| **[`Tantrh/scoop-bucket`](https://github.com/Tantrh/scoop-bucket)** | Official Scoop bucket for Sharbh on Windows | `Apache-2.0` |

> **Note on forked UI repositories:** Twelve additional public repositories (`floem`, `freya`, `rune`, `waterui`, `gpui`, `xilem`, `iced`, `blitz`, `makepad`, `dioxus`, `vizia`, `Ribir`) are `[Upstream Benchmark Fork]` references used strictly for competitive study. They retain their upstream licenses and attributions.

## Core Principles

- **Clean-room pure Rust:** Core code uses permissive dependencies only and `DCO` 1.1 (`Signed-off-by:`) commits.
- **Fail-closed defaults:** Enforce Cedar policies, OS sandboxing, secret redaction, and signed commits.
- **Reproducible builds:** Keep outputs deterministic and verify every invariant in CI.
- **ASD-STE100 Issue 9 prose:** Write clear, active-voice documentation, specs, and errors.

## Start Here

- Explore **[Sharbh docs and interactive tracks](https://sharbh.dev/learn/)** on `sharbh.dev`.
- Browse **[956+ tool audits and 434+ verified papers](https://tantrh.github.io/sharbh/)** on GitHub Pages.
- Read **[Org Security Policy](https://github.com/Tantrh/.github/blob/main/SECURITY.md)** before reporting vulnerabilities.
- Inspect the machine-readable repository manifest in **[`repos.yaml`](https://github.com/Tantrh/.github/blob/main/repos.yaml)**.
