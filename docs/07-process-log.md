# Process Report & Research Transcript

> **Purpose:** Chronological, reproducible audit log of every research step, primary source, tool, search query, API endpoint, inspected URL, and technical limitation encountered while building this repository.  
> **Central Bibliography & Full URLs:** All cited studies, statutes, and websites are registered with full metadata in [docs/10-references-and-sources.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/10-references-and-sources.md).

---

## Phase 1: Repository Audit & Primary PDF Extraction (2026-12-14, ~17:36–18:01 CET)

1. **Initial Workspace Inventory**
   - Inspected legacy `.rtf` notes (`Agent.md.rtf`, `Quellen/Websites/Websites.rtf`) and the three primary local PDFs:
     - [Hackathon - Technology and development.pdf](file:///Users/ppzahnder/Git/techdevprojekt/Hackathon%20-%20Technology%20and%20development.pdf) (Mahrenbach, TUM, POL60402)
     - [ADT_Studie_Antrag-und-Alltag-Lebensrealitaeten-von-Wohngeldberechtigten.pdf](file:///Users/ppzahnder/Git/techdevprojekt/Quellen/Quellen/ADT_Studie_Antrag-und-Alltag-Lebensrealitaeten-von-Wohngeldberechtigten.pdf) (Hecht & Plomin, 2025)
     - [ssoar-2025-matta_et_al-Bestandsaufnahme_quantitativer_Studien_zum_Ausma.pdf](file:///Users/ppzahnder/Git/techdevprojekt/Quellen/Quellen/ssoar-2025-matta_et_al-Bestandsaufnahme_quantitativer_Studien_zum_Ausma.pdf) (Matta & Engels, 2025)
2. **Parallel Subagent PDF Extraction**
   - **`research` subagent (`ADT Study Researcher`, `c7613a75`):** Extracted study methodology, 4 empirical personas (Walter 71, Wiebke 39, Wanda 24, Wasim 42), 7 systemic friction areas, and design principles with exact page numbers (Hecht & Plomin, 2025, pp. 1–41).
   - **`research` subagent (`Quantitative Study Researcher`, `1229ab3c`):** Extracted post-2005 German *Wohngeld* non-take-up rates (**56%–87%**), cross-benefit comparisons (*Kinderzuschlag*, SGB II, SGB XII), drivers, and survey Beta-error caveats with exact page numbers (Matta & Engels, 2025, pp. 8–38).
3. **Markdown Consolidation & Cleanup**
   - Created [AGENTS.md](file:///Users/ppzahnder/Git/techdevprojekt/AGENTS.md), [docs/01-hackathon-brief.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/01-hackathon-brief.md), [docs/02-problem-and-data.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/02-problem-and-data.md), [docs/03-personas-and-pain-points.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/03-personas-and-pain-points.md), and [docs/04-links-and-stakeholders.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/04-links-and-stakeholders.md).
   - Verified 100% content parity with both legacy `.rtf` files, removed stale `.rtf` links, and deleted `Agent.md.rtf`, `Quellen/Websites/Websites.rtf`, and the empty `Quellen/Websites/` folder.

---

## Phase 2: Portal Benchmarking, UX Analysis & EfA / Bavaria Investigation (2026-12-14, ~18:01–18:36 CET)

### Step 2.1 — Browser Subagent Troubleshooting & Connection
- **Attempt 1 (`f3448585`):** Invoked `browser` subagent to visually inspect `dashboard.digitale-verwaltung.de`, `sozialplattform.de`, `stadt.muenchen.de`, and `luebeck.de`. Failed because the `chrome_devtools` MCP server was not exposed.
- **Attempt 2 (`d74e5846`):** Re-tested after server restart; diagnosed root cause via Antigravity official browser/MCP docs (`https://antigravity.google/docs/ide/browser.md`, `https://antigravity.google/docs/commands/browser.md`, `https://antigravity.google/docs/mcp.md`): Chrome remote debugging (`DevToolsActivePort` on `localhost:9222`) was active, **but `node` and `npx` were missing from `PATH`**.
- **Resolution & Attempt 3 (`6c882471`, after user installed Node.js via Homebrew and restarted):** **`chrome_devtools` MCP connected successfully!**
  - Executed live interactive PLZ checks on `https://sozialplattform.de/wohngeld` for **Munich (`80331`)** and **Lübeck (`23552`)** (recording: [recording.mp4](file:///Users/ppzahnder/.gemini/antigravity/brain/6c882471-8861-427f-90c4-170651bbc9ba/recording.mp4)).
  - Domain checks for `dashboard.digitale-verwaltung.de` and `stadt.muenchen.de` initially timed out at 60s awaiting `execute_url` approval (Munich was subsequently completed in Phase 3).

### Step 2.2 — Direct HTTP, DOM & Official REST API Inspection
1. **Sandbox vs. Network Verification:** Sandboxed `curl` returned HTTP `403` due to standard sandbox network isolation; read-only `curl` GETs were executed outside the sandbox and all HTML/JS/JSON parsing ran strictly inside the sandbox.
2. **Directly Fetched & Parsed Portal URLs (all logged in [docs/10-references-and-sources.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/10-references-and-sources.md)):**
   - **Sozialplattform:** `https://sozialplattform.de/`, `/informationsseite-fuer-beratungsstellen`, `/wohngeld`, `/leistung/wohngeld_antrag`, `/alle-antraege-der-uebersicht`, `/sozialleistungen-finden`, `/leichte-sprache` (revealed Nuxt.js SSR, 6 languages including RTL Arabic, ReadSpeaker, and static "no direct Wohngeld filing" disclaimer).
   - **City of Munich:** `https://stadt.muenchen.de/service/info/fachbereich-wohngeld/10245406/`, `.../1063504/n0/`, and `https://service.muenchen.de/intelliform/forms/01/03/03/onlinewohngeldantrag/index` (revealed 11-language shell, Berlin calculator link, 2025 rent caps, `it@M` IntelliForm, mandatory `BayernID`, and `.html` local draft upload/resume).
   - **City of Lübeck & SH EfA:** `https://www.luebeck.de/de/buergerservice/leistungen/leistungen?lid=8938711` and `https://serviceportal.gemeinsamonline.de/Onlinedienste/Service/Entry?id=WOGEMIZUEA&location=010030000000` (revealed empty `.language-menu`, 8 EfA service IDs, Dataport `ODControls v2.29`, MV eID copy leak, and postal follow-up contradiction).
3. **Dashboard Digitale Verwaltung REST API v2 Inspection (`OZG-ID 10092`):**
   - Inspected `https://dashboard.digitale-verwaltung.de/env-config.js` and Vite bundles (`/assets/index-CoOj8A_l.js`, `OnlinediensteEinzel-CSt6Kt3p.js`) to locate the official public API base `https://api.dashboard-digitale-verwaltung.gov.de/`.
   - Queried official JSON endpoints directly:
     - `https://api.dashboard-digitale-verwaltung.gov.de/v2/ausgewaehlteOnlinedienste/10092` (metadata: `isEfa: true`, `isBund: false`, SH lead)
     - `https://api.dashboard-digitale-verwaltung.gov.de/v2/verfuegbarkeitEinwohner/10092` (population coverage across all 16 states: 69,405,597 / 83,577,140 = 83.0%)
     - `https://api.dashboard-digitale-verwaltung.gov.de/v2/qualitaetNachnutzung/10092` (12 EfA states `available`, 0 `planned`, 4 `not planned`: Bavaria, Baden-Württemberg, Berlin, Saxony)
     - `https://api.dashboard-digitale-verwaltung.gov.de/v2/nutzungAntraegeZsk/10092` (138,115 cumulative ZSK online applications across 29 months, May 2024 – Sept 2026)
     - `https://api.dashboard-digitale-verwaltung.gov.de/v2/qualitaetReifegradFoederal/10092` (Grade 3 / 3)
     - `https://api.dashboard-digitale-verwaltung.gov.de/v2/qualitaetStatus/10092` & `.../v2/qualitaetnfk/10092` (empty / `null` for `10092`)

### Step 2.3 — Grounded Web Searches Executed (`search_web`) & Verified Domains Returned
*(Original German search queries were used because target German administrative portals and statutes are published in German.)*

| Research Topic | Queries Run | Key Verified Source Domains Grounding Our Findings |
|---|---|---|
| **Sozialplattform & EfA** | `"sozialplattform.de" Wohngeld Kommunen Umsetzung EfA`; `site:sozialplattform.de Wohngeld`; `domain:sozialplattform.de` | `sozialplattform.de`, `bmas.de`, `digitale-verwaltung.de` |
| **Dashboard `10092` & EfA Rollout** | `"dashboard.digitale-verwaltung.de" "10092" Wohngeld Schleswig-Holstein Mitnutzung`; `OZG-ID 10092 Mitnutzung` | `digitale-verwaltung.de`, `dashboard-digitale-verwaltung.gov.de`, `itvsh.de`, `d-nrw.de`, `fitko.de`, `hessen.de`, `sachsen-anhalt.de`, `bundestag.de` |
| **SH EfA Tech Stack & Open Source** | `Schleswig-Holstein EfA Onlinedienst Wohngeld Dataport Architektur Tech Stack XWohngeld FIT-Connect`; `openCode GitLab Dataport FIT-Store` | `dataport.de`, `fitko.de`, `it-planungsrat.de`, `schleswig-holstein.de`, `opencode.de`, `bund.de` |
| **Bavaria Sovereign Model & Munich** | `Bayern Wohngeld Online-Antrag intelliForm AKDB BayernPortal Eigenentwicklung`; `"stadt.muenchen.de" "Fachbereich Wohngeld" Bearbeitungszeit` | `akdb.de`, `bayernportal.de`, `baykommun.bayern`, `bayern.de`, `muenchen.de`, `abendzeitung-muenchen.de` |
| **Lübeck & SH Local Portal** | `"luebeck.de" Wohngeld Online-Antrag "Schleswig-Holstein"`; `domain:luebeck.de` | `luebeck.de`, `gemeinsamonline.de`, `schleswig-holstein.de`, `hl-live.de` |

---

## Phase 3: Munich Visual UX Audit, Sozialplattform PLZ Proof & Visual Wohngeld Guide (2026-12-14, ~18:42–18:50 CET)

1. **Live Browser Check (`6c882471`, follow-up run)**
   - Tested NRW postal codes `40213` (Düsseldorf) and `50667` (Cologne) on `https://sozialplattform.de/wohngeld` — confirmed even NRW (lead state of Sozialplattform) redirects out to `service.duesseldorf.de` and `stadt-koeln.de`.
   - Visually inspected `https://stadt.muenchen.de/service/info/fachbereich-wohngeld/10245406/` and `https://service.muenchen.de/intelliform/forms/01/03/03/onlinewohngeldantrag/index` on desktop and 375px mobile (documented Muckl chatbot overlap, hidden mobile language switcher, IntelliForm Art. 9 GDPR wall of text pushing `Starten` below fold, icon-only `[ ✕ ]` / `[ → ]` sticky mobile footer, and total loss of 11-language / read-aloud / Easy Language aids).
   - Session recordings saved: [recording_2.mp4](file:///Users/ppzahnder/.gemini/antigravity/brain/6c882471-8861-427f-90c4-170651bbc9ba/recording_2.mp4), [recording_3.mp4](file:///Users/ppzahnder/.gemini/antigravity/brain/6c882471-8861-427f-90c4-170651bbc9ba/recording_3.mp4), [recording_4.mp4](file:///Users/ppzahnder/.gemini/antigravity/brain/6c882471-8861-427f-90c4-170651bbc9ba/recording_4.mp4).
2. **Authoritative Sozialplattform Scope Proof**
   - Fetched `https://sozialplattform.de/informationsseite-fuer-behoerden` — verified Section 2 explicitly lists the 13 OZG services built natively into Sozialplattform; *Wohngeld* is absent, proving no German PLZ supports direct *Wohngeld* filing on Sozialplattform.
3. **Authority Site Mapping & Legal Verification (`search_web`)**
   - Mapped additional official websites for City of Munich / Bavaria (`stadt.muenchen.de`, `stmb.bayern.de`, `bayernportal.de`) and City of Lübeck / Schleswig-Holstein (`luebeck.de`, `hltermin.luebeck.de`, `bekanntmachungen.luebeck.de`, `zufish.schleswig-holstein.de`, `schleswig-holstein.de`).
   - Verified German *Wohngeld* statutory framework (`WoGG`, `WoGV`, `WoGVwV`, `§ 68 Nr. 10 SGB I`, `§ 12a SGB II`, `SGB X`, `§ 6a BKGG`, `VwGO` Administrative Court jurisdiction, `§ 27`/`§ 28`/`§ 32`/`§ 33 WoGG` via `gesetze-im-internet.de`, `sozialgesetzbuch-sgb.de`, `openjur.de`, `dsrv.info`).
4. **Deliverables Updated/Created**
   - Updated [docs/05-portal-benchmark-and-ux.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/05-portal-benchmark-and-ux.md) with live Munich visual UX, Sozialplattform PLZ proof, point-by-point ADT/Fraunhofer FOKUS comparison for Munich & Lübeck, and official authority link directories.
   - Created the English visual *Wohngeld* & legal guide with 4 Mermaid diagrams ([docs/09-wohngeld-guide-en.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/09-wohngeld-guide-en.md); an initially drafted German version `08-wohngeld-guide-de.md` was deleted per user request).

---

## Phase 4: Citation Governance, Consolidation & English Standardization (2026-12-14, ~18:52–19:20 CET)

1. **Direct PDF Verification:** Read pages 1–40 of `ssoar-2025-matta_et_al-Bestandsaufnahme_quantitativer_Studien_zum_Ausma.pdf` to verify exact study citations, DOIs, and SSOAR URN for `docs/02-problem-and-data.md`.
2. **Central Bibliography & Workspace Rules:**
   - Created `docs/10-references-and-sources.md` as the central bibliography and URL registry.
   - Created three `always_on` workspace rules: `.agents/rules/citations-and-references.md`, `.agents/rules/english-output-only.md`, and `.agents/rules/todos-in-hackathon-brief.md`.
3. **File Consolidation & Cleanup:**
   - Merged `docs/04-links-and-stakeholders.md` into `docs/10-references-and-sources.md` (portal links) and `docs/01-hackathon-brief.md` (Stakeholder Map & centralized TODOs), then deleted `docs/04-links-and-stakeholders.md`.
   - Verified `§ 16`, `§ 17`, `§ 25`, `§ 27` (>10% increase vs. >15% reduction), `§ 32 WoGG` (50/50 funding), and `§ 40 Abs. 1 VwGO` against `gesetze-im-internet.de`, and updated `docs/09-wohngeld-guide-en.md` with full inline citations.
   - Verified live authentication redirect from `service.muenchen.de/.../onlinewohngeldantrag/index` → `sso.muenchen.de` via `/browser`, confirming both **BundID** (listed first) and **BayernID** are supported (no guest mode or M-Login).
   - Standardized all remaining German prose/labels across all docs into English.

*(All open follow-up tasks and optional visual checks are tracked in [docs/01-hackathon-brief.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/01-hackathon-brief.md).)*

---

## Phase 5: Political-Science Literature Expansion & Reproducible Evidence Archive (2026-12-14, ~19:25–19:45 CET)

1. **Political-Science & Welfare-State Literature Review (`search_web`):** Grounded `docs/03-personas-and-pain-points.md` in peer-reviewed political-science and public-administration frameworks (Herd & Moynihan, 2018; Christensen et al., 2020; Soss & Moynihan, 2014; Bovens & Zouridis, 2002; Schou & Pors, 2019; Eubanks, 2018; Alston, 2019 UN `A/74/493`; Initiative D21 & TUM, 2024/2025; OECD, 2022) and logged all full citations in `docs/10-references-and-sources.md`.
2. **In-Repo Reproducible Evidence Package (`evidence/`):**
   - Archived 5 Dashboard REST API v2 JSON responses (`EV-10`–`EV-14`) and 3 plain-text portal snapshots (`EV-15`–`EV-17`) into `evidence/snapshots/` with SHA-256 checksums.
   - Captured 9 targeted desktop/mobile PNG screenshots (`EV-01`–`EV-09`) via `/browser` covering Sozialplattform PLZs (`80331`, `40213`), Munich info + IntelliForm + SSO, and Lübeck `375px` mobile + SH EfA (`gemeinsamonline.de`), saving them in `evidence/screenshots/` and indexing all 17 artifacts in [evidence/README.md](file:///Users/ppzahnder/Git/techdevprojekt/evidence/README.md).
   - Linked every empirical finding in `docs/05-portal-benchmark-and-ux.md` and `docs/06-efa-schleswig-holstein-and-bavaria.md` to its `EV-XX` artifact and checked off completed TODOs in `docs/01-hackathon-brief.md`.
