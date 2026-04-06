# IEDF System Architecture

Version: 0.1.0-draft
Status: Normative
Last Updated: 2026-03-06

---

## Overview

This document defines the high-level architecture of the Intelligent Electronics Design
Format (IEDF). The architecture is organized around three principles: layered separation of
concerns, a graph-based canonical data model, and deterministic derived output generation.

IEDF is not a single file format -- it is an architecture for representing, validating,
transforming, and evolving electronics designs. The format itself (a `.iedf` container file)
is one artifact of this architecture. The validation pipeline, AI interaction model, and
derived output pipeline are equally fundamental.

---

## 1. Three-Layer Architecture

IEDF is organized into three distinct layers. Each layer has a single responsibility, and
layers interact only through defined interfaces.

```
+=========================================================================+
|                                                                         |
|                         SEMANTIC LAYER                                  |
|                     (Typed Property Graph)                              |
|                                                                         |
|   Nodes:  Component, Net, Pin, Pad, Trace, Via, Rule, ...              |
|   Edges:  symbol_to_component, pin_to_net, trace_to_net, ...           |
|   Attrs:  geometry, intent, constraints, provenance                    |
|                                                                         |
+=========================================================================+
                                  |
                    Serialized as |
                                  v
+=========================================================================+
|                                                                         |
|                         DOCUMENT LAYER                                  |
|                         (JSON Files)                                    |
|                                                                         |
|   design.json      - Root document, project metadata, design hash      |
|   components.json  - Component definitions and placements              |
|   nets.json        - Net definitions and connectivity                  |
|   geometry.json    - Board outline, zones, copper pours                |
|   stackup.json     - Layer stackup, materials, thicknesses            |
|   rules.json       - Design rules, constraints, parameters            |
|   schematic.json   - Schematic sheets, symbols, wires                 |
|   history.json     - Patch history, hash chain                         |
|                                                                         |
+=========================================================================+
                                  |
                    Packaged into |
                                  v
+=========================================================================+
|                                                                         |
|                         CONTAINER LAYER                                 |
|                      (ZIP Archive - .iedf)                              |
|                                                                         |
|   mimetype              - "application/vnd.iedf+zip" (uncompressed)    |
|   META-INF/             - Container metadata                           |
|     manifest.json       - File inventory, checksums, format version    |
|   design/               - JSON document files                          |
|     design.json                                                        |
|     components.json                                                    |
|     nets.json                                                          |
|     ...                                                                |
|   schemas/              - JSON Schema files (self-contained)           |
|   history/              - Patch log                                    |
|     history.json                                                       |
|   derived/              - Generated outputs (optional)                 |
|     gerber/                                                            |
|     drill/                                                             |
|     bom.csv                                                            |
|                                                                         |
+=========================================================================+
```

### Layer 1: Semantic Layer (Typed Property Graph)

**Responsibility:** Represent the complete design as a machine-readable graph with full
engineering semantics.

The semantic layer is the authoritative representation of the design. It is an in-memory
typed property graph where:

- **Nodes** represent design objects (components, nets, pins, pads, traces, vias, rules,
  schematic symbols, board outlines, etc.)
- **Edges** represent relationships between objects (pin-to-net connectivity,
  symbol-to-component mapping, rule-to-object constraint bindings)
- **Properties** carry all data: geometry (integer nanometer coordinates), electrical
  parameters, design intent, provenance, and metadata

The semantic layer is abstract. It is not a file -- it is the logical data model that all
other layers serialize, validate, and derive from.

Key properties:
- Every node has a UUIDv7 identifier (stable, time-ordered, globally unique)
- Every node has a `type` field from a closed enumeration
- Edges are typed and directional, with `source` and `target` UID references
- The graph is acyclic within each domain but may have cross-domain cycles (e.g.,
  a component references a rule which references the component)

### Layer 2: Document Layer (JSON Files)

**Responsibility:** Serialize the semantic graph into a set of well-defined JSON documents,
each with a corresponding JSON Schema.

The document layer splits the graph into domain-specific JSON files for practical reasons:

1. **Partial loading.** A BOM generator needs only `components.json`, not the full geometry.
2. **Parallel editing.** Two designers can work on `schematic.json` and `rules.json`
   independently with minimal merge conflicts.
3. **Incremental validation.** Changing a design rule requires re-validating `rules.json`
   and affected constraint references, not the entire design.

Each JSON file is self-describing:

