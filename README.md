# T.D. Arjun

**Registered architect turned automation engineer.** I build **Relievo**: an AI agent that works *inside* Revit,
AutoCAD, Rhino and Tekla, plus the harness that lets it touch a live project model without breaking it.

Four years of BIM on real projects — interiors and joinery in India, GFRC façades in Saudi Arabia (Jawharat Riyadh Mall,
Saudi Entertainment Ventures), the GRC façade of Wynn Al Marjan Island in the UAE — and over two of them spent automating it with Dynamo, pyRevit and the Revit API.
Relievo is my own Revit automation project: I built it for my office, and my colleagues use it to produce drawings
faster and with fewer mistakes.

<!-- HERO GIF: agent builds a shop-drawing sheet in Revit from an empty sheet, 12 s, anonymised model -->

| | |
|---:|---|
| **4 years** | of BIM on real projects in India, Saudi Arabia and the UAE · 2+ of them automating it |
| **LOD 400–500** | fabrication models: GRC / GFRC panels, brackets, embeds, sockets — modelled, parameter-filled and drawn by code |
| **1,377** | agent tools: AutoCAD 478 · Revit 431 · Tekla 245 · Rhino 223 |
| **≈ 11,000** | commits (closed source; they're the green squares below) |
| **43,909** | tool calls through my own tools on live and test models |
| **2,700+** | automation scripts run on real Revit / AutoCAD project models |
| **14** | outside users since October · 26,782 field-data rows |
| **6,365** | code files across the products, 2,330 of them tests; 4,959 files each declare their one job |

---

## What I automate

| Workflow | What it does |
|---|---|
| **Shop-drawing sheet sets from the model** | views, sections, locked 3D details, dimensions on real faces, labels, title blocks and revision clouds — checked side by side against the client's PDF / CAD until they match |
| **LOD 400–500 parameter filling** | a client's shared-parameter standard bound to every family and filled from Excel on hundreds of panels and brackets in one run; families renamed to the naming standard, with an audit trail |
| **7D asset data** | classification codes, element and activity IDs and BIM tags written to every panel and bracket for the client's asset register; IMBUE pushes asset IDs, type data, MEP systems and room inheritance in one undo (in testing) |
| **Clash and clearance without moving anything** | elements checked against linked models, CSV / HTML reports, clearance cutters, and a before / after fingerprint proving nothing moved |
| **Parametric fabrication families by API** | brackets that stretch to the structure face, embeds and sockets, inclined panel families with dozens of types |
| **True-shape façade drawings** | inclined panels straightened into elevations, details and production sheets across Revit and AutoCAD |
| **Drawing-set control** | revision tables filled, rules checked and sheets captured across whole folders of drawings |

## How Relievo fits together

```mermaid
flowchart LR
  subgraph Hosts["Host apps"]
    RV[Revit 2022, 2024–2027]
    AC[AutoCAD 2021–2027]
    RH[Rhino 8 + Grasshopper]
    TK[Tekla Structures]
  end
  subgraph AddIns["In-host add-ins"]
    A1["preview, then one undo per change<br/>crash guard · dialog watch"]
  end
  subgraph Platform["Relievo MCP Platform"]
    P1["sign-in · licence · chat · script rules<br/>library · cross-app data transfer"]
    AG["Relievo Agent<br/>ask loop · procedures · lessons"]
  end
  LLM[(AI model)]
  subgraph Remote["Relievo Remote"]
    PH[Android app] --- HUB[Laptop Hub] --- EN[Rust engine]
  end
  subgraph Learn["Learning loop"]
    FD[(field data)] --> EV[EVOLVE: rank failures] --> AM[ActionMiner: missing tools]
  end
  Hosts <--> AddIns <--> Platform <--> LLM
  HUB <--> Platform
  Platform --> FD
  AM -.-> Platform
```

## Products

Each has its own page: [Revit](https://github.com/arjun558064-cpu/relievo-revit) ·
[AutoCAD](https://github.com/arjun558064-cpu/relievo-autocad) · [Rhino](https://github.com/arjun558064-cpu/relievo-rhino) ·
[Tekla](https://github.com/arjun558064-cpu/relievo-tekla) · [Remote](https://github.com/arjun558064-cpu/relievo-remote-app)

| Product | What it does | Status |
|---|---|---|
| **Relievo Revit** | a shop-drawing engine that plans a sheet around what it must hold, builds it, checks it against sheet rules and learns an existing sheet's layout as a reusable recipe · fabrication families by command (L-brackets, GRC panels, sockets, panels along curves, assembly views) · dimensions on real faces, tags, schedules, parameters, clash and gap checks in mm · a self-test that runs every tool in a throw-away model | **shipped** · 1.0.3 live, Revit 2022 and 2024–2027 |
| **Relievo AutoCAD** | headless batch across folders of drawings · revision tables · block attributes to Excel and back · drawing checks and comparison with a CSV report · reads closed drawings · saved scripts that re-run with no AI | **shipped** · 1.0.1 live |
| **Relievo Rhino** | modelling, Grasshopper definitions and components, a personal tool library users grow by chatting | **shipped** · 1.9.18 live |
| **Relievo Tekla** | STAAD models built into Tekla, rebar, connections, concrete and loads, numbering, drawings, IFC export, preview-then-apply member placement | **beta** |
| **Relievo MCP Platform** | one core all four apps run on: auth, licence, chat, script rules, library, data transfer between apps | **shipped** inside every installer |
| **Relievo Agent** | one agent loop shared by all four apps: procedures, resumable runs, lessons, action mining | built · live proof pending |
| **Relievo Remote** | phone ↔ laptop: live screen with touch and the agent's chat today; next build adds opening Revit from the phone, before / after stills, notices when a dialog blocks a job, phone tools | running on my devices |
| **CONFLUX** | Rhino → Revit: opens 13,000-object `.3dm` façade and steel models and rebuilds them as Revit families and exact solids (B-rep encoding, arc recovery, curved GRC builder) | used on live façade / steel models |
| **Relievo desktop + geometry** | standalone 3D app (Stride), GENIX parametric node engine, exact B-rep through OpenCASCADE, panel type system, CGAL geometry referee | R&D |
| **Licence server + site** | download site, signed licence keys, machine binding, release pipeline | live |

<details>
<summary><b>What the shared platform does for every app</b></summary>

| Block | What it does |
|---|---|
| **Antzy planner** | decides when an ask is a multi-step job, shows a plan card, runs the steps in order — each one only after the step above passed its check |
| **Task door** | sizes every changing call before it runs (what it will add, change or remove), gives it a risk level, and asks when a saved script changed since it was read |
| **Link** | live changes between apps on one PC: changesets kept on disk in order, landed as one undo, all or nothing, every write read back |
| **Revivo** | a one-press doctor for each app: add-in, licence, versions, Windows' "downloaded" mark, the AI's config — and the fixes |
| **Crash cards** | a crash is shown at the next start; a script that crashed the host cannot run again until you say Got it |
| **Backups and Teach** | Revit copies the open model before any big call; Teach turns what you did in Revit into steps it can run again |
| **Headless batch** | AutoCAD runs a whole folder through several background AutoCADs, every check first |
| **No-clash gate** | in Rhino, a geometry call that would create a clash is held or rolled back |
| **Voice** | a local voice worker with words you teach it |
| **Account** | encrypted sign-in, Ed25519-signed licences, a server switch that can turn off a broken feature for everyone |
</details>

<details>
<summary><b>The Revit tool suite on Live Link (14 tools, built and tested, live trials running)</b></summary>

One Revit add-in, driven from Relievo panels — no ribbon clutter inside Revit.

| Tool | Job |
|---|---|
| **TRUE-SHAPE / SHEETZO** | inclined façade panels → true-shape views, sections, dimensions and sheets |
| **CRUX** | clash runs with filters, view templates and BCF in both directions |
| **FALX** | finds views on no sheet and prunes them safely (dry run first) |
| **FORAMEN** | service openings through floors and walls, horizontal and vertical, per-void rules |
| **IMBUE** | 7D data push: asset IDs, type writes, MEP systems, room inheritance, standards packs |
| **STRATA** | workset census and clean-up |
| **TETHER** | elements that lost their host: orphans and drifted instances, mark or re-host |
| **LUCIDA** | traces the linework a view actually shows |
| **SIPHON** | pulls a whole model's data out for analysis and the type system |
| **ARCA** | parametric casework and joinery where the shop controls every rule and formula |
| **VELUM · LUMEN · TENON** | room finishes · missing interior elevations · joinery cut lists |
| **TALLY · DECREE · CONCORD** | UAE-shaped BOQ by trade · Dubai Municipality and Civil Defence checks · declared vs actual finishes |
</details>

<details>
<summary><b>Harness engineering: what keeps an agent safe on a live model</b></summary>

**Inside each host app**
- every write is previewed, runs in one transaction and is one undo
- a crash guard reads a script's compiled code before it runs and refuses whole-model scans that would kill Revit
- an in-flight journal records each risky call before it starts, so a crash leaves evidence of what caused it
- busy / modal-dialog detection: the agent is told which dialog is blocking it instead of hanging
- document identity: two open models with the same title are refused, never guessed

**Learning from real use**
- a lesson is written when a step fails and then works, and is read before similar work (1,453 so far)
- EVOLVE groups every field failure into fingerprints (854 so far), ranks them by real users affected and tracks each one daily
- ActionMiner finds jobs people repeat (→ one-click tools) and requests no tool could do (→ the backlog)
- 257 saved tools re-run with zero AI tokens

**How I build it (my own dev harness)**
- runtime hooks that refuse destructive commands, and refuse a commit that wasn't built and tested after the last edit
- mutation "red-proof": every fix must have a test that fails when the fix is undone
- an ownership register checked by tests: one capability per file, no job with two owners
- one source tree builds Revit 2022 and 2024–2027 (.NET Framework 4.8 · .NET 8 · .NET 10)
- headless WPF tests that render real pixels and measure contrast across every theme
- self-hosted CI runners
- POLLEX: a desktop-control engine that reads the screen as words (UI Automation) instead of screenshots
</details>

<details>
<summary><b>Production work it was used on</b></summary>

- **Wynn Al Marjan Island — GRC façade, model to factory:** found why every true-shape panel elevation was wrong
  (panels raked 9.99°, all 169 elevations 10° off the face) and ran the production as one AI workflow: a GRC panel
  factory from CAD, true-shape views, the panel-type sheet set (after a model change, 100 cells re-dimensioned in
  41 minutes), the fascia panel schedule, and Revit sections exported into the AutoCAD production drawings.
- **H2 GRC Columns (91002) — fabrication data:** 72 shared parameters on 968 elements — 69,696 values written in
  17 seconds of Revit run time, 0 failures, and a 74-column schedule 3 minutes after starting.
- **H2 GRC Canopy (91001) and D1 All-Day-Dining, Revit 2022:** sheet sets built from the model until each sheet matched
  the client's PDF / CAD; 74 shared parameters filled from Excel on 625 elements; 465 brackets clash-checked against the
  linked models and stretched flush with zero elements moved; parametric bracket and socket families.
- **Steel vault and façade models:** large Rhino models brought into Revit through CONFLUX.
- **What outside users did with it:** levels and grids copied from linked models, base-point elevation changes without
  moving geometry, NWC export level fixes, revision tables filled across folders of drawings, STAAD models into Tekla.
</details>

<details>
<summary><b>Career: India → Saudi Arabia → UAE</b></summary>

- **India (2023–2024):** interior and architectural BIM, joinery production drawings, parametric families and Dynamo workflows that cut repetitive modelling.
- **Saudi Arabia (2025):** GFRC shop and fabrication drawings for a major mall and entertainment venues; parametric GRC panel families; Dynamo that places façade panels from coordinates, calculates panels and generates curved façades; Navisworks clash detection.
- **UAE (Oct 2025 –):** LOD 400–500 GRC façade models, shop, production and IFC deliverables for the factory, automated with the Revit API.

A few of the tools that grew out of it:

- **pyRevit, ≈ 76,000 lines of product Python plus ≈ 81,000 lines of tests:** NexRe (rule-based bulk renamer with
  conflict check and audit trail), TypeForge (family types from Excel and back, with a diff before writing), Titan Tag
  Engine (auto-tagging), Vernier (reference-based dimensioning)
- **C# Revit add-ins:** Solidus (solid twin of a model), Stylus, GlyphNote, NexaAddins (2023–2027, MSI), TypeForge,
  Prism, Vernier
- **Dynamo (16 graphs of my own):** AutoDimension (every room's walls, with Python nodes), dimensions between reference
  planes, bulk sheet renaming, coordinates to parameters, curtain panels calculated and placed from coordinates,
  parametric façades, Rhino geometry to DirectShape, CAD lines to Revit
- **Research:** 8,000 AEC tasks rated against Dubai regulations (DM, DCD, DEWA, DBC 2021) to decide what to automate next;
  PARKFIT, a parking-layout engine built on the Dubai Building Code
</details>

**Stack** · C# / .NET · Revit API · AutoCAD .NET · RhinoCommon / Grasshopper · Tekla Open API · Python / pyRevit ·
Dynamo · WPF · Rust · Kotlin · OpenCASCADE · CGAL · MCP · Supabase / Postgres

---

Relievo is closed source. If you're hiring, I'll walk you through the code on a call.
[LinkedIn](https://linkedin.com/in/CONTACTARJUNBIMARCHITECT) · [Relievo](https://relievo-site.relievo.workers.dev/)
