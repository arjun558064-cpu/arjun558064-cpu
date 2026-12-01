# T.D. Arjun

**Registered architect turned automation engineer.** I build **Relievo**: an AI agent that works *inside* Revit,
AutoCAD, Rhino and Tekla, plus the harness that lets it touch a live project model without breaking it.

I've been automating BIM for over two years: a year in Saudi Arabia, then Dubai, with Dynamo graphs, pyRevit tools
and Revit API add-ins on real façade, interior and fabrication projects. In June 2026 I started turning all of it into
one product. Built solo.

<!-- HERO GIF: agent builds a shop-drawing sheet in Revit from an empty sheet, 12 s, anonymised model -->

| | |
|---:|---|
| **2+ years** | of BIM automation in Saudi Arabia and the UAE: Dynamo, pyRevit, Revit API |
| **1,377** | agent tools: AutoCAD 478 · Revit 431 · Tekla 245 · Rhino 223 |
| **≈ 11,000** | commits since June 2026 (closed source; they're the green squares below) |
| **43,909** | tool calls through my own tools on live and test models |
| **2,700+** | automation scripts run on real Revit / AutoCAD project models |
| **14** | outside users since October · 27,782 field-data rows |
| **6,365** | code files across the products, 2,330 of them tests; 4,959 files each declare their one job |

---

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
| **Relievo Revit** | sheets, views, sections, locked 3D details, dimensions on real faces, tags, schedules, shared parameters, families, clash checks, exports, revision clouds | **shipped** · 1.0.3 live, Revit 2022 and 2024–2027 |
| **Relievo AutoCAD** | drawing edits, layers, blocks, revision tables across a whole folder, drawing-rule checks, LISP / C# runs, saved scripts that re-run with no AI | **shipped** · 1.0.1 live |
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

- **Integrated-resort GRC façade, UAE:** 685+ Revit API scripts on the project model and GRC families; found why every
  true-shape panel elevation was wrong (panels raked 9.99°, all 169 elevations 10° off the face) and rebuilt them; a
  46-type inclined GRC family; ≈ 4,000 AutoCAD operations checking the production drawing set.
- **GRC canopy packages, Revit 2022 (3 freelance projects):** sheet sets built from the model until each sheet matched
  the client's PDF / CAD; 74 shared parameters filled from Excel on 625 elements; 465 brackets clash-checked against the
  linked models and stretched flush with zero elements moved; parametric bracket and socket families.
- **Steel vault and façade models:** large Rhino models brought into Revit through CONFLUX.
- **What outside users did with it:** levels and grids copied from linked models, base-point elevation changes without
  moving geometry, NWC export level fixes, revision tables filled across folders of drawings, STAAD models into Tekla.
</details>

<details>
<summary><b>Two years of BIM automation before Relievo: Saudi Arabia → Dubai</b></summary>

Dynamo, pyRevit and Revit API work on live projects in Saudi Arabia and the UAE. A few of the tools that grew out of it:

- **pyRevit, ≈ 105,000 lines of Python:** Nexa (NexRe naming engine, TypeForge v4), TypeForge (family types from
  Excel), TitanTag (auto-tagging), Vernier (measuring), a Revit MCP server
- **C# Revit add-ins:** Solidus (solid twin of a model), Stylus, GlyphNote, NexaAddins (2023–2027, MSI), TypeForge,
  Prism, Vernier
- **Dynamo:** auto-dimensioning, PDF / DWG / NWC export manager, bulk sheet renaming, curtain panels from coordinates,
  CAD lines to Revit, parametric façades
- **Research:** 8,000 AEC tasks rated against Dubai regulations (DM, DCD, DEWA, DBC 2021) to decide what to automate next;
  PARKFIT, a parking-layout engine built on the Dubai Building Code
</details>

**Stack** · C# / .NET · Revit API · AutoCAD .NET · RhinoCommon / Grasshopper · Tekla Open API · Python / pyRevit ·
Dynamo · WPF · Rust · Kotlin · OpenCASCADE · CGAL · MCP · Supabase / Postgres

---

Relievo is closed source. If you're hiring, I'll walk you through the code on a call.
[LinkedIn](https://linkedin.com/in/CONTACTARJUNBIMARCHITECT) · [Relievo](https://relievo-site.relievo.workers.dev/)