```json
{
  "$schema": "https://iedf.org/schemas/v0.1/components.schema.json",
  "iedf_version": "0.1.0",
  "document_type": "components",
  "content": [ ... ]
}
```

Serialization rules (enforced by Principle 2: Deterministic Representation):
- RFC 8785 JSON Canonicalization Scheme (JCS)
- Integer nanometer coordinates (no floating-point in geometry)
- Sorted keys, canonical array ordering by UID
- UTF-8 encoding, no BOM, no trailing whitespace

### Layer 3: Container Layer (ZIP Archive)

**Responsibility:** Package all JSON documents, schemas, metadata, and optional derived
outputs into a single distributable file.

The container is a standard ZIP archive with the `.iedf` extension. Design choices:

- **ZIP format.** Universally supported. Can be opened with any archiver. Individual files
  are extractable without specialized tools.
- **`mimetype` file first.** The first entry in the ZIP archive is an uncompressed file
  named `mimetype` containing the string `application/vnd.iedf+zip`. This enables MIME
  type detection by reading the first bytes of the file (same convention used by ODF, EPUB,
  and OOXML).
- **Manifest.** `META-INF/manifest.json` lists every file in the container with its SHA-256
  checksum, size, and document type. This enables integrity verification without parsing
  the JSON files.
- **Self-contained schemas.** The `schemas/` directory contains the JSON Schema files used
  to validate the design documents. This ensures the file can be validated even without
  network access.

```json
{
  "manifest_version": "1.0",
  "iedf_version": "0.1.0",
  "design_hash": "a1b2c3d4e5f6...",
  "created_at": "2026-03-06T12:00:00.000Z",
  "files": [
    {
      "path": "design/design.json",
      "type": "design_root",
      "sha256": "...",
      "size": 4096
    },
    {
      "path": "design/components.json",
      "type": "components",
      "sha256": "...",
      "size": 28672
    }
  ]
}
```

### Layer Interaction

```
                Read / Query
Application  ──────────────>  Semantic Layer
                                    |
                              Serialize (JCS)
                                    |
                                    v
                              Document Layer
                                    |
                              Package (ZIP)
                                    |
                                    v
                              Container Layer (.iedf file)
```

The flow is bidirectional:

- **Writing:** Application builds the semantic graph, serializes to JSON documents,
  packages into ZIP container.
- **Reading:** Application opens ZIP container, extracts JSON documents, deserializes into
  semantic graph.
- **Querying:** Application works entirely at the semantic layer. Graph traversal, AI
  processing, rule checking -- all operate on the typed property graph, never on raw JSON.

---

## 2. Design Graph Model

### Graph Structure

The IEDF design graph is a typed property graph with the following formal definition:

```
G = (N, E, T_n, T_e, P)

Where:
  N   = Set of nodes (design objects)
  E   = Set of directed edges (relationships)
  T_n = Node type function: N -> NodeType
  T_e = Edge type function: E -> EdgeType
  P   = Property function: (N | E) -> Properties
```

### Node Types by Domain

IEDF defines 19 node types organized into 7 domains:

```
Domain              Node Types                          Count
---------------------------------------------------------------
Project             Project, DesignVariant                  2
Component           Component, Footprint, Pad, Pin          4
Net                 Net, NetClass                           2
Schematic           SchematicSheet, SchematicSymbol,        3
                    SchematicWire
PCB                 BoardOutline, TraceSegment, Via,        5
                    CopperZone, Keepout
Rules               DesignRule, ConstraintSet               2
Manufacturing       LayerStackup                            1
---------------------------------------------------------------
                                                    Total: 19
```

Each node type has a defined set of required and optional properties. All nodes share a
common base:

```json
{
  "uid":         "UUIDv7 - globally unique, time-ordered",
  "type":        "string - node type from closed enumeration",
  "created_by":  "UUIDv7 - patch UID that created this node",
  "created_at":  "ISO 8601 timestamp",
  "modified_by": "UUIDv7 - patch UID that last modified this node",
  "modified_at": "ISO 8601 timestamp"
}
```

### Edge Types

IEDF defines 7 core edge types that connect nodes across domains:

```
Edge Type               Source              Target            Cardinality
-------------------------------------------------------------------------
symbol_to_component     SchematicSymbol     Component         1:1
component_to_footprint  Component           Footprint         1:1
pin_to_pad              Pin                 Pad               1:1
pin_to_net              Pin                 Net               N:1
pad_to_net              Pad                 Net               N:1
trace_to_net            TraceSegment        Net               N:1
rule_to_object          DesignRule          (any node)        N:M
-------------------------------------------------------------------------
```

