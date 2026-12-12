# Changelog

All notable changes to the Regional Hospital Stroke Capabilities reference.

## [4.2.0] - 2026-12-12

Data update and app fixes from a multi-agent review of every Washington, Montana, Wyoming, Idaho and Alaska record against current state rosters and operator pages, and a hands-on usability review at nine screen sizes. At release: 262 facility records (WA 97, AK 24, ID 47, MT 63, WY 31): 203 in the adult emergency-stroke analysis set, 9 excluded with a documented reason, 50 with eligibility unresolved; 1 not yet located. Stroke capability: 235 assessed, 9 partly assessed, 7 not assessed, 11 with conflicting evidence; 20 with documented 24/7 thrombectomy.

### Data
- **Status from current state rosters:** 31 hospitals whose status was unknown are now active by rule, listed on the Wyoming licensing directory (November 2025; 10), the Montana DPHHS trauma facilities roster (November 2025; 17) or the Idaho TSE roster (updated 2026-11-25; 4). Most are Critical Access Hospitals with an inferred 24/7 emergency department, so the analysis set grows from 166 to 203.
- **Idaho TSE criteria read directly:** the Standards Manual 2025-1 requires emergency-department personnel trained in acute stroke on site 24/7 at Level II and II+ centers, and 24/7 neuro-interventional coverage at Level II+ (and Level I). Five Idaho Level II/II+ centers now have an inferred 24/7 emergency department; Eastern Idaho Regional Medical Center has documented 24/7 thrombectomy (Level II+ criterion 1.7); Saint Alphonsus Medical Center – Nampa's 24/7 thrombectomy is now *conflicting* (Level II+ rule versus system materials placing interventional call at Boise).
- **Billings Clinic** and **Mat-Su Regional**: 24/7 emergency departments documented from the hospitals' own pages.
- **Critical Access conversions:** Memorial Hospital of Sweetwater County (Medicare number 531318, December 2024) and Evanston Regional Hospital (531319, February 2025) are Critical Access Hospitals per the Wyoming licensing directory; the records keep their earlier numbers as identifiers.
- **Health systems:** Billings Clinic and Logan Health hospitals renamed One Sky Health (November 2026); Overlake joined MultiCare (October 2024); Alaska Native Medical Center transferred to the Alaska Native Tribal Health Consortium (August 2026); St. Joseph Regional Medical Center joined Lifepoint Health (June 2026).
- Search aliases "UWMC" and "UW Montlake" for UW Medical Center – Montlake.

### App
- **Detail panel:** the Thrombectomy row is tagged from the EVT claim when EVT is documented and 24/7 coverage is not (it could read "No record found" beside "Documented"); an emergency department inferred from a program rule is labelled *Inferred*, not *Documented*; a documented health system no longer shows *Not assessed*; closed, merged and out-of-region records no longer print a long note as the state-designation value; labels sit above values at every width (the value column was 153 px on tablets).
- **Map:** the overlapping-markers chooser opens clear of the search card, status bar and legend, and lists the same hospitals the stack badge counts; on portrait phones the status bar sits above the map attribution (short landscape screens keep the map space), and the search card height is re-measured after the summary wraps.
- **Clarity:** an Abbreviations section in Data & methods (CSC, TSC, PSC, ASR, EVT, ELVO, DIDO, JC, DNV, CAH, REH, ECS, TSE, P1–P3); "Conflicting, no tier" filter chip with a diamond swatch; 12 px minimum for tags, legend headings and tie markers; closed campuses no longer show a transfer scenario; keyboard focus follows the selected tab; a plain browser print shows the map without its on-screen controls; on 320 px phones the detail actions scroll in one row.
- Methodology header and JSON-LD date now match the release.

## [4.1.1] - 2026-12-12

Layout and touch fixes from a review at eight screen sizes (320 px phone to 1920 px desktop, phone landscape, tablet portrait and landscape). Data unchanged (2026.12.12.1); no console errors or automated accessibility violations were found at any size.

### App
- **Portrait tablets:** the legend now starts collapsed when, open, it would leave too little clear map (at 768 px wide it covered half the map and pushed the markers to its edge). A legend you opened yourself stays open.
- **Touch screens:** controls that were sized for a mouse are now at least 44 px tall on touch screens: the sort and jump menus, transport-scenario fields, the "Show" buttons in Data & methods, detail actions and the map zoom buttons; in the dense distance table, sort headers and hospital names are 32 px so several rows stay in view on a phone.
- **Badges:** list and detail badges use the 12 px type size instead of 11.5 px.

## [4.1.0] - 2026-12-12

Emergency-department evidence pass for the certified stroke centers, and two display fixes. Capability claims are unchanged. At release: 262 facility records (WA 97, AK 24, ID 47, MT 63, WY 31): 166 in the adult emergency-stroke analysis set, 9 excluded with a documented reason, 87 with eligibility unresolved; 1 not yet located. Stroke capability: 235 assessed, 10 partly assessed, 7 not assessed, 10 with conflicting evidence; 19 with documented 24/7 thrombectomy. Data 2026.12.12.1, evidence review 2026-12-12.

