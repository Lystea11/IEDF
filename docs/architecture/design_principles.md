# IEDF Design Principles

Version: 0.1.0-draft
Status: Normative
Last Updated: 2026-03-06

---

## Overview

The Intelligent Electronics Design Format (IEDF) is governed by seven core engineering
principles. These principles are not aspirational guidelines -- they are hard constraints
that every feature, schema decision, and implementation choice must satisfy. A proposed
change to IEDF that violates any principle is rejected by definition.

Each principle exists because existing electronics interchange formats (Gerber RS-274X,
Excellon, ODB++, IPC-2581, KiCad S-expression, Altium binary) fail in a specific,
documented way. IEDF does not attempt to improve these formats incrementally. It replaces
the assumptions that caused the failures.

---

## Principle 1: Design Intent Preservation

### Definition

The format must capture not only the geometric and electrical representation of a design,
but the engineering meaning behind every design decision. Intent includes rationale,
constraints, trade-offs, rejected alternatives, and the relationship between requirements
and implementation.

### Problem: Lost Engineering Context

Existing formats separate the "what" from the "why":

- **Gerber RS-274X** encodes copper geometry as draw/flash commands. A 0.254 mm trace is
  just a draw operation -- there is no record that the width was chosen to meet a 50-ohm
  single-ended impedance target on a specific stackup.
- **ODB++** and **IPC-2581** carry layer stackup and netlist data but not the design rules
  or constraints that drove the layout. A differential pair routed at 0.127 mm spacing
  carries no metadata explaining the coupling requirement.
- **KiCad S-expression** stores design rules in a separate file (`*.kicad_dru`) with no
  per-object linkage. The rule that forced a specific clearance is not referenced by the
  objects it constrains.

The consequence is that downstream consumers (manufacturers, reviewers, AI systems) must
reverse-engineer intent from geometry. This is lossy, error-prone, and often impossible.

### IEDF Implementation

IEDF attaches an `intent` metadata block to every node in the design graph. The intent
block is a structured object, not free-form text:

```json
{
  "uid": "01961a3b-7e00-7f00-8000-000000000001",
  "type": "trace_segment",
  "geometry": {
    "start": [25400000, 12700000],
    "end":   [50800000, 12700000],
    "width": 254000
  },
  "intent": {
    "constraint_refs": ["01961a3b-7e00-7f00-8000-000000000090"],
    "rationale": "Routed at 0.254 mm to achieve 50-ohm single-ended impedance on layer F.Cu with 1.6 mm FR-4 stackup (Er=4.35). Calculated via IPC-2141 microstrip model.",
    "alternatives_considered": [
      {
        "width": 203200,
        "reason_rejected": "Impedance too high (58 ohm) for USB 2.0 HS specification"
      }
    ],
    "requirement_ref": "USB_2.0_HS_IMPEDANCE"
  }
}
```

Key properties of the intent system:

1. **Structured, not narrative.** `constraint_refs` links to the actual constraint node by
   UID. Tooling can resolve the reference programmatically.
2. **Machine-readable rationale.** The `rationale` field is a human-readable string, but
   `constraint_refs` and `requirement_ref` are machine-resolvable identifiers.
3. **Alternatives preserved.** Rejected options are recorded so reviewers (human or AI)
   understand the decision space.
4. **Non-optional for constrained objects.** If an object is governed by a design rule, the
   `constraint_refs` array must be non-empty. Schema validation enforces this.

### Concrete Examples

| Scenario | Legacy Format Behavior | IEDF Behavior |
|---|---|---|
| 50-ohm USB trace | Gerber: 0.254 mm draw command, no context | Trace node carries impedance constraint ref, stackup parameters, calculation method |
| 3.3V power plane | Gerber: filled polygon on layer, unnamed | Plane node linked to net `VCC_3V3`, intent records voltage domain and current budget |
| Component placement | Pick-and-place CSV: X, Y, rotation | Component node carries placement rationale (thermal, signal integrity, mechanical keep-out) |
| Via selection | Excellon: drill hit at coordinate | Via node references via-in-pad rule, impedance continuity constraint, thermal relief requirement |