All edges are first-class graph objects with their own UIDs, properties, and provenance.
Edges are directional but traversable in both directions (forward lookup by source,
reverse lookup by target).

### Graph Neural Network Compatibility

The typed property graph maps directly to GNN input formats:

```
Node feature matrix X:
  - Each row is a node
  - Features are type-specific numerical encodings
  - Categorical properties (type, layer) are one-hot encoded
  - Geometric properties (coordinates, dimensions) are normalized integers

Adjacency matrices A (one per edge type):
  - A_pin_to_net[i][j] = 1 if pin i connects to net j
  - A_trace_to_net[i][j] = 1 if trace i belongs to net j
  - etc.

This is the native input for:
  - PyTorch Geometric: HeteroData with node and edge types
  - DGL: Heterogeneous graph with typed edges
  - Standard message-passing GNN architectures
```

### Example Queries on the Design Graph

The graph structure enables powerful queries without specialized parsers:

| Query | Graph Operation |
|---|---|
| "Find all components on net VBUS" | Traverse `pad_to_net` edges where target = VBUS net UID; collect source pad UIDs; traverse `pin_to_pad` reverse to get component UIDs |
| "Which rules constrain trace T1?" | Traverse `rule_to_object` edges where target = T1 UID; collect source rule nodes |
| "List all unconnected pins" | Find Pin nodes with no outgoing `pin_to_net` edges |
| "What is the schematic symbol for component U3?" | Traverse `symbol_to_component` reverse from U3 UID |
| "All traces on layer F.Cu for net GND" | Filter TraceSegment nodes where `layer == "F.Cu"`; follow `trace_to_net` edges; filter where target = GND net UID |

---

## 3. Derived Output Pipeline

### Principle: Derived, Not Hand-Edited

Manufacturing outputs (Gerber, drill files, BOMs, etc.) are never created manually or
stored as canonical data. They are derived from the design graph through deterministic
renderers. The design graph is the single source of truth.

```
                        +---------------------+
                        |                     |
                        |   IEDF Design Graph |
                        |   (Canonical Source) |
                        |                     |
                        +----------+----------+
                                   |
                    Deterministic  |  Rendering
                                   |
              +--------------------+--------------------+
              |          |         |         |          |
              v          v         v         v          v
         +--------+ +--------+ +------+ +------+ +---------+
         | Gerber | |Excellon| | BOM  | | P&P  | |IPC-2581 |
         |RS-274X | | Drill  | | CSV  | | CSV  | |  XML    |
         +--------+ +--------+ +------+ +------+ +---------+
              |          |         |         |          |
              v          v         v         v          v
         +--------+ +--------+ +------+ +------+ +---------+
         | STEP   | | ODB++  | | PDF  | |DXF/  | | Custom  |
         | 3D     | |        | |Dwgs  | |SVG   | | Formats |
         +--------+ +--------+ +------+ +------+ +---------+
```

### Output Types

| Output | Source Data | Renderer |
|---|---|---|
| Gerber RS-274X | TraceSegment, CopperZone, Pad, BoardOutline nodes | Geometry renderer per layer; aperture table from pad/trace dimensions |
| Excellon Drill | Via, Pad (through-hole) nodes | Drill hit coordinates from node geometry; tool table from hole sizes |
| BOM (CSV/JSON) | Component nodes | Aggregate by `manufacturer_part_number`; columns from component properties |
| Pick & Place CSV | Component nodes | X, Y, rotation, side from placement properties |
| IPC-2581 XML | Full design graph | Graph-to-XML transformation; maps IEDF nodes to IPC-2581 elements |
| STEP 3D | Component, BoardOutline, LayerStackup nodes | 3D model assembly from component STEP files + board extrusion |
| ODB++ | Full design graph | Graph transformation to ODB++ directory structure |

### Traceability

Every derived output carries a provenance header linking it back to the source:

```
; Gerber file header (comment lines)
; Generated by: IEDF Gerber Renderer v1.0
; Source: design_hash=a1b2c3d4e5f6...
; Layer: F.Cu
; Timestamp: 2026-03-06T12:00:00.000Z
```

