# Architecture Decision Records (ADRs) — Bahía Negra RP

> **Scope:** Architectural intent, constraints, trade-offs, and verified outcomes only.  
> Production source code, database schemas, configuration tuning, 3D assets, and security implementation details remain strictly private.

---

## ADR-01 · Ports-and-Adapters Modular Monorepo

- **Context:** A roleplay server spanning economy, law enforcement, vehicles, real estate, journalism, casino, racing, governance, and a smartphone suite quickly collapses into cyclic dependencies if plugins reference each other directly.
- **Decision:** Separate **contracts** (`nemeles-core-api` — interfaces, events, records only) from **implementations** (`nemeles-core` + 37+ independent domain plugins), connected through a single static facade and soft-dependency guards.
- **Trade-off:** Higher upfront boilerplate per new module (Maven POM, API contract, independent migrations).
- **Verified Outcome:** Grew from **30 → 39 Maven modules** and **66 active plugins** in staging with clean isolated builds and graceful degradation when optional modules are absent.

---

## ADR-02 · Concurrency-Safe Dual-Currency Economy

- **Context:** Roleplay economies suffer catastrophic duplication exploits ("dupes") when async database writes race against player transfers, disconnects, or repeated network retries (common on mobile/Bedrock).
- **Decision:** Model clean and dirty balances separately using exact integer/decimal arithmetic, deterministic lock ordering to eliminate deadlocks, dedicated async DB execution, and append-only auditability per transaction.
- **Trade-off:** Every new money-moving feature must declare disjoint audit reason namespaces and flow through the central economy service rather than mutating balances directly.
- **Verified Outcome:** **Zero negative balances, zero orphaned ledger entries**, and full automated reconciliation across economy integration tests and live staging database audits.

---

## ADR-03 · Zero-Mod Crossplay Parity (Java + Bedrock + Consoles)

- **Context:** Requiring client mods excludes mobile, Xbox, PlayStation, and Nintendo Switch players — dramatically shrinking the addressable community.
- **Decision:** Commit to **100% vanilla clients** across PaperMC + Geyser/Floodgate:
  - A **unified UI abstraction** renders native dialog menus on Java and controller/touch-friendly forms on Bedrock from a single plugin call.
  - Strict **resource-pack budgeting** treats Nintendo Switch limits (`10 MiB ZIP / 25 MiB RAW`) as a hard release gate.
  - Cross-engine 3D model pipelines sync animations while preserving distinct first-/third-person handling per platform.
- **Trade-off:** Features that look trivial on modded Java (custom GUIs, high-res assets, 3D animations) require careful parity engineering and smaller asset footprints.
- **Verified Outcome:** **42 animated 3D props** (`100` world placements) running inside **`7.75 MiB ZIP / 19.25 MiB RAW`** — zero client mods required.

---

## ADR-04 · Server-Side Voxel Raytracer Camera (`FILLED_MAP`)

- **Context:** Players want an in-game smartphone camera with landscapes, selfies, and shareable photos — without installing a client mod or blowing up the Bedrock resource-pack budget.
- **Decision:** Build a pure-Java **server-side voxel raytracer** that captures a fast immutable snapshot of loaded chunks on the main thread, renders asynchronously off-thread (atmosphere, shadows, translucent water, tinted glass, emissive glow, z-buffered player billboards), quantizes to the vanilla map palette with ordered dithering, and outputs standard `FILLED_MAP` items.
- **Trade-off:** Output resolution is constrained by vanilla map tiles (`128×128` standard, `256×256` 2×2 HD mosaic) and guarded by strict concurrency/rate limiting to protect server TPS.
- **Verified Outcome:** Sub-second end-to-end rendering (`~35 ms` standard / `~47 ms` HD 2×2 in offline benchmarks on real world data), **`+0 MB` pack overhead**, and **`0` persistent entities**.

---

## ADR-05 · Deterministic FSM Street Life vs. Always-On Runtime LLMs

- **Context:** Early prototypes explored local LLM-driven NPCs (Ollama). While impressive in demos, running continuous LLM inference introduces latency spikes, hardware requirements, and unpredictable dialogue failure modes in live gameplay.
- **Decision:** Keep LLM experimentation decoupled/optional for future phases, and power live city ambience and faction presence with **deterministic finite-state-machine (FSM) NPCs** using distance-based tick throttling and structured dialogue menus.
- **Trade-off:** Less open-ended free-form improvisation per NPC.
- **Verified Outcome:** Predictable `~20 TPS` server stability, **zero GPU/LLM dependency at runtime**, and reactive world behavior tied to district context, reputation, and city alerts.

---

## ADR-06 · Multi-AI Orchestrated Delivery & Automated Security Gates

- **Context:** Building and auditing a `~79k LOC` multi-module Java system solo requires strict guardrails so velocity never compromises stability or security.
- **Decision:** Combine AI-assisted implementation with human architectural ownership and **deterministic verification gates**:
  - Offline Maven + JUnit 5 regression suites (**129 test files / 360+ tests passing**).
  - Static command-collision verification across all plugin descriptors (**0 collisions across 38 manifests**).
  - Automated world-region validation and economy ledger integrity checks before promoting builds to staging.
  - Pre-beta local static security analysis (**SpotBugs + Find Security Bugs**) and dependency auditing (**OWASP Dependency-Check**, covering **both internal code and third-party server plugins**).
- **Trade-off:** Slower promotion between staging and production; nothing ships without passing automated checks and human review.
- **Verified Outcome:** Clean, repeatable staging deployments with rollback backups and zero unverified claims about live client QA.

---

*Copyright © 2026 Nemeles / Bahía Negra RP. All Rights Reserved. Portfolio documentation only.*