---

## Principle 2: Deterministic Representation

### Definition

The serialized form of a design must be canonical and fully reproducible. Given the same
logical design state, IEDF must produce a byte-identical file that yields an identical
cryptographic hash. There must be exactly one valid serialization for any given design
state.

### Problem: Non-Reproducible Output

Existing formats are not deterministic:

- **Gerber RS-274X** has no canonical ordering. Two exports of the same board from the same
  tool can differ in aperture numbering, command ordering, coordinate formatting
  (leading/trailing zero suppression), and decimal precision. The files are functionally
  equivalent but byte-different.
- **KiCad S-expression** uses floating-point text serialization. The same coordinate can
  serialize as `1.27`, `1.270`, or `1.2700000` depending on the code path. Property order
  within S-expressions is not guaranteed.
- **Altium binary** uses OLE compound document format with timestamps, internal allocation
  tables, and padding bytes that change on every save.

Non-determinism means:

1. **No reliable change detection.** `diff` and `git diff` produce false positives.
2. **No integrity verification.** You cannot hash a file and compare it later to verify
   nothing changed.
3. **No reproducible builds.** The same design source can produce different manufacturing
   outputs on different machines or tool versions.

### IEDF Implementation

IEDF enforces determinism through four mechanisms:

#### 2a. Integer Nanometer Coordinates

All geometry uses signed 64-bit integers in nanometer units. There are no floating-point
values anywhere in the geometry representation.

```
1 mil   = 25400 nm   → stored as integer 25400
1 mm    = 1000000 nm → stored as integer 1000000
0.1 mm  = 100000 nm  → stored as integer 100000
```

This eliminates floating-point representation error, rounding ambiguity, and
platform-dependent IEEE 754 behavior. The integer domain is sufficient:

- Minimum resolution: 1 nm (sub-atomic for PCB purposes; most fabs work to 1 um)
- Maximum range: +/- 9.2 x 10^18 nm = +/- 9.2 x 10^9 m (sufficient for any board)

#### 2b. RFC 8785 JSON Canonicalization Scheme (JCS)

All JSON files within an IEDF container are serialized using JCS:

- Object keys sorted lexicographically by Unicode code point
- No insignificant whitespace
- Numbers serialized per ECMAScript `Number.toString()` rules
- No duplicate keys
- UTF-8 encoding, no BOM

This guarantees that the same JSON object always produces the same byte sequence.

#### 2c. Canonical Array Ordering

Where JSON arrays represent unordered collections (e.g., lists of components, nets, pads),
IEDF defines a sort key for each array type. Typically this is the `uid` field (UUIDv7,
which is lexicographically sortable by time). Arrays of coordinates use lexicographic
comparison of `[x, y]` tuples.

#### 2d. SHA-256 Design Hash

The canonical serialization of `design.json` (the root document) is hashed with SHA-256.
This hash:

- Uniquely identifies the exact design state
- Is stored in the container manifest
- Is referenced by every derived output
- Forms the basis of the patch hash chain

```
design_hash = SHA-256(JCS(design.json))
```

### Concrete Examples

| Operation | Non-Deterministic Format | IEDF |
|---|---|---|
| Export same design twice | Different Gerber files, different checksums | Identical `.iedf` file, identical SHA-256 |
| Compare two revisions | Text diff shows formatting noise | Diff shows only semantic changes (new traces, moved components) |
| Verify file integrity | No mechanism | `sha256sum design.json` matches manifest hash |
| Reproduce manufacturing output | Tool-version-dependent | Deterministic: same design hash always yields same Gerber |

---

## Principle 3: Machine Readability

### Definition

Every structure in IEDF must be parseable by general-purpose software without specialized,
proprietary, or reverse-engineered tooling. The format must be directly consumable by AI/ML
systems, particularly graph neural networks (GNNs) and transformer architectures.

### Problem: Opaque and Proprietary Encodings

- **Altium Designer** uses a binary OLE (Object Linking and Embedding) compound document
  format. Parsing requires understanding Microsoft COM structured storage, Altium-specific
  record types, and undocumented binary field encodings. No official specification exists.
  Community-driven reverse engineering (e.g., altium-lib-python) is incomplete and fragile.
