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
