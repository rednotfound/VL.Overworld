# CLAUDE.md

Guidance for Claude Code (claude.ai/code) working in this repository.

## Start here

Read this section, then `docs/CURRICULUM.md`, then `D:\2026_Projects\vl-mapsui\docs\RULES.md`.
**Before writing or editing a chapter, read `docs/PATCH-GRAMMAR.md`** — the shared canvas grammar
and every patch-engineering fact Act I paid for.

**Renamed from VL.Cartography to VL.Overworld on 2026-08-22** (the third correction made the old
name wrong: a course that no longer starts with maps cannot be called cartography). The rename is
complete — folder, repo, nuspec, memory junction — and the smoke test passed the same day.

**The memory directory for this project is a junction onto the shared one**, which lives in
vl-nettopologysuite's project folder (`~\.claude\projects\D--2026-Projects-vl-nettopologysuite\memory`;
until 2026-10-18 it was vvvv-gis's, retired). vl-mapsui and vl-geojson are junctions onto the same
files, so everything learned in any of the four repositories is already loaded. Keep it that way. Do not write a second copy of something a
repository already records: a memory that drifts out of date is worse than no memory, and this
family has been bitten by exactly that (a memory saying "Mapsui is blocked" survived months after
VL.Mapsui was working, and cost a round of wrong reasoning before anyone checked).

### 2026-11-15 — reprojection unblocked: Tutorial 3.2, and a fourth library