- **Gerber RS-274X** is a line-oriented text format, but its semantics require a state
  machine interpreter. Aperture macros use a mini programming language with variables and
  arithmetic. Parsing is non-trivial.
- **ODB++** uses a directory structure with mixed text/binary files, positional fixed-width
  fields, and format-specific compression. The specification is available only under NDA
  from Mentor Graphics (now Siemens).

For AI/ML systems, the problem is worse. These formats must be converted to graph or tensor
representations before any model can process them. The conversion is lossy and
implementation-specific.

### IEDF Implementation

#### 3a. JSON as the Base Serialization

JSON is the most widely supported structured data format in existence. Every programming
language, every cloud platform, every AI framework has native JSON support. IEDF uses JSON
exclusively for all structured data.

```
# Python: 1 line to load an IEDF design
design = json.loads(open("design.json").read())

# JavaScript: 1 line
const design = JSON.parse(fs.readFileSync("design.json"));
```

No specialized parser is required. No binary decoding. No state machine.

#### 3b. Typed Property Graph Structure

The design graph maps directly to standard graph representations:

```
Node: { uid, type, properties }
Edge: { uid, type, source, target, properties }
```

This is the native input format for:

- **Graph Neural Networks** (PyTorch Geometric, DGL): nodes become feature vectors, edges
  become adjacency matrices
- **Knowledge Graph engines** (Neo4j, Amazon Neptune): direct import as labeled property
  graph
- **Transformer models**: nodes serialize as token sequences with structural positional
  encoding

#### 3c. JSON Schema Draft 2020-12 Validation

Every JSON file in IEDF has a corresponding JSON Schema. The schema defines:

- Required and optional fields
- Data types and value constraints
- Cross-references between objects (`$ref`)
- Pattern validation for UIDs, hashes, and enumerated types

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://iedf.org/schemas/v0.1/trace_segment.schema.json",
  "type": "object",
  "required": ["uid", "type", "geometry", "net_ref", "layer"],
  "properties": {
    "uid": { "type": "string", "pattern": "^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$" },
    "type": { "const": "trace_segment" },
    "geometry": { "$ref": "#/$defs/line_segment" },
    "net_ref": { "type": "string", "description": "UID of the net this trace belongs to" },
    "layer": { "type": "string", "enum": ["F.Cu", "B.Cu", "In1.Cu", "In2.Cu"] }
  }
}
```

Any JSON Schema validator (ajv, jsonschema, etc.) can validate an IEDF file with zero
IEDF-specific code.

### Concrete Examples

| Task | Legacy Approach | IEDF Approach |
|---|---|---|
| Parse design in Python | Altium: reverse-engineer binary OLE records | `json.load(f)` |
| Feed design to GNN | Convert Gerber to custom graph (lossy, weeks of work) | Design graph is already a typed property graph |
| Validate file structure | Write custom parser with format-specific checks | `jsonschema.validate(data, schema)` |
| Query design data | Tool-specific API (locked to vendor) | Standard JSON path queries or graph traversal |

---

## Principle 4: Stable Object Identity

### Definition

Every object in the design graph must have a persistent, globally unique, immutable
identifier. The identifier must remain stable across edits, exports, format conversions,
and tool migrations. It must be usable as a long-lived reference by external systems,
particularly AI models tracking objects across design revisions.

### Problem: Fragile and Positional References

- **Gerber RS-274X** has no object identity. A copper trace is a sequence of draw commands.
  There is no way to refer to "trace #47" -- the concept does not exist. If you reorder
  the file, the traces are the same but their positions in the file change.
- **KiCad S-expression** uses `tstamp` (timestamp) fields as pseudo-identifiers. These are
  generated at creation time but can collide, are not globally unique, and change format
  between KiCad versions. S-expression position is sometimes used as an implicit identifier.
- **IPC-2581** uses sequential integer IDs (`<Component id="1">`) that are local to a
  single export. Re-exporting the same design produces different IDs.
- **Altium** uses internal record indices that are position-dependent within the binary
  file. Moving a component can change its internal ID.

For AI systems, this is a critical failure. A model trained on revision N of a design
cannot track which objects changed in revision N+1 if identifiers are unstable.

### IEDF Implementation

IEDF uses UUIDv7 as defined in RFC 9562 for all object identifiers.

#### Properties of UUIDv7

```
Structure: TTTTTTTT-TTTT-7RRR-RRRR-RRRRRRRRRRRR
           |            |    |
           Unix ms      v7   Random
           timestamp    flag  bits
