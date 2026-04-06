# IEDF Container Format Specification

**Version:** 0.1.0
**Status:** Draft
**Date:** 2026-03-06
**Authors:** IEDF Working Group

---

## 1. Conventions and Terminology

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be
interpreted as described in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

**Definitions:**

| Term | Meaning |
|---|---|
| Archive | The `.iedf` ZIP container file |
| Entry | A single file within the ZIP archive |
| Entry path | The full relative path of an entry within the archive (e.g., `design/design.json`) |
| JCS | JSON Canonicalization Scheme per [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785) |
| UUIDv7 | Time-ordered UUID per [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562), Section 5.7 |

---

## 2. Overview

IEDF (Intelligent Electronics Design Format) files use the `.iedf` extension and
are standard ZIP archives conforming to the PKZIP APPNOTE specification
(version 6.3.10 or later). This approach follows the proven pattern established
by EPUB ([RFC 4839](https://www.rfc-editor.org/rfc/rfc4839)), OOXML
(`.docx`/`.xlsx`/`.pptx`), and ODF (`.odt`/`.ods`/`.odp`).

Any ZIP-compliant tool (e.g., `unzip`, `7z`, Python's `zipfile` module) can
extract the contents of an `.iedf` archive for inspection, diffing, or
programmatic manipulation.

The registered MIME type for IEDF files is:

```
application/vnd.iedf+zip
```

All internal data files use JSON encoding. There are no XML files and no
proprietary binary formats inside an IEDF archive. JSON files MUST use UTF-8
encoding without a byte order mark (BOM).

---

## 3. MIME Type Entry

The **first** entry in the ZIP archive MUST be an uncompressed file named
`mimetype` (no directory prefix, no path separator) containing exactly the
following 26 ASCII bytes:

```
application/vnd.iedf+zip
```

Requirements:

- The entry name MUST be exactly `mimetype` (lowercase, no extension).
- The content MUST NOT include a trailing newline (`\n`), carriage return
  (`\r`), or byte order mark (BOM).
- The content length MUST be exactly 24 bytes.
- The ZIP compression method MUST be 0 (Stored, no compression).
- The ZIP local file header for this entry MUST NOT include an extra field
  (extra field length = 0).
- The entry MUST begin at byte offset 0 of the archive (i.e., it is the very
  first local file header).

**Rationale:** Storing `mimetype` uncompressed at a fixed offset allows
magic-number detection tools (e.g., `file(1)`, shared-mime-info) to identify
the file type without decompressing the archive. The string
`application/vnd.iedf+zip` appears at byte offset 38 in a conforming archive
(30 bytes for the local file header + 8 bytes for the filename `mimetype`).

---

## 4. Manifest

The root of the archive MUST contain a file named `manifest.json`. This file
serves as the table of contents and integrity record for the entire archive.

### 4.1 Manifest Schema

```json
{
  "iedf_version": "0.1.0",
  "created": "2024-01-15T10:30:00Z",
  "modified": "2024-01-15T14:22:00Z",
  "tool": {
    "name": "ExampleEDA",
    "version": "2.1.0"
  },
  "design_hash": "sha256:a1b2c3d4e5f6...",
  "entries": [
    {
      "path": "design/design.json",
      "sha256": "a1b2c3d4e5f6...",
      "size": 12345,
      "role": "design_graph"
    },
    {
      "path": "pcb/geometry.json",
      "sha256": "f6e5d4c3b2a1...",
      "size": 98765,
      "role": "pcb_geometry"
    }
  ]
}
```

### 4.2 Manifest Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `iedf_version` | string | REQUIRED | Semantic version of the IEDF specification this archive conforms to. |
| `created` | string | REQUIRED | ISO 8601 timestamp (UTC, `Z` suffix) of initial archive creation. |
| `modified` | string | REQUIRED | ISO 8601 timestamp (UTC, `Z` suffix) of most recent modification. |
| `tool` | object | REQUIRED | Identifying information about the creating tool. |
| `tool.name` | string | REQUIRED | Human-readable name of the tool that wrote this archive. |
| `tool.version` | string | REQUIRED | Version string of the tool. |
| `design_hash` | string | REQUIRED | SHA-256 hash of the JCS-canonicalized `design/design.json` (see Section 9). |
| `entries` | array | REQUIRED | Array of entry descriptor objects (see below). |

### 4.3 Entry Descriptor Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `path` | string | REQUIRED | Full relative path within the archive. MUST use forward slashes (`/`). MUST NOT begin with `/` or `./`. |
| `sha256` | string | REQUIRED | Lowercase hexadecimal SHA-256 hash of the uncompressed file content. 64 characters, no prefix. |
| `size` | integer | REQUIRED | Uncompressed file size in bytes. MUST be a non-negative integer. |
| `role` | string | REQUIRED | Semantic role identifier (see Section 4.4). |

### 4.4 Defined Roles

The following role values are defined by this specification:

| Role | Path | Description |
|---|---|---|
| `design_graph` | `design/design.json` | Master design graph |
| `schema` | `schema/*.schema.json` | Embedded JSON Schema files |
| `symbol` | `libraries/symbols/*.symbol.json` | Component symbol definitions |
| `footprint` | `libraries/footprints/*.footprint.json` | Component footprint definitions |
| `pcb_geometry` | `pcb/geometry.json` | PCB physical layout geometry |
| `schematic_graph` | `schematic/schematic_graph.json` | Schematic domain representation |
| `manufacturing_output` | `manufacturing/derived_outputs/**` | Generated manufacturing files |
| `variant` | `variants/*.json` | Assembly variant definitions |
| `patch` | `history/patches/*.json` | History patch records |
| `documentation` | `docs/**` | Embedded documentation |
| `extension` | `x-*/**` | Vendor/tool extension data |

Tools MAY define additional role values prefixed with `x-` (e.g.,
`x-myvendor-simulation`).

### 4.5 Manifest Completeness

Every file in the archive except `mimetype` and `manifest.json` itself MUST
have a corresponding entry in the `entries` array. Conversely, every entry
listed in `entries` MUST exist in the archive.

A conforming reader MUST reject an archive where:
- A file exists in the archive without a manifest entry (excluding `mimetype`
  and `manifest.json`).
- A manifest entry references a path that does not exist in the archive.
- The `sha256` of an entry does not match the actual content hash.
- The `size` of an entry does not match the actual uncompressed size.

### 4.6 Manifest Serialization

`manifest.json` MUST be serialized using RFC 8785 JCS canonical form when
computing the archive for deterministic output. However, tools MAY store a
pretty-printed version in the archive for human readability. The manifest itself
is not integrity-checked (it is the integrity root); instead, the
`design_hash` field ties the manifest to a specific design state.

---

## 5. Internal Directory Structure

A conforming IEDF archive has the following directory layout:

```
project.iedf (ZIP archive)
├── mimetype                          # MIME type marker (uncompressed)
├── manifest.json                     # Archive manifest and integrity record
├── design/
│   └── design.json                   # Master design graph (nodes + edges)
├── schema/
│   ├── design.schema.json            # JSON Schema for design.json
│   ├── pcb.schema.json               # JSON Schema for pcb/geometry.json
│   └── schematic.schema.json         # JSON Schema for schematic_graph.json
├── libraries/
│   ├── symbols/                      # Component symbol definitions
│   │   └── {uid}.symbol.json
│   └── footprints/                   # Component footprint definitions
│       └── {uid}.footprint.json
├── pcb/
│   └── geometry.json                 # PCB physical layout geometry
├── schematic/
│   └── schematic_graph.json          # Schematic domain representation
├── manufacturing/
│   └── derived_outputs/              # Generated manufacturing files
│       ├── gerber/
│       ├── drill/
│       ├── bom.csv
│       └── pick_place.csv
├── variants/
│   └── {variant_name}.json           # Assembly variant definitions
├── history/
│   └── patches/                      # Ordered patch log
│       └── {sequence}_{patch_uid}.json
├── docs/
│   └── ...                           # Embedded documentation
└── x-{vendor}/                       # Extension directories (optional)
    └── ...
```

### 5.1 `design/` -- Master Design Graph

**Contents:** The `design/design.json` file is the single authoritative
representation of the electronics design. It encodes a directed graph of
components (nodes) and connections (edges) using the IEDF Design Graph schema.
All other domain-specific files (`pcb/`, `schematic/`) are derived views of
this canonical graph.

**File naming:** This directory MUST contain exactly one file named
`design.json`. No other files are permitted in this directory.

**Required/Optional:** REQUIRED. Every valid IEDF archive MUST contain
`design/design.json`.

**Relationships:**
- `pcb/geometry.json` and `schematic/schematic_graph.json` are domain
  projections of this graph.
- `history/patches/` contains patch records that transform one version of
  this file into the next.
- The `design_hash` in `manifest.json` is computed from this file.
- `schema/design.schema.json` defines the validation schema for this file.

### 5.2 `schema/` -- Embedded JSON Schemas

**Contents:** JSON Schema files ([JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12/json-schema-core.html))
that define the structure of the primary data files. Embedding schemas makes the
archive self-validating: a tool can validate the archive contents without
external dependencies.

**File naming:** Each schema file MUST be named `{target}.schema.json`, where
`{target}` corresponds to the data file it validates:
- `design.schema.json` validates `design/design.json`
- `pcb.schema.json` validates `pcb/geometry.json`
- `schematic.schema.json` validates `schematic/schematic_graph.json`

Additional schema files MAY be present for extension types, named
`x-{vendor}-{name}.schema.json`.

**Required/Optional:** REQUIRED. A conforming archive MUST contain at least
`schema/design.schema.json`.

**Relationships:**
- Each schema corresponds to one or more data files in other directories.
- Tools SHOULD validate data files against their embedded schemas before
  processing.

### 5.3 `libraries/` -- Component Libraries

**Contents:** Reusable component definitions used by the design graph. The
directory is subdivided into `symbols/` and `footprints/`.

#### 5.3.1 `libraries/symbols/`

**Contents:** Graphical symbol definitions for schematic representation of
components. Each file defines the pins, graphics primitives, and metadata for
one symbol.

**File naming:** `{uid}.symbol.json`, where `{uid}` is the UUIDv7 identifier
of the symbol (lowercase, no braces, hyphenated: e.g.,
`01912345-6789-7abc-8def-0123456789ab.symbol.json`).

**Required/Optional:** OPTIONAL. An archive MAY omit the `libraries/` directory
entirely if the design references no components (e.g., a bare PCB outline).
If `libraries/symbols/` exists, it MUST contain at least one symbol file.

**Relationships:**
- Symbols are referenced by UID from nodes in `design/design.json`.
- Each symbol corresponds to a schematic-domain visual representation.

#### 5.3.2 `libraries/footprints/`

**Contents:** Physical footprint definitions (land patterns) for PCB layout.
Each file defines pads, courtyard, silkscreen graphics, and metadata for one
footprint.

**File naming:** `{uid}.footprint.json`, where `{uid}` is the UUIDv7
identifier of the footprint (same format as symbols).

**Required/Optional:** OPTIONAL (same rules as `libraries/symbols/`).

**Relationships:**
- Footprints are referenced by UID from nodes in `design/design.json`.
- Each footprint corresponds to a physical land pattern used in
  `pcb/geometry.json`.

### 5.4 `pcb/` -- PCB Physical Layout

**Contents:** The `pcb/geometry.json` file defines the physical layout of the
printed circuit board, including the board outline, layer stackup, component
placements (positions, rotations), copper traces, vias, zones, and keepout
areas. All coordinates use nanometer int64 values.

**File naming:** This directory MUST contain exactly one file named
`geometry.json`. No other files are permitted in this directory.

**Required/Optional:** OPTIONAL. An archive MAY omit this directory for designs
that have no physical layout (e.g., schematic-only designs).

**Relationships:**
- Component placements reference footprints from `libraries/footprints/`.
- Net connectivity is derived from `design/design.json`.
- `manufacturing/derived_outputs/` is generated from this file.
- Validated by `schema/pcb.schema.json`.

### 5.5 `schematic/` -- Schematic Representation

**Contents:** The `schematic/schematic_graph.json` file defines the
schematic-domain representation of the design, including sheet hierarchy,
symbol placements, wire routing, net labels, power flags, and annotations.
This is a visual/organizational projection of the canonical design graph.

**File naming:** This directory MUST contain exactly one file named
`schematic_graph.json`. No other files are permitted in this directory.

**Required/Optional:** OPTIONAL. An archive MAY omit this directory for designs
that have no schematic representation (e.g., PCB-only imports).

**Relationships:**
- Symbol placements reference symbols from `libraries/symbols/`.
- Connectivity is derived from `design/design.json`.
- Validated by `schema/schematic.schema.json`.

### 5.6 `manufacturing/` -- Manufacturing Outputs

**Contents:** The `manufacturing/derived_outputs/` subtree holds generated
manufacturing files. These files are **derived** artifacts: they can be
regenerated from `pcb/geometry.json` and `design/design.json` and are included
for convenience.

**Subdirectories and files:**

| Path | Contents |
|---|---|
| `manufacturing/derived_outputs/gerber/` | Gerber RS-274X files, one per layer. Named `{layer_name}.gbr`. |
| `manufacturing/derived_outputs/drill/` | Excellon drill files. Named `{drill_set}.drl`. |
| `manufacturing/derived_outputs/bom.csv` | Bill of Materials in RFC 4180 CSV format. |
| `manufacturing/derived_outputs/pick_place.csv` | Pick-and-place centroid data in RFC 4180 CSV format. |

**File naming:** Gerber filenames MUST correspond to the layer names defined in
`pcb/geometry.json` (e.g., `F_Cu.gbr`, `B_SilkS.gbr`). Drill filenames MUST
use descriptive names matching the drill set (e.g., `plated.drl`,
`non_plated.drl`).

**Required/Optional:** OPTIONAL. Manufacturing outputs are derived data and
MAY be omitted. When present, they MUST be listed in `manifest.json` with
role `manufacturing_output`.

**Relationships:**
- Generated from `pcb/geometry.json` and `design/design.json`.
- Each manufacturing output SHOULD record the `design_hash` it was derived
  from, so tools can detect stale outputs.

### 5.7 `variants/` -- Assembly Variants

**Contents:** Assembly variant definitions that describe alternative
component populations. Each variant file specifies which components are
included, excluded, or substituted relative to the base design.

**File naming:** `{variant_name}.json`, where `{variant_name}` is a
human-readable identifier using lowercase ASCII letters, digits, and hyphens
only (matching the regex `^[a-z0-9][a-z0-9-]*$`). Examples:
`default.json`, `low-cost.json`, `mil-spec.json`.

**Required/Optional:** OPTIONAL. An archive MAY omit this directory entirely.
When present, there MUST be at least one variant file.

**Relationships:**
- Variant files reference component UIDs from `design/design.json`.
- BOM generation uses variant data to produce variant-specific BOMs.

### 5.8 `history/` -- Change History

**Contents:** The `history/patches/` subtree contains an ordered sequence of
patch files that record modifications to the design graph over time. Patches
enable undo/redo, branching, and collaborative conflict resolution.

**File naming:** `{sequence}_{patch_uid}.json`, where:
- `{sequence}` is a zero-padded 8-digit decimal integer (e.g., `00000001`),
  representing the ordinal position of the patch in the history.
- `{patch_uid}` is the UUIDv7 of the patch.
- Example: `00000001_01912345-6789-7abc-8def-0123456789ab.json`

The sequence number MUST be strictly monotonically increasing with no gaps.
Sequence numbering starts at `00000001`.

**Required/Optional:** OPTIONAL. An archive MAY omit this directory. When
present, patches MUST be a contiguous sequence starting at `00000001`.

**Relationships:**
- Each patch references a `before_hash` and `after_hash` (both `sha256:`
  prefixed) corresponding to `design_hash` values.
- Applying all patches in sequence to an initial `design/design.json` MUST
  produce the current `design/design.json`.

### 5.9 `docs/` -- Embedded Documentation

**Contents:** Supplementary documentation embedded in the archive. This MAY
include design notes, specification documents, images, or any other reference
material.

**File naming:** No strict naming convention. Files SHOULD use descriptive
names. Binary files (e.g., images) are permitted in this directory.

**Required/Optional:** OPTIONAL. An archive MAY omit this directory entirely.

**Relationships:**
- Documentation files have no structural relationship to other directories.
- They are listed in `manifest.json` with role `documentation`.

### 5.10 `x-{vendor}/` -- Extension Directories

**Contents:** Tool-specific or vendor-specific data that is not part of the
IEDF core specification. Extension directories allow tools to embed proprietary
data (simulation results, annotation layers, project settings) without
conflicting with the standard structure.

**File naming:** The directory name MUST match the pattern `x-{vendor}` where
`{vendor}` is a lowercase identifier using ASCII letters, digits, and hyphens
(matching `^x-[a-z0-9][a-z0-9-]*$`). Files within the directory have no
naming restrictions beyond valid ZIP entry names.

**Required/Optional:** OPTIONAL. Extension directories are never required for
a conforming archive.

**Relationships:**
- Extension entries MUST be listed in `manifest.json` with role `extension`.
- Conforming tools MUST preserve unrecognized extension directories during
  read-modify-write operations (round-trip safety).
- Tools MUST NOT require extension data for core operations (opening, viewing,
  editing, manufacturing output).

---

## 6. Deterministic Archive Construction

To enable byte-for-byte reproducible builds and meaningful content-addressable
storage, conforming writers MUST produce deterministic ZIP archives by following
these rules:

### 6.1 Entry Ordering

1. The `mimetype` entry MUST be the first entry in the archive.
2. The `manifest.json` entry MUST be the second entry in the archive.
3. All subsequent entries MUST be ordered lexicographically by their full
   UTF-8 encoded path, using byte-value comparison (i.e., `memcmp` ordering).
4. Directory entries (trailing `/`) MUST NOT be included in the archive.
   Only file entries are stored.

### 6.2 Compression

| Entry | ZIP Method | Notes |
|---|---|---|
| `mimetype` | 0 (Stored) | REQUIRED for magic-number detection |
| All other entries | 8 (Deflate) | Compression level 6 (default zlib) |

Tools MUST use DEFLATE compression level 6 with the default zlib strategy
for all entries except `mimetype`. This ensures identical compressed output
across implementations that use the same zlib algorithm.

### 6.3 Timestamps

All ZIP entry timestamps (modification date/time in both the local file header
and central directory header) MUST be set to the ZIP minimum representable
timestamp: **1980-01-01 00:00:00** (MS-DOS date `0x0021`, time `0x0000`).

**Rationale:** ZIP timestamps are irrelevant for IEDF (real timestamps are in
`manifest.json`) and would introduce non-determinism.

### 6.4 Header Fields

- The **extra field** in both local file headers and central directory headers
  MUST be empty (length = 0). No extended timestamps, no Unix UID/GID, no
  NTFS timestamps.
- The **file comment** field in central directory headers MUST be empty
  (length = 0).
- The **internal file attributes** MUST be set to `0x0000`.
- The **external file attributes** MUST be set to `0x00000000`.
- The **version made by** field MUST be set to `0x0014` (2.0, MS-DOS).
- The **version needed to extract** field MUST be set to `0x0014` (2.0).
- The **general purpose bit flag** MUST have bit 11 set (UTF-8 encoding for
  entry names) and all other bits clear, except bit 1 and bit 2 which encode
  the compression level for DEFLATE entries.
- The **archive comment** in the end of central directory record MUST be empty
  (length = 0).

### 6.5 ZIP64 Extensions

ZIP64 extensions MUST NOT be used unless at least one of the following
conditions is true:
- The uncompressed size of a single entry exceeds 4,294,967,295 bytes (2^32 - 1).
- The compressed size of a single entry exceeds 4,294,967,295 bytes.
- The total number of entries exceeds 65,535.
- The total size of the archive exceeds 4,294,967,295 bytes.

When ZIP64 is required, only the specific fields that exceed their 32-bit
limits SHOULD use ZIP64 extended information.

### 6.6 Verification

Two independently created archives from the same logical content MUST produce
byte-identical output when both writers follow these rules. Tools SHOULD
provide a `--verify-deterministic` flag that rebuilds the archive from
extracted contents and compares the result byte-for-byte.

---

## 7. JSON Encoding Rules

All JSON files within the archive MUST conform to the following rules:

### 7.1 Character Encoding

- UTF-8 encoding, no BOM.
- No trailing newline after the closing brace/bracket.

### 7.2 Canonical Form (for Hashing)

When computing hashes or producing deterministic output, JSON MUST be
serialized using [RFC 8785 JSON Canonicalization Scheme (JCS)](https://www.rfc-editor.org/rfc/rfc8785):
- Object keys sorted lexicographically by Unicode code point.
- No whitespace between tokens.
- Numbers serialized per ECMAScript `Number.toString()` rules.
- Strings use minimal escaping (only characters required by JSON grammar).
- No duplicate object keys.

### 7.3 Storage Form (in Archive)

JSON files stored in the archive MAY use pretty-printed formatting (2-space
indentation, newlines) for human readability. The canonical form is used only
for hash computation, not for storage.

When pretty-printing:
- Indentation: 2 spaces (U+0020), no tabs.
- Newlines: U+000A (LF), no CR.
- No trailing whitespace on any line.
- One trailing newline (U+000A) after the final closing brace/bracket.
- Object keys sorted lexicographically by Unicode code point (same order as
  JCS, maintained even in pretty-printed form).

### 7.4 Numeric Precision

- Coordinates use nanometer int64 values represented as JSON numbers.
  Values MUST be integers (no decimal point, no exponent notation) within
  the safe integer range (-2^53 + 1 to 2^53 - 1).
- Angles use millidegree int32 values (360000 = 360 degrees).
- Ratios and percentages use decimal numbers with explicit precision.

---

## 8. Identifier Format

### 8.1 UUIDv7

All object identifiers (components, nets, pins, footprints, symbols, patches)
use [UUIDv7](https://www.rfc-editor.org/rfc/rfc9562#section-5.7), which
provides:
- Time-ordered generation (monotonically increasing).
- Global uniqueness without coordination.
- 128-bit value space.

UUIDs MUST be serialized as lowercase hyphenated strings:
```
01912345-6789-7abc-8def-0123456789ab
```
(8-4-4-4-12 hexadecimal character groups, 36 characters total.)

### 8.2 Identifier Stability

Once assigned, an object's UUIDv7 identifier MUST NOT change across saves,
exports, or format version upgrades. Identifiers are permanent and immutable.
This invariant enables reliable cross-referencing between files, history
tracking, and external tool integration.

---

## 9. Design Hash Computation

The design hash uniquely identifies the state of the design graph and is used
by patches, derived outputs, and external references to unambiguously refer to
a specific design version.

### 9.1 Algorithm

The design hash is computed as follows:

1. **Read** the contents of `design/design.json` from the archive as a byte
   stream.
2. **Parse** the byte stream as a JSON document. Parsing MUST fail if the
   content is not valid JSON.
3. **Canonicalize** the parsed JSON using RFC 8785 JCS:
   - Object keys are sorted recursively in lexicographic order by Unicode
     code point value.
   - No whitespace between tokens.
   - Numbers are serialized per ECMAScript `Number.toString()`.
   - Strings use minimal escaping.
4. **Encode** the canonical JSON string as a UTF-8 byte sequence (without BOM,
   without trailing newline).
5. **Hash** the UTF-8 bytes using SHA-256.
6. **Format** the hash as a lowercase hexadecimal string prefixed with
   `sha256:`.

### 9.2 Example

Given a `design/design.json` with content:
```json
{
  "nodes": [],
  "edges": [],
  "metadata": { "name": "Example" }
}
```

Step 3 (JCS canonical form) produces:
```
{"edges":[],"metadata":{"name":"Example"},"nodes":[]}
```

Step 5 (SHA-256 of UTF-8 bytes) produces:
```
sha256:b7e23ec29af22b0b4e41da31e868d57226121c84a26731e51d2a16c10e3e0c42
```

(Note: this is an illustrative example; the actual hash depends on the exact
byte content.)

### 9.3 Hash References

The `design_hash` value appears in the following locations:
- `manifest.json` field `design_hash`: identifies the current design state.
- `history/patches/{seq}_{uid}.json` fields `before_hash` and `after_hash`:
  identifies the design state before and after the patch.
- `manufacturing/derived_outputs/` metadata: identifies the design state from
  which the outputs were generated.

A mismatch between `manifest.json`'s `design_hash` and the actual computed
hash of `design/design.json` indicates archive corruption or tampering.
Conforming readers MUST verify this hash on load and MUST reject the archive
if verification fails.

---

## 10. Entry-Level Integrity Verification

### 10.1 Per-Entry Hashes

Every entry listed in `manifest.json` includes a `sha256` field containing the
lowercase hexadecimal SHA-256 hash of the entry's **uncompressed** content.

### 10.2 Verification Procedure

A conforming reader MUST perform the following checks when opening an archive:

1. Verify that `mimetype` is the first entry with correct content.
2. Parse `manifest.json`.
3. Verify that `iedf_version` has a known MAJOR version (see Section 11).
4. For each entry in `manifest.json`:
   a. Verify the entry exists in the archive.
   b. Decompress the entry.
   c. Verify the uncompressed size matches `size`.
   d. Compute SHA-256 of the uncompressed content.
   e. Verify the hash matches `sha256`.
5. Verify no unexpected files exist in the archive (other than `mimetype` and
   `manifest.json`).
6. Compute the design hash (Section 9) and verify it matches `design_hash`.

### 10.3 Error Handling

If any verification step fails, the reader MUST:
- Report the specific verification failure (which entry, what mismatch).
- Refuse to process the archive for write operations.
- MAY allow read-only access with a prominent integrity warning.

---

## 11. Versioning

### 11.1 Version Format

The `iedf_version` field in `manifest.json` uses [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html)
with the format `MAJOR.MINOR.PATCH`:

| Component | Incremented When |
|---|---|
| MAJOR | Breaking changes to container structure, removal of required directories, incompatible schema changes. |
| MINOR | New optional directories, new optional fields in existing structures, new defined roles. |
| PATCH | Clarifications to specification text, typo fixes, no structural changes whatsoever. |

### 11.2 Compatibility Rules

- Tools MUST reject archives with an unknown (higher) MAJOR version. The tool
  cannot safely interpret the archive structure.
- Tools SHOULD accept archives with a known MAJOR version but unknown (higher)
  MINOR version. Unknown optional directories and fields MUST be preserved
  during round-trip operations.
- Tools MAY ignore the PATCH version for compatibility decisions.

### 11.3 Version History

| Version | Date | Description |
|---|---|---|
| 0.1.0 | 2026-03-06 | Initial draft specification |

---

## 12. Extension Points

### 12.1 Custom Directories

The format reserves the `x-{vendor}/` namespace for tool-specific or
vendor-specific extensions. Examples:

```
x-altium/project_settings.json
x-kicad/board_setup.json
x-mycompany/simulation_results/thermal.json
```

### 12.2 Extension Rules

1. Extension directory names MUST match the pattern `^x-[a-z0-9][a-z0-9-]*$`.
2. Extension files MUST be listed in `manifest.json` with role `extension`.
3. Extension data MUST NOT be required for any core operation (open, view,
   edit, validate, manufacture).
4. Conforming tools MUST preserve extension directories they do not recognize
   during read-modify-write operations.
5. Extension data MAY use any file format (JSON, binary, etc.), but JSON is
   RECOMMENDED for consistency.
6. If an extension requires a JSON Schema, it SHOULD be placed in `schema/`
   and named `x-{vendor}-{name}.schema.json`.

### 12.3 Custom Roles

Extension-defined roles MUST be prefixed with `x-` (e.g.,
`x-altium-project-settings`). Core role names (those without the `x-` prefix)
are reserved for this specification.

### 12.4 Custom Manifest Fields

Future extensions to `manifest.json` top-level fields MUST use the `x_`
prefix (underscore, not hyphen, for JSON key compatibility):

```json
{
  "iedf_version": "0.1.0",
  "x_altium_project_id": "some-value",
  ...
}
```

Conforming tools MUST preserve unrecognized `x_`-prefixed fields during
round-trip operations.

---

## 13. Security Considerations

### 13.1 ZIP-Specific Risks

Implementations MUST guard against known ZIP attack vectors:
- **Zip bombs:** Enforce a maximum decompression ratio (RECOMMENDED: 100:1)
  and maximum total uncompressed size (RECOMMENDED: 10 GB).
- **Path traversal:** Entry paths MUST NOT contain `..` segments, absolute
  paths, or backslash characters. Implementations MUST reject such entries.
- **Symlinks:** ZIP symlink entries MUST be rejected.
- **Duplicate entries:** Archives with duplicate entry paths MUST be rejected.

### 13.2 JSON-Specific Risks

- Implementations SHOULD enforce a maximum JSON nesting depth (RECOMMENDED:
  64 levels).
- Implementations SHOULD enforce a maximum JSON file size (RECOMMENDED: 500 MB
  uncompressed).
- Duplicate JSON object keys MUST be rejected.

---

## 14. Conformance Levels

### 14.1 Minimal Conformance

A **minimally conforming** IEDF archive MUST contain:
1. `mimetype` (as specified in Section 3)
2. `manifest.json` (as specified in Section 4)
3. `design/design.json` (valid per the design graph schema)
4. `schema/design.schema.json`

### 14.2 Full Conformance

A **fully conforming** IEDF archive additionally:
- Passes all integrity checks (Section 10).
- Validates all JSON files against their embedded schemas.
- Contains all libraries referenced by the design graph.
- Has a complete and accurate `manifest.json`.

### 14.3 Reader Conformance

A **conforming reader** MUST:
- Perform all integrity checks (Section 10).
- Support the current MAJOR version.
- Preserve unrecognized extensions during round-trip operations.
- Reject archives that fail integrity verification for write operations.

### 14.4 Writer Conformance

A **conforming writer** MUST:
- Produce archives following the deterministic construction rules (Section 6).
- Compute and include correct hashes for all entries.
- Compute and include the correct `design_hash`.
- Include all required entries (Section 14.1).
- List all entries in `manifest.json`.

---

## Appendix A: Reference Implementation Pseudocode

```python
import hashlib
import json
import zipfile
from datetime import datetime

def create_iedf(output_path: str, design: dict, entries: list[tuple[str, bytes]]):
    """Create a minimal conforming IEDF archive."""

    # 1. Serialize design
    design_bytes = json.dumps(design, sort_keys=True, separators=(',', ':')).encode('utf-8')
    design_hash = 'sha256:' + hashlib.sha256(design_bytes).hexdigest()

    # 2. Build manifest
    manifest_entries = []
    all_files = [('design/design.json', design_bytes, 'design_graph')] + entries

    for path, data, role in all_files:
        manifest_entries.append({
            'path': path,
            'sha256': hashlib.sha256(data).hexdigest(),
            'size': len(data),
            'role': role,
        })

    manifest = {
        'iedf_version': '0.1.0',
        'created': datetime.utcnow().strftime('%Y-%m-%dT%H:%M:%SZ'),
        'modified': datetime.utcnow().strftime('%Y-%m-%dT%H:%M:%SZ'),
        'tool': {'name': 'reference-impl', 'version': '0.1.0'},
        'design_hash': design_hash,
        'entries': manifest_entries,
    }
    manifest_bytes = json.dumps(manifest, sort_keys=True, indent=2).encode('utf-8')

    # 3. Write ZIP
    ZIP_EPOCH = (1980, 1, 1, 0, 0, 0)

    with zipfile.ZipFile(output_path, 'w') as zf:
        # mimetype first, uncompressed
        info = zipfile.ZipInfo('mimetype', date_time=ZIP_EPOCH)
        info.compress_type = zipfile.ZIP_STORED
        zf.writestr(info, 'application/vnd.iedf+zip')

        # manifest second
        info = zipfile.ZipInfo('manifest.json', date_time=ZIP_EPOCH)
        info.compress_type = zipfile.ZIP_DEFLATED
        zf.writestr(info, manifest_bytes)

        # remaining entries, sorted
        for path, data, _role in sorted(all_files, key=lambda x: x[0].encode('utf-8')):
            info = zipfile.ZipInfo(path, date_time=ZIP_EPOCH)
            info.compress_type = zipfile.ZIP_DEFLATED
            zf.writestr(info, data)
```

---

## Appendix B: MIME Type Detection

For systems that use shared-mime-info or similar databases, the following
magic rule can identify IEDF files:

```xml
<mime-type type="application/vnd.iedf+zip">
  <comment>IEDF Electronics Design File</comment>
  <glob pattern="*.iedf"/>
  <magic priority="60">
    <match type="string" value="PK\x03\x04" offset="0">
      <match type="string" value="mimetype" offset="30">
        <match type="string" value="application/vnd.iedf+zip" offset="38"/>
      </match>
    </match>
  </magic>
</mime-type>
```

---

## Appendix C: Coordinate System Reference

All physical coordinates in IEDF use **nanometers** (nm) represented as 64-bit
signed integers in JSON.

| Unit | Value in nm | JSON Representation |
|---|---|---|
| 1 nm | 1 | `1` |
| 1 um | 1,000 | `1000` |
| 1 mil (thou) | 25,400 | `25400` |
| 1 mm | 1,000,000 | `1000000` |
| 1 inch | 25,400,000 | `25400000` |

The coordinate origin (0, 0) is at the **bottom-left** of the design space.
The X axis increases to the right. The Y axis increases upward. This follows
standard mathematical convention and avoids the inverted Y axis common in
screen-space coordinate systems.

Angles are expressed as **millidegrees** (int32). 360 degrees = 360,000
millidegrees. Positive angles rotate counter-clockwise from the positive X
axis.