```csv
# BOM generated from IEDF design
# design_hash=a1b2c3d4e5f6...
# timestamp=2026-03-06T12:00:00.000Z
Reference,Value,Footprint,Manufacturer,MPN,Quantity
```

This means:

1. Given a Gerber file, you can verify which exact design state produced it
2. Given a design hash, you can regenerate the identical Gerber file
3. If the Gerber does not match the current design hash, it is stale

### Derived Output Storage

Derived outputs may optionally be stored in the `.iedf` container under the `derived/`
directory:

```
derived/
  gerber/
    F.Cu.gbr
    B.Cu.gbr
    F.Mask.gbr
    B.Mask.gbr
    F.SilkS.gbr
    B.SilkS.gbr
    Edge.Cuts.gbr
  drill/
    plated.drl
    non_plated.drl
  bom/
    bom.csv
  pick_and_place/
    pnp_top.csv
    pnp_bottom.csv
  3d/
    board.step
```

These are convenience copies. They are never authoritative. If the design graph changes,
stored derived outputs are invalidated (their source hash no longer matches the current
design hash).

---

## 4. Validation Pipeline

### Hierarchical Validation

IEDF validation is organized into 7 levels. Each level depends on all previous levels
passing. Validation halts at the first failing level.

```
Level 0: Container Integrity
    |
    v  (pass)
Level 1: Schema Validation
    |
    v  (pass)
Level 2: Identity Checks
    |
    v  (pass)
Level 3: Reference Integrity
    |
    v  (pass)
Level 4: Connectivity Validation
    |
    v  (pass)
Level 5: Geometry Validation
    |
    v  (pass)
Level 6: Design Rule Checks (DRC)
    |
    v  (pass)
Level 7: Manufacturing Checks

    FAIL at any level --> stop, report errors
```

### Level Definitions

#### Level 0: Container Integrity

Verify the ZIP container structure:

- `mimetype` file exists, is first entry, is uncompressed, contains correct MIME type
- `META-INF/manifest.json` exists and is valid JSON
- All files listed in manifest exist in the container
- All SHA-256 checksums in manifest match actual file checksums
- No extraneous files outside of defined directories

**Error example:**
```json
{
  "level": 0,
  "severity": "fatal",
  "code": "CONTAINER_CHECKSUM_MISMATCH",
  "message": "File design/components.json checksum does not match manifest",
  "expected": "a1b2c3...",
  "actual": "d4e5f6..."
}
```

#### Level 1: Schema Validation

Validate every JSON document against its declared JSON Schema:

- `$schema` URI resolves to a schema in the `schemas/` directory
- All required properties are present
- All property types match their schema definitions
- All enum values are valid
- All string patterns match (UID format, hash format, etc.)

#### Level 2: Identity Checks

Verify the integrity of the identifier system:

- Every `uid` field is a valid UUIDv7 per RFC 9562
- No duplicate UIDs exist across the entire design
- All UIDs in cross-reference fields (`net_ref`, `source`, `target`, etc.) resolve to
  existing nodes
- No orphaned UIDs (referenced but undefined)
- No dangling UIDs (defined but unreachable from the design root)

#### Level 3: Reference Integrity

Verify that all typed edges are valid:

- Edge `source` UID exists and has the correct node type for the edge type
- Edge `target` UID exists and has the correct node type for the edge type
- Cardinality constraints are satisfied (e.g., `symbol_to_component` is 1:1)
- No contradictory edges (e.g., a pin connected to two different nets)

#### Level 4: Connectivity Validation

Verify electrical connectivity:

- Every net has at least 2 connected pins/pads
- No floating pins (pins with `pin_to_net` edge but net has only one connection)
- Net names are unique within scope
- Power nets have correct topology (star, tree, or plane as specified)

#### Level 5: Geometry Validation

Verify physical geometry:

- All coordinates are within board outline bounds
- No zero-length trace segments
- No zero-area zones
- Via drill sizes are within pad sizes
- Pad geometries are non-degenerate
- Trace endpoints connect to pads or other traces (no floating ends)
- Board outline is a closed polygon

#### Level 6: Design Rule Checks (DRC)

Evaluate all design rules defined in `rules.json`:

- Minimum trace width per net class
- Minimum clearance (trace-to-trace, trace-to-pad, pad-to-pad)
- Minimum annular ring
- Minimum drill size
- Impedance targets (with stackup parameters)
- Differential pair spacing and length matching
- Via constraints (allowed layers, maximum count per net)

DRC errors reference the specific rule UID and the violating object UIDs:

```json
{
  "level": 6,
  "severity": "error",
  "code": "DRC_CLEARANCE_VIOLATION",
  "rule_uid": "01961a3b-7e00-7f00-8000-000000000090",
  "objects": [
    "01961a3b-7e00-7f00-8000-000000000001",
    "01961a3b-7e00-7f00-8000-000000000002"
  ],
  "message": "Clearance between trace T1 and pad P2 is 152400 nm, minimum required 203200 nm",
  "actual_nm": 152400,
  "required_nm": 203200
}
```

#### Level 7: Manufacturing Checks

Verify manufacturability against a target fabrication profile:

- Minimum feature sizes for the specified PCB process
- Drill aspect ratios within limits
- Copper balance per layer (within percentage threshold)
- Silkscreen clearance from pads
- Solder mask expansion from pads
- Board dimensions within panel limits
- Layer count and stackup compatibility with fab capabilities

### Validation Report Format

```json
{
  "validation_version": "1.0",
  "design_hash": "a1b2c3d4...",
  "timestamp": "2026-03-06T12:00:00.000Z",
  "levels_passed": 5,
  "levels_failed": [6],
  "levels_skipped": [7],
  "total_errors": 3,
  "total_warnings": 12,
  "errors": [ ... ],
  "warnings": [ ... ]
}
```

---

## 5. AI Interaction Model

### Design Philosophy

AI systems are first-class participants in IEDF. The format is designed to be read,
analyzed, and modified by machine learning models. However, AI interaction is constrained
by Principle 6 (Safe Automation) to prevent uncontrolled modification.

### Interaction Flow

```
+------------------+       +-------------------+      +------------------+
|                  |       |                   |      |                  |
|   AI System      |       |   IEDF Validator  |      |   Design Graph   |
|   (GNN, LLM,    |       |                   |      |   (Canonical     |
|    Optimizer)    |       |                   |      |    State)        |
|                  |       |                   |      |                  |
+--------+---------+       +---------+---------+      +--------+---------+
         |                           |                          |
         |  1. Read design graph     |                          |
         |<---------------------------------------------------------+
         |                           |                          |
         |  2. Analyze               |                          |
         |  (internal to AI)         |                          |
         |                           |                          |
         |  3. Propose patch         |                          |
         +-------------------------->|                          |
         |                           |                          |
         |                           |  4. Validate patch       |
         |                           |  - Check preconditions   |
         |                           |  - Verify hash match     |
         |                           |  - Schema-validate ops   |
         |                           |                          |
         |                           |  5. Apply operations     |
         |                           +------------------------->|
         |                           |                          |
         |                           |  6. Run post-validation  |
         |                           |  - Check postconditions  |
         |                           |  - Run DRC on affected   |
         |                           |    objects               |
         |                           |                          |
         |                           |  7a. PASS: Commit        |
         |                           |     - New design hash    |
         |                           |     - Append to history  |
         |                           |                          |
         |                           |  7b. FAIL: Rollback      |
         |                           |     - Revert operations  |
         |                           |     - Report errors      |
         |                           |                          |
         |  8. Receive result        |                          |
         |<--------------------------+                          |
         |                           |                          |
```

### AI Interaction Rules

**Rule 1: Read access is unrestricted.**

AI systems can read the full design graph at any time. The typed property graph is the
ideal input format for graph neural networks, transformers, and other ML architectures.
No special permissions or API calls are needed -- the design graph is a data structure.

**Rule 2: Write access is exclusively through patches.**

AI systems must never modify JSON files directly. All changes are expressed as structured
patches with the following mandatory fields:

| Field | Purpose |
|---|---|
| `patch_uid` | Unique identifier for this patch (UUIDv7) |
| `author` | AI model identification (name, version, session) |
| `timestamp` | When the patch was created |
| `applies_to_hash` | SHA-256 hash of the design state this patch targets |
| `justification` | Human-readable explanation of why this change is proposed |
| `preconditions` | Conditions that must be true before the patch can be applied |
| `operations` | Add, modify, or remove operations on graph nodes/edges |
| `postconditions` | Conditions that must be true after the patch is applied |
| `rollback` | Inverse operations to undo the patch |

**Rule 3: Patches are validated before and after application.**

Pre-validation checks:
- `applies_to_hash` matches the current design hash (prevents stale patches)
- All preconditions are satisfied
- All operations are schema-valid
- No operations violate immutability constraints (e.g., changing a UID)