```

1. **Globally unique.** 122 bits of entropy (48-bit timestamp + 74-bit random) make
   collisions astronomically improbable.
2. **Time-ordered.** The leading 48 bits are a Unix millisecond timestamp. UIDs sort
   chronologically by creation time. This provides natural ordering without a separate
   sequence counter.
3. **Immutable.** Once assigned, a UID never changes. If an object is modified, it keeps
   its UID. If it is copied, the copy gets a new UID.
4. **Cross-system stable.** The UID is valid across tools, exports, revisions, and
   repositories. An AI model can reference UID `01961a3b-7e00-7f00-8000-000000000001`
   and that reference is valid forever.

#### Identity Rules

| Operation | UID Behavior |
|---|---|
| Create object | Generate new UUIDv7 |
| Modify object property | UID unchanged |
| Move object | UID unchanged |
| Copy object | New UUIDv7 for the copy |
| Delete object | UID retired (never reused) |
| Import from legacy format | Generate new UUIDv7, store legacy ID in `legacy_refs` |
| Export to legacy format | Map UID to format-specific ID; record mapping |

#### Cross-Revision Tracking

Because UIDs are stable, comparing two design revisions is straightforward:

```
Revision N UIDs:   {A, B, C, D, E}
Revision N+1 UIDs: {A, B, C, F, G}

Added:   {F, G}      (new UIDs not in revision N)
Removed: {D, E}      (UIDs in N but not N+1)
Changed: {A, B, C}   (same UIDs, compare properties for modifications)
```

AI systems use this for:
- Training on design evolution (which changes correlate with DRC fixes?)
- Generating targeted patches (modify specific objects by UID)
- Maintaining persistent knowledge graphs across design iterations

---

## Principle 5: Bidirectional Mapping

### Definition

The relationships between schematic symbols, PCB components, nets, pins, and pads must be
explicit, first-class elements of the format. It must be possible to traverse the design
graph in any direction -- from schematic to PCB, from PCB to schematic, from net to all
connected pins, from pin to its pad -- without relying on name-matching heuristics or
external cross-reference files.

### Problem: One-Way and Implicit Relationships

The electronics design workflow involves multiple representations of the same design:

```
Schematic (logical) <---> PCB Layout (physical)
```

Existing formats handle this poorly:

- **Gerber + Excellon** are purely physical. They contain no schematic information at all.
  The mapping from schematic net names to copper geometry exists only inside the EDA tool
  that generated the files. Once exported, the relationship is severed.
- **KiCad** maintains schematic-PCB linkage through matching reference designators (e.g.,
  `R1` in schematic corresponds to `R1` footprint on PCB). This is a string-matching
  convention, not a structural relationship. Renaming a component in the schematic can
  break the linkage.
- **Altium** uses a "unified design" model where schematic and PCB share an internal
  database. But this database is proprietary and non-exportable. The relationship exists
  only within Altium.
- **IPC-2581** carries netlist information but not the full schematic structure. You can see
  which pins connect to which nets, but not the schematic hierarchy, sheet organization, or
  symbol-level information.

### IEDF Implementation

IEDF represents schematic-PCB relationships as typed edges in the design graph:

```
                          Schematic Domain                PCB Domain
                    ┌──────────────────────┐      ┌──────────────────────┐
                    │                      │      │                      │
                    │  [SchematicSheet]     │      │  [PCBLayer]          │
                    │       │               │      │       │              │
                    │  [SchematicSymbol]────┼──────┼──[Component]         │
                    │       │               │      │       │              │
                    │  [SymbolPin]──────────┼──────┼──[Pad]              │
                    │       │               │      │       │              │
                    │  [Net]────────────────┼──────┼──[TraceSegment]     │
                    │                      │      │                      │
                    └──────────────────────┘      └──────────────────────┘

