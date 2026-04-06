# IEDF — Intelligent Electronics Design Format

IEDF is an open file format for electronics design interchange, built from the ground up for machine readability, design intent preservation, and AI-native workflows.

> **Status: Early Development (v0.1.0-draft)**
> The specification is actively being written. Nothing is stable yet. Expect breaking changes.

## What is IEDF?

Existing PCB file formats (Gerber, ODB++, KiCad, Altium) were designed for either human use or single-tool ecosystems. They lose critical engineering context at every handoff — why a trace was routed at a specific width, what impedance target drove a stackup choice, which alternatives were rejected.

IEDF captures the full design graph — schematic, PCB layout, constraints, and the reasoning behind every decision — in a single, deterministic, JSON-based container.

### Core Principles

| # | Principle | What it means |
|---|-----------|---------------|
| 1 | **Design Intent Preservation** | Every object carries structured rationale, not just geometry |
| 2 | **Deterministic Representation** | Same design = identical bytes, every time |
| 3 | **Machine Readability** | JSON + typed property graph — parseable in one line of code |
| 4 | **Stable Object Identity** | UUIDv7 identifiers that survive edits, exports, and tool migrations |
| 5 | **Bidirectional Mapping** | Schematic-to-PCB links are first-class graph edges, traversable both ways |
| 6 | **Safe Automation** | AI writes structured patches with preconditions, postconditions, and rollback |
| 7 | **Auditability** | Hash-chained history log — who changed what, when, and why |

### Key Technical Decisions

- **Container:** ZIP archive (`.iedf` extension), same pattern as EPUB/OOXML
- **Data format:** JSON exclusively — no XML, no binary
- **Coordinates:** Integer nanometers (int64) — no floating-point ambiguity
- **Identifiers:** UUIDv7 (RFC 9562) — time-ordered, globally unique
- **Canonicalization:** RFC 8785 (JCS) — deterministic hashing
- **Integrity:** SHA-256 design hash with hash-chained patch history
- **Schema:** JSON Schema Draft 2020-12

## Repository Structure

```
├── spec/                    # Format specifications
│   ├── container_format.md  # .iedf ZIP container structure
│   └── object_model.md     # Design graph nodes, edges, and invariants
├── docs/
│   ├── architecture/        # System architecture and design principles
│   └── research/            # Analysis of existing formats (Gerber, ODB++, etc.)
├── schema/                  # JSON Schema definitions (TODO)
├── examples/                # Example .iedf files (TODO)
├── tests/                   # Validation and round-trip tests (TODO)
└── tools/                   # Reference tooling (TODO)
```

## Current State

What exists today:

- **Specification drafts** for the container format and object model
- **Architecture documents** covering the three-layer design and seven core principles
- **Research survey** of nine existing formats and their limitations

What's next:

- JSON Schema definitions for all node and edge types
- Reference implementation (Python) for reading/writing `.iedf` files
- Validator tool
- Example designs (starting with a minimal USB power board)
- KiCad import bridge

## License

TBD