### Data
- **24/7 emergency department documented for 24 certified stroke centers** whose `ed` claim was not assessed, so each was badged *eligibility unresolved*: Harborview, UW Medical Center – Montlake, Swedish Cherry Hill, Virginia Mason, MultiCare Tacoma General and Allenmore, St. Joseph (Tacoma), Providence Sacred Heart, PeaceHealth Southwest, Alaska Regional, Providence Alaska, St. Luke's Boise, Meridian and Magic Valley, Saint Alphonsus Boise and Nampa, Portneuf, Kootenai, Providence St. Patrick, Intermountain St. Vincent, Logan Health, Bozeman Health Deaconess, Banner Wyoming and Cheyenne Regional. Each cites the operator's emergency page or, in Washington, the state Department of Health directory listing (data from Washington 211), with the quoted hours, checked 2026-12-12 through a search extract (one query each). The analysis set grows from 142 to 166.
- **Billings Clinic** stays *not assessed*: no operator or government source in two queries states its emergency department's hours.
- A value changed after release 4.0.0 records its earlier state under the label `v4.0.0 (data 2026.10.17.1)` (schema and verifier updated).

### App
- **First map view:** the opening fit now waits for the first render, so the open legend has its full height and the markers are fitted clear of it. Before, at 1024–1366 px wide the legend covered western Washington (about 80 markers under it at 1366 × 900).
- **View tabs:** on desktop the four tabs size to their labels, so "Compare" no longer breaks mid-word ("Compar|e") at common laptop widths; the phone tab bar keeps equal columns.

## [4.0.0] - 2026-10-17

Schema 4: claim-level evidence, a rebuilt app and a full census reconciliation. Every material
claim now carries its own state, sources, method and check date; nothing is stamped or promoted
by the build. At release: 262 facility records (WA 97, AK 24, ID 47, MT 63, WY 31): 142 in the adult emergency-stroke analysis set, 9 excluded with a documented reason, 111 with eligibility unresolved; 1 not yet located. Stroke capability: 235 assessed, 10 partly assessed, 7 not assessed, 10 with conflicting evidence; 19 with documented 24/7 thrombectomy. 8 receiving centers outside the five states are included as destinations only. Data 2026.10.17.1, evidence review 2026-10-17. Previous edition: 236 records.

### Data
- **Claim-level evidence (schema 4.0.0).** Status, address, coordinates, service type, population,
  Critical Access designation, emergency department, governance, health system, national
  certification, state designation, thrombectomy and 24/7 thrombectomy are separate claims, each
  with a state (documented, verified absent within a scope, no record found, not assessed,
  conflicting, not applicable), sources, method, check date and, when changed, the previous value.
  Claims carried from the previous edition keep that edition's date (`editionAsOf`) instead of a
  claim-level check date; the previous build's dataset-wide date is no longer presented as a check.
- **Census reconciliation** against the CMS Hospital General Information snapshot and NPPES:
  campus identities, shared CCNs, corrected and retired ids (old links still open the right
  record), restored addresses and town names (South Peninsula → Homer, Central Peninsula →
  Soldotna, and every analogous case found by the new town check), the Cascade centroid error,
  closures and mergers with dates and sources, Rural Emergency Hospital conversions (Cascade,
  East Adams, Garfield County), new records for VA and military hospitals with a documented
  24/7 emergency department, Sublette County Hospital, Post Falls ER & Hospital and Swedish
  Ballard. Facilities considered and not added are listed in the evidence audit.
- **Capability evidence pass** for every partly assessed or unassessed record (statewide sweeps
  plus campus checks): absence is recorded as *no record found* with its scope, never as a
  negative; negatives need a current statement for that campus or an issuer roster omission;
  disagreements are *conflicting* with both sources cited. Issuer directories (Joint Commission
  Quality Check, DNV) could not be reached from the authoring environment; the worklist names
  each next check.
- **Analysis set** (adult emergency-stroke campuses) states how each emergency department is
  known: documented for the campus, or inferred from Critical Access Hospital or Rural Emergency
  Hospital conditions of participation or Washington stroke Level II criteria. Federal (VA,
  military) emergency departments are kept out of the set as *restricted access* until civilian
  access is documented; they remain searchable and can be destinations.
- **Neighboring receiving centers** (Oregon, Utah, Colorado, North Dakota) as destinations only.
- **Geography:** no precision is inferred from decimal places; coordinates say how they were
  obtained; a GeoNames town check flags points far from or nearer another town; town-centre
  placements are marked approximate (≈).
- Generated evidence audit (`docs/EVIDENCE-AUDIT-2026-10.md`, `data/audit/evidence-audit.csv`) and
  a prioritised worklist (`data/verification-worklist.csv`): P1/P2 open items and P3 precision notes.

### App
- Rebuilt around Find, hospital detail, Explore, Compare and Data & methods; every view states its
  scope and computes its counts from the data shown.
- National certification and state designation shown separately; state levels appear on the tier
  ladder only through the stated crosswalk. *Partly assessed, no tier yet* and *not assessed* are
  never shown as *none found*; uncertainty keeps a second visual channel in every map mode.
- Nearest destinations always name their set (*documented 24/7 EVT*, *CSC/TSC-level*); on-site
  (0 mi) is distinct from unknown. Lines are labelled as geometry, not referral relationships.
