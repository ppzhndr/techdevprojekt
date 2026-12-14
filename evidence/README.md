# Empirical Evidence Archive & Reproducibility Protocol

> **Purpose:** Self-contained, version-controlled evidence package supporting all live portal, UI/UX, postal-code (PLZ), authentication, and Dashboard Digitale Verwaltung (`OZG-ID 10092`) findings in [docs/05-portal-benchmark-and-ux.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/05-portal-benchmark-and-ux.md) and [docs/06-efa-schleswig-holstein-and-bavaria.md](file:///Users/ppzahnder/Git/techdevprojekt/docs/06-efa-schleswig-holstein-and-bavaria.md).  
> **Capture Date:** `2026-12-14` (CET) — archived to prevent link rot and enable offline academic verification.

---

## 1. Visual Screenshots (`evidence/screenshots/`)

| ID | File | Target URL | Viewport / Test Input | SHA-256 (first 16) | Verified Empirical Claim |
|---|---|---|---|---|---|
| **EV-01** | [01-sozialplattform-plz-munich-80331.png](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/01-sozialplattform-plz-munich-80331.png) | `https://sozialplattform.de/wohngeld` | Desktop `1440×900` / PLZ `80331` (Munich) | `e15eea2e48f5bc8f` | Proves no direct *Wohngeld* filing on Sozialplattform for Munich; shows 4 external links and generic City Hall address (`Marienplatz 8`). |
| **EV-02** | [02-sozialplattform-plz-duesseldorf-40213.png](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/02-sozialplattform-plz-duesseldorf-40213.png) | `https://sozialplattform.de/wohngeld` | Desktop `1440×900` / PLZ `40213` (Düsseldorf, NRW) | `0f42930934bc30f9` | Proves even NRW (lead state of Sozialplattform) has no direct *Wohngeld* filing and redirects out to `service.duesseldorf.de`. |
| **EV-03** | [03-munich-info-desktop-muckl-overlap.png](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/03-munich-info-desktop-muckl-overlap.png) | `https://stadt.muenchen.de/service/info/fachbereich-wohngeld/10245406/` | Desktop `1440×900` | `dcc0daa58bb7ab69` | Shows clean above-the-fold hero + 11-language switcher AND Muckl chatbot bubble overlapping `"Seiteninhalt"` and `"Beschreibung"` text. |
| **EV-04** | [04-munich-info-mobile-375px.png](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/04-munich-info-mobile-375px.png) | `https://stadt.muenchen.de/service/info/fachbereich-wohngeld/10245406/` | Mobile `375×812` | `937d858fa8de79d1` | Shows language switcher hidden in hamburger menu, tight breadcrumb, and Muckl icon overlapping `"Seiteninhalt"` accordion chevron. |
| **EV-05** | [05-munich-intelliform-desktop-legal-wall.png](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/05-munich-intelliform-desktop-legal-wall.png) | `https://service.muenchen.de/intelliform/forms/01/03/03/onlinewohngeldantrag/index` | Desktop `1440×900` | `267ecd8dcefb4728` | Shows Art. 9 GDPR legal wall pushing `Starten` below fold, `.html` local draft upload, and loss of 11 languages / TTS / Easy Language. |
| **EV-06** | [06-munich-intelliform-mobile-375px-unlabeled-buttons.png](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/06-munich-intelliform-mobile-375px-unlabeled-buttons.png) | `https://service.muenchen.de/intelliform/forms/01/03/03/onlinewohngeldantrag/index` | Mobile `375×812` | `e6a824367857752b` | Shows sticky bottom footer with icon-only `[ ✕ ]` and `[ → ]` buttons lacking visible text labels. |
| **EV-07** | [07-munich-sso-bundid-bayernid.png](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/07-munich-sso-bundid-bayernid.png) | `https://sso.muenchen.de/auth/realms/public/...` (from `Starten`) | Desktop `1440×900` | `18ddaac176eef1a2` | Proves Munich's online *Wohngeld* login gate supports both **BundID** (first) and **BayernID**, with no guest mode or M-Login. |
| **EV-08** | [08-luebeck-portal-mobile-375px.png](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/08-luebeck-portal-mobile-375px.png) | `https://www.luebeck.de/de/buergerservice/leistungen/leistungen?lid=8938711` | Mobile `375×812` | `8287baa2e6da23f7` | Shows clipped breadcrumb, collapsed `"Online-Dienste anzeigen"` pill hiding form links, expanded text wall, and no foreign-language switcher. |
| **EV-09** | [09-luebeck-efa-mv-leak-and-postal-notice.png](file:///Users/ppzahnder/Git/techdevprojekt/evidence/screenshots/09-luebeck-efa-mv-leak-and-postal-notice.png) | `https://serviceportal.gemeinsamonline.de/Onlinedienste/Service/Entry?id=WOGEMIZUEA&location=010030000000` | Desktop `1440×900` (full page) | `f4ba2ec555ecf597` | Proves MV eID copy leak on Lübeck's SH entry page, `"ausschließlich per Post"` contradiction, and broken `mailto:Bitte wenden Sie sich an Ihre Wohngeldstelle` link. |

---

## 2. Raw API JSON & Plain-Text DOM Snapshots (`evidence/snapshots/`)

| ID | File | Source Endpoint / URL | SHA-256 (first 16) | Verified Empirical Claim |
|---|---|---|---|---|
| **EV-10** | [2026-12-14-dashboard-10092-metadata.json](file:///Users/ppzahnder/Git/techdevprojekt/evidence/snapshots/2026-12-14-dashboard-10092-metadata.json) | `https://api.dashboard-digitale-verwaltung.gov.de/v2/ausgewaehlteOnlinedienste/10092` | `4dfe9392ad8fc59c` | Official metadata: `ozgId: 10092`, `isEfa: true`, `isBund: false`, SH lead state, `nfk: null`. |
| **EV-11** | [2026-12-14-dashboard-10092-availability-citizens.json](file:///Users/ppzahnder/Git/techdevprojekt/evidence/snapshots/2026-12-14-dashboard-10092-availability-citizens.json) | `.../v2/verfuegbarkeitEinwohner/10092` | `6644fe39804103af` | Exact 16-state population coverage (69,405,597 / 83,577,140 = 83.0%; Bavaria 100.0%; NRW 53.4%; SH 84.1%). |
| **EV-12** | [2026-12-14-dashboard-10092-efa-reuse.json](file:///Users/ppzahnder/Git/techdevprojekt/evidence/snapshots/2026-12-14-dashboard-10092-efa-reuse.json) | `.../v2/qualitaetNachnutzung/10092` | `173e0144cba01e66` | Exact EfA reuse status: 12 states `available`, 0 `planned`, 4 `not planned` (Bavaria, Baden-Württemberg, Berlin, Saxony). |
| **EV-13** | [2026-12-14-dashboard-10092-zsk-usage.json](file:///Users/ppzahnder/Git/techdevprojekt/evidence/snapshots/2026-12-14-dashboard-10092-zsk-usage.json) | `.../v2/nutzungAntraegeZsk/10092` | `39d43fdfaca39807` | 29 months of ZSK usage telemetry (May 2024 – Sept 2026; 138,115 cumulative applications across 8 reporting states). |
| **EV-14** | [2026-12-14-dashboard-10092-maturity.json](file:///Users/ppzahnder/Git/techdevprojekt/evidence/snapshots/2026-12-14-dashboard-10092-maturity.json) | `.../v2/qualitaetReifegradFoederal/10092` | `22e36f6c05affb96` | Federal maturity level: Grade 3 (3 of 3). |
| **EV-15** | [2026-12-14-sozialplattform-authorities-scope.txt](file:///Users/ppzahnder/Git/techdevprojekt/evidence/snapshots/2026-12-14-sozialplattform-authorities-scope.txt) | `https://sozialplattform.de/informationsseite-fuer-behoerden` | `c965af4b7ddd6521` | Full plain-text archive of Section 2 listing the 13 OZG services natively built on Sozialplattform (confirming *Wohngeld* is absent). |
| **EV-16** | [2026-12-14-munich-intelliform-entry.txt](file:///Users/ppzahnder/Git/techdevprojekt/evidence/snapshots/2026-12-14-munich-intelliform-entry.txt) | `https://service.muenchen.de/intelliform/forms/01/03/03/onlinewohngeldantrag/index` | `ebd56aa9764b1289` | Plain-text archive of Munich's IntelliForm entry copy (`it@M`, Art. 9 GDPR text, `.html` resume instructions). |
| **EV-17** | [2026-12-14-luebeck-sh-efa-entry.txt](file:///Users/ppzahnder/Git/techdevprojekt/evidence/snapshots/2026-12-14-luebeck-sh-efa-entry.txt) | `https://serviceportal.gemeinsamonline.de/Onlinedienste/Service/Entry?id=WOGEMIZUEA&location=010030000000` | `081de8e8faf79224` | Plain-text archive of Lübeck's SH EfA entry copy (`ODControls v2.29`, MV eID leak, `"ausschließlich per Post"`, ~60 min estimate). |

---

## 3. Reproducibility Notes
- **Browser session recordings (`.mp4`):** Raw video backups (`recording.mp4`–`recording_10.mp4`) were intentionally kept out of Git to avoid repository bloat; every key frame is preserved here as lightweight, checksummed `.png` screenshots + raw JSON/text snapshots.
- **Verification:** Any file's integrity can be re-checked with `shasum -a 256 evidence/screenshots/* evidence/snapshots/*`.
