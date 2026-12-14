# Hackathon Brief, Stakeholders & Project TODOs (POL60402)

> **Full References:** See [docs/10-references-and-sources.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/10-references-and-sources.md).  
> **Course:** POL60402: Technology and Development (MA-level, TUM, PD Dr. Laura Mahrenbach)  
> **Format:** Semester-long group hackathon (groups of up to 4), basis for the 3rd assignment (group presentation) (Mahrenbach, TUM, p. 1).

---

## 1. Hackathon Phases & Key Questions (Mahrenbach, TUM, pp. 1–2)

### Phase 1: Identify the Problem (pp. 1–2)
1. **Discuss, research, and evaluate potential challenges:**
   - What development challenges does the **city of Munich** face?
   - Which challenges can be addressed technologically?
   - Are these the most important challenges the city needs to address?
   - *Tip:* Align with group members' skills and experience.
2. **Map the challenge:**
   - What is the challenge? Whom does it impact?
   - What is being done to address it? What role does technology play?
3. **Measure & evaluate progress:**
   - How can progress be measured? Is it sustainable?
   - Why has progress been slow/stalled/unsatisfactory? (Actor mistakes vs. structural context.)

### Phase 2: Identify Solutions (p. 2)
1. **Focus your challenge:**
   - Read everything available on the challenge. Who benefits from the status quo? Who doesn't? Where are tech solutions likely to help?
2. **Brainstorm:**
   - Which technologies can help? Are they feasible/available? In what timeframe? What resources are needed and where could they come from?
3. **Map stakeholders and data requirements:**
   - Whose participation is required (e.g., City of Munich, Sozialplattform, social counseling centers)?
   - Which data do we need? Is it available or can it be made available?
4. **Get firsthand information:**
   - Contact stakeholders: What do they see as the biggest problems, hurdles, and potential partnerships?
5. **Develop an action plan:**
   - Concrete steps, necessary/desired partners, budgetary needs, implementation timeline, and progress indicators.
6. **Get your plan vetted:**
   - Share the plan with experts/stakeholders and adapt based on feedback.

### Phase 3: Act! (p. 2)
1. **Get to work:** Start implementing the plan (prototype, pilot, or validated concept); document challenges and solutions.
2. **Prepare group presentation:** Graded deliverable synthesizing problem, stakeholder/data insights, solution, and action plan.

---

## 2. Stakeholder Map (Initial)

- **Public Sector / Platform Owners:**
  - **City of Munich (*Landeshauptstadt München* — Housing Allowance Division / *Sozialreferat* & *it@M*):** Local implementation, processing bottlenecks (~21-week avg. wait), and document follow-up (*Nachforderungen*) pain points (LH München; Abendzeitung München, accessed 2026-12-14).
  - **Sozialplattform (MAGS NRW / BMAS / FITKO):** Central benefit-bundling platform, cross-benefit finder (*Sozialleistungsfinder*), and technical integration standards (Sozialplattform, accessed 2026-12-14).
- **Intermediaries & Counseling:**
  - **Social Counseling Centers (e.g., Caritas, Diakonie, Munich municipal social hubs / *Sozialbürgerhäuser*):** Firsthand insight into Walter, Wiebke, and Wasim; potential pilot partners (Hecht & Plomin, 2025, pp. 7, 13–14, 26–27; LH München, accessed 2026-12-14).
- **Target End Users:**
  - Pensioners, single parents / low-wage workers, students, and non-native speakers in Munich and across Germany (Hecht & Plomin, 2025, pp. 29–33).

---

## 3. Project TODOs & Future Tasks

> **Rule:** Per [.agents/rules/todos-in-hackathon-brief.md](file:///Users/ppzahnder/Git/techdevprojekt/.agents/rules/todos-in-hackathon-brief.md), **all future tasks, open research questions, and project TODOs are tracked here**.

### Completed Research Tasks
- [x] Inspect `dashboard.digitale-verwaltung.de` (OZG-ID `10092`) to see which states/municipalities have implemented online *Wohngeld* best practices → [docs/06-efa-schleswig-holstein-and-bavaria.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/06-efa-schleswig-holstein-and-bavaria.md) & raw JSON (`EV-10`–`EV-14`).
- [x] Compare **City of Munich** vs. **City of Lübeck** against the ADT/Fraunhofer FOKUS recommendations (including NRW's explainer-video benchmark; Hecht & Plomin, 2025, p. 39) → [docs/05-portal-benchmark-and-ux.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/05-portal-benchmark-and-ux.md).
- [x] Complete mobile visual check (`375px`) of `luebeck.de` (`lid=8938711`) and `serviceportal.gemeinsamonline.de`, and capture presentation-ready screenshots of Sozialplattform, Munich, and Lübeck → [evidence/README.md](file:///Users/ppzahnder/Git/techdevprojekt/evidence/README.md) (`EV-01`–`EV-09`).

### Open Tasks & Next Steps
- [ ] **Stakeholder outreach (Hackathon Phase 2):** Contact City of Munich (*Fachbereich Wohngeld*), Sozialplattform, and/or local counseling centers (Caritas, *Sozialbürgerhäuser*) for firsthand problem & partnership insights (Mahrenbach, TUM, p. 2).
- [ ] **Local Munich data check:** Research official City of Munich reports for Munich-specific *Wohngeld* recipient counts, backlogs, or local non-take-up estimates (flagged `[Unverified / Open for research]` in [docs/02-problem-and-data.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/02-problem-and-data.md)).
- [ ] **Product bet & AI-first scope:** Decide where an AI-first layer (conversational/voice pre-check, multilingual/Easy Language document-prep assistant, counseling co-pilot, or renewal assistant) adds the highest value for Sozialplattform and/or City of Munich.