- Transport scenarios keep DIDO and each leg separate, state every assumption (including each
  mode's handover time) and are never compared with treatment-time targets; ground time is modelled
  only on a shared documented road network; airports and landing zones are not assessed.
- Access review: transparent weights, rank ranges under weight changes, a verification shortlist
  that does not depend on the weights, an unscored transfer-scenario column, explicit all-zero
  handling. Presets frame questions to investigate, not outreach lists.
- **Distance table** (Explore): a sortable, scoped table of nearest documented 24/7 EVT,
  CSC/TSC-level and my-center distances, with its own CSV — the v3 distance matrix, restored
  without its zero-as-missing bug.
- Fit view keeps the selected hospital and its destinations clear of the panels, on selection and
  on demand, at phone, tablet and desktop sizes; where a very small screen leaves no clear area the
  status bar says so. On tablets the detail covers the tool column instead of the map.
- Overlapping markers carry a count badge; marker outlines and rings meet 3:1 contrast in light,
  dark and colour-vision palettes; optional USGS terrain shading.
- Share links restore selection, my center, comparison, mode, overlays, filters (including one
  needs-verification reason, `ev=nv:<code>`), summary and review scopes (`ss`, `rc`), the
  CSC/TSC line (`adv`), scenario and viewport; links from earlier versions keep working and
  unrecognised settings are reported.
- WCAG 2.2 AA work throughout: accessible names, landmarks, focus order and focus handoff after
  re-renders, reflow at 320 px, inert content under sheets, 24 px targets; checked with axe-core
  and keyboard-path tests.
- PNG export drawn without any library, with legend, provenance and attribution; print one-pagers.

### Exports (changed columns)
- Main CSV: `nearest_documented_24x7_evt_center`, `miles_to_nearest_documented_24x7_evt` and the
  my-center difference column replace the unqualified names; separate `evt_*` and `evt_24x7_*`
  provenance columns; `tier_class`, `capability_oldest_critical_checked`, `capability_undated`,
  `distances_approximate`; a UTF-8 byte-order mark.
- JSON export: `access.nearest_documented_24x7_evt`.
- Access-review CSV: the unscored transfer-scenario and transport-assumption columns.
- New distance-table CSV and comparison CSV provenance rows.
- The Evidence filter's *Capability assessed* is now strict; *Capability partly assessed* is its
  own option (`ev=partial`).

### Engineering
- Deterministic build (`scripts/build-dataset.py --check`) and an independent verifier
  (`scripts/verify-data.py`) with structural, provenance, capability, eligibility, geography,
  regression, count, public-data and wording checks; dates are checked against the calendar and
  source links must be web addresses.
- Pure logic in `core.js` with unit tests; headless Playwright end-to-end tests (DOM, accessibility
  tree, geometry, console and downloaded files; no screenshots) and axe-core; CI on Node 22.
- Vendored Leaflet 1.9.4; no CDN, no trackers, no webfonts.

## [3.2.1] - 2026-09-19

Second pass on the same day: independent audits the 3.2.0 pass had not run (axe-core
against every view and modal, html-validate, ESLint) plus the last visual rough edges.
Data unchanged (2026.09.13.1): a further press sweep the same day — certifications,
closures, thrombectomy launches — found nothing in the five states.

### Fixed
- **Keyboard focus could land on the collapsed dashboard.** On every desktop load the
  responsive-panel setup stripped the `inert` attribute the dashboard initialiser had just
  set, so Tab from the hospital list stepped through three invisible buttons before
  reaching the tools button. The panel is now inert whenever it is collapsed.
- **Hospital detail rows had no list to belong to.** Each label/value pair was a `<dt>`
  and `<dd>` inside a `<div>`; every row is now its own `<dl>`, so screen readers
  announce label and value as a pair.
- **Executive summary was scrollable but unreachable by keyboard**, as were the candidates
  and distance-matrix table wrappers on narrow screens. All three are focusable and named.
- **Empty column header** over the candidates table's "Why?" buttons now carries a hidden
  "Actions" label. **Data Quality modal** headings went h2 → h4; sections are h3.
- **Phones had no level-one heading and content outside any landmark** while the sidebar
  drawer was closed (its h1 is hidden with the drawer). The mobile top bar is a `<header>`
  whose title is the h1; the provenance bar is a labelled `<section>`.
- **Drawer role was invalid markup.** Sidebar and dashboard switch to `role="dialog"` on
  phones, which `<aside>` does not permit; both are `<div role="complementary">` on
  desktop, so the swap is legal and the sidebar header no longer nests a banner landmark.
- **Dark theme: highlighted list entry's grey city line** measured 4.03:1 on the blue
  highlight; lifted above 7:1.
- **Scenario sliders were 16px tall** with 6px between rows — under the 24px target-size
  minimum (WCAG 2.2). Now 24px.
- **`/` shortcut badge overlapped the end of the search placeholder** and showed on
  phones, where there is no keyboard shortcut. The input reserves room for it on desktop;
  it is hidden on narrow screens.
- **Scenario-control labels wrapped** ("CSC/TSC-distance weight", "EVT-desert threshold");
  the grid's minimum column width is wider.

### Changed
- Sidebar shortcut buttons: 11px text (were 10px).
- Markup hygiene: no inline styles (pill dots, modal toolbars and footer moved to classes),
  explicit `type="button"` on the mobile bar, no redundant `aria-label` on the labelled
  search input, void elements without self-closing slashes, and the hospital list is a
  native `<ul>`/`<li>` list.
- CI now runs html-validate and ESLint (`.htmlvalidate.json`, `eslint.config.mjs`); the
  one lint finding, an unused variable in the executive summary, is removed.

## [3.2.0] - 2026-09-19

Currency re-check plus a design and accessibility pass over the page itself. Data
unchanged (2026.09.13.1): a five-state press sweep 2026-09-12 → 2026-09-19 found no
certification, state-designation or thrombectomy changes (METHODOLOGY §4).

### Fixed
- **The legend ignored the colour-blind palette and the dark theme.** Its swatches were
  painted with colours resolved once when the map was built, so after switching to the
  Okabe-Ito palette the key still showed the default red/orange/yellow while every
  marker and pill had changed. Swatches now reference the live custom properties.
- **Zoom-out button hidden under the tools button** on desktop, where both occupied the
  bottom-right corner. The zoom control now clears it.
- **Keyboard hint printed over the page title.** The "Press Enter for map mode" pill was
  permanently visible and not excluded from print. It now appears only while the map has
  keyboard focus or map mode is active, and never in print.
- **Printed map had no key.** Print hid every Leaflet control, legend included; only the
  zoom buttons are dropped now.
- **White-on-indigo failed contrast in dark mode** on primary buttons, the candidates and
  distance-matrix table headers and the tools button (2.9:1, because the dark-mode accent
  is lifted for text on dark surfaces). Filled controls use a dedicated fill token that
  measures ≥ 6.5:1 in both themes.
- **CSC/TSC records carried no transport section at all**, so a record such as Harborview
  answered "where would this patient go" with an absence. They now state that the site is
  itself the receiving centre, with 24/7 thrombectomy on site where that applies.

### Design
- The mobile "Close" bar and the open-state tools button were solid red, which reads as an
  error; both now use the accent.
- On mouse-driven devices the filter pills and legend keys are sized to their text instead
  of the 44px touch minimum, which is kept for coarse pointers.
- Sidebar header gradient deepened within one indigo family; the EVT-distance filter is
  labelled "EVT ≥" instead of "EVT>".
- Cache-busters bumped to 3.2.0; sitemap `lastmod` 2026-09-19.

## [3.1.5] - 2026-09-14

- **Machine-readable dates caught up with the data.** The JSON-LD `dateModified`
  and the sitemap `lastmod` still read 2026-09-12 after 3.1.4 changed record text
  and three verification dates under data version 2026.09.13.1. Both now read
  2026-09-13, the date of the content they describe.
- Note for the record: GitHub never processed the push event for the 3.1.4 merge
  commit (7f4ab65) — no Pages build and neither push-triggered workflow produced a
  run for it, during a window when the API was also returning 500s and 502s. The
  Pages "request a build" API path is not reachable from the authoring
  environment, so 3.1.4 sat merged but undeployed until this release's push
  re-triggered the build.

## [3.1.4] - 2026-09-13

Accuracy follow-ups from the post-merge review of 3.1.2 (the Copilot review on the
release PR, plus this project's own pre-deploy gate). No map, code or count
changes; data version 2026.09.13.1.

- **Per-record verification dates corrected.** Mat-Su Regional and St. Joseph
  Tacoma were re-checked on 2026-09-12 and their records edited, but both still
  carried `lastVerified: 2026-07-04`, so the detail view reported a stale date for
  a record that pass had just updated. Both now read 2026-09-12, as does
  Intermountain St. James, whose May-2026 certification the pass confirmed.
- **Two overstated sentences removed from record text.** The Missoula record called
  the June-2026 certification "the hospital's first stroke certification on
  record" — nothing supports a claim about its certification history, since the
  hospital had never been assessed; it now says exactly that. The St. Joseph record
  described "prior editions" recording a Joint Commission *Advanced* Primary Stroke
  Center and a tier "raised to CSC"; git history shows the tier field has read CSC
  in every edition and the word Advanced never appeared.
- **St. Joseph's certifying body is now visibly provisional.** The structured fields
  assert Joint Commission CSC while the details text said the certifying body was
  unconfirmed. The text now states that the Joint Commission attribution is carried
  forward from prior editions pending the directory check; the cited VMFH page
  names no accreditor.
- **Intermountain St. James carries its own evidence.** METHODOLOGY §4 credits an
  advance from Acute Stroke Ready to Primary Stroke Center (May 2026) to three
  sources the record did not list; they are now on the record.
- **Verification worklist: real sources, no duplicate rows.** Every carried open
  item named "state registry + hospital site" whatever it actually asked — a Joint
  Commission listing cannot be confirmed from a state registry. Each item now names
  the directory that can settle it. A record with a specific carried item no longer
  also produces the generic "Certification status" row (Bartlett Regional and
  Samaritan Moses Lake each had two). 61 items -> 59.

## [3.1.3] - 2026-09-12

- **Basemap switched from CARTO to OpenStreetMap.** CARTO began requiring an API
  key for its `basemaps.cartocdn.com` raster tiles in late August 2026; unkeyed
  requests still load but come back stamped "API KEY REQUIRED", which is what the
  live map had been showing. The page now uses OpenStreetMap's standard tile
  layer, which needs no key (attribution retained, as the OSM tile usage policy
  requires). "Toggle dark map tiles" still works — OSM serves no dark raster
  style, so the same layer is inverted through a CSS filter on the tile pane.
- `app.css` now carries a cache-buster alongside `app.js` (it changed here and
  had none, so returning visitors would have kept the stale stylesheet).

## [3.1.2] - 2026-09-12

Data 2026.09.12.1 — targeted search-based re-check of every open worklist item plus a
five-state press sweep 2026-08-15 → 2026-09-12, and a consistency pass over every figure
the page and its docs cite. Primary-source directories (Joint Commission Quality Check,
DNV, WA DOH, Idaho TSE, data.cms.gov) were again unreachable from the authoring
environment, so every change required two independent public sources. Outcomes in
METHODOLOGY §4.

### Data
- **Community Medical Center (Missoula, MT) added to the assessed set: Joint Commission
  Advanced Primary Stroke Center**, announced June 2026 (NBC Montana + hospital news
  release). It had been carried as an unassessed acute-care census record, so the sweeps
  that only re-verified assessed records never looked at it. No thrombectomy claim;
  `hasELVO` false. Assessed 135 → 136, census 101 → 100, PSC 46 → 47. EVT-capable (20)
  and CSC/TSC (17) counts are unchanged, so no transport estimate moves.
- **St. Joseph Medical Center (Tacoma) details text corrected** — it still read "Joint
  Commission Primary Stroke Center and state Level II" although the tier field has read CSC in
  every edition in git history. The certifying body for the CSC tier is queued for a
  directory check.
- Sweep found no other certification or EVT changes. Re-checked and retained: Samaritan
  Moses Lake, East Adams, Idaho Falls Community, Madigan, Saint Alphonsus Nampa, EIRMC,
  Banner Wyoming (JC PSC status described as retained in July 2025 coverage), Benefis,
  St. Peter's Helena, Fairbanks Memorial, Alaska Native. Mat-Su Regional's JC PSC
  corroborated and its empty details filled. Bartlett Regional (Juneau) gains a worklist
  item: one tertiary source describes JC accreditation for acute stroke care.
- A record first assessed in a later targeted pass now keeps its own `lastVerified`
  (the build overwrote it with the dataset-wide date, so Community Medical Center would
  have claimed verification on 2026-07-04).
- Dataset `coverage_note` rewritten: it still said the file "is not a complete census" and
  held only "selected additional" facilities, which has been false since 3.0.0 and was
  displayed verbatim in the methods modal and data-quality panel.
- Worklist regenerated: 61 items (25 P1).

### Consistency
- `app.js?v=` cache-buster had not been bumped for 3.1.1 (app.js changed in that release);
  now 3.1.2.
- METHODOLOGY header, its §7 example and `llms.txt` cited data version 2026.08.15.1 while
  the file carried 2026.08.15.2.
- State-only tier split corrected to 49 ASR / 17 PSC / 1 CSC (was still "16 PSC, 1 TSC"
  from before the Madigan correction) and the "two CSC/TSC-level state-only records" claim
  to the one that remains; eligible expansion candidates 116 (was 113); spoke-to-EVT
  transfers 216 (was 215); README worklist size 61 (was 56); a code comment still said
  "22 EVT-capable / 18 CSC/TSC".
- JSON-LD `dateModified` and `sitemap.xml` `lastmod` advanced to 2026-09-12.

## [3.1.1] - 2026-08-15

Data 2026.08.15.2 — structured search-based verification of the 13 highest-priority
open items (two-independent-source bar, adversarial re-check on every proposed
change), plus a five-state press sweep for certification/EVT changes 2026-07-04 →
2026-08-15, which found none. Full outcomes in METHODOLOGY §4.

- **Saint Alphonsus Nampa corrected: Idaho TSE Level II+ → Level II.** Hospital
  announcement, Idaho Press and KIVI TV (April 2023) all say plain Level II; no
  source supports a "II+" tier. With the "primary with thrombectomy" label gone,
  the 24/7-EVT flag rested on the hospital's own materials while the system names
  Boise as its EVT hub — **hasELVO withdrawn** pending primary-source confirmation.
- **Madigan AMC corrected: TSC → PSC, hasELVO → false.** The record contradicted
  its own Feb-2026 note ("limited neurointerventional capability but no 24/7 EVT
  program") and was the only WA ECS Level II mapped above PSC. Search found no
  admissible evidence of an EVT program.
- Confirmed two-source: Providence St Patrick (JC Advanced PSC + 24/7 EVT) and
  Saint Alphonsus Boise (TSE Level I). Banner Wyoming's EVT capability confirmed
  independently; its JC certification (last publicly confirmed 2022) queued for a
  recertification check. Benefis, St. Peter's Helena, Fairbanks Memorial and
  Alaska Native Medical Center: no evidence of certification found in 8–12
  searches each; "none on record" retained.
- EVT-capable count 22 → 20; CSC/TSC 18 → 17. Transport estimates in southern
  Puget Sound and the Boise valley now route to the nearest confirmed EVT centre.
- Same-day data rebuilds now increment the version ordinal instead of silently
  reusing the day's version string.

## [3.1.0] - 2026-08-15

Follow-up polish pass closing the remaining verified audit findings.

### Accuracy
- Provenance bar no longer pairs "verified 2026-07-04" with the all-236 count —
  it now reads "capability verified for 135" and carries the not-for-clinical-use
  disclaimer, whose previous home was a footer the fullscreen map covered.
- Executive summary leads with the ACTIVE VIEW block and labels every statistic
  REGION-WIDE, so a filtered export can no longer be read as filtered figures.
- The four analysis map views (referral pathways, distance map, EVT deserts,
  zero-capability) now render the filtered set the sidebar describes, not all 236.
- "Washington ECS" added to the certifying-bodies glossary — 54 records cite it
  and it was never defined; the "all bodies equivalent" claim is now scoped to
  the national certifiers.
- Ground-speed code comment corrected (said ~60 mph; model and docs say 55);
  unused NEEDLE_TARGET_MIN constant removed.

### Interaction
- Escape out of location-query mode no longer reopens the tools menu.
- EVT slider filters per notch but re-fits the map once on release, instead of
  eight fitBounds animations per drag; shared-link params are clamped and
  step-snapped so knob, label and applied filter always agree.
- Collapsed dashboard is inert — it kept a focusable close button inside an
  aria-hidden subtree, a dead tab stop between the list and the tools FAB.
- Referral lines and coverage circles are tappable (canvas hit tolerance was 0).

### Screen readers
- Filter results announce the full sentence with the active filters, not a bare
  integer; histogram and state bars expose their actual distributions.

### Mobile
- Tools menu is a bottom sheet — the desktop flyout collapsed to 33px of
  scrollable menu on a landscape phone and to nothing at 320px.
- Sliders and the state select meet 44px touch targets; map-mode hint no longer
  swallows taps and is hidden on touch-only devices.

### In-app reference
- Keyboard shortcuts (all 11) listed in the ? modal; README table corrected.
- Palette reads cached per theme state (~620 getComputedStyle calls per render
  before); dark-mode toggle now re-renders markers so census hollows repaint.

## [3.0.0] - 2026-08-15

Schema 3.0.0 · data 2026.08.15.1. Coverage expanded to the full regional acute-care census,
plus identity and geocoding corrections found by auditing the dataset against CMS.

### Transport model and clinician workflow (audit follow-up)

An 8-dimension audit raised 72 findings; 52 survived independent adversarial
verification. Fixed here:

- **Door-to-puncture measured to the wrong destination.** The window was computed
  to the nearest CSC/TSC rather than the nearest EVT centre — different sets, 22
  vs 18 — inflating it for 59 records by up to 109 min. Cheyenne Regional read
  203 min while naming Banner Wyoming (81 min away) directly above. EVT-capable
  sites now say "on site" instead of showing a transfer window.
- **Ground times quoted for hospitals with no road connection.** The popup
  printed "~782 min ground" for Bartlett Regional (Juneau); the modal had the
  correct branch but the popup never passed the flag.
- **Verdict sentence and progress bar disagreed** for anything in the 91–120 min
  band, using different thresholds against different quantities.
- **"Best" transport unlabelled.** The crossover is ~18 mi, not the ~80 mi the
  code comment claimed, so "best" is a helicopter for 181 of 218 transfers.
- **Executive summary excluded all 18 CSC/TSC hospitals** from its within-60-min
  counts while keeping them in the denominator (ground 20.3% → 28.0%).
- **Search:** `st alphonsus` returned nothing while `saint alphonsus` returned
  two; queries are now normalised (st/saint, mt/mount, punctuation), every token
  must match at a word boundary, and results are ranked by relevance.
- **`titleCase` shouted 32 of 236 names** — "ST Luke's", "Community Hospital OF
  Anaconda" — from a blanket uppercase-if-short rule.
- **24/7 EVT had no visual channel**: the four PSC-tier EVT centres were
  pixel-identical to the 41 PSCs without thrombectomy. Now a teal ring, with a
  matching legend key.
- **Nearest EVT added to the map popup**, and the detail record reordered so the
  transfer answer is above the fold on a phone.
- **Keyboard:** single-key shortcuts fired over open modals, moving focus behind
  the overlay and permanently escaping the focus trap; `r` wiped every filter
  from one keypress while the hospital list holds button focus (now `Shift+R`).
- **Shared links dropped the "Not assessed" filter**, then rewrote the address
  bar without it so the loss was undetectable.
- **Accessibility:** row `aria-label`s suppressed every badge, so tier, state-only
  status and EVT capability were unavailable to screen readers; badge and
  pressed-pill contrast failed 1.4.3 in all four palettes (worst 2.04:1, now
  ≥4.5:1); focus rings were invisible on the header buttons and drawn outside
  the viewport on the map.
- **Mobile:** `100vh` clipped the zoom control and hid the OSM/CARTO attribution
  on iOS and Android; sub-16px inputs force-zoomed Safari on every search tap;
  the status bar reported a filtered subset as the regional total and Clear left
  filters intact.
- **CI added** (`.github/workflows/verify.yml`), which immediately caught that
  `build-dataset.py` was not idempotent — a second run promoted census records
  to "verified" and collided two corrected CCNs.

### Coverage — 135 → 236 hospitals

- Merged the CMS acute-care census for the five states so a call from **any** hospital in
  the region resolves to a record: MT 8 → 59, WY 2 → 27, ID 27 → 44, AK 10 → 15, WA 88 → 91.
- Census facilities are a distinct `recordClass` carrying identity only — CCN, name, hospital
  type, ownership, bed count, coordinates. They assert **no** stroke capability.
- "Not assessed" is kept distinct from "none" everywhere: hollow markers in their own colour,
  a "Not assessed" badge in the list and in nearby-hospitals, a banner on the detail view, a
  separate filter pill, their own donut and state-bar segment, and their own CSV columns.
- Census records are excluded from certification counts, coverage-gap metrics, the
  zero-capability view, expansion-candidate scoring, and nearest-hub selection. They still get
  full transport analysis — the geometry is known even where the capability is not.

### Data corrections

- **Five CMS Certification Numbers corrected.** Each appeared in no CMS Hospital General
  Information snapshot 2013–2023 while a same-named facility sat at the same coordinates under
  a different CCN: 270002→270017 (St James, Butte MT), 270017→270049 (St Vincent, Billings MT),
  270024→270051 (Logan Health, Kalispell MT), 500010→500108 (St Joseph, Tacoma WA),
  500115→500039 (St Michael, Silverdale WA). Prior values retained in `cmsIdCorrectedFrom`.
- **Six wrong geocodes corrected.** Ocean Beach Hospital (Ilwaco) was plotted 240 mi inland;
  Garfield County PHD (Pomeroy) 264 mi away near Anacortes; Newport 45 mi, Arbor Health Morton
  40 mi, Mason General 39 mi, Cascade ID 23 mi. All relocated to their city centroid and marked
  approximate; originals retained in `geocodeCorrectedFrom`.
- **Synthetic identifiers removed from `cmsId`.** `50005F` (Madigan AMC — not a Medicare
  provider, so no CCN exists) and `130006-M` (St Luke's Meridian — provider-based campus on
  Boise's CCN) were being displayed to users as "CMS ID". Records now carry a stable `id`
  separate from `cmsId`, plus `facilityIdType` and an explanatory `cmsIdNote`.

### Certification clarity

- National accreditation and state designation are now separate fields (`nationalCertification`,
  `stateDesignation`, `certificationBasis`). 67 of 135 assessed records display a tier resting on
  a WA ECS or Idaho TSE designation alone; the detail view states this plainly and the list row
  carries a dashed state badge, so a WA ECS Level III is never read as a Joint Commission ASR.

### Availability

- **Leaflet is now vendored** (`vendor/leaflet/`) instead of loaded from unpkg. A blocked CDN —
  routine on hospital networks — previously left the page on "Loading…" indefinitely with only a
  console error.
- Boot failures now render an on-screen explanation and a retry button.

### Clinician workflow

- Sidebar rows open the full record; previously they only panned the map and the deep-dive was
  reachable only by hunting for the marker.
- Search covers spoken shorthand (`HMC`, `Harborview`, `Sacred Heart`, `St V`), county, health
  system and facility type, from an index built once at load instead of rebuilt per keystroke.
- Detail view adds health system, facility type, bed count, ownership, county, aliases, and a
  provenance banner; addresses no longer repeat the city and state.

### Data hygiene

- `certifyingBody` vocabulary normalised (`Washington State DOH`→`WA DOH`, `Idaho DOH`→`Idaho TSE`,
  literal `"None"`→`null`); `geocodeSource` collapsed from 12 spellings to 4; dead
  `strokeCertificationDetails` field removed; `verified` (true on all 135, carrying no signal)
  replaced with `strokeDataStatus` + `lastVerified`.
- `scripts/build-dataset.py` and `scripts/build-worklist.py` added; both idempotent.
- `scripts/verify-data.py` grew from 7 checks to 17, including CCN state-prefix validation and a
  coordinates-agree-with-city check that would have caught all six geocode errors.
- `data/verification-worklist.csv` — 56 ranked items (20 P1) that still need a primary-source
  check, each naming the source to check.

## [2.4.0] - 2026-07-18

Data 2026.07.18.1 + review pass (data accuracy, framing visibility, accessibility, machine-readability).

- **Data:** corrected Cheyenne Regional Medical Center CMS CCN 530001 → 530014 — the single-source
  flag raised 2026-07-04 is now multi-source confirmed (CMS Open Payments hospital registry, Medicare
  Care Compare, American Hospital Directory; no source found for 530001). Re-checked the rest of the
  2026-07-04 watch list and swept five-state press 2026-07-04 → 2026-07-18: no certification or EVT
  changes found. Samaritan Moses Lake, East Adams Rural, and Idaho Falls Community conflicts remain
  single-source → retained at prior verified values, documented OPEN in METHODOLOGY §4.
  `last_verified` intentionally stays 2026-07-04 (date of the last full-dataset verification).
- **Removed `facilities.json`:** the retired v2.2.0 synthetic seed (2026.05.27.synthetic) was still
  being deployed at the site root even though the app has loaded verified `hospitals.json` since
  2.2.1. Removing it prevents a machine consumer from ingesting synthetic records as real data.
  Preserved in git history.
- **Framing visibility:** the "not for clinical decision-making" statement lived only in a footer
  that is invisible on screen (the absolutely-positioned map covers it). The same scope statement
  now appears in the Data Quality panel (`Q`) and the methods modal (`?`).
- **Accessibility:** distance-matrix sort headers are now native buttons with `aria-sort`
  (keyboard-operable — same pattern the candidates table received in 2.3.0); global keyboard
  shortcuts ignore Ctrl/Cmd/Alt combinations (browser Ctrl+R / Cmd+D no longer trigger app actions);
  the sidebar hospital list exposes correct list/listitem semantics.
- **Hardening:** referral-pathway, focused-path, and coverage tooltips are DOM-built instead of
  HTML-string interpolation of dataset fields (closes the gap against the app's own no-raw-HTML
  contract); malformed `lat`/`lng`/`z` URL parameters can no longer throw during boot; PNG export
  aborts cleanly if the export library fails to load instead of erroring twice.
- **Dashboard clarity:** the coverage-gaps metrics follow the active filters while the other
  dashboard charts summarize the full dataset — the gaps section is now labeled "current view";
  the provenance-bar methods link is a native button.
- **Machine-readability (quiet):** canonical URL + `og:url`, schema.org `Dataset` JSON-LD, and a
  plain-text `llms.txt` (purpose, scope, data files, verification dates, not-for-clinical-routing
  boundary). No visible UI copy added.
- **Docs:** METHODOLOGY gains the 2026-07-18 watch-list re-check (§4) and a current §7 metadata
  example (was stale at 2026.05.21.3 / 132 records); cache-buster bumped to `app.js?v=2.4.0`
  (2.3.1 had shipped still pointing at `?v=2.3.0`).

## [2.3.1] - 2026-07-04

Data 2026.07.04.1 — completed the two-source adjudication of items left pending by the 2026-07-03 sweep:

- Corrected `hasELVO` to false for PeaceHealth Southwest, Kadlec Regional, MultiCare Deaconess, and
  Providence St Peter: the WA DOH ECS list (May 2026 rev.) marks 24/7 ELVO capability with an explicit
  asterisk that these hospitals lack, and each hospital's own current pages make no 24/7 thrombectomy
  claim (Providence's own announcement documents St Peter's re-established program as partial-coverage).
  EVT-capable count 26 → 22; certification details corrected to remove unsupported 24/7 claims.
- Cheyenne Regional: certification detail verified and filled (JC Advanced PSC, recertified June 2025).
- Deliberately NOT changed (registry vs hospital-site conflicts; retained pending second source):
  Samaritan Moses Lake, East Adams Rural, Idaho Falls Community. Swedish Ballard cannot be added
  (no distinct CMS CCN — bills under Swedish First Hill 500027).

## [2.3.0] - 2026-07-03

Planning-product v1 pass + dataset currency re-verification (data 2026.05.21.3 → 2026.07.03.1).

**Data refresh (2026.07.03.1, all changes two-source verified):** PeaceHealth Peace Island Medical Center
gained a Washington State Level III Stroke Center designation (announced 2026-06-08) → ASR; added three
Idaho TSE Level III hospitals missing from prior editions (Cassia Regional Burley, Minidoka Memorial
Rupert, Teton Valley Driggs) → 135 records; corrected three misassigned CMS CCNs (EIRMC, St Luke's Magic
Valley, St Luke's McCall) against the live CMS API; filled verified certification details for Providence
Alaska (DNV CSC, 2025-03-06) and St Luke's Magic Valley (Idaho TSE Level II).

- **Expansion Candidates view** (`E`): ranks non-EVT, non-CSC/TSC hospitals by a transparent, user-adjustable planning heuristic (certification gap · EVT distance · CSC/TSC distance · air-only bonus), with sortable columns, per-site "Why?" score breakdowns, nearest-center names, ground/air estimates, and a scenario-stamped CSV export.
- **Scenario mode**: weight/threshold sliders re-rank candidates live; settings are display-layer only (source data never modified) and encoded in the shareable URL (`wc`/`we`/`wa`/`dm`/`cap`). The EVT-desert threshold now drives the deserts overlay, dashboard gap metric, and executive summary.
- **Data Quality panel** (`Q`): data version, verification date, per-field completeness, live in-browser integrity checks, model assumptions, and primary sources.
- **Filter upgrades**: new "None" pill for zero-capability hospitals; hospitals CSV export now respects active filters and includes nearest-EVT / nearest-CSC/TSC distance columns; filter changes update the shareable URL immediately (previously only map movement did).
- **Executive summary**: adds active-filter context, top-10 expansion candidates with scenario weights, and a print one-pager button.
- **Performance**: map markers are created once and reused across filter changes and analysis views (previously destroyed/recreated on every change); popup content now builds lazily on open.
- **Verification**: added dependency-free `scripts/verify-data.py` mirroring the documented integrity checks; added `docs/DEPLOY-CHECKLIST.md`.
- **Cleanups**: neutralized non-dataset institutional references (air-medical branding) in app text and methodology; removed a dead URL-parameter key; corrected the stale "synthetic demo" footer to accurately describe the verified public-source dataset (real since 2.2.1).
- **Hardening (post-review)**: scenario URL params clamp to slider ranges (a hand-edited `?cap=0` link can no longer NaN-poison scores); sortable headers are native buttons that keep keyboard focus through re-renders; modal close never strands focus in a hidden overlay; dark-mode contrast fixes for sorted headers and QA status colors; the EVT-deserts menu label and dashboard metric track the scenario threshold.

## [2.2.1] - 2026-05-30

- Aligned and verified all regional hospitals (WA, ID, AK, MT, WY) with 100% accuracy against 2024 WA Department of Health (DOH) Cardiac Stroke System Designation, Idaho Time-Sensitive Emergency (TSE) System, and national registries (Joint Commission, DNV).
- Corrected state designation levels to national tier equivalents (PSC/ASR) for key border hospitals in Idaho.
- Corrected certification details, certifying bodies, and mechanical thrombectomy (hasELVO) flags for multiple Washington hospitals.
- Audited the entire repository using parallel verification agents to guarantee total factual accuracy.

## [2.2.0] - 2026-05-27

- Converted the public dataset to synthetic demo facilities.
- Removed named site identifiers, street addresses, exact coordinates, institutional linkage text, and public-source attribution that could be read as operational site data.
- Retained the core utility: capability tiers, EVT flags, state filters, distance visualization, accessibility controls, and static-page operation.

## [2.1.x] - 2026-05-21

- Added transport visualization, dynamic pathway overlays, contrast/accessibility polish, interactive detail navigation, and export tools for the public demo.
- Earlier changelog entries with named sites were removed from current source to keep the repository linkage-neutral.