Post-validation checks:
- All postconditions are satisfied
- DRC passes on all objects affected by the patch
- Reference integrity is maintained
- No orphaned or dangling references

**Rule 4: Failed patches are fully rolled back.**

If any post-validation check fails, all operations in the patch are reversed. The design
graph returns to its pre-patch state. The failure is logged with specific error details.

**Rule 5: AI authorship is permanently recorded.**

The history log records:
- `author.type`: "ai_model"
- `author.name`: Model name (e.g., "IEDF-Router-v2")
- `author.model_id`: Specific model version (e.g., "gnn-router-2026.03.15-a7b8c9")
- `author.session_id`: Session identifier for grouping related patches
- `justification`: Why the AI made this change

This enables:
- Filtering all AI-made changes in a design
- Auditing AI behavior over time
- Comparing AI model performance across versions
- Regulatory compliance for safety-critical designs

### AI-Optimized Data Access Patterns

| AI Task | Data Access Pattern |
|---|---|
| Autorouting | Read: component placements, net connectivity, design rules, board outline. Write: trace segments, vias |
| Component placement optimization | Read: netlist, board outline, thermal constraints. Write: component X/Y/rotation |
| DRC fixing | Read: DRC violation report, violating object geometry. Write: move/resize objects to clear violations |
| Design review | Read: full design graph. Write: none (analysis only, output is a report) |
| BOM optimization | Read: component list, parametric data. Write: component value/MPN substitutions |

---

## 6. Deterministic Hash System

### Purpose

The hash system provides a cryptographic fingerprint for the exact state of a design at
any point in time. This enables integrity verification, change detection, patch sequencing,
and derived output traceability.

### Hash Computation Procedure

```
Step 1: Load design.json (root document)
           |
           v
Step 2: Serialize with RFC 8785 JCS
        - Sort all object keys lexicographically
        - Remove all insignificant whitespace
        - Normalize numbers per ECMAScript rules
        - Encode as UTF-8
           |
           v
Step 3: Compute SHA-256
        hash = SHA-256(jcs_bytes)
           |
           v
Step 4: Encode as lowercase hexadecimal
        design_hash = hex(hash)
        (64 characters, 256 bits)
```

### What the Hash Covers

The `design.json` root document contains references (by SHA-256 checksum) to all other
design documents:

```json
{
  "iedf_version": "0.1.0",
  "design_uid": "01961a3b-7000-7f00-8000-000000000000",
  "documents": {
    "components": { "sha256": "..." },
    "nets":       { "sha256": "..." },
    "geometry":   { "sha256": "..." },
    "stackup":    { "sha256": "..." },
    "rules":      { "sha256": "..." },
    "schematic":  { "sha256": "..." }
  }
}
```

When any sub-document changes, its checksum changes, which changes `design.json`, which
changes the design hash. This creates a Merkle-tree-like structure where the root hash
reflects the state of every object in the entire design.

### Hash Chain

Patches form a hash chain through the design's evolution:

```
Initial State
  design_hash = H0 = SHA-256(JCS(design_v0.json))

Patch P1 applies to H0:
  P1.applies_to_hash = H0
  P1 modifies design
  design_hash = H1 = SHA-256(JCS(design_v1.json))

Patch P2 applies to H1:
  P2.applies_to_hash = H1
  P2 modifies design
  design_hash = H2 = SHA-256(JCS(design_v2.json))

...

Current state:
  design_hash = HN

Hash chain: H0 --P1--> H1 --P2--> H2 --P3--> ... --PN--> HN
```

### Hash Chain Verification

To verify the integrity of the design history:

```
1. Start with H0 (initial state, recorded in first history entry)
2. For each patch P_i in history:
   a. Verify P_i.applies_to_hash == H(i-1)
   b. Apply P_i operations to reconstruct design state
   c. Compute H_i = SHA-256(JCS(reconstructed_design))
   d. Verify H_i == P_i.design_hash_after (recorded in history)
3. Verify final H_N matches current design_hash in manifest
```

If any step fails, the history has been tampered with or corrupted.

### Hash Uses Summary

| Use Case | How the Hash Is Used |
|---|---|
| Change detection | Compare hashes of two versions; different hash means different design |
| Integrity verification | Recompute hash from file contents; compare to stored hash |
| Patch sequencing | `applies_to_hash` ensures patches are applied in correct order |
| Derived output traceability | Gerber header carries source `design_hash`; verify match |
| Cache invalidation | Stored derived outputs are valid only if their source hash matches current |
| Reproducible builds | Same design hash guarantees same manufacturing outputs |

