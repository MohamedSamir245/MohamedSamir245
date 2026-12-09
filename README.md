# Mohamed Samir Said

**Software Engineer — Platforms, Full-Stack Systems & Developer Tooling (TypeScript & Rust)**

Software Engineer and Computer Engineering graduate from Cairo University. I build modular web platforms, typed SDKs, and production-oriented backend/systems software—with a strong focus on **Rust** systems architecture, clean boundaries, and developer experience.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mohamed%20Samir-1e3a5f?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/mohamedsamir245/)
[![Email](https://img.shields.io/badge/Email-mohamed.samir.s.salem%40gmail.com-334155?style=flat-square&logo=gmail)](mailto:mohamed.samir.s.salem@gmail.com)

---

## Currently Working On

- **Modular Web Platform Architecture** — Re-architecting large enterprise web applications into decoupled kernels, typed SDKs, runtime ES-module loaders, and internal developer tooling without disrupting live delivery.
- **Backend & Systems Engineering in Rust** — Designing and shipping Rust services, proc-macros, static AST tooling, and full-stack applications while expanding my production focus toward backend and systems engineering.

---

## Featured Projects

### [T3ahd](https://t3ahd.app/) ([Source](https://github.com/t3ahd/t3ahd-backend)) — Quran Revision & Retention Engine
*Rust (2024 Edition) · Actix-web · SQLx · SQLite · OpenAPI 3.1 · Next.js 16*

- Pure **Hexagonal (Ports & Adapters)** and **DDD** architecture with injectable `Clock` and `EmailSender` ports, strict tenant isolation, and a custom procedural macro (`#[derive(CodedEnum)]`) mapping domain enums cleanly across SQLite and API contracts.
- Code-first email verification using email-bound **HMAC-SHA256** Base32 codes, **Argon2id** password hashing, atomic 5-attempt brute-force lockout, client `Idempotency-Key` retry protection, and transactional reconciliation across session/plan edits.
- Compile-time **OpenAPI 3.1** (`utoipa`) + Orval TypeScript client codegen powering a Next.js 16 frontend with a 604-page mastery heatmap and rolling 7d/30d pacing forecasts, backed by **250+ unit and black-box TCP HTTP integration tests**.

### [Hunkweave](https://github.com/hunkweave/hunkweave) — Story-Driven Local Code Review Cockpit
*Rust (5-Crate Workspace) · Axum · SQLite · tree-sitter · React 19 · TypeScript*

- Single-binary code review engine that indexes multi-repo/PR diffs into a content-hashed `HunkLedger` and verifies **100% hunk coverage** against generated review chapters so nothing is silently dropped.
- Local **`tree-sitter`** symbol and static dependency graph extraction (`ast-hybrid`), Secret Guard redaction, generated/bulk noise folding, and isolated AI CLI adapters.
- Loopback-only **Axum HTTP/SSE** server with BLAKE3/constant-time auth, CSRF/Origin guards, SQLite persistence, 5 diff viewers (including 3-Way and Connected Ribbon), and headless JSON Schema support for **VS Code** and **JetBrains** extensions.

---

## Core Stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | Rust, TypeScript, JavaScript (ES6+), SQL, Python |
| **Backend & Systems** | Actix-web, Axum, SQLx, Hexagonal / DDD, OpenAPI 3.1, SSE, Proc Macros, `tree-sitter`, Argon2id / HMAC / Ed25519 |
| **Frontend & Platform** | React 19, Next.js, Angular, Redux Toolkit (RTK Query), Tailwind CSS, Vite, ESM Runtime Loaders, Monorepos |
| **Data & Search** | SQLite, Elasticsearch, Query Builders, Transactional Reconciliation, Caching & Invalidation |
| **DevOps & Quality** | Docker, GitHub Actions, Changesets, Blue-Green CI/CD, Integration & Contract Testing, Linux |

---

## Connect

- **LinkedIn:** [linkedin.com/in/mohamedsamir245](https://www.linkedin.com/in/mohamedsamir245/)
- **Email:** [mohamed.samir.s.salem@gmail.com](mailto:mohamed.samir.s.salem@gmail.com)