VL.PROJ (`D:\2026_Projects\vl-proj`, `Reproject` and `CRS`, on nuget.org since 2026-11-14) closed
gap rank 2, the one Help.xml and CURRICULUM had been holding chapter 3's second slot for. **`Tutorial
3.2 Whose metres are these`** is that lesson: 44 Delft buildings in Dutch grid metres (EPSG:28992) →
`SetSRID` → `Reproject` (4326) → `Geometry` over `Graticule` and, behind the usual consent toggle,
`OpenStreetMap`. One knob, the SRID: 31370 sends the buildings elsewhere, 0 makes `Reproject` refuse.
The decision to open the frozen spine for it and to write it in the narrative-column style was the
user's, the same day. Chapter 3.1's "honest gap" paragraph now points at it (text only).

What it changed outside `help\`: **VL.PROJ is a family member here** - `Get-PackageRepositories`
(a fourth sibling, so eight folders and four feeds), `Test-VLPackage`'s `$Family`,
`Normalize-HelpPatches`' `$LocalPackages`, and the nuspec (VL.PROJ 0.0.1-alpha; VL.NetTopologySuite
moved to 0.0.7-alpha, the first with `SetSRID`). The footprints are 3DBAG, CC BY 4.0, in
THIRD-PARTY-NOTICES.

Rungs: 1 green for the new file (the validator's five failures are all `World City Population.vl`,
the maintainer's uncommitted patch), 2 and 3 green (generated C#: `SetSRID` takes the knob pad,
`Reproject` feeds both the layer and OUT, every `.Update(` sits in `Update()`), **rung 4 by camera
only**: the buildings draw in Delft on the graticule, Message reads `EPSG:28992 to EPSG:4326,
accurate to about 1 m.`; probe copies with the knob at 31370 and at 0 behave as PLAY says (OUT
moves to 3.39 E and Message warns about the area of use; Success goes off, Accuracy -1, nothing
drawn, no exception). **Not seen: FETCH on** - no session here switches a tile fetch on; the
buildings-on-OSM picture is VL.PROJ's own acceptance (`vl-proj\docs\acceptance-delft-2026-11-11.png`).
The layout is machine-generated and the maintainer has not arranged it.

VL.Mapsui's working 0.0.3-alpha reads a geometry's SRID (0 and 4326 projected, 3857 as it is,
anything else refused in `Status`). This lesson does not depend on that: it hands the map 4326.

### 2026-11-08 — the family renamed its conversions, and the course followed

VL.NetTopologySuite **0.0.6-alpha** renamed `Read WKT` / `Write WKT` to `FromWKT` / `ToWKT`, and
VL.NetTopologySuite.GeoJSON **0.0.2-alpha** renamed `Read GeoJSON` / `Write GeoJSON` to `FromGeoJSON` /
`ToGeoJSON` - no alias, named after what you get, as VL names `FromHSL` or `ToString`; *Read* stays
for a file or a stream (`GeoJSONReader (Reactive)` kept its name). VL.Mapsui **0.0.2-alpha** follows;
all three are on nuget.org. Every chapter here was edited in place (names only - node references
and the notes that name them), the nuspec now asks for those versions, and the four rungs were
re-run. VL.NetTopologySuite 0.0.6-alpha also brought shape nodes (`Rectangle`, `Circle` …) and
`Coordinate (FromVector2)` - the Coordinate<-Vector2 bridge the 2026-09-24 note below says did not
exist; the reverse direction was deliberately left out (a Float32 map coordinate is about a metre
coarse). `World City Population.vl` is the maintainer's, uncommitted; it got the new names and
nothing else. Dated sections below keep the names of their day.

**The same round found three chapters that had not compiled for weeks, and fixed them in place.**
`Prompt A mountain` and `Tutorial 2.1` still used `Attribution [Mapsui.Widgets]`, removed from
VL.Mapsui on 2026-09-26 (Mapsui's renderer draws every layer's credit itself): it was a pass-through
between `ZoomByWheel` and `ToSkiaLayer`, so the node went and the link joins them. `Tutorial 1.1`
carried hard `<CategoryReference>`s to `NTS`, the category renamed `NetTopologySuite` on 2026-10-17
("Not found: Point"). All 24 chapters compile again; the generated C# shows `ToSkiaLayer` fed by
`ZoomByWheel` and `ToWKT` called in 1.1; 1.1 and 2.1 were opened in vvvv 7.4 and drawn. Nothing
caught this earlier because no one compiled the course after those library changes: **compile
the course after every library change that renames or removes a node** - that is what this pack
is for.

### 2026-11-09 — the globe question, researched and its first rung built

The user asked whether the 2D map can go onto a sphere in Stride, and what exists. The answer is
`docs/GLOBE-RESEARCH.md`: nothing in .NET ships tiles-on-a-globe as a component (Mapsui will stay
2D; vvvv never had one); the first globe costs zero new nodes (`SkiaTexture` + a ShaderFX UV
remap on Stride's `Sphere`); its ceiling is one texture ≈ 10 km/px, and past it the architecture
is one patch per tile (MapLibre's), a **new library** decided by scope proposal, not a patch; the
pure-3D future's one reuse candidate is Evergine's MIT bindings to cesium-native (.NET 10). **Stage
0 was built the same afternoon** — `lab\Experiment globe.vl` + `lab\shaders\`, ACT-IV-LAB
experiment 5, picture in `lab\Assets\globe-stage0.png`: countries and graticule on a sphere,
0.4 cores. Stages 1–3 are the user's call.
**Stage 2 step 1 followed the same evening**, stage 1 skipped by decision: `lab\Experiment globe
tiles.vl` — 64 zoom-3 OSM tiles as 64 Stride Planes projected onto the sphere by a material-
extension shader, seamless, 1.0 core; ACT-IV-LAB experiment 6, with the five PATCH-GRAMMAR rows it
cost (a `Keep` loop disposes dropped slices' state; the vertex hook is `TransformPosition`;
`GridSpread` is not integers; `HoldLatest` after `HTTPGet`; probe by drawing the number). Mapsui
is not in that patch: the globe is a new library's territory. Next is the algorithm — view-driven
tile selection and LOD — which is a scope proposal.
**Step 2 the same evening**: `lab\Experiment globe view.vl` — the camera's height picks the zoom
(3..11), its direction the tile under it, a 5 × 5 window is fetched at that zoom above the base;
zoom 5 over the Gulf of Guinea and zoom 9 over Gabon photographed (ACT-IV-LAB experiment 7). The
user's "fetch what the view sees" is proven in a patch; frustum selection, a tile-keyed cache and
LOD are the engine — a library, by scope proposal. One PATCH-GRAMMAR trap: `OrbitCamera`'s
distance is negative.
**The proposal is written: `docs/GLOBE-SCOPE-PROPOSAL.md`** — a fifth repository `vl-globe`, ⊙ name
`VL.Globe` (alternatives `VL.Stride.Globe`, `VL.Earth`; nuget survey in §2), five phase-1 nodes
(`Globe`, `OpenStreetMap`, `XyzTiles`, `ToGlobe`, `FromGlobe`), CPU tile meshes, BruTile pinned to
VL.Mapsui's version, non-scope stated. Awaiting the user's decision.
**Decided and built the same day** in `D:\2026_Projects\vl-globe`: `Globe`, `OpenStreetMap`, `XyzTiles`, `ToGlobe`, `FromGlobe`; zoom 9-10 OSM over Gabon seen in vvvv through the library. The course does not use it yet - the nuspec gains the package when a chapter does.
**Later the same day** the user found OrbitCamera unusable for GIS (proposal §9: `GlobeCamera`, `Drag`, `ZoomByWheel` - built, confirmed working by the user) and set the standard: street level. **Globe work continues in `D:\2026_Projects\vl-globe` — start at its CLAUDE.md, then `docs/ROADMAP.md`; item 1 (camera-relative rendering) is decided and next.**

### The current phase — set 2026-09-06

**The first volume (Tutorials 01–13) is frozen as a coherent whole.** The project now runs on three
tracks instead of adding numbered chapters: **A** — review and polish the first volume from the
learner's perspective (the honesty/navigation sweep below was its first pass; hand-arranging the
18 machine-generated layouts is its long tail, and the user's); **B** — keep expanding Prompts as
the research frontier (next candidates assessed: Voronoi, sun-and-shadow, time-window quakes, GPS
painting, audio-driven buffer — Voronoi and Simplify would trigger the small NTS wraps the roadmap
already reserves); **C** — an unnumbered Act IV laboratory around *"what if the world doesn't fit
in memory?"*: experiments first (tile-request counter, resolution ladder, same-data-two-layouts,
a range-request reconnaissance), technologies (COG/PMTiles/GeoParquet/STAC) only as answers, and
**no Chapter 14 until several prototypes show the same recurring mental-model shift**. Reprojection
stays a wait-for-consumer gap; any new permanent capability goes through a scope proposal first.

### Where the work stands — 2026-09-24

**The spine has its seven chapters — decided AND renamed the same day** (the user pulled the
rename forward: seeing the structure is what gives the remaining work direction). One chapter per
question: 1 geometry (1.1–1.5), 2 onto-the-earth (2.1–2.4), then one thin chapter each — 3
projections, 4 indexing, 5 fields, 6 networks, 7 data access (thin = a labelled growth slot,
QGIS-style). Filenames are `Tutorial <chapter>.<lesson> <title>.vl` in a **flat** `help\` (scheme
B; subfolders rejected — every serialized asset path is document-relative, so B cost zero path
edits). Prompts/Explanations stay unnumbered; chapter 1's charter is *no tiles, no network*,
which legalises the redesigned 1.1. Done with the rename: Help.xml (seven chapter Topics named by
their questions), Test-VLPackage (chapter.lesson format + contiguity check, green), README and
CURRICULUM (fourth correction) retabled, 1.1 recompiled through the real harness. Evidence and
the rejected scheme: `docs/CHAPTER-STRUCTURE-PROPOSAL.md`. **Still owed to the words batch**:
in-PATCH texts (narrative openers still say "09 - Real data", NEXT pointers still name flat
numbers) and the eight single-package description warnings; rung-4 residuals (Help Browser
display of dotted names, Open-Chapter.cmd) land next time vvvv opens.

**Same day, the repetition cleanup pass — the user's composition grammar, learned and applied.**
The grammar read out of their 1.3/1.4 reworks is now a PATCH-GRAMMAR section (one source fans
out to both worlds; one pad, many consumers; bool→Switch.Index; generated vertices; CPs as wire
elbows; data-repetition stays, structure-repetition loops). Applied through rungs 1–3, rung 4
falling to the user's arranging pass: **1.2** (7 vertex pads + 18 nodes → two Spread<Vector2>
pads + two ForEach, the region XML transplanted from the user's own 232168c serialization),
**1.5** (same surgery; the three Buffer→outline columns kept parallel on purpose — three actors),
**Explanation You do not…** (16 hand-laid grid Rectangles → two Int2→GridSpread→ForEach[Rectangle]
→Group (Spectral) loops, 5.1's own idiom). Deliberately NOT touched: **2.2** (the user's rework
in progress), **A mountain** (nine named peaks are typed data, and Vector2 would demote Float64
degrees), **3.1** (three projection formulas side by side ARE the chapter), **Grow a town**
(already subpatched). **The one remaining offender is `Explanation Sharper…` (369 nodes, six
~55-node fetch columns in a 3×2 layout)** — measured 2026-09-24: the six columns are NOT
mechanically isomorphic (top row ~59 nodes each, bottom ~40), so folding them into one ForEach
is a mechanism rebuild of a working rung-4-verified chapter, not a mechanical cleanup; parked
for the user's decision (script it with camera verification / they hand-rework it / leave it).
A library-gap observation for a future scope question: the 3-node Coordinate↔Vector2 motif
(Split→ToFloat32×2→Join and its inverse) recurs in nearly every patch; vl-nettopologysuite has
no Vector2 bridge, deliberately (no Stride dependency) — if that ever changes it goes through a
scope proposal there.

**Same day, later: chapter 2 learned to ramp, and the ramp found defect nine.** The user's
critique — 2.1 opened on six concepts at once (Map, tiles, network, consent, URL templates,
attribution) — matched the third correction's own argument one level down. Decided and executed:
**chapter 2 now opens tile-less** (the Nature-of-Code move: lesson 1 re-does the reader's own
shapes, changing only the canvas to degrees; evidence in CURRICULUM, the reusable principle
recorded there too). The Haneda chapter was de-tiled (OpenStreetMap/TileCache + six pads out,
Graticule in) and swapped to 2.1; Change-how-the-world-looks became 2.2, tiles as the chapter's
one new idea. Raster-vs-vector tiles stays a NAMED distinction only (nothing in vl-mapsui draws
vector tiles) — words-batch material, or a future Explanation. **First open froze vvvv and found
vl-mapsui defect nine** (NOTES.md 2026-09-24): Graticule's `Show Labels` (default on) builds a
point feature per CROSSING, and 0.05° is 7,200 × ~3,400 = 24.5 million features — labels multiply
where lines add. Fixed with two guards (labels only ≤ 10,000 crossings; > 100,000 lines = no
layer, like `<= 0`), three regressions, 252 green, repacked. Rung-4 camera then passed on the
de-tiled 2.1: Home at Haneda on a feature-only map (defect eight's fix at work), 0.05° grid
visible with no label crowd, all three typed geometries drawn, vvvv responsive.

**Same day, latest: the graticule became VIEW-DRIVEN — the design answer the user demanded**
("直接上来创建几千个 feature 那肯定爆炸呀"). vl-mapsui `998b942`: `GraticuleLayer : BaseLayer`
computes only the lines crossing the view `GetFeatures` asks for (memoised per view/spacing/
labels); `Degrees Spacing 0` = **automatic** (1/2/5 ladder, ~6 lines across, follows the zoom);
a positive spacing coarsens up the ladder when a view can't afford it; labels build while the
view's crossings ≤ 400 — in-view counts, the combinatorial product structurally gone. The
first-aid caps from the morning are superseded; tests rewritten to ask views, 252 green, both
pixel tests proving the renderer reaches `GetFeatures`. **2.1's spacing pad is now 0 (auto)** —
rung-4 camera: at Haneda the grid picked 0.1° and every crossing carries its own label
("139.8, 35.6"), Home correct, layers healthy, vvvv responsive.

### Where the work stands — 2026-09-23

**The hand-arranging campaign is under way, and it changed more than layouts.** Tutorials 01/02
arranged (pure moves); **03 reworked twice by the user** (one vertex-spread IOBox feeding NTS and
Skia alike; `Contains`' bool driving a `Switch` between paints; then the shape made GENERATIVE —
LinearSpread + seeded RandomSpread zipped through FromPolar); **04 reworked from point-to-shape to
SHAPE-to-shape** (a point-cloud polygon riding the cursor); **07 in progress (the user's)**.
Narratives condensed to the new voice as each lands. **01 was redesigned by the user into the
course's new opening statement: two windows, two coordinate systems, one cursor** — left the Skia
canvas, right a tile-less map (zero network, the geometry-act promise holds), the same
Coordinate/Point/WKT chain carrying canvas units and degrees. Its debugging found **library defect
eight** (vl-mapsui NOTES.md 2026-09-23): `Home`'s `CenterOn` silently clamped to the layers'
extent on feature-only maps — fixed with `OverridePanBounds` = world, failing-first regression,
242 tests green — plus three patch-side traps now in PATCH-GRAMMAR (hand-placed Renderer's
valueless `Bound to Document`; hot-editing misses the Initial pins' one-shot; `ScreenToWorld`
eats pixels, and the 0,0-readout triage that tells the diseases apart). T01's blank map then asked for bearings, and the answer became
**vl-mapsui's `Graticule [Mapsui.Layers]`** (2026-09-23, user-approved scope): the lat/lon grid
Mapsui itself never shipped — meridians/parallels at a `Degrees Spacing`, `Show Labels` putting
each crossing's own coordinates beside it (point features through `StyleByGeometry` → `LabelStyle`
— the defect-three fix reused), composed from FeatureLayerNode + VectorStyleNode; 249 tests incl.
two PIXEL tests (line pixels at world view; labels-on > labels-off), `HowTo Draw a graticule`
(offline on purpose), first consumer T01. Its one usage trap is a PATCH-GRAMMAR row: a
fixed-degree grid is invisible at the wrong zoom — pure arithmetic, no error anywhere. The
narrative rewrite of 01 awaits the user's read (their rung 4).

### Where the work stands — 2026-09-07

**2026-09-07, latest: `Tutorial 7.1 What if the world does not fit in memory` — built and all four
rungs passed the same day.** Act IV's first numbered chapter (23 units, 14 in the spine), decided
by the user with a binding design brief (in ACT-IV-LAB): ONE capability — the question determines
what gets read. Point at a local 5×5 index grid (`Assets\watercolor-directory.geojson`, derived by
`lab\probe-pmtiles.py --emit-directory`, THIRD-PARTY row); `Contains` picks the piece; one gated
ranged fetch pulls ~7–15 KB (~0.05%) out of the remote 18.6 MB watercolor archive and draws it;
asked = received, 206, vocabulary only at the end of the text; 'no piece covers this point' is an
answer. Rung 4's camera caught three defects first (two black windows): Console's layer belongs at
the BOTTOM of the group; a constant path needs `OnOpen`, not `Changed`; and an empty-match
`GetSlice` fed `TryGetValue` a null every frame — the fix pattern (read INSIDE the Keep loop,
bottom CPs out, GetSlice defaults) is in PATCH-GRAMMAR. **Nothing queued.** Candidates: Track B
prompts (Voronoi), publish-readiness (the node surface last moved 2026-08-28 — over a week now),
the 18 machine-generated layouts (the user's), more lab experiments toward Act IV's next earned
chapter.


**2026-09-07, later: experiment 4 ran the same day — the lab's queue is empty and the pipeline
diagram is fully evidenced.** `HTTPGet` turned out to have had a `Headers` pin all along
(`"Name: Value"` strings; .NET 8 no longer restricts `Range`). `lab\Experiment read only what you
need.vl` + `lab\probe-pmtiles.py`: two ranged requests against Stamen's public watercolor PMTiles
archive (18,588,472 B, CC BY, never downloaded whole) — 127 header bytes, then one z4 tile,
**13,431 bytes = 0.07%, drawn**; both 206 PartialContent; person-verified. Findings: PMTiles
offsets are stored +1 (one wrong byte cost a JPEG its leading `ff`); `ToString` on a String is
ambiguous to vvvvc. All four boxes of the user's pipeline diagram now have evidence, so **Chapter
14 is proposable for the first time — proposing it is the next session's decision, not a
default.** Alternatives standing: Track B prompts (Voronoi), the publish-readiness question, the
18 machine-generated layouts (the user's).

**`Explanation Sharper is a different question` — built and rung-4 verified the same day** (22
units; three Explanations now). Experiment 2's ladder, cursor-driven on the How-high chassis: OSM
map (Basemap toggle, off) + the place under the cursor asked its height at all six Terrarium zooms
at once (Elevation toggle, off); each column re-fetches only when ITS OWN tile number changes, so
gliding shows the pyramid's cost live; bytes-fall on the picture; the asked place spoken as WKT
(NTS). Its one defect was caught by the camera before any person: **`FontAndParagraph`'s default
text paint is WHITE** — every readout invisible on the consent-off white ground; the fix (a wired
dark ink, as How high's `Ink` pad) is a PATCH-GRAMMAR row. Full record in ACT-IV-LAB. **Next
queued: experiment 4** — the Range reconnaissance (first question: can `HTTPGet` send a Range
header? if not, that gap is the finding).

### Where the work stands — 2026-09-06

**2026-09-06, later: the lab produced its first shipped unit.** The user answered the unit
proposal with a pipeline diagram (question → where/how much/how detailed → decides what to read →
data access → answer; recorded in ACT-IV-LAB) and chose **B + experiment 4**: two Explanations,
then the Range reconnaissance; Chapter 14 neither promised nor scheduled. The first Explanation is
**built: `Explanation You do not have to read everything`** (21 units now) — the layouts
experiment shipped, plus the full 8×8 grid, the small file's features as teal centroid dots that
cannot leave the orange cell, readouts and the ODbL credit on the picture. Tiles moved to
`help\Assets\haneda-tiles` with the cut recorded and verified reproducible (`lab\cut-tiles.py`);
**all four rungs
passed the same evening** — the camera first (`Capture-Renderer`: cell 3,4 → 306,984/754/6 vs
2,447/6/6, every number matching the file on disk), then the person, who caught the unit's one
defect before signing off: the tile FileReader flashed purple on every empty cell, because the
patch was using the reader's exception as its absence signal. Absence is the lesson, so it is now
data: `Exists` gates the Read, a `Switch (Boolean)` feeds the parser '' when there is nothing to
read (and `AND`'s output pin is `Output`, not `Result`). Found on the way and recorded in
PATCH-GRAMMAR: **vvvvc crashes on a document filename containing an apostrophe** (hence "You do
not", not "You don't"). The second Explanation followed on
2026-09-07 (entry above); the lab's queue is down to experiment 4.

**2026-09-06, evening: the Act IV laboratory opened** — `docs/ACT-IV-LAB.md` (rules: contradiction
first, no new surface, consent as everywhere, results as numbers) and its first two experiments.
**Experiment 1, the tile ledger**, measured without a patch: all of this course's sessions ever
have fetched 3,422 tiles ≈ 73 MB, against ~366 billion in a full pyramid — the maps always felt
complete at 0.0000004%. **Experiment 2, the resolution ladder**, built as `lab\Experiment
resolution ladder.vl` (outside help\, unpacked, unvalidated, on purpose): Fuji's summit asked its
height at zooms 8–13 — 3705 → 3753 m toward the true 3776 as pixels shrink 499 → 16 m — and the
unexpected finding that per-tile bytes FALL with zoom (121 → 40 KB); sharpness costs tile count,
not tile size. "Resolution is part of access" currently reads as the strongest Act IV candidate;
per the lab rule it waits for a second experiment pointing the same way.
**Later the same day, experiment 3 delivered that second experiment** — `lab\Experiment two
layouts.vl`: the 754 Haneda features as one 307 KB file vs 32 centroid-grid files; the same
in-cell answer (31 = 31) for 26x fewer bytes and 24x fewer features parsed. The lab's candidate
model ("how much and how sharp you read is part of the query") now has two independent
confirmations — the threshold for PROPOSING a conceptual unit, next session's question. Three
building findings are in ACT-IV-LAB.md, including: a Path IOBox resolves against the document but
a runtime-computed Path against the process CWD (folder pad + Combine is the fix), and two
'identical' centroid rules disagreeing until they were literally the same formula.

**2026-09-06, later: the honesty and navigation sweep** — the first volume's words caught up with
its libraries (see commit 9875323): no course text calls the network experimental any more,
A mountain no longer claims StyleByValue's wall exists, five "(planned)" markers and two dead NEXT
pointers are gone, Tutorials 07/09 gained their missing exits (09 → 10 is the Act II → III hinge),
the Explanation gained inbound paths from 08 and 10, README finally lists Act III + the six real
prompts with a network-consent column, and Help.xml presents the course as its three acts.


**`Prompt Paint by numbers` — built and rung-4 verified the same day.** The choropleth unit GST 101
Lab 4's coverage row had waited for since `StyleByValue` (2026-08-23): Natural Earth's 177 countries
painted by population between two teals, **no tiles — the countries are the map**; one LOG toggle
switches attribute + MIN + MAX together (a scale is all three or it is nonsense); hover reads name
and the very number the paint uses; MIN/MAX pads are the smallest possible classification exercise.
The two classic lies are the lesson: linear × heavy tail (China and India hold the deep end — the
first capture shows it), and raw counts on areas — **named and deliberately not fixed**. Design
record and the three compile faults (`Line Width` is Float32, `Initial Zoom Level` is Integer32,
`Split [NTS.Feature]` needs `VL.NetTopologySuite` declared even though it reaches transitively) in
`docs/ACT-III-DESIGN.md`, "Prompt Paint by numbers". Asset: `Assets\countries-population.geojson`
(public domain, row in THIRD-PARTY-NOTICES.md). **Next: nothing queued** — candidates: more Act III
prompts (`Two colours only`, `Minimal map`, `Places and their names` still unbuilt from the first
set), or the publish-readiness question (the node surface must go a week without moving; it last
moved 2026-08-28).

### Where the work stands — 2026-08-28

**Everything listed below is built, rung-4 verified and committed.** Today added
`Prompt How high is here` (Terrarium elevation, renamed from `Walk across a mountain`),
`Prompt Which door` (the first of the two consumers `NTS.Experimental.Network` needs before a scope
proposal — it wanted the surface unchanged, and `Nearest Node` was not needed), and — evening, in its
own session — **`Prompt Grow a town`: all four rungs passed.** Rung 4 caught a patch compiled entirely into `__Create__` (the seventh defect the pack has found, the first in operation assignment rather than in a library) — fixed, then FOUND / ROUTE / RESET / SAVE all watched. It is the second network
consumer and `Write GeoJSON`'s first consumer anywhere. Two design corrections were made before it was
opened (a connected seed could never have shown `Found = false`; a grid town cannot shrink below its
Manhattan floor) and are written up with the press-by-press prediction in `docs/ACT-III-DESIGN.md`,
"Built 2026-08-28". §4b is marked built in `vl-nettopologysuite/docs/NETWORK-SCOPE-EVIDENCE.md`. **2026-08-28, night: the Network
Package Scope Proposal was written, decided and implemented** (`vl-nettopologysuite/docs/NETWORK-SCOPE-PROPOSAL.md`):
the network is **promoted in place to `NTS.Network`**, the process node is now **`Network`** (was `BuildNetwork`), and
`ShortestPath` gained **`Max Snap Distance`** (default ∞, refusal still reported; 126 tests). The three consumer
chapters are repointed and re-verified through all four rungs. Next was more Act III — `Prompt Paint by numbers` followed on 2026-09-06 (entry above).
`docs/SUBPATCHES.md` holds the survey of how vvvv's own help uses Process definitions, the XML,
and — since the same evening — **the first subpatched chapter in the pack** (`Grow a town`, eight
definitions) with the four mechanics faults that cost four compiles. Everything else open is
unchanged from the 08-23 entry below.

### Where the work stands — 2026-08-23

**Act III is under way, and it is not a third act of maps.** 12 (a field becoming a raster) and 10
(three projections, one knob) are built and rung-4 verified, and so is the pack's first
`Explanation`. Both spine chapters ended up **map-free on purpose** — 12 because a basemap would put
an object under a field, 10 because a basemap can only draw ONE projection. The tiles that do belong
in this topic went into the `Explanation`, which is the local, single-projection half of the same
subject. Full reasoning, including two rejected designs of chapter 10, in `docs/ACT-III-DESIGN.md`.

**Three things are waiting, and two of them are not mine to decide:**

| waiting on | what it blocks |
|---|---|
| ~~STRtree wrap~~ **built and rung-4 verified 2026-08-23** as `NTS.Index` — `SpatialIndex` (that package's first `[ProcessNode]`) + `Query`, 16 tests; seen in the GUI through Tutorial 11 with `Indexes Built` holding at 1. Decisions (STRtree only, geometry in not four floats, `Candidates` not results, element-wise reference change detection) in that repo's `ARCHITECTURE.md` | **nothing** — `Tutorial 11` is built |
| ~~review: `NTS.Network`~~ **promoted 2026-08-28** by the Network Package Scope Proposal (`vl-nettopologysuite/docs/NETWORK-SCOPE-PROPOSAL.md`), after both consumers it demanded were rung-4 verified: category `NTS.Network`, node `Network` (was `BuildNetwork`), `ShortestPath` + `Max Snap Distance` (default ∞). The 2026-08-23 decision that parked it under `NTS.Experimental.Network` is recorded there and in that repo's ARCHITECTURE.md | **nothing** |
| ~~queued: `Prompt How high is here`~~ **built 2026-08-28, rung 4 passed the same day** with zero new capability (`HTTPGet` → `ImageDecoder` → `Pipet`), as predicted. Its rung 4 took three GUI rounds; each is in `docs/ACT-III-DESIGN.md`, "Built 2026-08-28" | nothing |

### Where the work stood — 2026-08-22

**2026-08-22, evening: the spine now runs in two acts** — geometry (01–05: no basemap, no network,
no files, VL.NetTopologySuite only) then maps (06–09). The map act's chapters kept their content
and hand-arranged layouts; only numbers and in-text references moved. The reasoning is
`docs/CURRICULUM.md`'s **third correction**.

| unit | state |
|---|---|
| `Tutorial 1.1 Your cursor is now data` (geometry act) | **redesigned by the user 2026-09-23: two windows, two coordinate systems, one cursor** — left the Skia canvas (original chain), right a tile-less map (Mapsui + NTS, zero network) where the cursor's lon/lat point draws on the map it was read from (FrameDelay on the data). Behaviour user-verified the same day; the rewritten narrative still awaits their read. Edit in place only |
| `Tutorial 1.2 A dot, a path, a plot of ground` (geometry act) | done — **rung 4 passed 2026-08-22**. **Layout hand-arranged by the user 2026-09-23** — edit in place only from here |
| `Tutorial 1.3 In or out` (geometry act) | done — **rung 4 passed 2026-08-22**. **Hand-reworked by the user 2026-09-23** (335 lines removed: one vertex-spread IOBox feeds NTS and Skia alike; `Contains`' bool drives a `Switch` between two paints; narrative condensed by half) — edit in place only from here |
| `Tutorial 1.4 The shortest line between` (geometry act) | done — **rung 4 passed 2026-08-22**. First consumer of `Nearest Points`. **Hand-reworked by the user 2026-09-23: point-to-shape became SHAPE-to-shape** — a seeded generative polygon vs a `RandomSpread (2d)` point-cloud polygon riding the cursor, both anchors of the shortest line sliding; one Count pad drives both shapes; narrative/labels rewritten to match — edit in place only from here |
| `Tutorial 1.5 Grow a shape` (geometry act) | done — **rung 4 passed 2026-08-22**. First ForEach region in the pack. Layout still machine-generated |
| `Tutorial 2.1 Your own points, lines and polygons` | **de-tiled and moved to the chapter's door 2026-09-24** (was 07, then briefly 2.2): OpenStreetMap + TileCache out, Graticule (0.05°) in at the stack bottom — your typed shapes on a map that is only a coordinate system. The user's rework continues on it (their arrangement untouched by the surgery). Rung-4 camera passed: Home at Haneda on a feature-only map, grid visible, all three typed geometries drawn |
| `Tutorial 2.2 Change how the world looks` | done, **arranged by hand** (was 01, then briefly 2.1; swapped behind the tile-less lesson 2026-09-24 — tiles are now the chapter's ONE new idea in lesson 2, not its door) |
| `Tutorial 2.3 The map is just giving you coordinates` | **rebuilt 2026-08-23** after the first draft reproduced the recorded `WithinCommonSpace` disappearance (vl-mapsui NOTES.md, 2026-08-14 and 2026-08-23): now `ScreenToWorld` → live Buffer circle → `Feature`/`FeatureLayer`, with a `FrameDelay` breaking the map↔geometry cycle. **Rung 4 passed 2026-08-23** — circle renders and follows, interaction normal, no flicker (a per-frame layer rebuild would flicker, per the 2026-08-14 measurement). Layout machine-generated |
| `Tutorial 2.4 Real data` | done (was 04, and 05 before that) |
| `Tutorial 3.1 Same place, different numbers` | built 2026-08-23, **rung 4 passed the same day** (north up, world in frame, and Greenland changing size as the knob turns — watched by a person). **Rebuilt three times**, and the two discarded versions are the valuable part of the record: see `docs/ACT-III-DESIGN.md`, "the design above was wrong about the subject". No map — a basemap can draw only ONE projection. 17 parallels plus Natural Earth's coastlines, one `PROJECTION` knob, three cylindrical formulas differing only in what they do to a latitude. First chapter to read a GeoJSON file for its geometry rather than for a map layer |
| `Tutorial 4.1 Do you really want to ask 100,000 points one by one` | built 2026-08-23, **rung 4 passed the same day** — and it was `NTS.Index`'s rung 4 too: `Indexes Built` stayed at 1 while the mouse moved, the two `Accepted` counts stayed equal, `Candidates` hugged them from above. **8 fps, measured, by design**: the brute-force half really runs 100,000 `Contains` per frame and the comparison IS the chapter. First `Cache` region in the pack (with a ForEach nested inside), first `Keep`-filtered loops, first `Points` layer. Layout machine-generated |
| `Tutorial 5.1 What if space is not an object` | built 2026-08-23, **rung 4 passed the same day** (cells tile seamlessly, grid centred, and at Resolution 8 the `Field Here` number slides while the block underfoot stays flat — the chapter's whole argument, watched by a person). Act III's first chapter, and the pack's first with NO map and no geospatial computation: `SimplexNoise` over a `GridSpread (2D)`, one ForEach making one Skia `Rectangle` per cell, one knob (`Resolution`). Three NTS nodes (`Coordinate`/`Point`/`Write WKT`) stand the object model beside a field that has none — that is the chapter, and the single-package exemption is spent on it. Layout machine-generated |
| `Explanation The map is not to scale` | built 2026-08-23, **rung 4 passed the same day**, after the user fixed the text paint in the GUI. The pack's first `Explanation`, and the split half of Tutorial 10: local distortion on a **real OSM basemap**, which is the one place in this topic tiles belong. A cross follows the cursor, 200 km on the ground each way; hold the right mouse button and it becomes 2 degrees each way, arms visibly unequal. `STRETCH = 1/cos(latitude)`. Closes the loop Tutorial 08 left open about buffering in degrees. **Hand-edited in the GUI** for the text paint — see the `FontAndParagraph` row in PATCH-GRAMMAR.md — so it is edit-in-place only from here |
| `Tutorial 6.1 Close does not mean reachable` | built 2026-08-23, **rung 4 passed the same day** (200 m straight vs 800 m by the streets; closing the bridge makes `Found` False and the teal path vanish while the grey line does not move; `Networks Built` 1→2→3). First consumer of the network nodes (then `NTS.Experimental.Network`, **promoted to `NTS.Network` 2026-08-28** — an algorithm of ours; the decision is `vl-nettopologysuite/docs/NETWORK-SCOPE-PROPOSAL.md`). Local Cartesian town, one unit = one metre, by declaration. Layout machine-generated |
| `Prompt A mountain` | done, layout still machine-generated |
| `Prompt Live earthquakes` | built 2026-08-23, **rung 4 passed the same day** (dots sized/coloured by magnitude, hover-Pick reads title/mag/time, null-mag quakes counted by Status). The family's first network fetch — `HTTPGet` fires only on its Refresh pin, zero requests on open. First prompt consumer of `StyleByValue` and `Pick`. Layout machine-generated |
| `Prompt How high is here` | built 2026-08-28, **renamed the same day from `Walk across a mountain`**: the patch does not make anyone walk — the cursor goes anywhere — and a prompt title is a permission, not a promise of an action the patch cannot ask for; **rung 4 passed the same day** (39 m on Tokyo Bay's shore, the fetched Terrarium tile drawn bottom-right with an orange dot on the pixel being read). Real elevation under the cursor from **Terrarium PNG tiles** (AWS Open Data, Mapzen encoding `(R*256+G+B/256)-32768`) at fixed z=11 — reads a **pixel colour** and translates it to metres by a published convention; the field of chapter 12, with real data. Fetches only when the tile number or the `Elevation` toggle changes; **first-frame empty body guarded by an `If` region**, the pack's first. Not a raster library: nearest pixel, no interpolation, ~60 m cells at this latitude. Layout machine-generated |
| `Prompt Which door` | built 2026-08-28, **rung 4 passed the same day** (cursor top-left by West Avenue's dead end: the nearest door as the crow flies is North, the patch says South â 720 m by the streets, 30 m door-to-street â and `Networks Built` holds at 1). **The first of the two consumers the network's promotion waited for** (promoted to `NTS.Network` 2026-08-28), and it wanted the surface unchanged: one ForEach asks `ShortestPath` once per door, `Length + From Snap Distance` is the total, `Min` â `IndexOf` â `GetSlice` picks the winner. The town comes from `Assets\which-door.geojson`, sorted by `GeometryType` through three `Keep` loops â and the file **lies about its units on purpose** (RFC 7946 has no way to say metres; every feature's `units` property admits it). `Nearest Node` was NOT needed: the winning path's first vertex is the snapped node, gated by `Count > 0`. Layout machine-generated |
| `Prompt Paint by numbers` | built 2026-09-06, **rung 4 passed the same day** (linear: pale world, China and India deep — the heavy-tail lesson in one frame; LOG: structure everywhere; hover reads name + the switched attribute; drag/wheel normal). The choropleth unit for GST 101 Lab 4's categorised half; first tile-free WORLD map in the pack, first unit whose knob switches attribute/MIN/MAX as one scale. Data: Natural Earth 110m countries thinned to name/pop/log10_pop (the log column precomputed on purpose — a mapping decision carried in the data). The counts-on-areas lie is named and left unfixed; density and cartograms are pointers, not features. Layout machine-generated |
| `Prompt Grow a town` | built 2026-08-28, **rung 4 passed the same evening — after it found the pack's seventh defect: the whole patch had compiled into `__Create__`** (a computed chain on FrameDelay's `Initial Value` — see ACT-III-DESIGN, "First open"). Fixed; then watched through screenshots driven from PowerShell: FOUND flips on the 11th press, ROUTE 960 at once (the Manhattan floor; the simulation's 9th-press/1080 prediction was wrong in detail), 164 streets at 19, `NETWORKS BUILT` = presses + 2, RESET reproduces the town; SAVE pressed by the user → `help\grow-a-town.geojson`, 129 LineString features at 129 streets, empty `properties` as the text says. **Late evening: rebuilt from eight Process definitions** (`GrowTown` + five steps, `DrawLines`, `Readouts`; 175 nodes, `Application` ~45) — the pack's first subpatched chapter, same rung-4 numbers; the four definition-mechanics faults it took are in `docs/SUBPATCHES.md`, "Built". The second consumer the network's promotion waited for (promoted to `NTS.Network` 2026-08-28), and **`Write GeoJSON`'s first consumer in the pack** (SAVE → `FileWriter (String)` → `help\grow-a-town.geojson`, gitignored). Two seed stubs under two dots; GROW extends every dead end by one 60 m grid step (a hash of the tip's own coordinates picks straight/left/right, and branches 4 in 10), so the same presses give the same town. State is a `FrameDelay<Spread<LineString>>`; the growth step is one `Cache` region with two outputs; dead ends are a `Keep` loop inside a `Keep` loop. Predicted by simulation: `FOUND` flips on the 9th press at 1080 m, 960 m from the 11th — the Manhattan floor, which the text teaches instead of a fall it cannot deliver. `Nearest Node` still not needed; a *snap tolerance* is the first pin a consumer has wanted. Layout machine-generated |

Nothing is published anywhere. Everything runs off the siblings' `dist\` folders on disk.

### The four repositories, and who is responsible for what

| repository | owns | tests | source files |
|---|---|---|---|
| `D:\2026_Projects\vl-mapsui` | drawing maps: tiles, layers, styles, picking, widgets | **225** xunit | 30 |
| `D:\2026_Projects\vl-nettopologysuite` | geometry **and the feature model**: create, inspect, operate — and since 2026-08-23 **index** (`NTS.Index`, its first `[ProcessNode]`) plus **`NTS.Network`** (`Network` + `ShortestPath`, an algorithm of ours, promoted from experimental 2026-08-28 by that repo's `docs/NETWORK-SCOPE-PROPOSAL.md`). Category `NTS` | **126** xunit | 13 |
| `D:\2026_Projects\vl-geojson` | **`VL.NetTopologySuite.GeoJSON`** (was `VL.GeoJSON` until 2026-10-18): reading and writing GeoJSON — `FromGeoJSON`, `ToGeoJSON` (`Read GeoJSON` / `Write GeoJSON` until 2026-11-08), in `NetTopologySuite.IO`. Depends on VL.NetTopologySuite; opening a feature (`Split`, `GetAttribute`) is that package's | **60** (+4 skipped) | 8 |
| **here** | the course. **No nodes, no assembly, no `src\`** | none, and none is wanted | 0 |

**The division that matters: a missing or broken NODE is never fixed here.** If a chapter cannot be
written because a node does not exist or misbehaves, the work belongs in the library that owns it,
with a test there — and this repository's job is to have found it. Writing a workaround in a patch
would hide the finding, which is the one thing this pack exists to prevent. Five defects have gone
that route in two days; see the section below.

They compose through **NetTopologySuite**, a library they share rather than an agreement they made.
**Every dependency arrow points at VL.NetTopologySuite** — VL.Mapsui and VL.NetTopologySuite.GeoJSON each depend
on it (so their help patches open working), neither depends on the other, and VL.NetTopologySuite
references nothing of ours. Until 2026-10-18 this line said "none references another", which the
published VL.Mapsui had already made untrue; the GeoJSON package was renamed and joined
`NetTopologySuite.IO` the same day (its ARCHITECTURE.md has why).

**2026-08-22: the `Feature`/`Split` nodes moved from VL.Mapsui to VL.NetTopologySuite**
(`NTS.Feature`), because a feature — geometry + attributes — is a data-model object that must be
constructible without a map engine; every standard and every geometry core in the field layers it
that way, and Mapsui itself converts into its own scene feature at the boundary. The evidence and
the costs are recorded in vl-nettopologysuite's `docs/ARCHITECTURE.md`, "Where a feature lives".
Seven help patches across two repositories were repointed (19 references); the four rungs below
were run through rung 3 the same day, and **rung 4 was discharged 2026-08-23**: Tutorial 08's
live circle runs through `NTS.Feature`'s `Feature` node in the GUI, watched by a person.

### How each one is tested

```powershell
# the libraries - fast, no network, no vvvv. Close vvvv first: it holds the assemblies.
dotnet test D:\2026_Projects\vl-mapsui\test\VL.Mapsui.Tests\VL.Mapsui.Tests.csproj
dotnet test D:\2026_Projects\vl-nettopologysuite\test\VL.NetTopologySuite.Tests\VL.NetTopologySuite.Tests.csproj
dotnet test D:\2026_Projects\vl-geojson\test\VL.NetTopologySuite.GeoJSON.Tests\VL.NetTopologySuite.GeoJSON.Tests.csproj

# here - there is no unit suite, and there should not be. A course is tested by compiling it.
.\tools\Test-VLPackage.ps1                              # static: BOM, ids, links, the rules
.\tools\Compile-HelpPatches.ps1 -OutputDirectory <abs>  # every unit, headless
```

**Four rungs, and each catches what the one below cannot.** Skipping a rung is how every silent
failure in this family got in:

1. **`Test-VLPackage.ps1`** — structure. It cannot tell you a node resolved.
2. **`Compile-HelpPatches.ps1`** — exit 0 means the document **parsed**. It cannot tell you a node
   resolved either: an unimported type is dropped in silence.
3. **Read the generated C#.** This is the rung people skip. A pin fed by nothing compiles as a
   literal (`string Cache_Folder_11 = @"";`) and looks identical to a wired one from the outside.
   Check that values arrive from `__pad_…`, that process nodes are constructed in `__Create__`, **that
   no definition call site reads `default(…)` for a pin you wired** (an untyped or misnamed pin drops
   the link in silence), **and that the `.Update(` calls sit inside `Update()`, not inside `__Create__`** (2026-08-28: a computed
   chain on FrameDelay's `Initial Value` put an entire chapter into `__Create__`; it ran once, every
   readout stayed 0, and three green compiles said nothing).
4. **Open it in vvvv and look.** Two of the five defects below were invisible to every automated
   signal — the layer rebuilt, the counters advanced, the status pins named real folders, and the
   picture did not change. **Never leave vvvv running unattended, and launch only through
   `tools\Open-HelpPatch.ps1`.** After any GUI session run `tools\Normalize-HelpPatches.ps1`.
   When the picture is the control, the numbers can be fetched without a person at the mouse —
   `tools\Capture-Renderer.ps1` clicks on the renderer and saves it as a PNG to read back; the judgement
   still belongs to the person, and the seventh defect above was reported by one before any
   screenshot was taken.

### Known gaps in the libraries — do not rediscover these

- ~~`GradientTheme` is not wrapped~~ **closed 2026-08-23**: `StyleByValue [Mapsui.Styles]` maps a
  numeric attribute onto the range between two styles — choropleth and graduated symbols both.
  15 tests incl. pixel-level; `HowTo Style by a value` **passed rung 4 the same day** (gradient
  seen, the attribute-less square absent by design) — and being the family's first tile-free map
  it found defect six on its first open: `Initial Zoom Level` silently meant nothing without a
  tile layer. Both are in vl-mapsui NOTES.md, 2026-08-23. Remaining there: `ColorBlend`
  multi-stop ramps.
- **Nothing reprojects.** `SphericalMercator` is used internally and never exposed, and no
  `VL.ProjNet` exists. Area and length in lon/lat come out in degrees.
- **No image markers, no callouts, no layer opacity, no raster/DEM reading, no editing.**
- **The map layer cannot be transformed inside VL.Skia** — `PixelSpace.Draw` resets the matrix — and
  nothing produces a texture. Whether rendering the whole scene to a texture works is unmeasured.

Full list with measurements: `D:\2026_Projects\vl-mapsui\docs\MAPSUI-SURFACE.md`.

## What this is

**VL.Overworld is a course, not a library.** It contributes **no nodes**. It declares the three
libraries it teaches, and holds every patch that needs more than one of them.

| repository | what it is |
|---|---|
| `D:\2026_Projects\vl-mapsui` | draws maps: tiles, layers, styles, picking |
| `D:\2026_Projects\vl-nettopologysuite` | geometry — points, lines, polygons, operations |
| `D:\2026_Projects\vl-geojson` | `VL.NetTopologySuite.GeoJSON` — reads and writes the format data arrives in |
| **here** | the chapters that use two or more of them |

The shape is copied from [VL.ExtendedTutorials](https://www.nuget.org/packages/VL.ExtendedTutorials)
and [VL.TheBigBang](https://github.com/chkw-rks/VL.TheBigBang): **no assembly, an empty entry
document, everything in `help\`, and a nuspec that declares the libraries.** ExtendedTutorials'
entry `.vl` is 1322 bytes of nothing, which is exactly right — the alternative is inventing nodes
so the package has something to contribute.

## The rule this repository exists for

> **A patch that needs ONE package belongs in that package's own `help\`. A patch that needs TWO
> OR MORE belongs here — *except* a spine `Tutorial`, which may need one package when the course's
> sequence requires it, and must say why in its own description.**

Both halves are enforced. `tools\Test-VLPackage.ps1` here fails a chapter that names only one
family package **unless its filename starts `Tutorial `**; vl-mapsui's fails a help patch that names
a foreign `VL.*` one. Neither is a convention to remember.

**The exemption exists because a course with a hole at chapter 1 is worse than a duplicated node.**
Every unit with a payoff inside five minutes — a world you can drag, a basemap you can restyle, the
longitude under the cursor — needs VL.Mapsui and nothing else. The rule was written for a
*library's* `help\`, where a foreign dependency opens red for whoever installed that library alone.
**This pack declares all three packages, so a single-package patch here is duplication, never
breakage** — a far smaller cost than sending a beginner elsewhere for lesson one, which is exactly
how the Gray Book loses people: it has no first lesson, it links out to YouTube.

The exemption is narrow on purpose. **A `Prompt` gets none.**

**Why it matters:** everything under a library's `help\` is packed, so a patch needing a package
that library does not depend on opens red for anyone who installed it alone. And the cure is never
to add the dependency — a map engine has no business requiring a GeoJSON reader. An `examples\`
folder was the first attempt and was worse: nothing there is packed, so **no user ever saw it**.

## And the second reason, which matters more

**The chapters are how the libraries get tested**, and the record is now five defects in two days,
none of which the unit suite had.

On **2026-08-16**, one cross-package patch found three that 218 tests had missed:

- `SymbolStyle` drew **0 pixels** for a polygon, silently erasing half a dataset
- the first fix stacked two styles and put a second circle on every point
- a nested `StyleCollection` rendered nothing at all — 156 px where the flat one drew 14884

On **2026-08-17**, the basemap tutorial (then `Tutorial 01`, now `06`) — whose entire lesson is
switching basemaps — found two more on its first run:

- **every tile source shared one cache folder**, so the second basemap you picked never fetched
  anything. Changing the preset appeared to do nothing while every status pin reported success
- **each switch leaked a connection pool**, because the `HttpTileSource` was rebuilt along with the
  layer and BruTile never releases one

Note the shape of all five. **Not one is an arithmetic error; every one is about composition or
lifetime** — two styles meeting, two packages meeting, two tile sources meeting one cache. A suite
organised one node at a time cannot contain them, which is an argument about test *shape* rather
than test count. The second pair also needed something the tests structurally lack: **a person
looking at the picture.** Every automated signal said the switch had worked.

**This pack is a standing integration test that happens also to teach**, which is why it has a
compile harness and is a package rather than a folder of files.

## Working rules carried from the sibling repositories

Read `D:\2026_Projects\vl-mapsui\docs\RULES.md` and `docs\VL-PATCH-XML.md` before editing a `.vl`.
The ones that bite hardest here:

1. **Opening a document in vvvv is running it.** Read the value and close. Never leave it running
   unattended, never start it in the background. **Launch only through
   `tools\Open-HelpPatch.ps1`** — this pack needs **six** package repository folders, and vvvv
   ignores a repository that does not exist, so a missing one shows up as an error naming something
   else entirely.
2. **`Enabled` is off by default** on anything that fetches. Whoever opens a chapter has not agreed
   to anything yet; OSM's tile policy is a real constraint, not etiquette.
3. **A `.vl` is UTF-8 with BOM**, every `Id` exactly 22 characters starting `[A-V]`, unique within
   its document. `tools\New-VLId.ps1` generates them — never derive one by editing a character.
4. **Multi-step `.vl` edits go in a script FILE, not an inline command block.** An inline
   here-string terminator with an argument after it wrote PowerShell source into a patch on
   2026-08-16; the XML still parsed, `vvvvc` still compiled it, and only the validator noticed.
5. **Validate before committing, in a separate step.** A check whose result arrives after the push
   is not a gate.
6. **NOTES.md is the failure log, and it is read BEFORE composing, not after failing.** This file
   and PATCH-GRAMMAR.md record what works; the siblings' NOTES.md record what was tried and how it
   died — and rungs 1–3 cannot catch a recorded dead end, because parse-and-resolve says nothing
   about pixels. Tutorial 08's first draft rebuilt one (2026-08-23); the rule and the two
   sanctioned map-act directions are in `docs/PATCH-GRAMMAR.md`, "The map act".

## Before adding a unit, read `docs/CURRICULUM.md`

**The order is derived, not invented — and it has been corrected twice.** The first outline was
invented outright. The second was derived from FOSS4G GeoAcademy's GST 101 and still put a
vocabulary lesson at the door, because GST 101 is a graded university course and its reader cannot
leave. `docs/CURRICULUM.md` carries the sources, their licences, the evidence, and both corrections.

Four things from it that constrain the work:

- **GST 101 is the coverage checklist, not the sequence.** It answers "do we teach what the field
  considers core?" It does not name or order the units.
- **Name a unit by what the reader ends up with; put the concept in the subtitle.** The evidence is
  in-community and free: VL.TheBigBang opens on `Explanation 01. Types and IOBoxes` and renders
  nothing until chapter 8 of 45; the NODE Institute's paid beginner class opens on "create your
  first visual compositions" and is in 3D by session 2.
- **Only [FOSS4G GeoAcademy](https://github.com/FOSS4GAcademy) may be borrowed from as text** —
  CC-BY 3.0, attribution required. QGIS Training Manual is CC BY-**SA** and would spread share-alike
  into our MIT patches; Geocomputation with R is CC-BY-**NC-ND** and may only be cited.
  **The 30DayMapChallenge's licence is unverified** — its day *names* are used as evidence here, but
  check before any prompt description reaches a shipped patch.
- **A unit with no source is allowed but must say so.** Several prompts have none, because a desktop
  GIS has neither a frame loop nor a cursor to ask. A stated decision, not an accident.

## Two tiers, and the filename says which

```
help\Tutorial 01 ….vl     the spine. Ordered, numbered, each adds exactly one capability
help\Explanation ….vl     proves one fact. Unordered, skippable; the title IS the assertion
help\Prompt ….vl          unordered, unnumbered, skippable, no prerequisites
```

**Three genres now, still two tiers.** `Explanation` arrived 2026-08-23 with
`Explanation The map is not to scale`, and the reason it is not a `Prompt` is the definition: a
prompt is a **permission** ("two colours only", "out of this world"), and that patch is a
**demonstration**. It is not a `Tutorial` either, because it adds no capability to the sequence —
it splits one off a Tutorial that was carrying two lessons at once. `Help.xml` gained an
`Explanations` topic; the validator already accepted the prefix.

**How that split was decided, because the test is reusable:** two patches belong apart when they
answer *different questions* and one of them can do something the other structurally cannot.
Tutorial 10 asks *why are there different maps?* and therefore cannot have a basemap (tiles exist
in exactly one projection). The Explanation asks *how wrong is THIS map, HERE?* and therefore can.

**Numbering is a claim that order matters, so it is spent only on the spine.** Number everything and
the numbers become noise, and a reader arriving at unit 05 feels late — when the entire point of the
prompt tier is that they are not. [The Coding Train](https://thecodingtrain.com/tracks) says the same
in its own words: Main Tracks "you can follow like a course syllabus", Side Tracks "don't necessarily
need to be watched in order".

A **prompt** is phrased as a permission, not an instruction: a material restriction ("two colours
only") or a subject ("out of this world"), never "learn X". Tone from Genuary — *"You don't have to
follow the prompt exactly. Or even at all."*

The prefixes extend vvvv's existing `Explanation` / `HowTo` / `Example` convention, which is already
three-quarters of Diátaxis. `Tutorial` is the genre Diátaxis says those three are missing.

`Help.xml` carries the tags and groups the units into the two tiers, and the validator checks it
against the disk in both directions.

## The dev loop, and the one step that is not optional

Nothing is published. Every node a chapter uses comes off a sibling's `dist\` folder on disk, so
the loop never touches nuget.org:

```
1. close vvvv                        build refuses while it holds the assemblies, and says so
2. change a library -> run THAT library's .\pack.ps1
3. here:  .\tools\Compile-HelpPatches.ps1      <- the integration test
4.        .\tools\Open-HelpPatch.ps1 "name"    -> read -> close
```

**Step 2 is mandatory, and the reason is not obvious.** Every package sits at `0.0.1-alpha` and the
version never changes during development. **NuGet sees a matching version, uses its cache, and
never looks at the feed** — so a library you just rebuilt is silently ignored and you spend half an
hour debugging yesterday's code. All three siblings' `pack.ps1` evict the stale copy from both
`%USERPROFILE%\.nuget\packages` and vvvv's `package-cache`; skipping `pack.ps1` is what reopens the
hole.

**Step 3 is why this pack is worth its weight.** Change a pin name in a library and the compile
here goes red — `VisibleRange doesn't have a pin called "Result"` is a real one from 2026-08-16.
A library's API cannot move without a chapter telling you.

### When to publish

`VL.NetTopologySuite` depends on nothing of ours; `VL.Mapsui` and `VL.NetTopologySuite.GeoJSON` depend on
VL.NetTopologySuite (VL.NetTopologySuite.GeoJSON on 0.0.3-alpha, the first with `GetAttribute`); this pack depends on
all three. **Publish in that order or an install fails.**

**But not yet.** A published version is permanent — nuget.org cannot delete, only unlist, and this
family already spent a day on the consequences of one published alpha (`VL.GIS 0.2.0-alpha`, which
declares BruTile 6 and breaks VL.Mapsui; the fix exists in source and was never published). Mean-
while the same `0.0.1-alpha` gets repacked a dozen times a day here, which is flatly incompatible
with permanence.

The signal to publish is **the node surface going a week without moving**, plus enough chapters to
learn from. Until then `Test-Install.ps1` in each library already simulates a real install locally:
NuGet resolves the real dependency graph into a temp folder, and the help patches are compiled
**from the installed package**.

This repository has no `build.ps1` or `pack.ps1` yet — there is nothing to compile. One is needed
before it can be published; `nuget pack VL.Overworld.nuspec` has been verified by hand to produce
the right contents.

## Commands

```powershell
# validate: BOM, ids, references, the cross-package rule, Help.xml, the nuspec
.\tools\Test-VLPackage.ps1

# the real test - compiles every chapter against all three siblings' packages.
# Needs each sibling's pack.ps1 to have run first.
.\tools\Compile-HelpPatches.ps1 -OutputDirectory <abs-dir>
#   exit 0 means the document PARSED. Read the generated C# to see the nodes RESOLVED.

# open one, read it, close it
.\tools\Open-HelpPatch.ps1 -List
.\tools\Open-HelpPatch.ps1 "Drawing GeoJSON"

# or without a command line: double-click Open-Chapter.cmd in the repository root.
# A window lists the chapters; Open goes through Open-HelpPatch.ps1 (same gate, same
# refusals, printed in the log box), and a second button runs Normalize afterwards.

# rung 4's camera: photograph the running renderer, optionally clicking in it first (a click is the
# GROW bang in Grow a town). Refuses to click if another window covers the renderer. Never launches
# or closes vvvv.
.\tools\Capture-Renderer.ps1 -RightClicks 1 -Clicks 11 -Out grow11.png
.\tools\Capture-Renderer.ps1 -Clicks 20 -EachClick -Out seq\p.png   # one PNG per click

# after any GUI session - vvvv repins dependency versions and saves Enabled=True
.\tools\Normalize-HelpPatches.ps1
```

`tools\Get-PackageRepositories.ps1` is the single source of truth for the six repository folders
and three feeds. Both other scripts read it. It exists because that list was written out twice next
door and cost two launches.

## Assets

Every file in `help\Assets\` gets a row in `THIRD-PARTY-NOTICES.md` **before** it is committed.
Geographic data almost always carries a licence, and several require attribution wherever the data
is *shown* rather than merely redistributed — which is a working constraint on anyone building a
map, and part of what chapter 09 teaches.

## The checked-in `.vl` is the source of truth. Never regenerate one.

The basemap tutorial (now `Tutorial 06`) was first *generated* — a script derived it from vl-mapsui's
`HowTo Drive the map with the mouse.vl`, deleting and rebuilding the file each run. That was the
right way to get a patch that compiles. **It stopped being right the moment the patch was arranged
by hand**, on 2026-08-18, and re-running that script now would silently destroy the arrangement.

This reverses nothing; it is the rule vl-mapsui already carries, arriving here for the same reason:

> Regenerating turned out to be the more destructive of the two once a patch was in use: it
> discarded a layout arranged by hand in the GUI.

So: **edit in place, and validate every edit** — anchor each change on a match that occurs exactly
once and fail loudly otherwise, then check ID legality and uniqueness, dangling link endpoints, the
BOM, an XML parse, `tools\Test-VLPackage.ps1`, and a `vvvvc` compile.

### What the hand-arranging changed, and why it is worth preserving

Reading the diff taught two things a generator would not have produced:

- **Things that belong together go on the same rows.** The six basemap URLs and their six credits
  now sit in two columns at the same six vertical positions, so "this credit belongs to that
  basemap" is something the eye establishes. The generated version had them 700 units apart because
  the strings are long — which hid the one design rule the chapter exists to teach.
- **A short label next to a control beats a paragraph about it.** The long explanation stayed, moved
  aside into a tall column; what got *added* was two one-line labels — an arrow beside the `Basemap`
  knob, and "if you don't have a scroll wheel, click here" beside the zoom buttons. Nobody opening a
  patch reads sixty lines first. They do read the label touching the thing they are about to click.

Generated patches run. Arranged patches get read. **A chapter has to do the second.**