Edges:
    symbol_to_component  : SchematicSymbol  --> Component
    component_to_footprint: Component       --> Footprint
    pin_to_pad           : SymbolPin        --> Pad
    pin_to_net           : SymbolPin        --> Net
    pad_to_net           : Pad              --> Net
    trace_to_net         : TraceSegment     --> Net
    via_to_net           : Via              --> Net
```

#### Edge Structure

Each edge is a first-class graph object with its own UID:

```json
{
  "uid": "01961a3b-8000-7f00-8000-000000000050",
  "type": "symbol_to_component",
  "source": "01961a3b-7e00-7f00-8000-000000000010",
  "target": "01961a3b-7e00-7f00-8000-000000000020",
  "properties": {
    "mapping_confidence": 1.0,
    "mapping_source": "design_tool"
  }
}
```

#### Bidirectional Traversal

Because edges are explicit and indexed by both source and target UID, traversal in either
direction is a constant-time lookup:

- **Forward (schematic to PCB):** Given a SchematicSymbol UID, find all
  `symbol_to_component` edges where `source` matches, retrieve the Component UID from
  `target`.
- **Reverse (PCB to schematic):** Given a Component UID, find all `symbol_to_component`
  edges where `target` matches, retrieve the SchematicSymbol UID from `source`.
- **Net traversal:** Given a Net UID, find all `pin_to_net`, `pad_to_net`, `trace_to_net`,
  and `via_to_net` edges where `target` matches, retrieve all connected objects.

#### Round-Trip Propagation

When a change is made in one domain, the bidirectional edges enable propagation:

1. User changes component value in schematic (e.g., R1 from 10k to 4.7k)
2. `symbol_to_component` edge identifies the corresponding PCB component
3. PCB component's `value` property is updated
4. BOM derivation picks up the change automatically

No re-export, no re-import, no manual synchronization.

---

## Principle 6: Safe Automation

### Definition

Automated systems (AI models, scripts, design rule checkers, optimizers) must interact with
the design exclusively through a structured patch mechanism. Direct file modification is
prohibited. Every automated change must include preconditions, postconditions, author
attribution, justification, and a defined rollback path.

### Problem: No Safety Model for Automated Design Modification

No existing electronics format defines how automated tools should safely modify designs:

- **Gerber** is write-once. There is no modification model at all.
- **KiCad S-expression** can be edited as text, but there are no guardrails. An AI that
  modifies a `.kicad_pcb` file directly can corrupt the design in ways that are not
  detectable until the board fails in manufacturing (or in the field).
- **Altium** provides a scripting API, but it operates on the live in-memory design with no
  structured change tracking. A script that crashes mid-modification can leave the design
  in an inconsistent state.

As AI becomes a primary design tool, this gap becomes critical. An AI model that can modify
a design without constraints, validation, or audit trail is a liability.

### IEDF Implementation

#### Patch Structure

All modifications to an IEDF design are expressed as patch operations:

```json
{
  "patch_uid": "01961a3b-9000-7f00-8000-000000000100",
  "author": {
    "type": "ai_model",
    "name": "IEDF-Router-v2",
    "model_id": "gnn-router-2026.03",
    "session_id": "sess_abc123"
  },
  "timestamp": "2026-03-06T12:00:00.000Z",
  "applies_to_hash": "a1b2c3d4e5f6...SHA-256 of design state before patch",
  "justification": "Route USB_D+ trace to meet 50-ohm impedance target per constraint CR-0042",
  "preconditions": [
    { "type": "node_exists", "uid": "01961a3b-7e00-7f00-8000-000000000001" },
    { "type": "net_unrouted", "net_uid": "01961a3b-7e00-7f00-8000-000000000005" },
    { "type": "drc_clean", "scope": "affected_nets" }
  ],
  "operations": [
    {
      "op": "add",
      "node": {
        "uid": "01961a3b-9100-7f00-8000-000000000101",
        "type": "trace_segment",
        "geometry": { "start": [25400000, 12700000], "end": [50800000, 12700000], "width": 254000 },
        "layer": "F.Cu",
        "net_ref": "01961a3b-7e00-7f00-8000-000000000005"
      }
    }
  ],
  "postconditions": [
    { "type": "net_routed", "net_uid": "01961a3b-7e00-7f00-8000-000000000005" },
    { "type": "drc_clean", "scope": "affected_nets" },
    { "type": "impedance_check", "net_uid": "01961a3b-7e00-7f00-8000-000000000005", "target_ohm": 50, "tolerance_pct": 10 }
  ],
  "rollback": {
    "operations": [
      { "op": "remove", "uid": "01961a3b-9100-7f00-8000-000000000101" }
    ]
  }
}
```

#### Patch Application Protocol

```
1. Verify applies_to_hash matches current design hash
2. Evaluate all preconditions
3. If any precondition fails: REJECT patch, log reason
4. Apply operations atomically (all or nothing)
5. Evaluate all postconditions
6. If any postcondition fails: ROLLBACK all operations, log reason
7. Compute new design hash
8. Append patch to history log
```

#### Safety Properties

| Property | Mechanism |
|---|---|
| **Atomicity** | All operations in a patch succeed or all are rolled back |
| **Traceability** | Every patch has `author`, `timestamp`, `justification` |
| **Auditability** | Full patch history is preserved in the design container |
| **Reproducibility** | `applies_to_hash` ensures patch is applied to the expected state |
| **Bounded scope** | Preconditions and postconditions constrain what the patch can affect |
| **Reversibility** | `rollback` block defines explicit undo operations |

---

## Principle 7: Auditability

### Definition

All changes to a design must be traceable to a specific author (human or machine), at a
specific time, for a specific reason. The complete history of how a design evolved from
initial creation to its current state must be reconstructable from the format itself,
without relying on external version control systems.

### Problem: Design History Trapped in Tools

- **Gerber** files are snapshots. There is no history. A Gerber file tells you what the
  design looks like now but nothing about how it got there.
- **KiCad** relies on external Git for version control. The `.kicad_pcb` file format
  contains no internal history. If the Git repository is lost, all history is lost.
- **Altium** has a "version control" feature, but it is Altium-specific, stored in
  proprietary format, and not exportable.
- **ODB++** is a manufacturing snapshot. It carries no design evolution information.

For AI systems, lack of history is a training data problem. A model cannot learn from
design evolution if the format does not record it. For compliance (aerospace, automotive,
medical), lack of traceability is a regulatory problem.

### IEDF Implementation

#### History Log

The IEDF container includes a `history.json` file containing an ordered sequence of
applied patches:

```json
{
  "history": [
    {
      "patch_uid": "01961a3b-8000-7f00-8000-000000000060",
      "timestamp": "2026-03-01T09:00:00.000Z",
      "author": { "type": "human", "name": "Alice Chen", "email": "alice@example.com" },
      "summary": "Initial board outline and layer stackup definition",
      "design_hash_before": "0000000000000000000000000000000000000000000000000000000000000000",
      "design_hash_after": "a1b2c3d4..."
    },
    {
      "patch_uid": "01961a3b-8100-7f00-8000-000000000061",
      "timestamp": "2026-03-02T14:30:00.000Z",
      "author": { "type": "human", "name": "Alice Chen", "email": "alice@example.com" },
      "summary": "Place power regulation components (U1, C1-C4, L1)",
      "design_hash_before": "a1b2c3d4...",
      "design_hash_after": "e5f6a7b8..."
    },
    {
      "patch_uid": "01961a3b-8200-7f00-8000-000000000062",
      "timestamp": "2026-03-03T11:15:00.000Z",
      "author": { "type": "ai_model", "name": "IEDF-Router-v2", "model_id": "gnn-router-2026.03" },
      "summary": "Auto-route power nets VCC_3V3 and GND",
      "design_hash_before": "e5f6a7b8...",
      "design_hash_after": "c9d0e1f2..."
    }
  ]
}
```

#### Hash Chain

The `design_hash_before` and `design_hash_after` fields form a hash chain:

```
patch_0: hash_before = 000...000  →  hash_after = H1
patch_1: hash_before = H1         →  hash_after = H2
patch_2: hash_before = H2         →  hash_after = H3
...
patch_N: hash_before = H(N-1)     →  hash_after = H(N) = current design hash
```

Properties of the hash chain:

1. **Tamper detection.** If any historical patch is modified or removed, the chain breaks
   (hashes no longer link). Verification is O(N) in the number of patches.
2. **Point-in-time reconstruction.** To reconstruct the design at any historical point,
   start from the initial state and apply patches up to the desired point.
3. **Fork detection.** If two designers branch from the same state, their patches reference
   the same `design_hash_before` but produce different `design_hash_after` values. This is
   a detectable fork.

#### Per-Object Provenance

Every node in the design graph carries provenance metadata:

```json
{
  "uid": "01961a3b-7e00-7f00-8000-000000000001",
  "type": "component",
  "created_by": "01961a3b-8100-7f00-8000-000000000061",
  "created_at": "2026-03-02T14:30:00.000Z",
  "modified_by": "01961a3b-8200-7f00-8000-000000000062",
  "modified_at": "2026-03-03T11:15:00.000Z"
}
```

The `created_by` and `modified_by` fields are patch UIDs. Following the reference to the
patch reveals the author, timestamp, and justification for the change.

### Concrete Examples

| Query | How IEDF Answers It |
|---|---|
| "Who placed component U3?" | Look up U3's `created_by` patch UID, read patch author field |
| "Why was this trace rerouted?" | Look up trace's `modified_by` patch, read `justification` field |
| "What did the design look like on March 2nd?" | Replay patches up to March 2nd from the hash chain |
| "Did any AI modify safety-critical nets?" | Filter history for patches where `author.type == "ai_model"` and operations touch safety-net UIDs |
| "Has this file been tampered with?" | Walk the hash chain; verify each `design_hash_after` matches recomputed hash |

---

## Principle Interaction Matrix

The seven principles are not independent. They reinforce each other:

```
                  P1     P2     P3     P4     P5     P6     P7
                Intent  Determ Machine  ID   Bidir  Safe  Audit
