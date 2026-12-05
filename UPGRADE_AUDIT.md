# Asset Upgrade & Publication Audit — `reed-bed-wetland`

- **Local Path:** `C:\github\poiesis\reed-bed-wetland`
- **Target GitHub Repository:** `https://github.com/qualia-poiesis/reed-bed-wetland` (**NOT ON GITHUB**)
- **Asset Family:** `manufactured_enclosure_extract_organisms`
- **Assigned Execution Batch:** **Wave 3 — Domain-Boundary (DOM-AX-1): Move Living/Cultivar Taxa to Eco-Intent & Strip Baked Organisms from Poiesis**
- **Involves Human Beings (`selfhood.n3` / `agency.n3`):** `True`
- **Synth `0.0.41.22` `verify-outputs` Status:** `fail`
- **Active `webizen-website` References:** None wired yet

---

## 1. Current Container, Geometry & Binary State

| Deliverable / Check | Present / Value | Notes |
| :--- | :--- | :--- |
| **`.hmc` Container (`QBDL` v1)** | `1` file(s) | `reed-bed-wetland.hmc` (`4.65 MiB`, `18` entries, valid=`True`) |
| **Streaming LODs (`dist/lods/*.10d`)** | `3` file(s) | Target: `lod0`, `lod1`, `lod2` (+ `rhizosphere` for flora) |
| **Compiled `.q42` Vaults** | `artefact.q42, index.q42, reed-bed-wetland-gtop.q42` | Target: `index.q42` + `artefact.q42` |
| **Matter `.m64` / Field `.emf` / Audio `.qac`** | `m64=1`, `emf=1`, `qac=0` | Bidirectionally coupled physical & spectral sidecars |
| **VibeScript Recipe (`reed-bed-wetland.vibe`)** | `33` morphism calls (`22` distinct) | `actuation.vibe` present: `True` |
| **Git State** | `init=False`, `commits=0`, `dirty=0` | Remote: `UNSET` |

### Binary `.10d` Envelope Inspection

| `.10d` File | Header | Verts / Tris | Metric AABB (`min` -> `max` m) | Diag (m) | `HOLO` `0x0306` | `MSTR` `0x0304` | `CBLD` `0x0305` | `MAT4` / `UV01` / `SKL` |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| `reed-bed-wetland-pbr.10d` | `v2` | `76` / `128` | `[-2.18, 0.0, -1.05]` -> `[2.18, 0.55, 1.05]` | `4.8705` | `True` | `True` | `True` | `MAT=True, UV=True, SKL=SKL2, EONT=True` |
| `reed-bed-wetland.10d` | `v2` | `76` / `128` | `[-2.18, 0.0, -1.05]` -> `[2.18, 0.55, 1.05]` | `4.8705` | `True` | `True` | `True` | `MAT=True, UV=True, SKL=SKL2, EONT=True` |

---

## 2. Ontological, SHACL/N3 & W3C Solid Alignment Status

- **`manifest.q42.yaml` (`yaml-ld-q42` v2):** `True` | **`L0`–`L6` Strata:** `True` (`L6_QuantumPhysics`: `True`)
- **10D Coordinates:** `False` | **3 Delivery Profiles (`film`/`open_world_game`/`cartoon`):** `False` | **Component/Organ BOM:** `False`
- **N3Logic (`.n3`) Files:** `2` | **SHACL (`shapes.shacl.ttl`) Files:** `1` | **ShEx (`.shex`) Files:** `0` | **Legacy OWL Axioms Present:** `False`
- **QUDT Physical Units:** `True` | **Human-Being Grounding (`selfhood.n3` / `agency.n3`):** `False` | **W3C Solid Exit Metadata:** `False`
- **Google Colab High-RAM Ontology Burst Candidate (`synth colab`):** `True` *(strictly native QualiaDB/Synth runtime, `disallow_third_party_rdf_engines: true`)*