---

## 7. Interoperability

### IEDF as Canonical Source

IEDF is designed to be the canonical representation from which all other formats are
derived, and into which legacy formats can be imported with maximum fidelity.

```
                Import (lossy)                    Export (lossy)
                     |                                 |
                     v                                 v
  +-----------+   +------+   +-----------+   +------+   +-----------+
  | KiCad     |-->|      |   |           |   |      |-->| Gerber    |
  | .kicad_pcb|   |      |   |           |   |      |   | RS-274X   |
  +-----------+   |      |   |           |   |      |   +-----------+
                  |      |   |           |   |      |
  +-----------+   | IEDF |   |   IEDF    |   | IEDF |   +-----------+
  | Altium    |-->|Import|-->|  Design   |-->|Export|-->| Excellon  |
  | ASCII     |   |Bridge|   |  Graph    |   |Bridge|   | Drill     |
  +-----------+   |      |   |(Canonical)|   |      |   +-----------+
                  |      |   |           |   |      |
  +-----------+   |      |   |           |   |      |   +-----------+
  | EDIF      |-->|      |   |           |   |      |-->| IPC-2581  |
  | Netlist   |   |      |   |           |   |      |   | XML       |
  +-----------+   +------+   +-----------+   +------+   +-----------+
                                                   |
                                                   |    +-----------+
                                                   +--->| ODB++     |
                                                   |    +-----------+
                                                   |
                                                   |    +-----------+
                                                   +--->| STEP 3D   |
                                                   |    +-----------+
                                                   |
                                                   |    +-----------+
                                                   +--->| BOM / P&P |
                                                        | CSV       |
                                                        +-----------+
```

### Import Bridges

Import bridges convert external formats into the IEDF design graph. All imports are
inherently enriching -- IEDF captures more information than the source format, so the
importer adds IEDF-specific metadata (UIDs, provenance, placeholder intent) that did not
exist in the original.

#### KiCad Import (.kicad_pcb, .kicad_sch)

| KiCad Element | IEDF Mapping |
|---|---|
| Module/Footprint | Component node + Footprint node + Pad nodes |
| Segment/Track | TraceSegment node |
| Via | Via node |
| Zone | CopperZone node |
| Net | Net node |
| `tstamp` field | Stored in `legacy_refs.kicad_tstamp`; new UUIDv7 assigned |
| Design Rules (.kicad_dru) | DesignRule nodes with `rule_to_object` edges |

Limitations:
- KiCad does not store design intent; `intent` fields are populated with placeholders
- KiCad schematic hierarchy may not perfectly map to IEDF's flat sheet model
- Custom pad shapes may require geometry approximation

#### Altium Import (ASCII Export)

Altium's native binary format is not directly importable. The workflow is:
1. Export from Altium as ASCII PCB/Schematic (text-based representation)
2. Parse ASCII format (documented, though verbose)
3. Map to IEDF nodes and edges

| Altium Element | IEDF Mapping |
|---|---|
| Component record | Component + Footprint + Pad nodes |
| Track record | TraceSegment node |
| Via record | Via node |
| Fill/Polygon | CopperZone node |
| Net record | Net node |
| Design Rule record | DesignRule node |

Limitations:
- ASCII export may lose some Altium-specific metadata
- 3D body definitions are Altium-proprietary; STEP references may not transfer
- Altium variants map to IEDF DesignVariant nodes with best effort

#### EDIF Netlist Import

EDIF (Electronic Design Interchange Format) provides netlist-only import:

| EDIF Element | IEDF Mapping |
|---|---|
| Cell | Component node (logical only, no physical) |
| Port | Pin node |
| Net | Net node |
| Instance | Component instance node |

Limitations:
- No physical layout information (no geometry, no stackup)
- No design rules
- Component-level data only (no trace routing, no placement)

### Export Bridges

Export bridges convert the IEDF design graph into external formats. All exports are
inherently lossy -- the target format cannot represent IEDF's full semantic richness.

#### Information Loss by Export Format