P1 Intent         -     uses   uses   uses   uses   uses   uses
P2 Deterministic  -       -    enables  -      -    enables enables
P3 Machine Read   -       -      -    enables  -    enables  -
P4 Stable ID     enables  -      -      -    enables enables enables
P5 Bidirectional enables  -      -    uses     -      -      -
P6 Safe Auto     preserves uses  uses  uses    -      -    feeds
P7 Auditability  records  uses   -    uses     -    uses     -
```

- **P4 (Stable ID) enables P5 (Bidirectional Mapping):** Bidirectional edges reference
  nodes by UID. Without stable IDs, edges would break on every export.
- **P2 (Deterministic) enables P7 (Auditability):** The hash chain requires deterministic
  hashing. Non-deterministic serialization would produce different hashes for the same
  state.
- **P6 (Safe Automation) feeds P7 (Auditability):** Every patch is an auditable event.
  Safe automation produces the raw material for the audit trail.
- **P1 (Intent) is preserved by P6 (Safe Automation):** Patches carry justification,
  ensuring that intent metadata is maintained even when AI makes changes.

---

## Compliance Verification

For an implementation to claim IEDF compliance, it must pass verification for all seven
principles:

| Principle | Verification Method |
|---|---|
| P1: Design Intent | Schema validation: constrained objects must have non-empty `constraint_refs` |
| P2: Deterministic | Round-trip test: export, re-import, re-export produces identical bytes |
| P3: Machine Readable | Parse with generic JSON parser; validate with standard JSON Schema validator |
| P4: Stable Identity | Modify design, re-export; verify all unmodified objects retain original UIDs |
| P5: Bidirectional | Traverse every edge forward and reverse; verify all references resolve |
| P6: Safe Automation | Apply patch with failing postcondition; verify rollback and no state change |
| P7: Auditability | Walk hash chain from initial state to current; verify all hashes link correctly |