### Recommended External Ontology Bindings (`C:\github\lod-cloud\lod-q42-ontology-index.jsonld`)
- **`agrovoc`** (*AGROVOC*, tier `T2_ArchiveOrOboStep`, direct RDF/N3/SHACL, **Colab High-RAM Burst**)
- **`bioportal-ncbitaxon`** (*NCBI organismal classification*, tier `T1_DirectQ42Ready`, migrate OWL -> SHACL+N3, **Colab High-RAM Burst**)
- **`artxscienceinternational-wikidata`** (*Wikidata entry for Art × Science International*, tier `T1_DirectQ42Ready`, direct RDF/N3/SHACL)
- **`dbpedia`** (*DBpedia*, tier `T1_DirectQ42Ready`, migrate OWL -> SHACL+N3, **Colab High-RAM Burst**)

---

## 2B. Semantic Spatial, Horizon & Boundary Description (`GTOP` `0x0300` + `RCC8` `.q42` + `.m64`)

- **Current `GTOP` (`0x0300` Geometry-Topology Complex) in `.10d`:** `False` | **Primary Terrain/Hydrology Substrate:** `True`
- **Role in Spatial Scripting:** Primary Landscape / Corridor / Hydrological Substrate Twin — serves as the authoritative spatial boundary & horizon provider queried by all placed flora (root IK), vehicles (traction/grade), buildings (footings), and fauna (navigation/wading).

### Required Structured Boundary, Horizon & Socket Contracts
- **Vertical Stratigraphic & Hydrodynamic Horizons (`.m64` `M64StrataColumnRecord` + `M64PhaseJunctureRecord`):** per Hilbert DGGS cell `h_terrain(x,z)` + surface normal/slope, `h_water(x,z)` + flow vector/flood stage, and 6-layer SLGA soil horizons (`O/A/B/C` -> `saprolite` -> `h_bedrock(x,z)` + `phreatic_water_table_m`) queried by tree `SKL2` root-skeleton clamping and Bekker-Wong/Mohr-Coulomb tire contact (`couple_continuum_xpbd`).
- **Horizontal Surface Regime & Corridor Zone Polygons (`GTOP` `0x0300` 2-cells + `synthesize_corridor_and_isogloss`):** typed semantic regions (`carriageway_lane`, `gravel_shoulder`, `drainage_swale`, `cut_fill_batter`, `footpath_trail`, `riparian_buffer`, `wading_ford_zone`, `civic_pad_clearing`, `conservation_exclusion_zone`).
- **Topological Seam Links & NavMesh Portals (`filter_gpu_vbd_contact_and_seam_links` + `navigate_funnel_orca`):** 1-cell curb/bank/waterline/fence boundary seams, accessible grade portals (`<= 1:14`), vehicle turnout laybys, and wildlife crossing corridors.
- **Situated Place-Time & Deontic Land-Care Predicates (`encode_spatial_predicates_and_situated_place_time` + `Rcc8ConfigurationShape`):** `RCC8` containment/adjacency (`NTPP`, `EC`, `PO`) + QUDT soil pH/moisture/bearing-capacity + SHACL excavation/clearing gates.

---

## 2C. Responsive `.q42` Environmental Logic, Online Botany Datasets, Variants & Foliage Architecture

- **Responsive Interaction Vault (`SLG-VM` `N3Logic` inside `.hmc`):** `dist/artefact.q42` (currently has `N3Logic` rules: `False`)
- **Multi-Variant `TwinFamilyManifest` (`variant_matrix.rs`) Present:** `False` | **`PROC` (`SectionType=18`) Procedural Seed Section:** `True`
- **Variant & Seeded Diversity Target:** Optional operational state / configuration variants via `IOVR` (`0x0302`) instance overrides (`new`, `weathered`, `deployed`, `stowed`).

### Declarative Cross-Entity & Responsive Environment Rules (`.q42` + `actuation.vibe`)
- **Responsive Human-Environment & Microgrid/Water Coupling (`N3Logic` in `artefact.q42`):** React declaratively to natural-person proximity/occupancy (threshold lighting, accessible door assist, acoustic damping), weather/environmental fields (rainwater roof-harvest flow into tank `.q42`, solar `.emf` irradiance -> battery SOC, high-wind awning/rotor safehold), and terrain contact (vehicle tire rutting/grass depression).

---

## 3. Rigging, Animation, Runtime Scripting, Triggers/Macros & Tiny-LLM (`p64`) Readiness

