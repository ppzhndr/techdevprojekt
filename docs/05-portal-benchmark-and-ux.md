# Portal Benchmark, Visual UI/UX & ADT/Fraunhofer Comparison: Sozialplattform, Munich & Lübeck

> **Purpose:** Comprehensive comparison of **Sozialplattform**, **City of Munich (*Landeshauptstadt München* / LH München)**, and **City of Lübeck (*Hansestadt Lübeck*)** for *Wohngeld* (housing allowance)—including live browser visual UI/UX findings, definitive proof of Sozialplattform's nationwide postal-code (PLZ) coverage, a point-by-point comparison against the **Agora / Fraunhofer FOKUS (2025)** recommendations, and a directory of additional official authority sites for Munich and Lübeck.  
> **Inspection Date:** 2026-12-14 (verified via live Chrome DevTools `/browser` inspection, DOM/HTML analysis, and official authority pages).  
> **Reproducible Evidence Archive (Screenshots & Raw Snapshots):** See [evidence/README.md](file:///Users/ppzahnder/Git/techdevprojekt/evidence/README.md) (`EV-01`–`EV-17`).  
> **Full References & Verified URLs:** See [docs/10-references-and-sources.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/10-references-and-sources.md).

---

## 1. Sozialplattform (`sozialplattform.de`) — What It Can Help With & Nationwide PLZ Coverage Proof

### 1.1 Can Sozialplattform Help More in Any Other Postal Code (PLZ)? (No Brute-Force Needed)
**Short answer: No.** Testing every German postal code is unnecessary. We proved this conclusively via two independent checks:

1. **Official Scope Proof (`sozialplattform.de/informationsseite-fuer-behoerden`, accessed 2026-12-14; [EV-15](file:///Users/ppzahnder/Git/techdevprojekt/evidence/snapshots/2026-12-14-sozialplattform-authorities-scope.txt)):**  
   Section 2 (*"Which services does Sozialplattform cover?"* / *"Welche Leistungen deckt die Sozialplattform ab?"*) explicitly lists the **13 OZG services** with native online application flows (*Antragsstrecken*) built on Sozialplattform:
   - Activation and vocational integration (*Aktivierung und berufliche Eingliederung*), Basic Income Support (*Grundsicherungsgeld*, operated as a Hesse EfA service), Education and Participation (*Bildung und Teilhabe* / BuT), Low-Income Certificate (*Bescheinigung für Geringverdiener*), Employment Uptake Support (*Förderung der Aufnahme einer Erwerbstätigkeit*), Basic Income Support in Old Age and Reduced Earning Capacity (*Grundsicherung im Alter und bei Erwerbsminderung*), Subsistence Assistance (*Hilfe zum Lebensunterhalt* / HzL), Assistance for Overcoming Special Social Difficulties (*Hilfe zur Überwindung besonderer sozialer Schwierigkeiten*), Asylum Seekers Benefits (*AsylbLG*), Social Compensation (*Soziale Entschädigung*, SGB XIV), Debt Counseling (*Schuldnerberatung*), Addiction Counseling (*Suchtberatung*), and Assumption of Rent Arrears (*Übernahme von Mietrückständen*).
   - ***Wohngeld* is NOT on this list**, because under the federal OZG division of labor, housing allowance (`OZG-ID 10092`) was assigned to **Schleswig-Holstein** as a separate EfA ("One for All") service—not to North Rhine-Westphalia's Sozialplattform (Dashboard Digitale Verwaltung, OZG-ID 10092, Nov 2026; Sozialplattform, accessed 2026-12-14).
2. **Live Browser Verification Across 4 Cities in 3 States (`sozialplattform.de/wohngeld`, live browser inspection 2026-12-14):**  
   Even in **North Rhine-Westphalia (NRW)**—whose ministry (MAGS NRW) built and leads Sozialplattform—entering a PLZ produces the exact same *"no direct online application"* message (*"Für diese Leistung in [Stadt] können wir Ihnen keinen Onlineantrag direkt über die Sozialplattform anbieten"*):
   - **Düsseldorf (`40213`, NRW):** Redirects to `service.duesseldorf.de` (City of Düsseldorf portal) ([EV-02](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/02-sozialplattform-plz-duesseldorf-40213.png)).
   - **Cologne (`50667`, NRW):** Redirects to `stadt-koeln.de/service/produkte/wohngeld` (City of Cologne portal).
   - **Lübeck (`23552`, Schleswig-Holstein):** Redirects to 2 Schleswig-Holstein EfA initial-application URLs (`WOGEMIZUEA`, `WOGELAZUEA`) on `serviceportal.gemeinsamonline.de`, omitting the renewal flow (*Weiterleistung*).
   - **Munich (`80331`, Bavaria):** Redirects to 4 external links—the federal BMWSB calculator, Munich's info page (`10245406`, not the form directly), online document upload (`kontaktwohngeld`), and moving clearance certificate (*Negativbescheinigung*)—and displays the generic City Hall address (`Marienplatz 8`) instead of the actual Housing Allowance Division (*Fachbereich Wohngeld*, `Werinherstraße 87/89`) ([EV-01](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/01-sozialplattform-plz-munich-80331.png)).

**Where to check nationwide online availability instead of testing PLZs:**  
The authoritative registry is the federal **Portalverbund Online-Gateway (PVOG)**, visualized publicly on **[Dashboard Digitale Verwaltung — OZG-ID 10092](https://dashboard.digitale-verwaltung.de/onlinedienste-im-detail/onlinedienste/10092)** (see [docs/06-efa-schleswig-holstein-and-bavaria.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/06-efa-schleswig-holstein-and-bavaria.md)).

### 1.2 Where Sozialplattform *Does* Add Value Today (Sozialplattform, accessed 2026-12-14)
- **Benefit Finder (*Sozialleistungsfinder*, `/sozialleistungen-finden`):** 3–5 minute cross-benefit orientation tool helping citizens distinguish *Wohngeld* from *Bürgergeld*, *Grundsicherung*, child supplement (*Kinderzuschlag*), and *BuT*.
- **Counseling Center Finder (*Beratungsstellenfinder*, `/beratungsstellenfinder`):** Nationwide directory for debt, addiction, and housing-emergency counseling (*Wohnungsnotfallhilfe*).
- **Accessibility & Multilingualism:** 6 languages (`German`, `English`, `Ukrainian`, `Russian`, `Turkish`, `Arabic` with RTL support), Easy Language (*Leichte Sprache*, `/leichte-sprache`), German Sign Language (*Gebärdensprache*, `/gebaerdensprache`), and ReadSpeaker text-to-speech.
- **Generic wait-time caveat:** Its *Wohngeld* overview claims *"typically within three months"* (*"in der Regel... innerhalb von drei Monaten"*), which misleads citizens in high-backlog municipalities like Munich (~21 weeks average) (Sozialplattform; LH München / Abendzeitung München, accessed 2026-12-14).

---

## 2. Live Visual UI/UX Findings: Munich vs. Lübeck

### 2.1 City of Munich (Verified via Live `/browser` Inspection on Desktop & 375px Mobile, 2026-12-14)

#### A. Service Info Page (`stadt.muenchen.de/service/info/fachbereich-wohngeld/10245406/`)
- **Strengths (LH München; live browser inspection 2026-12-14):**
  - Strong visual hierarchy above the fold on both desktop and 375px mobile: clear H1, read-aloud (`Vorlesen`) TTS link, 3-line summary, and 3 prominent action buttons (*Check Eligibility* / `Anspruch prüfen →`, *Apply Online* / `Online beantragen →`, *Contact* / `Kontakt ↓`). No horizontal overflow on mobile.
  - Local 2025 maximum eligible rent table (*berücksichtigungsfähige Wohnkosten* incl. climate component, e.g., €696.20 for 1 person up to €1,341.20 for 5 persons) with a concrete €900 rent example.
  - Transparent delay notice acknowledging *"very long processing times"* (reported averages: ~21 weeks overall, ~12 weeks simple cases, up to 12+ months complex; LH München / Abendzeitung München, accessed 2026-12-14) paired with retroactive payment reassurance.
- **Visual & Usability Issues Observed Live (2026-12-14):**
  - **Chatbot ("Muckl") Overlap:** On desktop, the bottom-right greeting bubble (*"Servus, I'm Muckl! Can I help?"* / *"Servus, ich bin Muckl! Kann ich behilflich sein?"*) overlaps both the right-hand `"Page Contents"` (*Seiteninhalt*) TOC box and the right edge of the `"Description"` (*Beschreibung*) body text ([EV-03](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/03-munich-info-desktop-muckl-overlap.png)). On 375px mobile, the floating robot icon overlaps the `⌄` chevron of the `"Page Contents"` accordion bar ([EV-04](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/04-munich-info-mobile-375px.png)).
  - **Hidden Language Switcher on Mobile:** The 11-language switcher (`Deutsch ⌄`) is clearly visible top-right on desktop ([EV-03](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/03-munich-info-desktop-muckl-overlap.png)), but disappears into the hamburger menu on 375px mobile ([EV-04](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/04-munich-info-mobile-375px.png))—hurting discoverability for smartphone-only non-native speakers (**Persona Wasim**; Hecht & Plomin, 2025, p. 33).
  - **Tight Mobile Breadcrumb:** Wraps to 2 lines with near-zero horizontal gap next to the Munich city crest ([EV-04](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/04-munich-info-mobile-375px.png)).
  - **Outsourced Calculator:** Clicking *"Check Eligibility"* (*Anspruch prüfen*) bounces Munich residents to **Berlin's Senate calculator** (`berlin.de`), relying on a small note warning users to enter *"City of Munich"* rather than *"District of Munich"*.

#### B. Online Form Entry (`service.muenchen.de/intelliform/forms/01/03/03/onlinewohngeldantrag/index`)
- **Severe UX & Accessibility Cliff Observed Live (2026-12-14; [EV-05](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/05-munich-intelliform-desktop-legal-wall.png), [EV-06](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/06-munich-intelliform-mobile-375px-unlabeled-buttons.png), [EV-07](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/07-munich-sso-bundid-bayernid.png), [EV-16](file:///Users/ppzahnder/Git/techdevprojekt/evidence/snapshots/2026-12-14-munich-intelliform-entry.txt)):**
  - **Wall of legal text pushes CTA below the fold (Desktop):** Before seeing any form field, the entire desktop screen is filled with 100 MB limits, dense **Art. 9(1) GDPR (*DSGVO*)** bank-statement redaction prose, privacy links, an `.html` file upload box, and mandatory login instructions—pushing `"Cancel"` (*Abbrechen*) and `"Start"` (*Starten*) below the fold ([EV-05](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/05-munich-intelliform-desktop-legal-wall.png)).
  - **Icon-only sticky mobile buttons (375px):** The sticky bottom bar renders `[ ✕ ]` and `[ → ]` **with no text labels**, causing severe ambiguity for low-literacy or first-time applicants ([EV-06](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/06-munich-intelliform-mobile-375px-unlabeled-buttons.png)).
  - **Complete loss of accessibility & multilingualism:** Moving from `stadt.muenchen.de` to `service.muenchen.de` strips away the **11-language switcher**, **read-aloud TTS**, and **Easy Language link** ([EV-05](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/05-munich-intelliform-desktop-legal-wall.png)).
  - **Mandatory login gate & legacy `.html` resume:** Forces **BundID** or **BayernID** login via Munich SSO (`sso.muenchen.de`, no guest mode; [EV-07](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/07-munich-sso-bundid-bayernid.png)) before even previewing questions; resuming a saved draft requires **downloading and re-uploading a local `.html` file**—nearly unusable on smartphones ([EV-05](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/05-munich-intelliform-desktop-legal-wall.png), [EV-16](file:///Users/ppzahnder/Git/techdevprojekt/evidence/snapshots/2026-12-14-munich-intelliform-entry.txt)).

---

### 2.2 City of Lübeck (`luebeck.de/...?lid=8938711` + SH EfA `serviceportal.gemeinsamonline.de`, accessed 2026-12-14)
- **Strengths (Hansestadt Lübeck; Serviceportal Gemeinsam-Online; hl-live.de, accessed 2026-12-14):**
  - Splits online access cleanly into **8 lifecycle entry points** (initial application / *Erstantrag*, renewal / *Weiterleistungsantrag*, increase / *Erhöhungsantrag*, and change notice / *Änderungsmitteilung* × rent vs. burden subsidy).
  - Local electronic file (*E-Akte*, `wohngeld@luebeck.de`) advising citizens **not** to mail original documents and explicitly listing irrelevant documents *not* to upload (electricity bills, private car/household insurance, broadcasting fee / *Rundfunkbeitrag*).
  - Local gross-income limits table (0%–30% deduction columns), dedicated student/apprentice/volunteer (*Bufdi*) FAQs, online appointments (`hltermin.luebeck.de`), plus upfront **~60 minute** completion estimate and categorized checklist on `gemeinsamonline.de` ([EV-17](file:///Users/ppzahnder/Git/techdevprojekt/evidence/snapshots/2026-12-14-luebeck-sh-efa-entry.txt)).
- **Visual & Usability Issues Observed Live (2026-12-14; [EV-08](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/08-luebeck-portal-mobile-375px.png), [EV-09](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/09-luebeck-efa-mv-leak-and-postal-notice.png), [EV-17](file:///Users/ppzahnder/Git/techdevprojekt/evidence/snapshots/2026-12-14-luebeck-sh-efa-entry.txt)):**
  - **Zero foreign languages & missing mobile aids:** No language switcher (German-only) and no visible `Vorlesen` or Easy Language link on `luebeck.de` mobile (`375px`) or `gemeinsamonline.de` ([EV-08](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/08-luebeck-portal-mobile-375px.png))—a severe barrier for **Persona Wasim** (Hecht & Plomin, 2025, p. 33).
  - **Mobile hierarchy & breadcrumb clipping (`375px`):** The breadcrumb clips at the right edge (`... › W`), and the primary `"Online-Dienste anzeigen"` pill is **collapsed by default**, hiding the actual application links while expanding a dense service-description text wall ([EV-08](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/08-luebeck-portal-mobile-375px.png)).
  - **Commercial third-party calculator link:** Links *"here"* (*hier*) to an ad-supported third-party website (`smart-rechner.de`) alongside the official BMWSB calculator.
  - **Live EfA Multi-Tenant Defects (`gemeinsamonline.de`):** Lübeck's Schleswig-Holstein entry page leaks **Mecklenburg-Western Pomerania** eID instructions, states *"Please send follow-up documents exclusively by postal mail"* (*"Bitte senden Sie nachzureichende Dokumente ausschließlich per Post..."*—contradicting Lübeck's local email *E-Akte*), and renders a broken email link `mailto:Bitte wenden Sie sich an Ihre Wohngeldstelle` under the Schleswig-Holstein contact block ([EV-09](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/09-luebeck-efa-mv-leak-and-postal-notice.png), [EV-17](file:///Users/ppzahnder/Git/techdevprojekt/evidence/snapshots/2026-12-14-luebeck-sh-efa-entry.txt)).
  - **Zero status tracking:** Explicitly tells users not to worry if they hear nothing about their application status for a long time.

---

## 3. Point-by-Point Comparison Against ADT / Fraunhofer FOKUS Recommendations (Hecht & Plomin, 2025)

| ADT / Fraunhofer FOKUS Recommendation (Hecht & Plomin, 2025) | City of Munich (`stadt.muenchen.de` + IntelliForm) | City of Lübeck (`luebeck.de` + SH EfA) | Verdict / Gap |
|---|---|---|---|
| **1. Seamless Click Paths & No Context Loss** *(pp. 36–37, 41)* | **Partially Failed:** Info page → Berlin calculator → separate `service.muenchen.de` IntelliForm → mandatory BundID/BayernID login; Sozialplattform links to info page, not the form. | **Partially Met:** Deep-links with `location=010030000000` into 8 specific EfA flows, but splits across `luebeck.de` & `gemeinsamonline.de` + MV text leak. | **Lübeck slightly ahead** on routing; both break flow at login & calculators. |
| **2. Upfront Transparency & Document Checklists** *(pp. 23, 27, 41)* | **Partially Met:** Generic examples upfront; personalized checklist only appears *inside/at end of* IntelliForm. Strong local rent-cap table. | **Well Met:** Full categorized checklist + *"approx. 60 minutes"* time estimate + explicit *"do not upload"* list before starting. | **Lübeck clearly ahead** on preventing follow-up loops & over-collection. |
| **3. Plain Language, Visual Aids & Explainer Videos** *(pp. 27, 38–39; NRW benchmark)* | **Mixed:** Clean info page + Easy Language + ReadSpeaker, **but** IntelliForm hits users with dense Art. 9 GDPR legal prose & icon-only mobile buttons; no explainer videos. | **Mixed:** ReadSpeaker & Sign Language on `luebeck.de`, Easy Language linked inside EfA entry, **but** dense text walls on `luebeck.de` and no explainer videos. | **Neither matches NRW's visual explainer benchmark**; both drop into bureaucratic jargon at the form. |
| **4. Multilingual Support (Persona Wasim)** *(pp. 29, 33, 41)* | **Info: Strong (11 languages) / Form: Failed (German only):** Hidden in mobile hamburger menu; vanishes completely on `service.muenchen.de`. | **Failed:** Empty language menu (German only) on both `luebeck.de` and `gemeinsamonline.de`. | **Both fail Wasim at actual form completion.** |
| **5. WCAG 2.2 Timeouts, Mobile UX & Reliable Save/Resume** *(pp. 17, 37–38, 41)* | **Failed (Save/Resume & Mobile CTA):** Local `.html` file download/upload is hostile to mobile users; sticky `[ ✕ ]`/`[ → ]` buttons lack labels; Muckl overlaps text/accordion. | **Partially Met:** Server-side account draft save + explicit session-timeout warning modal, though mandatory `Servicekonto SH` adds login friction. | **Lübeck ahead** on draft saving; **Munich has major mobile/a11y regressions** on IntelliForm. |
| **6. "Once-Only" & Simplified Renewals (Persona Wiebke)** *(pp. 23, 25, 29)* | **Failed:** No pre-filled renewal flow; citizens must re-submit full applications (or manually reload an old `.html` file). | **Partially Met:** Dedicated renewal (`WOGEMIZUWA`) entry, but still lacks cross-agency *Once-Only* pre-fill (Elster/BAföG/civil registry). | **Neither delivers true "only-ask-what-changed" renewals.** |
| **7. End-to-End Digital Without Media Breaks** *(pp. 11–12, 25)* | **Partially Met:** Digital upload (100 MB) + online follow-up upload form (`kontaktwohngeld`), but produces static PDF and replies often revert to post. | **Contradictory:** Local E-Akte accepts email (`wohngeld@luebeck.de`), yet EfA entry page instructs citizens to send follow-ups **exclusively by post**. | **Both still exhibit "pseudo-digital" media breaks.** |
| **8. Live Status Tracking & Receipt Confirmation** *(pp. 27, 38, 41)* | **Failed:** Honest about long wait (~21 wks) and retroactive payment, but **zero online status tracking**. | **Failed:** Tells citizens not to worry about months of silence; **zero online status tracking**. | **Major shared gap** driving anxiety for Walter, Wiebke, and Wanda. |
| **9. Analog Parity & Empathetic Support (Persona Walter)** *(pp. 17, 25–30)* | **Good:** Paper PDFs, postal address, phone hotline (`089 233-49250`), rent counseling, social hubs—though in-person visits require phone appointment. | **Good:** Paper PDFs, postal/in-person option, direct email, online appointment booking (`hltermin.luebeck.de`). | **Both preserve analog parity**, though neither bridges analog↔digital smoothly. |

---

## 4. Other Official Sites by the Competent Authorities (Munich & Lübeck)

*(All URLs verified 2026-12-14; full entries logged in [docs/10-references-and-sources.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/10-references-and-sources.md).)*

### 4.1 Munich & Bavaria (City of Munich + Free State of Bavaria)
Beyond the primary rent-subsidy page (`10245406`):

| Authority / Level | Official Service / Resource | URL | How It Helps |
|---|---|---|---|
| **City of Munich** | **Housing Allowance — Burden Subsidy (*Lastenzuschuss*)** | https://stadt.muenchen.de/service/info/fachbereich-wohngeld/10245406/ *(via Bürgerservice Wohngeld)* | Dedicated service info & forms for owner-occupiers. |
| **City of Munich** | **Online Rent Subsidy Application (it@M IntelliForm)** | https://service.muenchen.de/intelliform/forms/01/03/03/onlinewohngeldantrag/index | Direct online filing portal (requires BundID or BayernID via `sso.muenchen.de`). |
| **City of Munich** | **Online Follow-Up Document Upload (*Nachreichung*)** | https://service.muenchen.de/intelliform/forms/01/03/03/kontaktwohngeld/index | Digital upload of missing proofs/documents after initial application. |
| **City of Munich** | **Social Department Contact Form (*Kundencenter Wohnen*)** | https://service.muenchen.de/intelliform/forms/01/03/03/kontaktformular_sozialreferat/index | General digital inquiries (`kundencenter-wohnen.soz@muenchen.de`, `+49 89 233-49250`). |
| **City of Munich** | **Moving Clearance Certificate (*Negativbescheinigung*)** | https://stadt.muenchen.de/service/info/wohngeld-negativbescheinigung/10306469/n0/ | Mandatory certificate when moving to another municipality's jurisdiction. |
| **City of Munich** | **Tenant Counseling & Eviction Prevention (*Mietberatung*)** | https://stadt.muenchen.de/service/info/mietberatung/1074552/n0/ | Free municipal tenant counseling & housing-security support. |
| **City of Munich** | **District Social Hubs (*Sozialbürgerhäuser* / SBH)** | https://stadt.muenchen.de/infos/sozialbuergerhaeuser.html | District-level hubs for *Bürgergeld*/SGB XII/emergency counseling (complementary to central Housing Office). |
| **State of Bavaria (StMB)** | **Bavarian Ministry of Housing, Construction & Transport** | https://www.stmb.bayern.de/wohnen/wohngeld/ | State legal explanations, official screen-fillable Bavarian PDFs (application, earnings certificate, instructions), brochures. |
| **State of Bavaria** | **BayernPortal (Statewide Service Gateway)** | https://www.bayernportal.de/ | Statewide directory routing citizens to municipal *Wohngeld* forms via BayernID. |

### 4.2 Lübeck & Schleswig-Holstein (City of Lübeck + State of Schleswig-Holstein)
Beyond the primary service page (`lid=8938711`):

| Authority / Level | Official Service / Resource | URL | How It Helps |
|---|---|---|---|
| **City of Lübeck** | **Online Services Guide (*Anleitung Online-Dienste*)** | https://www.luebeck.de/de/buergerservice/anleitung-online-dienste | Step-by-step instructions for using digital services in Lübeck. |
| **City of Lübeck** | **Servicekonto SH Registration Guide** | https://www.luebeck.de/de/buergerservice/servicekonto-anleitung | Explains how to register for *Servicekonto SH* / *Servicekonto Plus* (eID). |
| **City of Lübeck** | **Online Appointment Booking (*Wohngeldbehörde*)** | https://hltermin.luebeck.de/termine/select2?md=8 | Book in-person appointments at *Verwaltungszentrum Mühlentor* (Tue 8–14, Thu 14–18). |
| **City of Lübeck** | **Direct Electronic File Inbox & Hotline** | `mailto:wohngeld@luebeck.de` / Tel. `+49 451 115` | Direct digital document submission & change notifications with case number (*Aktenzeichen*). |
| **City of Lübeck** | **Downloadable Paper Forms (PDF)** | https://bekanntmachungen.luebeck.de/dokumente/d/1834/inline *(Rent Subsidy Initial)* & `.../1836/inline` *(Renewal)* | Direct downloadable paper forms for offline users (**Persona Walter**). |
| **State of SH / Dataport** | **Serviceportal Gemeinsam-Online (8 Wohngeld Flows)** | https://serviceportal.gemeinsamonline.de/Onlinedienste/Service/Entry?id=WOGEMIZUEA&location=010030000000 | Live EfA online application suite (Initial, Renewal, Increase, Change × Rent/Burden Subsidy). |
| **State of SH (MIKWS)** | **Schleswig-Holstein State Portal — Wohngeld & FAQs** | https://www.schleswig-holstein.de/DE/fachinhalte/W/wohngeld/wohngeld_node.html | State-level *Wohngeld* portal, accessible FAQs, consumer-protection warnings against paid third-party sites. |
| **State of SH** | **ZuFiSH (Schleswig-Holstein Jurisdiction Finder)** | https://zufish.schleswig-holstein.de/ | Statewide municipal competence lookup & official online-service entry. |
| **Federal Level (BMWSB)** | **BMWSB Wohngeld-Plus Calculator (2025/2026)** | https://www.bmwsb.bund.de/DE/wohnen/wohngeld/wohngeldrechner/wohngeldrechner-2025_node.html | Official federal non-binding *Wohngeld* eligibility calculator used nationwide. |
