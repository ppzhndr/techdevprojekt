# Personas, Pain Points & Design Principles

> **Primary Source:** Hecht, S., & Plomin, J. (2025). *Zwischen Antrag und Alltag: Lebensrealitäten von Wohngeldberechtigten – Explorative Einblicke in Nutzungserfahrungen* (Between Application and Everyday Life: Lived Realities of Housing-Allowance Eligibles). Fraunhofer FOKUS & Agora Digitale Transformation gGmbH. [Local PDF](file:///Users/ppzahnder/Git/techdevprojekt/Quellen/Quellen/ADT_Studie_Antrag-und-Alltag-Lebensrealitaeten-von-Wohngeldberechtigten.pdf)  
> **Full References:** See [docs/10-references-and-sources.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/10-references-and-sources.md).

---

## 1. Core Thesis

Citizens do not experience the *Wohngeld* (housing allowance) application as proactive state support, but as exhausting **"bureaucracy work"** (*Bürokratiearbeit*) and **"communication of distrust"** (*Misstrauenskommunikation*) (Hecht & Plomin, 2025, pp. 2, 22, 40).

> *"What matters, therefore, is not more digitization, but better design."* (*"Entscheidend ist daher nicht mehr Digitalisierung, sondern bessere Gestaltung."*) (Hecht & Plomin, 2025, p. 2)

Barriers stem less from eligibility rules than from **communication, institutional fragmentation, and poor digital UX** (Hecht & Plomin, 2025, p. 41).

---

## 2. The 4 Empirical Personas (Hecht & Plomin, 2025, pp. 28–33)

### 1. Walter (71) — Offline-Oriented Pensioner
- **Context:** Lives with his wife in a larger city; retirement income strained by rising rents and heating costs. Learned about *Wohngeld* by chance at a counseling center (*Beratungsstelle*) rather than from public authorities (Hecht & Plomin, 2025, pp. 29–30).
- **Digital Profile:** Uses the internet only to look up information; finds online forms confusing; scanning, uploading, and emailing follow-ups is laborious. Prefers paper forms and in-person drop-off with an official receipt stamp (Hecht & Plomin, 2025, p. 30).
- **Pain Points:** Multi-month waiting without confirmation causes financial anxiety; bureaucratic German is hard to understand (especially for his wife); needs analog parity, clear letters, and reliable receipt confirmations (Hecht & Plomin, 2025, pp. 29–30).
- **Quote:** *"I never thought I would apply for housing allowance—but prices leave me no choice."* (*"Ich hätte nie gedacht, dass ich mal Wohngeld beantrage – aber die Preise lassen mir keine Wahl."*) (Hecht & Plomin, 2025, p. 30)

### 2. Wiebke (39) — Single Mother, Gastronomy Service Worker, Experienced Applicant
- **Context:** Single mother of two sons, working part-time in gastronomy on the city outskirts. Long-term *Wohngeld* recipient facing the annual renewal as a recurring mandatory ordeal (*"jährlicher Pflichttermin"*) (Hecht & Plomin, 2025, pp. 29, 31).
- **Digital Profile:** Tech-savvy in daily life (online banking, school apps on smartphone), yet switches to paper or personal counseling for *Wohngeld* because online forms feel intimidating and brittle (Hecht & Plomin, 2025, p. 31).
- **Pain Points:** Exhaustion after work; repeated financial disclosure affects **dignity and self-worth** (*Würde und Selbstwert*); nested legal sentences; anxiety from missing confirmations. Needs simplified renewals (querying only what changed) and immediate feedback (Hecht & Plomin, 2025, pp. 29, 31).
- **Quote:** *"You don't get the money for free—it is bureaucracy work!"* (*"Das Geld bekommt man nicht umsonst, das ist Bürokratie-Arbeit!"*) (Hecht & Plomin, 2025, p. 31)

### 3. Wanda (24) — University Student, Digital Native, First-Time Applicant
- **Context:** University student in a major city living in a shared flat (*WG*) with fluctuating part-time job income. Learned about *Wohngeld* from a friend (Hecht & Plomin, 2025, pp. 29, 32).
- **Digital Profile:** Digital native (banking, taxes, university all online) expecting seamless digital public services (Hecht & Plomin, 2025, p. 32).
- **Pain Points:** Media breaks (*Medienbrüche*); broken cross-agency dependencies (must separately obtain a student-aid rejection notice / *BAföG-Negativbescheid* first); collecting sensitive data and consent from shared-flat roommates; opaque legal terms (*Bedarfsgemeinschaft* / benefit unit); zero status tracking between submission and decision (Hecht & Plomin, 2025, pp. 29, 32).
- **Quote:** *"I thought digital meant simple—but really it's just paper on the internet!"* (*"Ich dachte, digital heißt einfach – aber eigentlich ist es nur Papier im Internet!"*) (Hecht & Plomin, 2025, p. 32)

### 4. Wasim (42) — Shift-Working Building Cleaner, Language Barriers
- **Context:** Shift-working building cleaner, 8 years in Germany, married with two children in a medium-sized city, earning just above minimum wage. Learned about *Wohngeld* from a colleague (Hecht & Plomin, 2025, pp. 29, 33).
- **Digital Profile:** Uses his smartphone mainly for messaging and translation apps; collects documents in a physical folder but loses track of what is missing. Relies on his older daughter or acquaintances to fill out forms (Hecht & Plomin, 2025, p. 33).
- **Pain Points:** Bureaucratic German (*Amtssprache*) is the #1 barrier (machine translation fails on legal terms); official letters trigger anxiety out of fear of making mistakes. Needs multilingual forms, visual aids, plain language, and guided step-by-step support (Hecht & Plomin, 2025, pp. 29, 33).
- **Quote:** *"I work a lot, but the letters from the office stress me out more than work!"* (*"Ich arbeite viel, aber die Briefe vom Amt machen mir mehr Stress als die Arbeit!"*) (Hecht & Plomin, 2025, p. 33)

---

## 3. Seven Systemic Friction Areas Identified in the Study

1. **Accidental Discovery:** Authorities rarely inform citizens proactively; awareness arises by chance or during biographical crises (Hecht & Plomin, 2025, pp. 12–13, 24, 26).
2. **Fragmented Portals & Broken Click Paths:** Users bounce between federal, state, and municipal portals (`Sozialplattform` → municipal portal → `Gemeinsam Online` → `Servicesuche Bund`), losing selected application types after Servicekonto login (Hecht & Plomin, 2025, pp. 11, 13, 35–36).
3. **Overwhelming & Intrusive Proof Requirements:** Surprise 2-page document lists with short deadlines; third-party dependencies (landlord certificate / *Wohnungsgeberbescheinigung*, shared-flat roommates, *BAföG-Negativbescheid*); redundant requests on renewals (Hecht & Plomin, 2025, pp. 14–16, 23, 26–27).
4. **Media Breaks ("pseudo-digital" / *"möchtegern digital"*):** Digital intake still results in postal replies due to social data protection; ~2-minute session timeouts (violating WCAG 2.2 Criterion 2.2.1); unreliable auto-save/drafts; poor mobile UX (Hecht & Plomin, 2025, pp. 11–12, 17, 23, 36–38).
5. **Linguistic & Cognitive Overload:** Complex bureaucratic language (*Beamtensprache*), unclear income/asset rules, and legal terms (*Bedarfsgemeinschaft*) exclude non-native speakers and stressed workers (Hecht & Plomin, 2025, pp. 15, 17–18, 23, 30–33).
6. **Long Waits & Follow-Up Loops:** Processing times of 2–12 months (+80% post-reform surge); at least 2 follow-up requests (*Nachforderungen*) on average (up to 5); zero status tracking (Hecht & Plomin, 2025, pp. 11–12, 15, 19–21, 27).
7. **Emotional Burden & Power Asymmetry:** Applicants feel placed in a petitioner role (*Bittstellerposition*) facing "ping-pong tactics" (*Pingpong-Taktik*) between offices (Hecht & Plomin, 2025, pp. 14, 18–19, 21–22, 25–27, 40).

---

## 4. Study Recommendations & Design Principles

- **Seamless Navigation & "Once-Only":** Preserve application context across redirects; interconnect agencies (Elster, BAföG, Jobcenter, civil registry / *Meldeamt*); pre-fill renewal applications (*Folgeanträge*) and query only changes (Hecht & Plomin, 2025, pp. 12, 23, 25, 27, 36–37, 41).
- **Transparency & Status Tracking:** Provide upfront document checklists *before* starting; reliable receipt confirmations; live status tracking; realistic timelines (Hecht & Plomin, 2025, pp. 23, 27, 38, 41).
- **Accessibility, Plain Language & Multilingualism:** Extended/adjustable session timeouts (WCAG 2.2 Criterion 2.2.1), mobile-first design, Easy Language (*Leichte Sprache*), multilingual support, and visual formats—citing **North Rhine-Westphalia's *Wohngeld* explainer videos** as a positive benchmark (Hecht & Plomin, 2025, pp. 29, 37–39, 41).
- **Equal Weight for UX, Accessibility & Data Protection:** Security rules must not force media breaks or lockouts (Hecht & Plomin, 2025, pp. 37, 40–41).
- **Hybrid / Analog Parity & Empathy:** Retain paper and in-person channels for offline users like Walter; sustainably support civil-society counseling centers (e.g., Caritas); measure administrative modernization by **citizens' experience quality** (*Erfahrungsqualität*) rather than purely technical KPIs (Hecht & Plomin, 2025, pp. 13–14, 17, 25–30, 41).

---

## 5. Broader Research on Digital Government Usability & Design Standards

To ground our product design beyond a single study, we triangulate Hecht & Plomin (2025) with five leading academic and governmental frameworks on digital public service design:

### 5.1 Administrative Burden Framework (Herd & Moynihan, 2018)
Herd & Moynihan (2018) conceptualize bureaucratic friction as three measurable citizen costs that systematically suppress benefit take-up and reinforce inequality:
1. **Learning Costs:** Time and cognitive effort to discover a benefit, decode eligibility rules, and understand how to apply (maps directly to **Wasim** and **Wanda**).
2. **Compliance Costs:** Effort to gather documents, complete long forms, handle logins/uploads, and file annual recertifications (maps directly to **Wiebke** and **Walter**).
3. **Psychological Costs:** Stress, anxiety, stigma, and loss of dignity from intrusive oversight and opaque waiting periods (maps across all four personas, especially **Wiebke**'s *"Würde und Selbstwert"* and **Wasim**'s fear of official letters; Hecht & Plomin, 2025, pp. 31, 33).

### 5.2 German Citizen Usage & Barriers (*eGovernment MONITOR*, Initiative D21 & TUM, 2024/2025)
Annual representative D-A-CH surveys by **Initiative D21** and **Technical University of Munich (TUM)** highlight Germany's usability gap:
- **Persistent analog gap:** ~**30%** of German citizens still choose analog channels despite needing a service (vs. ~20% in Austria and Switzerland) (Initiative D21 & TUM, 2024/2025).
- **Private-sector UX benchmark:** ~**70%** of citizens expect public services to be as simple and fast as private-sector digital apps, and ~**48%** view easy-to-use digital services as a direct driver of trust in the state (Initiative D21 & TUM, 2024/2025).
- **Top usability blockers:** Lack of awareness of online services (~**42%** in 2024), poor findability/navigation (**38%–61%** struggle to locate forms), **media breaks** (having to print, sign, or mail documents), fragmented federal/municipal portals, and low eID usage (~**22%–25%** of ID holders, leaving ~75% unused) (Initiative D21 & TUM, 2024/2025).

### 5.3 Germany's Binding Quality Standard (*Servicestandard* / `DIN SPEC 66336` / `OZSV`)
Developed by the **Federal Ministry of the Interior (BMI)** and **DigitalService des Bundes** (originally 19 voluntary principles in 2020), Germany's federal service standard has been streamlined into **13 concrete quality requirements** in **`DIN SPEC 66336`** (*Quality Requirements for Online Services and Portals of Public Administration*, `servicestandard.gov.de`), which became **legally binding** via the **OZSV** (*Onlinezugangsstandardverordnung*) (BMI / DigitalService des Bundes, accessed 2026-12-14). Its core pillar is **continuous user-centered design**, iterative usability testing with real citizens, accessibility, and measurable impact tracking.

### 5.4 UK Government Digital Service (GDS) — *GOV.UK Design Principles* & *"One Thing Per Page"*
Widely regarded as the international benchmark for civic-tech usability (GDS, accessed 2026-12-14):
- **Core Principles:** *"Start with user needs"* (not agency org charts), *"Do the hard work to make it simple"* (absorb legal complexity in the backend so citizens don't have to), and *"This is for everyone"* (universal accessibility).
- **"One Thing Per Page" Pattern:** Breaks intimidating multi-page forms into single, focused questions. Proven to reduce cognitive load for stressed/vulnerable applicants, scale effortlessly on smartphones, simplify inline error recovery, and provide clear progress visibility (GDS / GOV.UK Design System, accessed 2026-12-14).

### 5.5 OECD *Good Practice Principles for Service Design and Delivery in the Digital Age* (OECD, 2022)
Structured around 3 pillars and 9 principles emphasizing three capabilities directly missing in German *Wohngeld* portals (OECD, 2022):
- **Inclusive Design:** Continuous qualitative/quantitative user research paired with equitable access and supported offline/assisted channels.
- **Omnichannel Continuity:** Identical outcomes and shared context whether a citizen uses a smartphone, web browser, phone call, voice assistant, or in-person counseling desk.
- **Proactive / Anticipatory Delivery:** Triggering information, pre-filled renewals, and transparent progress notifications around life events (e.g., retirement, rent increase, childbirth) rather than waiting for citizens to navigate silos.

---

## 6. Actionable Design Rules & AI-First Product Ideas for Our Project

Synthesizing all six sources (Hecht & Plomin, 2025; Herd & Moynihan, 2018; Initiative D21 & TUM, 2024/2025; `DIN SPEC 66336`; GDS; OECD, 2022), any product we build for **City of Munich** and/or **Sozialplattform** should follow these **8 Design Rules**:

1. **One Question / One Action at a Time (GDS):** Never confront users with a legal wall of text or multi-section PDF-style form (eliminates Munich IntelliForm's below-the-fold CTA and dense Art. 9 GDPR opener).
2. **Zero-Login Pre-Check First (Herd & Moynihan; Initiative D21):** Let citizens check eligibility and generate their personalized document checklist *before* hitting a BundID / BayernID / Servicekonto wall (~75% do not use eID; Initiative D21 & TUM, 2024/2025).
3. **Language Parity End-to-End (Hecht & Plomin; OECD):** Never drop multilingual or Easy Language (*Leichte Sprache*) support when transitioning from an info page to an application flow (fixes Munich's 11-language cliff and Lübeck's German-only portal for **Wasim**).
4. **Voice-First & Mobile-First by Default (GDS; Hecht & Plomin):** Design for 375px smartphone screens with explicit text labels on every button (fixing Munich's unlabeled `[ ✕ ]`/`[ → ]` footer) and full voice input/read-aloud for low-literacy or exhausted users (**Walter**, **Wiebke**, **Wasim**).
5. **Upfront Proof Clarity + "Do Not Upload" Guardrails (Lübeck Best Practice; Hecht & Plomin):** Tell users *exact* required proofs—and irrelevant documents *not* to collect—before they start, preventing 2–5 *Nachforderungen* loops.
6. **Delta-Only Renewals ("Ask Only What Changed") (Hecht & Plomin; OECD):** Treat annual renewals (*Weiterleistungsantrag*) as a 2-minute confirmation of unchanged facts rather than a fresh interrogation (**Wiebke**).
7. **Omnichannel & Analog Handoff (OECD; Hecht & Plomin):** Always offer a clean printable summary / pre-filled official PDF or a "bring this code to Caritas / *Sozialbürgerhaus*" handoff for offline users (**Walter**).
8. **Dignified, Proactive Communication & Clear Status Expectations (Herd & Moynihan; OECD):** Replace bureaucratic threat language with supportive, transparent expectations (explicitly reassuring retroactive payment from application month under § 25 Abs. 2 WoGG and explaining what happens next).

### Concrete AI-First Product Ideas (Mapped to Personas & Partners)
1. **Multilingual Voice-First *Wohngeld* Intake & Eligibility Navigator:** Conversational agent (voice + text, 6–11 languages + Easy Language) that asks one plain-language question at a time, checks *Wohngeld* vs. *Bürgergeld* / *BAföG* boundaries (§ 7, § 20 Abs. 2 WoGG), and estimates Munich/local eligibility without bouncing users to Berlin's calculator (**Wasim**, **Wanda**).
2. **Smart Document-Prep & Completeness Checker ("Zero-*Nachforderungen*" Copilot):** Citizens snap smartphone photos of their lease (*Mietvertrag*), payslips, or pension notice; AI extracts key fields, flags missing proofs (e.g., *BAföG-Negativbescheid* or rent payment receipts), redacts sensitive bank-statement lines automatically (Art. 9 GDPR), and outputs a submission-ready bundle for Munich's IntelliForm/BayernPortal or Lübeck's E-Akte (**Wanda**, **Wiebke**, **Wasim**).
3. **2-Minute Conversational Renewal Assistant (*Folgeantrag*-Copilot):** Reads last year's *Wohngeld* notice (*Bescheid*), asks only what changed (rent, income, household size), and prepares the renewal package (**Wiebke**).
4. **Official Letter Decoder (*Amtsbrief-Übersetzer*):** Photograph any confusing *Nachforderung*, § 24 SGB X hearing, or *Bescheid* letter → instant plain-language / native-language explanation, deadline tracker, and guided reply checklist (**Wasim**, **Walter**).
5. **Counselor Co-Pilot for Hybrid Analog Support:** Lightweight tool for Caritas / *Sozialbürgerhäuser* caseworkers that turns a 10-minute spoken interview with an offline pensioner into a complete, error-checked paper/digital submission (**Walter**).
6. **Sozialplattform ↔ Municipal Bridge Widget:** Embeddable AI intake widget that sits inside `sozialplattform.de/wohngeld` (where native filing does not exist) to pre-qualify citizens, assemble their checklist/data, and hand off cleanly into Munich's or SH's EfA workflow without losing context.