- **Current `.10d` Binary Sections:** `SKL1/SKL2=True` | `EONT (SectionType 17 Affordance Table)=True` | `MRP1 Morphs=False`
- **Current `source/actuation.vibe` State:** `stub_only` (`919 B`, canonical `on_tick`/`on_trigger`/`on_macro` hooks=`False`)
- **Required Rigging & Articulation:** Architectural & civics mechanism SKL2 rig (`hypermedia.kinetics.compile_skl2_rig`): `foundation_root` (`y=0`), operable `entry_doors` / `accessible_stall_doors` (hinged/sliding with ergonomic clearance), `ventilation_louvers_windows`, active utility rotors/actuators (e.g., windpump rotor+vane, hoist trolley, solar tilt, tap/standpipe), and structural wind-load modal deflection (`HOLO` `0x0306`).
- **Required Animation Clips / Blendspaces (`ABSM` / `NLA`):** `idle_ambient_utility_operation`, `entry_door_accessible_open_close`, `ventilation_or_shade_adjust`, `primary_utility_cycle (water draw / solar charge / hoist / market shutter)`, `wind_load_structural_harmonic`

### Required Event Triggers (`IntentBus` / `DirectSpaceState` / Environmental)
- `trigger.person_approach_threshold (natural person within 1.8 m -> highlight accessible affordances & door interaction)`
- `trigger.resource_threshold_alert (potable tank level / battery SOC / greywater capacity -> emit cooperative stewardship notice)`
- `trigger.community_activity_schedule (civics scenario activation -> transition lighting, shutters, and acoustic ambience)`

### Required Multi-Step Composable Macros (SHACL-Gated)
- `macro.open_for_community_use: check SHACL safety/stewardship gate -> unlock & open shutters/doors -> enable utility ports & diegetic HUD`
- `macro.stewardship_clean_and_secure: cycle wash/sanitation check -> log cooperative contribution in `.q42` -> close shutters -> standby power`

### Future Tiny-LLM (`.p64`) Preparation Contract *(Interface Prep Only — Model Weights Separate)*
- **EONT & AI Tool Projection:** Invoke `qualia.twin.evaluate_ethogram_and_entity_affordance` with `export_ai_tools: true` so every `AffordanceBinaryRecord` (`action_id`, preconditions, state deltas, `animation_clip_id`) exports a deterministic tool/macro descriptor.
- **Governed Token Decoding (`infer.decode.governed_token_step`):** Pin stable 64-bit `action_id` & `macro_id` symbols in `ontology/*.n3` so a future tiny `.p64` model (`infer.decode.governed_token_step`) selects only valid, grammar-constrained action/macro IDs — never raw joint floats.
- **Compact Observation Slot Summary:** Expose `summarize_observation(instance_state_64)` in `source/actuation.vibe` emitting <= 16 named semantic slots (< 128 tokens) for tiny-LLM context windows.
- **Closed-World SHACL + Deontic Firewall:** Gate every LLM-proposed trigger/macro through `shacl_credential_gate` + `deontic_govern` (`qualia-agency.shacl.ttl`) before `QualiaPortal` executes any `SKL2` motor or port mutation.

---

## 4. Required Updates Before Initial Release (`11` Items)

