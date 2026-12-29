# Engineering Maturity & QA Roadmap

> Transparency matters in engineering portfolios. This document clearly distinguishes what is **implemented & verified automatically** from what is **still pending live player testing**.

---

## Verification Matrix (Dec 29, 2026)

| Area | Build / Automated Checks | Live Multi-Platform Client QA | Status |
|---|---|---|---|
| **Modular Core & Dual Economy** | ✅ Offline JUnit 5 + SQLite integrity audit | ⏳ Scheduled pre-beta | Staging Ready |
| **Zero-Mod 3D Camera (Raytracer)** | ✅ Unit tests + real-world `.mca` visual renders | ⏳ Final cross-client sign-off | Staging Ready |
| **Crossplay Resource Packs (Switch)** | ✅ Budget gate `7.75 / 10 MiB ZIP`, `19.25 / 25 MiB RAW` | ⏳ Device playtest (mobile / console) | Staging Ready |
| **Law, Justice, Vehicles & Crime** | ✅ Offline regression suites + 0 command collisions | ⏳ Scheduled pre-beta | Staging Ready |
| **Casino, Races, CityHall & Street Life** | ✅ Offline tests + `.mca` route/waypoint validation | ⏳ Scheduled pre-beta | Staging Ready |
| **Anti-Combat-Log & Defensive Hardening** | 🔄 In progress (paused cleanly) | ⏳ Relog & fault-injection test | Active Sprint |
| **Static Security Audit (`-Psecurity-audit`)** | 📋 Approved (SpotBugs + Find Security Bugs, local) | — | Queued post-hardening |
| **Dependency Audit (OWASP)** | 📋 Approved (internal + external Paper plugins) | — | Pre-Beta Gate |
| **1 → 10 Player Stress & Economy Soak** | 📋 Test protocol defined | ⏳ Live playtest window | Pre-Beta Gate |

---

## Engineering Milestones

1. **Dec 15, 2026 — Foundation Milestone:** 30 Maven modules, ports-and-adapters core, dual-currency bank, crossplay proof of concept, local-LLM NPC prototype.
2. **Dec 20–25, 2026 — World & Core Systems:** Neo-noir city build, unified Java/Bedrock UI layer, police MDT & witness/CCTV loop, medical system, custom 3D raytracer camera, GPS beacon.
3. **Dec 26–28, 2026 — Full Feature Expansion:** 39 modules / 66 active plugins, 42 animated 3D props (`100` placed), physical RP friction (arrest/escort/frisk/storage/documents), journalism, taxi/valet, heists, races, city hall governance, deterministic FSM street life.
4. **Dec 29, 2026 — Hardening & Pre-Beta Gates:** Static command-collision cleanup (**0 collisions**), world-region route validation, automated economy reconciliation, security-audit pipeline approved.

---

*Copyright © 2026 Nemeles / Bahía Negra RP. All Rights Reserved.*
