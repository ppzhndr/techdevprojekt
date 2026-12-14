# Project Outline: Inclusive Wohngeld Access (AI-First Civic Tech)

> **Purpose of this file:** Master context and entry point for humans and AI agents working in this repository. It provides a structured, evidence-based outline of the problem, target users, quantitative data, institutional context, and open product-discovery questions.

---

## 0. Mandatory Project Rules

- **Evidence & Citations:** Enforced via [.agents/rules/citations-and-references.md](file:///Users/ppzahnder/Git/techdevprojekt/.agents/rules/citations-and-references.md) — **never guess**, always place **short inline citations** where claims are used, and log **full references & verified URLs** in [docs/10-references-and-sources.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/10-references-and-sources.md).
- **English-Only Output:** Enforced via [.agents/rules/english-output-only.md](file:///Users/ppzahnder/Git/techdevprojekt/.agents/rules/english-output-only.md) — **always write all files, documentation, notes, and responses in English**, even if user prompts are written in German (provide English translations alongside any official German legal terms or verbatim quotes).
- **Centralized TODOs:** Enforced via [.agents/rules/todos-in-hackathon-brief.md](file:///Users/ppzahnder/Git/techdevprojekt/.agents/rules/todos-in-hackathon-brief.md) — **always add all future tasks, open research questions, and TODOs** to [docs/01-hackathon-brief.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/01-hackathon-brief.md).

---

## 1. Mission & Problem Statement

- **The Affordability Crisis:** Housing costs in major German cities (such as Munich) consume a large share of household income, straining low- and middle-income tenants and pensioners (Hecht & Plomin, 2025, pp. 4–5, 30–32).
- **The Take-Up Gap:** *Wohngeld* (German housing allowance) is designed to help low- and middle-income households, yet **56% to 87% of eligible households do not claim it** across four post-2005 quantitative studies (Matta & Engels, 2025, pp. 10–12; e.g., Henger & Niehues, 2019 report **58%** non-take-up, ~1.12M simulated eligible vs. ~387k self-reported recipients).
- **The Digital Execution Gap:**
  - `sozialplattform.de` aims to bundle German social benefits and simplify applications, but **does not offer native online *Wohngeld* filing for any postal code in Germany**—instead redirecting users to external state or municipal portals (Sozialplattform, accessed 2026-12-14).
  - Even where online portals exist, citizens experience them as *"just paper on the internet"* (*"nur Papier im Internet"*), creating stressful **"bureaucracy work"** (*Bürokratiearbeit*) and **"communication of distrust"** (*Misstrauenskommunikation*) (Hecht & Plomin, 2025, pp. 2, 32, 40).
- **Core Thesis:** The problem is not just lack of digitization, but **lack of human-centered, accessible design** (Hecht & Plomin, 2025, p. 2). An AI-first, conversational approach (e.g., natural language, voice-first, Easy Language / *Leichte Sprache*, multilingual support, upfront clarity) could dramatically lower barriers—**if** integrated into real municipal and platform workflows.

---

## 2. Strategic Partners & Exploration Scope

We have **not** locked in a final product yet. Current strategic direction:
- **Target Partners:** Work with **Sozialplattform** and/or **City of Munich (*Landeshauptstadt München* / LH München)**.
- **Benchmarking:** Identify **best practices from other municipalities and states in Germany** (e.g., Lübeck, North Rhine-Westphalia's explainer-video approach, Hamburg) to see what already works and where AI can add genuine value rather than creating another disconnected tool (Hecht & Plomin, 2025, p. 39; Dashboard Digitale Verwaltung, OZG-ID 10092, Nov 2026).
- **Course Context:** **POL60402: Technology and Development** (TUM, MA-level hackathon), focused on Munich and moving through *Identify the Problem → Identify Solutions → Act! → Group Presentation* (Mahrenbach, TUM, POL60402 Hackathon Brief, pp. 1–2).

---

## 3. Target Users: The 4 Personas (Hecht & Plomin, 2025, pp. 29–33)

Our design and product discovery are anchored in the 4 empirical personas from the Agora Digitale Transformation / Fraunhofer FOKUS study:

1. **Walter (71) — Offline-oriented pensioner:** Struggles with rising heating and rent costs; prefers paper forms and official stamps; overwhelmed by online portals, scanning/uploading, and months-long silence. Needs analog parity, clear letters, and receipt confirmation (Hecht & Plomin, 2025, p. 30).
2. **Wiebke (39) — Single mother, gastronomy service worker, repeat applicant:** Tech-savvy in daily life (smartphone banking), but exhausted by annual *Wohngeld* renewals (*"bureaucracy work"*). Feels stripped of dignity; needs pre-filled renewals, plain language, and immediate feedback (Hecht & Plomin, 2025, p. 31).
3. **Wanda (24) — Digital-native university student, first-time applicant:** Expects modern UX; frustrated by broken cross-agency dependencies (e.g., *BAföG* rejection notice / *Negativbescheid*), shared-flat roommate consent hurdles, opaque terms (*Bedarfsgemeinschaft* / benefit unit), and zero status tracking (Hecht & Plomin, 2025, p. 32).
4. **Wasim (42) — Shift-working building cleaner, language barriers:** Earns just above minimum wage; uses smartphone for messaging/translation; intimidated by bureaucratic German (*Amtssprache*) and official letters. Needs multilingual guidance, visual aids, and simple step-by-step support (Hecht & Plomin, 2025, p. 33).

---

## 4. Key Quantitative Facts (Matta & Engels, 2025; Hecht & Plomin, 2025)

- **Wohngeld Non-Take-Up (NIA):** **56%–87%** across 4 post-2005 German studies—substantially higher than *Grundsicherung / SGB II* (basic income support) at **37%–56%** of eligible benefit units (Matta & Engels, 2025, pp. 10–13, 16–17).
- **Scale:** ~1.2M current recipient households (~1.4M eligible households post-2023 *Wohngeld-Plus* reform; average ~€370/month; ~80% surge in applications) (Hecht & Plomin, 2025, pp. 5, 11).
- **Main Drivers of Non-Take-Up:** Smaller expected benefit amounts (higher perceived effort-to-reward ratio), temporary income drops, being employed (vs. unemployed), administrative/cognitive friction, and fragmented responsibilities between *Wohngeld* and *SGB II* (revolving-door effect / *Drehtüreffekt*) (Matta & Engels, 2025, pp. 13–14, 28, 31–32, 35).

---

## 5. Open Questions for Product Discovery

Before deciding what to build, we need to synthesize our findings into a concrete product bet:
1. **Municipal & Platform Reality:** How do we best complement **Sozialplattform** (which lacks native Wohngeld filing) and **City of Munich** (where IntelliForm drops 11 languages, lacks mobile button labels, requires `.html` draft re-uploads, and averages ~21 weeks processing time)?
2. **German Best Practices:** How can we combine Lübeck's upfront checklists/lifecycle splits, NRW's explainer videos, and Munich's multilingual shell without inheriting their legacy form UX gaps?
3. **Where AI-First Actually Helps:** Should our product be:
   - A **pre-application conversational/voice navigator** (eligibility check + personalized document checklist + Easy Language / multilingual translation)?
   - A **smart renewal / document-prep assistant** (reading leases/payslips, pre-filling forms, checking completeness to prevent follow-up requests / *Nachforderungen*)?
   - A **municipal/Sozialplattform integration layer** (e.g., an AI-assisted intake widget or voice interface feeding into existing OZG/EfA or Bavarian municipal workflows)?

---

## 6. Repository Documentation Index

- [docs/01-hackathon-brief.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/01-hackathon-brief.md) — Course syllabus, hackathon phases, stakeholder map, and **central Project TODOs** (Mahrenbach, TUM).
- [docs/02-problem-and-data.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/02-problem-and-data.md) — Quantitative data on *Wohngeld* eligibility, non-take-up, drivers, and caveats (Matta & Engels, 2025).
- [docs/03-personas-and-pain-points.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/03-personas-and-pain-points.md) — Full persona profiles, 7 friction areas, and design principles (Hecht & Plomin, 2025).
- [docs/05-portal-benchmark-and-ux.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/05-portal-benchmark-and-ux.md) — Live comparison, Munich visual UX audit, Sozialplattform PLZ proof, ADT/Fraunhofer comparison, and official Munich/Lübeck authority links.
- [docs/06-efa-schleswig-holstein-and-bavaria.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/06-efa-schleswig-holstein-and-bavaria.md) — Dashboard Digitale Verwaltung (`OZG-ID 10092`) data, SH EfA tech stack, and Bavaria's sovereign model.
- [docs/07-process-log.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/07-process-log.md) — Chronological research process log, inspected URLs/APIs, cited search sources, and tool limitations.
- [docs/09-wohngeld-guide-en.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/09-wohngeld-guide-en.md) — Complete *Wohngeld* explainer, legal framework (`WoGG`/`SGB`/`VwGO`), and visual overview of all administrative processes.
- [docs/10-references-and-sources.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/10-references-and-sources.md) — **Central bibliography & source registry** (full APA citations with DOIs/URNs, legal statutes, and all official *Wohngeld* portals/APIs). *Always add new citations and reference URLs here.*
- [evidence/README.md](file:///Users/ppzahnder/Git/techdevprojekt/evidence/README.md) — **Reproducible evidence archive** (`EV-01`–`EV-17`: 9 timestamped PNG screenshots, 5 Dashboard API v2 JSON snapshots, and 3 plain-text DOM snapshots with SHA-256 checksums).

### Original Source Files
- [Hackathon - Technology and development.pdf](file:///Users/ppzahnder/Git/techdevprojekt/Hackathon%20-%20Technology%20and%20development.pdf)
- [Quellen/Quellen/ADT_Studie_Antrag-und-Alltag-Lebensrealitaeten-von-Wohngeldberechtigten.pdf](file:///Users/ppzahnder/Git/techdevprojekt/Quellen/Quellen/ADT_Studie_Antrag-und-Alltag-Lebensrealitaeten-von-Wohngeldberechtigten.pdf)
- [Quellen/Quellen/ssoar-2025-matta_et_al-Bestandsaufnahme_quantitativer_Studien_zum_Ausma.pdf](file:///Users/ppzahnder/Git/techdevprojekt/Quellen/Quellen/ssoar-2025-matta_et_al-Bestandsaufnahme_quantitativer_Studien_zum_Ausma.pdf)