1. [ ] **[DOM-AX-1 Strip Baked Living Organisms (`made:*`) -> `AREF` to `eco-intent`]** Keep ONLY the manufactured lined gravel treatment cell, weir, and greywater inlet/outlet plumbing in `qualia-poiesis`; extract `made:Reed` into `eco-intent/phragmites-australis` via `AREF`.
2. [ ] **[Structured Semantic Spatial & Boundary Description (`GTOP` `0x0300` + `RCC8` `.q42`)]** Seal anchored `GTOP` geometry-topology graph (`qualia.topology.harbour_gtop_geometry_graphs`, currently `GTOP=False`) + `RCC8`/situated spatial predicates (`qualia.q42.encode_spatial_predicates_and_situated_place_time`) encoding footprints, horizon/enclosure boundaries, clearance zones, NavMesh portals, and 3D socket anchors for deterministic VibeScript/SHACL scripting.
3. [ ] **[Responsive Environmental & Cross-Entity Logic (`dist/artefact.q42` inside `.hmc`)]** Author zero-heap `N3Logic` (`SLG-VM`) interaction rules in `ontology/` -> `dist/artefact.q42` coupling `GTOP`/`RCC8` contact, `EONT` affordances, and `actuation.vibe` (e.g., walk-through grass parting, herbivore grazing morph + physiological regrowth, perching/browsing, weather/soil/microgrid feedback).
4. [ ] **[Runtime Scripting & Macros (`source/actuation.vibe`)]** Upgrade `actuation.vibe` (currently `stub_only`, `919 B`) to implement `on_spawn`, `on_tick`, `on_trigger`, `on_macro`, and `summarize_observation` driving `SKL2` clips `['idle_ambient_utility_operation', 'entry_door_accessible_open_close', 'ventilation_or_shade_adjust']`.
5. [ ] **[Tiny-LLM (`.p64`) Readiness Contract]** Project `export_ai_tools: true` (`qualia.twin.evaluate_ethogram_and_entity_affordance`) + grammar-constrained `action_id`/`macro_id` lexicon and SHACL/deontic firewall hooks so a future tiny `.p64` model can safely trigger macros without re-authoring the asset.
6. [ ] **[10D Coordinates]** Add `coordinates_10d: [q, v, w, x, y, z, t, alpha, mu, sigma]` in `manifest.q42.yaml`.
7. [ ] **[Three Delivery Profiles (`FILM` / `GAME` / `TOON`)]** Declare distinct `film`, `open_world_game`, and `cartoon` delivery profiles in `manifest.q42.yaml` (`ID-04`).
8. [ ] **[Hierarchical Component/Organ BOM]** Populate `components:` (for `poiesis`) or `organs:`/`anatomical_parts:` (for `intenteco`) with distinct part DIDs (`REQ-MADE-001`).
9. [ ] **[Epistemic Zone & Commons Policy Fix]** Change `epistemic_zone: "fiction"` / `fiction: true` to `epistemic_zone: "reality"` (`fiction: false`) and declare `licence_policy: "PermissiveCommons"`.
10. [ ] **[Human-Being Ontology Grounding (`involvesHumanBeings: true`)]** Bind operator/occupant/steward affordances and safety/ergonomic clearances to `qualiaDB/core-ontologies/selfhood.n3`, `agency.n3`, and `qualia-agency.shacl.ttl`.
11. [ ] **[Git Init & Clean v1 Release]** Initialize Git repository (`main` branch), add `.gitignore`, set `origin` to `https://github.com/qualia-poiesis/reed-bed-wetland.git`, and push single clean post-upgrade commit.

## 5. Desirable / High-Grade Enhancements (`2` Items)

1. [ ] **[W3C Solid Exit Strategy Metadata]** Add W3C Solid Pod export mappings (`solid:TypeIndex`, `acp:AccessControl`, lossless `.q42` <-> `.ttl`/`.nq` roundtrip provenance) aligned with `lod-cloud/solid_exit_exporter.py`.
2. [ ] **[193-Row Deliverable Dossier (`dossier/claims.json`)]** Populate/refresh pinned catalogue `2026-10-24.2` deliverable ledger (`model-completion-claims.md`).

---

## 6. Morphisms Currently Invoked in Source `.vibe`

`hypermedia.electromagnetics.compile_emf`, `hypermedia.electromagnetics.render_spectral_slice`, `hypermedia.geodesy.compile_m64`, `hypermedia.kinetics.bind_skin_and_morphs`, `hypermedia.kinetics.compile_skl2_rig`, `hypermedia.kinetics.evaluate_nla_channelbag`, `hypermedia.kinetics.interpolate_motor_fti`, `hypermedia.kinetics.solve_two_bone_ik`, `hypermedia.kinetics.step_cartoon_kinetics`, `hypermedia.kinetics.step_island_xpbd`, `hypermedia.manifold.compile_10d_pbr`, `hypermedia.manifold.loft`, `hypermedia.manifold.simplify`, `hypermedia.manifold.sweep_assembly_profile`, `hypermedia.radiance.encode_rgba_png`, `hypermedia.surface.compile_bsdf_graph`, `hypermedia.surface.compute_mikktspace`, `hypermedia.surface.pack_pbr_set`, `hypermedia.surface.synthesize_maps`, `hypermedia.surface.unwrap_slim`, `qualia.manifold.compile_ssm1_and_eont_affordances`, `qualia.topology.harbour_gtop_geometry_graphs`
