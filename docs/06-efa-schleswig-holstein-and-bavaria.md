# In-Depth Report: Schleswig-Holstein's EfA Wohngeld Service, Tech Stack & Bavaria's Delineation

> **Primary Data Sources:**  
> - Live REST API v2 of **Dashboard Digitale Verwaltung** (`OZG-ID 10092`, `https://api.dashboard-digitale-verwaltung.gov.de/v2/...`, data snapshot Nov–Dec 2026) — raw JSON archived in [evidence/README.md](file:///Users/ppzahnder/Git/techdevprojekt/evidence/README.md) (`EV-10`–`EV-14`).  
> - Official OZG / FITKO / IT-Planungsrat / Dataport / ITV.SH / AKDB / StMB Bavaria / BayKommun / `serviceportal.gemeinsamonline.de` ([EV-09](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/09-luebeck-efa-mv-leak-and-postal-notice.png), [EV-17](file:///Users/ppzahnder/Git/techdevprojekt/evidence/snapshots/2026-12-14-luebeck-sh-efa-entry.txt)) / `service.muenchen.de` ([EV-05](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/05-munich-intelliform-desktop-legal-wall.png), [EV-07](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/07-munich-sso-bundid-bayernid.png)) documentation (accessed 2026-12-14).  
> **Full References & Verified URLs:** See [docs/10-references-and-sources.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/10-references-and-sources.md).

---

## 1. Dashboard Digitale Verwaltung (`OZG-ID 10092`) — Live Rollout Data

On [Dashboard Digitale Verwaltung (Service 10092)](https://dashboard.digitale-verwaltung.de/onlinedienste-im-detail/onlinedienste/10092), **Wohngeld** (rent and burden subsidy) is registered via `v2/ausgewaehlteOnlinedienste/10092` (accessed 2026-12-14) as:
- **OZG-ID:** `10092` (`isBund: false`, `isEfa: true`)
- **Lead Federal State (*Umsetzungsland*):** **Schleswig-Holstein**
- **Official Description (translated):** *"With the online service provided by Schleswig-Holstein, citizens with low incomes can apply digitally for a rent or burden subsidy. The application takes into account, among other things, income, rent or housing burden, and household size."* (Dashboard Digitale Verwaltung, OZG-ID 10092, Nov 2026)

### 1.1 Nationwide EfA Reuse Status (`v2/qualitaetNachnutzung/10092`, as of 2026-11-05)
- **EfA Reuse Available (12 Federal States):**
  Schleswig-Holstein (lead), North Rhine-Westphalia, Hesse, Thuringia, Rhineland-Palatinate, Lower Saxony, Saxony-Anhalt, Brandenburg, Hamburg, Bremen, Mecklenburg-Western Pomerania, Saarland.
- **EfA Reuse Planned (0 Federal States):** *(none)*
- **EfA Reuse Not Planned (4 Federal States):**
  **Bavaria**, **Baden-Württemberg**, **Berlin**, **Saxony**.

### 1.2 Population Coverage (`v2/verfuegbarkeitEinwohner/10092`, as of 2026-11-10)
*Important distinction:* Population coverage (source: PVOG & Destatis) measures whether citizens have *any* OZG-compliant online *Wohngeld* service (either SH's EfA service or a state's own sovereign solution), not strictly SH EfA adoption (Dashboard Digitale Verwaltung, OZG-ID 10092, Nov 2026).

| Federal State | Available Citizens | Total Citizens | Coverage | Status (`fullyAvailable`) |
|---|---|---|---|---|
| **Germany (Total)** | **69,405,597** | **83,577,140** | **83.0%** | *partial* (`teilweise`) |
| **Bavaria** *(sovereign solution)* | 13,248,928 | 13,248,928 | **100.0%** | *full* (`voll`) |
| **Hamburg** *(SH/Dataport)* | 1,862,565 | 1,862,565 | **100.0%** | *full* (`voll`) |
| **Bremen** *(SH/Dataport)* | 704,881 | 704,881 | **100.0%** | *full* (`voll`) |
| **Saarland** *(EfA)* | 1,012,141 | 1,012,141 | **100.0%** | *full* (`voll`) |
| **Saxony** *(sovereign solution)* | 4,042,422 | 4,042,422 | **100.0%** | *full* (`voll`) |
| **Hesse** *(EfA)* | 6,280,793 | 6,280,793 | **100.0%** | *partial* (`teilweise`) |
| **Berlin** *(sovereign solution)* | 3,685,265 | 3,685,265 | **100.0%** | *partial* (`teilweise`) |
| **Saxony-Anhalt** *(EfA)* | 2,135,597 | 2,135,597 | **100.0%** | *partial* (`teilweise`) |
| **Rhineland-Palatinate** *(EfA)* | 4,023,226 | 4,129,569 | **97.4%** | *partial* (`teilweise`) |
| **Mecklenburg-Western Pomerania** *(EfA)* | 1,423,466 | 1,573,597 | **90.5%** | *partial* (`teilweise`) |
| **Baden-Württemberg** *(sovereign)* | 10,131,305 | 11,245,898 | **90.1%** | *partial* (`teilweise`) |
| **Schleswig-Holstein** *(Lead)* | 2,489,360 | 2,959,517 | **84.1%** | *partial* (`teilweise`) |
| **Thuringia** *(EfA)* | 1,485,186 | 2,100,277 | **70.7%** | *partial* (`teilweise`) |
| **Lower Saxony** *(EfA)* | 5,519,360 | 8,004,489 | **69.0%** | *partial* (`teilweise`) |
| **Brandenburg** *(EfA)* | 1,728,608 | 2,556,747 | **67.6%** | *partial* (`teilweise`) |
| **North Rhine-Westphalia** *(EfA)* | 9,632,494 | 18,034,454 | **53.4%** | *partial* (`teilweise`) |

### 1.3 Live Usage Telemetry (`v2/nutzungAntraegeZsk/10092`, May 2024 – Sept 2026)
From the **Central Statistics Component (*Zentrale Statistik-Komponente* / ZSK)** (covering 8 reporting EfA states over 29 months; updated 2026-12-08):
- **Cumulative online applications reported:** **138,115**
- **Monthly growth:** Rose from **1,561** (May 2024) to **10,310** (Sept 2026) — a ~6.6× increase.
- **Breakdown by reporting state:**
  - North Rhine-Westphalia: **48,683** (5,987 in Sept 2026)
  - Hamburg: **38,375** (1,543 in Sept 2026)
  - Lower Saxony: **16,535** (992 in Sept 2026)
  - Schleswig-Holstein: **14,974** (687 in Sept 2026)
  - Bremen: **6,276** (260 in Sept 2026)
  - Saxony-Anhalt: **5,065** (420 in Sept 2026)
  - Saarland: **4,995** (210 in Sept 2026)
  - Mecklenburg-Western Pomerania: **3,212** (211 in Sept 2026)
- **Maturity & Feedback:** Federal maturity level (`v2/qualitaetReifegradFoederal/10092`) = **Grade 3** (*3 of 3*); user-satisfaction telemetry (`qualitaet.nfk`) is currently `null` (not connected) (Dashboard Digitale Verwaltung, OZG-ID 10092, Nov 2026).

---

## 2. How Schleswig-Holstein Developed the EfA Service & Why Lübeck Uses It

1. **Origins (December 2019 Pilot):** Schleswig-Holstein served as the OZG lead state for the *Work & Retirement* domain (*Themenfeld Arbeit & Ruhestand*) and launched an early OZG Digitization Lab (*Digitalisierungslabor*) pilot (*"Wohngeld online"*) in December 2019 across **6 pilot municipalities**: Kiel, **Lübeck**, Flensburg, Neumünster, Pinneberg, and Reinbek (Dataport; Federal Ministry of the Interior / OZG, accessed 2026-12-14).
2. **EfA Governance & Scaling:** Rather than each state or city programming its own *Wohngeld* form, Schleswig-Holstein commissioned **Dataport** to build a multi-tenant service fulfilling the **IT-Planungsrat EfA Minimum Requirements** (*EfA-Mindestanforderungen*: accessibility, UX, security, standardized interfaces). Partner states procure and reuse it via **FIT-Store** (FITKO) and state municipal IT associations such as **ITV.SH** (IT-Planungsrat; FITKO; ITV.SH, accessed 2026-12-14).
3. **Why Lübeck is our reference case:** As one of the 6 original pilot cities, Lübeck (`location=010030000000`) routes citizens directly from `luebeck.de` into the central SH/Dataport portal `serviceportal.gemeinsamonline.de`, covering 8 distinct service IDs (`WOGEMIZUEA`, `WOGEMIZUWA`, `WOGEMIZUEH`, `WOGEMIZUAE` + `WOGELAZU*`) (Hansestadt Lübeck; Serviceportal Gemeinsam-Online, accessed 2026-12-14).

---

## 3. Technical Stack of the Schleswig-Holstein EfA Wohngeld Service

```
[Citizen Browser]
   │  Auth: BundID / eID / Servicekonto SH (Plus)
   ▼
[Frontend / Portal Layer]
   │  serviceportal.gemeinsamonline.de (Dataport OSI / ODControls v2.x)
   │  8 Service Entry IDs (Rent/Burden Subsidy: Initial / Renewal / Increase / Change)
   │  Telemetry: Central Statistics Component (ZSK)
   ▼
[Transport & Routing Layer]
   │  Standard Data Model: XWohngeld (XÖV XML)
   │  Routing Lookup: DVDV (by Official Regional Key ARS + FIM/LeiKa)
   │  Transport: FIT-Connect (primary D-Stack) / OSCI-Transport / XTA
   ▼
[Municipal Backend (Case Management Software)]
   │  e.g., LÄMMkom LISSA Wohngeld, DiWo / Prosoz + Municipal E-Akte (e.g., Lübeck)
```

- **Hosting & Platform:** **Dataport** **Online Service Infrastructure (OSI)** / **Gemeinsam-Online (`ODControls v2.29` observed in DOM)** running on containerized cloud infrastructure (**Kubernetes**, **Java** backend services) to absorb post-*Wohngeld-Plus* demand spikes (Dataport; Serviceportal Gemeinsam-Online DOM inspection, 2026-12-14).
- **Identity:** **BundID** / German **eID** (*AusweisApp*) / **Servicekonto SH** (with *Servicekonto Plus* for eID) (Dataport; Hansestadt Lübeck, accessed 2026-12-14).
- **Interoperability Standards:** **XWohngeld** (structured XÖV XML payload), **DVDV** (German Public Administration Services Directory) for endpoint routing by official regional key (*ARS*), and **FIT-Connect** (alongside **OSCI** / **XTA** via state intermediaries) for encrypted, media-break-free delivery into municipal case software such as *LÄMMkom LISSA*, *DiWo*, or *Prosoz* (FITKO; Dataport; IT-Planungsrat, accessed 2026-12-14).
- **Distribution & Open Source Context:** Contracted via **FIT-Store**; Dataport and Schleswig-Holstein increasingly align modern reusable components with **openCode.de** (GitLab) and accessible UI design systems (e.g., *KoliBri*) under Schleswig-Holstein's *"Public Money, Public Code"* strategy, though the legacy `gemeinsamonline.de` form stack (`UISystem v1` / `ODControls`) still displays multi-tenant copy leaks—such as Mecklenburg-Western Pomerania eID instructions and outdated postal-only follow-up text on Lübeck's entry page (Schleswig-Holstein Open-Source Strategy; openCode.de; live DOM inspection 2026-12-14).

---

## 4. Delineation: What Bavaria (and Munich) Are Doing Instead

Dashboard endpoint `v2/qualitaetNachnutzung/10092` explicitly marks **Bavaria** as **`not planned`** for Schleswig-Holstein's EfA *Wohngeld* service—yet `v2/verfuegbarkeitEinwohner/10092` reports Bavaria at **100.0% population coverage** (`13,248,928 / 13,248,928`, `fullyAvailable: voll`) (Dashboard Digitale Verwaltung, OZG-ID 10092, Nov 2026). Here is how the two models diverge:

| Dimension | Schleswig-Holstein EfA Model (12 States, e.g., Lübeck) | Bavarian Sovereign Model (Not in SH EfA, e.g., Munich) |
|---|---|---|
| **Governance & Lead** | **EfA ("One for All")** developed by SH + Dataport, distributed via **FIT-Store** (FITKO, accessed 2026-12-14). | **State + municipal sovereignty:** Bavarian in-house state development (*Eigenentwicklung*, Free State of Bavaria / StMB) + **AKDB** + local municipal IT (**it@M** in Munich) (StMB Bayern; AKDB; LH München, accessed 2026-12-14). |
| **Citizen Entry Portal** | `serviceportal.gemeinsamonline.de` (or state portals linked via `sozialplattform.de`). | **BayernPortal** / municipal portals (e.g., `service.muenchen.de/intelliform/...`) + **BayKommun** (*Digitaler Antrag*) (BayernPortal; BayKommun; LH München, accessed 2026-12-14). |
| **Authentication** | **Servicekonto SH** / **BundID** / eID (Hansestadt Lübeck, accessed 2026-12-14). | **BundID** or **BayernID** via Munich SSO (`sso.muenchen.de` — mandatory login gate before starting Munich's form; no guest mode; live browser inspection 2026-12-14). |
| **Form Technology** | Dataport **OSI / ODControls** (server-side draft saving inside account; live DOM inspection 2026-12-14). | **intelliForm** (in Munich via **it@M**; requires downloading/re-uploading a local `.html` file to resume) / AKDB *Bürgerserviceportal* & form servers (LH München; AKDB, accessed 2026-12-14). |
| **Backend & AI Adoption** | **XWohngeld** via **FIT-Connect / OSCI** into *LÄMMkom LISSA*, *DiWo*, etc. (Dataport; FITKO, accessed 2026-12-14). | **AKDB `OK.WOBIS`** (widely used across Bavarian municipalities), including AKDB's **iva** (*Intelligenter Verwaltungsassistent*, AI-assisted document extraction on the caseworker side) (AKDB, accessed 2026-12-14). |
| **Telemetry & Platform Link** | Connected to **ZSK** (138,115 tracked filings) & SH/NRW *Sozialplattform* routing (Dashboard Digitale Verwaltung, Nov 2026). | **Not in SH ZSK telemetry**; Munich links its eligibility check to **Berlin's calculator**, and citizens do not receive SH EfA UX updates (LH München; live browser inspection 2026-12-14). |

### Strategic Implication for Our Project
1. **Why Bavaria's 100% score is deceptive:** On paper, Bavaria has 100% OZG availability (Dashboard Digitale Verwaltung, OZG-ID 10092, Nov 2026). In practice, citizens in Munich face fragmented UX (Berlin's calculator + mandatory BundID/BayernID gate + `.html` file save/resume + ~21-week average wait + zero status tracking) (LH München / Abendzeitung München; live browser inspection 2026-12-14).
2. **Where AKDB & City of Munich are already investing:** AKDB is applying AI primarily on the **back-office / caseworker side** (**iva** for document recognition in *OK.WOBIS*) (AKDB, accessed 2026-12-14). Almost nobody is solving the **front-end citizen side** (Walter, Wiebke, Wanda, Wasim; Hecht & Plomin, 2025, pp. 29–33) with a unified, conversational, multilingual, voice-first intake and pre-check layer that bridges **Sozialplattform** and **City of Munich / BayernPortal**.