```
IEDF Feature          Gerber  Excellon  IPC-2581  ODB++  STEP  BOM CSV
-----------------------------------------------------------------------
Geometry               YES     YES       YES       YES    YES   no
Net names              no      no        YES       YES    no    no
Component data         no      no        YES       YES    no    YES
Design intent          no      no        no        no     no    no
Design rules           no      no        partial   partial no   no
Schematic structure    no      no        no        no     no    no
Patch history          no      no        no        no     no    no
Object UIDs            no      no        no        no     no    optional
Provenance             no      no        no        no     no    no
AI authorship          no      no        no        no     no    no
-----------------------------------------------------------------------
```

"no" = not representable in target format
"partial" = partially representable with information loss
"optional" = can be included as custom field but not standardized

#### Export Traceability

Every exported file carries metadata linking it to the IEDF source:

1. **Source hash:** The `design_hash` at the time of export
2. **Renderer version:** The export bridge software version
3. **Timestamp:** When the export was performed
4. **Parameter set:** Any export-specific parameters (e.g., Gerber coordinate format,
   drill zero suppression mode)

This enables:
- Verifying that an exported file matches the current design
- Regenerating identical exports from the same design state
- Detecting stale manufacturing files

### Round-Trip Fidelity

```
               Import                    Export
KiCad ────────────────> IEDF ────────────────> KiCad
  |                      |                      |
  |   geometry: lossless |   geometry: lossless |
  |   nets: lossless     |   nets: lossless     |
  |   rules: partial     |   rules: partial     |
  |   intent: N/A        |   intent: LOST       |
  |   UIDs: generated    |   UIDs: mapped       |
  |   history: N/A       |   history: LOST       |
```

The round-trip KiCad -> IEDF -> KiCad preserves all KiCad-native data (geometry, nets,
components) but the IEDF-enriched data (intent, history, stable UIDs) is lost in the
export back to KiCad.

The goal is not lossless round-trip with legacy formats -- that is impossible given
IEDF's richer data model. The goal is:

1. **Lossless import of what exists:** Everything the source format contains is preserved
2. **Enrichment in IEDF:** Additional metadata, intent, history are added during IEDF
   editing
3. **Graceful export degradation:** Export to legacy formats preserves everything the
   target format can represent, and clearly documents what was lost

---

## Appendix A: File Layout Reference

```
design.iedf (ZIP archive)
|
+-- mimetype                          # "application/vnd.iedf+zip"
|
+-- META-INF/
|   +-- manifest.json                 # File inventory with checksums
|
+-- design/
|   +-- design.json                   # Root document, project metadata
|   +-- components.json               # Component library + placements
|   +-- nets.json                     # Net definitions + connectivity
|   +-- geometry.json                 # Board outline, copper zones
|   +-- stackup.json                  # Layer stackup definition
|   +-- rules.json                    # Design rules + constraints
|   +-- schematic.json                # Schematic sheets + symbols
|
+-- schemas/
|   +-- design.schema.json
|   +-- components.schema.json
|   +-- nets.schema.json
|   +-- geometry.schema.json
|   +-- stackup.schema.json
|   +-- rules.schema.json
|   +-- schematic.schema.json
|
+-- history/
|   +-- history.json                  # Patch log, hash chain
|
+-- derived/                          # Optional generated outputs
    +-- gerber/
    |   +-- F.Cu.gbr
    |   +-- B.Cu.gbr
    |   +-- ...
    +-- drill/
    |   +-- plated.drl
    |   +-- non_plated.drl
    +-- bom/
    |   +-- bom.csv
    +-- pick_and_place/
    |   +-- pnp_top.csv
    |   +-- pnp_bottom.csv
    +-- 3d/
        +-- board.step
```

---

## Appendix B: Technology Decisions Summary

| Decision | Choice | Rationale |
|---|---|---|
| Serialization | JSON | Universal parser support; AI/ML framework native |
| Schema | JSON Schema Draft 2020-12 | Mature tooling; `$ref` for modular schemas |
| Canonicalization | RFC 8785 (JCS) | Deterministic serialization; IETF standard |
| Identifiers | UUIDv7 (RFC 9562) | Time-ordered, globally unique, sortable |
| Hash algorithm | SHA-256 | Widely supported; collision-resistant; 32-byte output |
| Coordinate system | Integer nanometers (int64) | Eliminates floating-point ambiguity; sub-nm resolution |
| Container | ZIP archive | Universal tool support; streamable; individual file access |
| Graph model | Typed property graph | Maps to GNN architectures; queryable; standard CS formalism |
| MIME type | application/vnd.iedf+zip | Follows RFC 6838 vendor media type conventions |
