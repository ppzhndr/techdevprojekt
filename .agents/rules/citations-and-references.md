---
trigger: always_on
description: Mandatory project-wide rule enforcing verified evidence, zero guessing, inline short citations, and centralized full references in docs/10-references-and-sources.md.
---

# Evidence, Citations & References Rule

Apply these rules to **every** document, analysis, prototype copy, and slide draft in this repository:

1. **Zero Guessing / Verification First**
   - Never fabricate or extrapolate statistics, legal paragraphs, municipal processing times, portal features, or URLs.
   - Ground every factual claim in a verified primary source (local PDF in `Quellen/`, inspected official portal/API, or verified legal statute).
   - If a claim cannot be verified, explicitly label it as **`[Unverified / Open for research]`**.

2. **Short Inline Citations Where Used**
   - Place a concise citation immediately next to every fact, statistic, quote, or legal norm:
     - Academic/policy studies: `(Matta & Engels, 2025, p. 12)`, `(Hecht & Plomin, 2025, p. 31)`
     - Statutes: `(§ 27 Abs. 1 WoGG)`, `(§ 68 Nr. 10 SGB I)`
     - Portals / APIs: `(Dashboard Digitale Verwaltung, OZG-ID 10092, Nov 2026)`, `(LH München, accessed 2026-12-14)`

3. **Full References in the Central Registry**
   - Whenever you cite a new source or inspect a relevant Wohngeld website/API, immediately add its complete entry to `docs/10-references-and-sources.md`:
     - **Studies:** Full APA citation including DOI or URN (and local PDF link if stored in `Quellen/`).
     - **Laws:** Statute name + official `gesetze-im-internet.de` link.
     - **Websites / APIs:** Resource name, exact verified URL, role/notes, and access date (`YYYY-MM-DD`).
   - Do **not** duplicate long reference lists inside individual `docs/` files—link to `docs/10-references-and-sources.md` instead.
