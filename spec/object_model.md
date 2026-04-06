# IEDF Object Model Specification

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
| Node | A typed vertex in the design graph representing a design object |
| Edge | A typed directed connection between two nodes representing a relationship |
| UID | A UUIDv7 identifier per [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562), Section 5.7 |
| Attribute | A key-value property on a node or edge |
| Metadata | Provenance and annotation data attached to every node and edge |
| JCS | JSON Canonicalization Scheme per [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785) |
| Nanometer (nm) | The base unit for all physical dimensions; 1 mm = 1,000,000 nm |
| Property Graph | A graph where both nodes and edges carry typed attributes |

**Key Technical Decisions (locked):**

- **UUIDv7** (RFC 9562) for all object identifiers
- **Nanometer int64** coordinates for all physical dimensions
- **JSON Schema Draft 2020-12** for validation
- **RFC 8785 JCS** for canonical serialization

---

## 2. Graph Structure Overview

IEDF represents the entire electronics design as a **typed property graph** — a
directed graph where both nodes (vertices) and edges carry a type identifier and
a set of key-value attributes.

Formally, the design graph is defined as:

```
G = (N, E)
```

Where:

- `N` = the set of typed nodes (design objects such as components, nets, pads,
  tracks, rules, etc.)
- `E` = the set of typed directed edges (relationships between design objects,
  such as pin-to-net connections, component-to-footprint links, etc.)

The design graph is stored in the archive entry `design/design.json` as two
top-level arrays: `nodes[]` and `edges[]`.

### 2.1. Top-Level JSON Structure

```json
{
  "iedf_version": "0.1.0",
  "design_hash": "sha256:a3f2b8c1d4e5f67890abcdef1234567890abcdef1234567890abcdef12345678",
  "nodes": [
    { "uid": "...", "type": "...", "attributes": {}, "metadata": {} }
  ],
  "edges": [
    { "uid": "...", "type": "...", "source": "...", "target": "...", "attributes": {}, "metadata": {} }
  ]
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `iedf_version` | `string` | REQUIRED | SemVer version of the IEDF specification this file conforms to. |
| `design_hash` | `string` | REQUIRED | SHA-256 hash of the JCS-canonicalized content of `nodes[]` and `edges[]` combined. Format: `sha256:<hex>`. |
| `nodes` | `array` | REQUIRED | Array of node objects. MAY be empty for a blank design. |
| `edges` | `array` | REQUIRED | Array of edge objects. MAY be empty. |

### 2.2. Design Hash Computation

The `design_hash` field provides tamper detection. To compute it:

1. Construct a JSON object: `{"nodes": [...], "edges": [...]}` containing all
   nodes and edges exactly as they appear in the file.
2. Canonicalize the object using JCS (RFC 8785).
3. Compute the SHA-256 hash of the resulting UTF-8 byte string.
4. Encode the hash as `sha256:<lowercase-hex>`.

Implementations MUST verify the design hash on load and SHOULD reject files
where the hash does not match.

---

## 3. Node Schema

Every node in the design graph conforms to the following base schema. The
`attributes` object varies by node type and is defined in Section 4.

### 3.1. Base Node Structure

```json
{
  "uid": "019abc12-3def-7000-8000-000000000001",
  "type": "component",
  "attributes": {
    "designator": "R1",
    "value": "5.1k\u03a9",
    "manufacturer": "Yageo",
    "mpn": "RC0402FR-075K1L",
    "package": "0402",
    "description": "Resistor, 5.1k ohm, 1%, 1/16W",
    "datasheet_url": "https://example.com/datasheet.pdf"
  },
  "metadata": {
    "created_at": "2024-01-15T10:30:00Z",
    "created_by": "human:designer@example.com",
    "modified_at": "2024-01-15T11:00:00Z",
    "modified_by": "ai:claude-3.5-sonnet",
    "tags": ["power", "usb"],
    "intent": {
      "rationale": "USB-C CC pull-down resistor per USB Type-C spec Table 4-25",
      "constraint_refs": ["019abc12-3def-7000-8000-000000000042"]
    }
  }
}
```

### 3.2. Base Node Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `uid` | `string` (UUIDv7) | REQUIRED | Globally unique identifier. Assigned at creation, immutable thereafter. See Section 7. |
| `type` | `string` | REQUIRED | The node type identifier. MUST be one of the types defined in Section 4. |
| `attributes` | `object` | REQUIRED | Type-specific attributes. Schema varies by `type`. MAY be `{}` only if the type defines no required attributes. |
| `metadata` | `object` | REQUIRED | Provenance and annotation data. Schema defined in Section 8. |

---

## 4. Node Type Catalog

This section defines every node type in the IEDF object model. For each type,
all attributes are specified with their name, JSON type, required/optional
status, and description.

Coordinate values throughout this specification use nanometer int64
representation unless otherwise noted. A position is an object
`{"x": <int64>, "y": <int64>}`.

---

### 4.1. Project Domain

#### 4.1.1. `project`

The root project node. Every design graph MUST contain exactly one `project`
node.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | REQUIRED | Human-readable project name. |
| `description` | `string` | OPTIONAL | Freeform project description. |
| `license` | `string` | OPTIONAL | SPDX license identifier (e.g., `"MIT"`, `"Apache-2.0"`) or `"PROPRIETARY"`. |
| `author` | `string` | REQUIRED | Primary author or organization name. |
| `created_date` | `string` (ISO 8601) | REQUIRED | Date the project was created. Format: `YYYY-MM-DD`. |

#### 4.1.2. `metadata`

A generic project-level metadata key-value entry. Used for storing arbitrary
project properties that do not fit into the `project` node itself.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `key` | `string` | REQUIRED | Metadata key name. MUST be unique among all `metadata` nodes within the same `category`. |
| `value` | `string \| number \| boolean \| array \| object` | REQUIRED | The metadata value. Any valid JSON value. |
| `category` | `string` | REQUIRED | Classification category (e.g., `"electrical"`, `"mechanical"`, `"compliance"`, `"custom"`). |

#### 4.1.3. `version`

Version tracking node. Every design graph SHOULD contain exactly one `version`
node representing the current design version.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `major` | `integer` | REQUIRED | Major version number. Non-negative. |
| `minor` | `integer` | REQUIRED | Minor version number. Non-negative. |
| `patch` | `integer` | REQUIRED | Patch version number. Non-negative. |
| `label` | `string` | OPTIONAL | Pre-release or build label (e.g., `"alpha.1"`, `"rc.2"`). |

---

### 4.2. Component Domain

#### 4.2.1. `component`

A logical component in the design (e.g., a resistor, IC, connector). This
represents the abstract component identity, independent of its schematic symbol
or PCB footprint.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `designator` | `string` | REQUIRED | Reference designator (e.g., `"R1"`, `"U3"`, `"C12"`). MUST be unique across the design. |
| `value` | `string` | OPTIONAL | Component value (e.g., `"5.1k\u03a9"`, `"100nF"`, `"STM32F405RGT6"`). |
| `manufacturer` | `string` | OPTIONAL | Manufacturer name. |
| `mpn` | `string` | OPTIONAL | Manufacturer part number. |
| `package` | `string` | OPTIONAL | Package type (e.g., `"0402"`, `"LQFP-64"`, `"SOT-23"`). |
| `description` | `string` | OPTIONAL | Human-readable description of the component. |
| `datasheet_url` | `string` (URI) | OPTIONAL | URL to the component datasheet. MUST be a valid URI if present. |

#### 4.2.2. `symbol`

A schematic symbol definition. Defines the graphical representation of a
component on a schematic sheet.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | REQUIRED | Symbol name (e.g., `"resistor"`, `"capacitor_polarized"`, `"opamp"`). |
| `library` | `string` | OPTIONAL | Name of the symbol library this definition originates from. |
| `graphics` | `array` | REQUIRED | Array of drawing primitive objects. Each primitive has a `"type"` field (`"line"`, `"rect"`, `"circle"`, `"arc"`, `"polyline"`, `"text"`) and type-specific geometry fields. All coordinates in nanometers relative to the symbol origin. |

**Graphics Primitive Types:**

| Primitive Type | Fields | Description |
|---|---|---|
| `line` | `start`, `end`, `stroke_width` | A straight line segment. |
| `rect` | `origin`, `size`, `stroke_width`, `fill` | A rectangle. `origin` is top-left corner; `size` is `{"w": <int64>, "h": <int64>}`. |
| `circle` | `center`, `radius`, `stroke_width`, `fill` | A circle. |
| `arc` | `center`, `radius`, `start_angle`, `end_angle`, `stroke_width` | A circular arc. Angles in millidegrees (integer, 0-360000). |
| `polyline` | `points[]`, `stroke_width`, `fill` | An open or closed polyline. |
| `text` | `position`, `content`, `font_size`, `anchor` | A text label. `anchor` is one of `"start"`, `"middle"`, `"end"`. |

#### 4.2.3. `footprint`

A PCB footprint definition. Defines the physical land pattern for soldering a
component to a circuit board.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | REQUIRED | Footprint name (e.g., `"R_0402_1005Metric"`, `"LQFP-64_10x10mm_P0.5mm"`). |
| `library` | `string` | OPTIONAL | Name of the footprint library this definition originates from. |
| `pads` | `array` of `string` (UIDs) | REQUIRED | Ordered array of UIDs referencing `pad` nodes that belong to this footprint. |
| `courtyard` | `object` | OPTIONAL | Courtyard boundary polygon. Object with `"polygon"` field (array of `{"x", "y"}` points in nm) defining the component exclusion zone. |
| `silkscreen` | `array` | OPTIONAL | Array of drawing primitives (same types as `symbol.graphics`) for the silkscreen layer. |

#### 4.2.4. `pin`

A pin on a component or symbol. Represents a single electrical connection point.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `number` | `string` | REQUIRED | Pin number or identifier (e.g., `"1"`, `"A3"`, `"VCC"`). String type to support alphanumeric pin identifiers. |
| `name` | `string` | REQUIRED | Pin functional name (e.g., `"VDD"`, `"GPIO_PA0"`, `"NC"`). |
| `electrical_type` | `string` (enum) | REQUIRED | Electrical type of the pin. One of: `"input"`, `"output"`, `"bidirectional"`, `"tri_state"`, `"passive"`, `"power_in"`, `"power_out"`, `"open_collector"`, `"open_emitter"`, `"unspecified"`, `"no_connect"`. |
| `position` | `object` | REQUIRED | Pin position relative to the symbol/component origin. `{"x": <int64>, "y": <int64>}` in nanometers. |

**Electrical Type Enum Values:**

| Value | Description |
|---|---|
| `input` | Signal input pin. |
| `output` | Signal output pin. |
| `bidirectional` | Bidirectional signal pin (e.g., data bus). |
| `tri_state` | Tri-state output pin. |
| `passive` | Passive pin (resistors, capacitors, etc.). |
| `power_in` | Power input pin (e.g., VCC, VDD). |
| `power_out` | Power output pin (e.g., voltage regulator output). |
| `open_collector` | Open collector/drain output. |
| `open_emitter` | Open emitter/source output. |
| `unspecified` | Electrical type not specified. |
| `no_connect` | Pin intentionally left unconnected. |

#### 4.2.5. `pad`

A physical pad on a PCB footprint. Represents the copper area where a component
pin is soldered.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `number` | `string` | REQUIRED | Pad number or identifier. MUST correspond to the associated `pin.number`. |
| `shape` | `string` (enum) | REQUIRED | Pad shape. One of: `"circle"`, `"rect"`, `"oval"`, `"roundrect"`, `"trapezoid"`, `"custom"`. |
| `size` | `object` | REQUIRED | Pad dimensions. `{"w": <int64>, "h": <int64>}` in nanometers. For `circle`, `w` and `h` MUST be equal. |
| `position` | `object` | REQUIRED | Pad position relative to the footprint origin. `{"x": <int64>, "y": <int64>}` in nanometers. |
| `drill` | `object \| null` | OPTIONAL | Drill specification for through-hole pads. `{"diameter": <int64>, "shape": "circle" \| "oval", "offset": {"x": <int64>, "y": <int64>}}`. `null` or omitted for SMD pads. |
| `layers` | `array` of `string` | REQUIRED | Layer names this pad exists on (e.g., `["F.Cu", "F.Mask", "F.Paste"]`). |
| `net` | `string` (UID) \| `null` | OPTIONAL | UID of the `net` node this pad is connected to. `null` if unconnected. |

**Pad Shape Enum Values:**

| Value | Description |
|---|---|
| `circle` | Circular pad. `size.w` MUST equal `size.h`. |
| `rect` | Rectangular pad with sharp corners. |
| `oval` | Oval (stadium/oblong) pad. |
| `roundrect` | Rounded rectangle. When used, `attributes` SHOULD include `corner_radius` (int64, nm). |
| `trapezoid` | Trapezoidal pad. When used, `attributes` SHOULD include `trapezoid_delta` (int64, nm). |
| `custom` | Custom-shaped pad defined by an arbitrary polygon. When used, `attributes` MUST include `custom_polygon` (array of `{"x", "y"}` points). |

---

### 4.3. Net Domain

#### 4.3.1. `net`

An electrical net — a named set of electrically connected pins and pads.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | REQUIRED | Net name (e.g., `"GND"`, `"VCC_3V3"`, `"USB_DP"`). MUST be unique across the design. |
| `net_class` | `string` (UID) \| `null` | OPTIONAL | UID of the `net_class` node this net belongs to. `null` if no class assigned. |

#### 4.3.2. `net_class`

A net classification defining default routing rules for all member nets.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | REQUIRED | Net class name (e.g., `"Default"`, `"Power"`, `"High_Speed"`). MUST be unique. |
| `trace_width` | `integer` (int64) | REQUIRED | Default trace width in nanometers. |
| `clearance` | `integer` (int64) | REQUIRED | Minimum clearance to other nets in nanometers. |
| `via_diameter` | `integer` (int64) | REQUIRED | Default via outer diameter in nanometers. |
| `via_drill` | `integer` (int64) | REQUIRED | Default via drill diameter in nanometers. |

#### 4.3.3. `differential_pair`

A differential pair — two nets driven with complementary signals that MUST be
routed together with controlled impedance and spacing.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `positive_net` | `string` (UID) | REQUIRED | UID of the positive (`+`, `P`, `D+`) net node. |
| `negative_net` | `string` (UID) | REQUIRED | UID of the negative (`-`, `N`, `D-`) net node. |
| `impedance_target` | `integer` (int64) | OPTIONAL | Target differential impedance in milliohms (e.g., `90000` for 90 ohm). |
| `spacing` | `integer` (int64) | OPTIONAL | Target edge-to-edge spacing between the two traces in nanometers. |

#### 4.3.4. `bus`

A bus — a logical grouping of related nets (e.g., a data bus, address bus).

| Attribute | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | REQUIRED | Bus name (e.g., `"DATA[7:0]"`, `"ADDR"`). MUST be unique. |
| `member_nets` | `array` of `string` (UIDs) | REQUIRED | Ordered array of UIDs referencing `net` nodes that are members of this bus. MUST contain at least one entry. |

---

### 4.4. Schematic Domain

#### 4.4.1. `sheet`

A schematic sheet (page). Supports hierarchical designs through parent-child
sheet relationships.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | REQUIRED | Sheet name (e.g., `"Top Level"`, `"Power Supply"`, `"USB Interface"`). |
| `number` | `integer` | REQUIRED | Sheet number for ordering. Positive integer, starting from 1. |
| `size` | `string` (enum) | REQUIRED | Sheet size. One of: `"A4"`, `"A3"`, `"A2"`, `"A1"`, `"A0"`, `"letter"`, `"legal"`, `"tabloid"`, `"custom"`. |
| `parent_sheet` | `string` (UID) \| `null` | OPTIONAL | UID of the parent sheet in a hierarchical design. `null` or omitted for the root sheet. |

When `size` is `"custom"`, the node attributes MUST additionally include:

| Attribute | Type | Required | Description |
|---|---|---|---|
| `custom_width` | `integer` (int64) | Conditional | Sheet width in nanometers. REQUIRED when `size` is `"custom"`. |
| `custom_height` | `integer` (int64) | Conditional | Sheet height in nanometers. REQUIRED when `size` is `"custom"`. |

#### 4.4.2. `port`

A hierarchical port or net label on a schematic sheet. Ports establish
electrical connections between hierarchical sheets.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | REQUIRED | Port name. Ports with the same `name` across sheets connected by hierarchy edges are electrically equivalent. |
| `direction` | `string` (enum) | REQUIRED | Signal direction. One of: `"input"`, `"output"`, `"bidirectional"`. |
| `position` | `object` | REQUIRED | Position on the schematic sheet. `{"x": <int64>, "y": <int64>}` in nanometers. |
| `net` | `string` (UID) | REQUIRED | UID of the `net` node this port is connected to. |

#### 4.4.3. `wire`

A schematic wire — a straight-line connection between two points on a schematic
sheet representing an electrical connection.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `start` | `object` | REQUIRED | Starting point. `{"x": <int64>, "y": <int64>}` in nanometers. |
| `end` | `object` | REQUIRED | Ending point. `{"x": <int64>, "y": <int64>}` in nanometers. |
| `net` | `string` (UID) | REQUIRED | UID of the `net` node this wire belongs to. |

---

### 4.5. PCB Domain

#### 4.5.1. `board_outline`

The physical outline of the PCB. Every design with PCB layout data MUST contain
exactly one `board_outline` node.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `polygon` | `array` of `object` | REQUIRED | Closed polygon defining the board boundary. Array of `{"x": <int64>, "y": <int64>}` points in nanometers. The first and last points MUST be identical (explicitly closed). The polygon MUST NOT self-intersect. |
| `thickness` | `integer` (int64) | REQUIRED | Total board thickness in nanometers (e.g., `1600000` for 1.6 mm). |

#### 4.5.2. `layer`

A PCB layer definition. Defines a single layer in the board stackup.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | REQUIRED | Layer name (e.g., `"F.Cu"`, `"B.Cu"`, `"In1.Cu"`, `"F.Mask"`, `"F.SilkS"`, `"Edge.Cuts"`). MUST be unique. |
| `type` | `string` (enum) | REQUIRED | Layer type. One of: `"copper"`, `"mask"`, `"silk"`, `"paste"`, `"courtyard"`, `"edge_cuts"`, `"fab"`, `"adhesive"`, `"user"`. |
| `order` | `integer` | REQUIRED | Layer ordering index. Lower values are closer to the front (top) of the board. |

**Layer Type Enum Values:**

| Value | Description |
|---|---|
| `copper` | Copper conducting layer. |
| `mask` | Solder mask layer. |
| `silk` | Silkscreen (legend) layer. |
| `paste` | Solder paste (stencil) layer. |
| `courtyard` | Component courtyard (exclusion zone) layer. |
| `edge_cuts` | Board outline / mechanical cutout layer. |
| `fab` | Fabrication drawing layer. |
| `adhesive` | Component adhesive layer. |
| `user` | User-defined layer. |

#### 4.5.3. `stackup`

The full layer stackup definition describing the physical construction of the
PCB from top to bottom.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `layers` | `array` of `object` | REQUIRED | Ordered array (top to bottom) of stackup layer entries. Each entry is defined below. |

**Stackup Layer Entry Schema:**

| Field | Type | Required | Description |
|---|---|---|---|
| `layer` | `string` (UID) | Conditional | UID of the corresponding `layer` node. REQUIRED for copper layers. Omitted for dielectric-only entries. |
| `material` | `string` | REQUIRED | Material name (e.g., `"Copper"`, `"FR4"`, `"Prepreg 2116"`). |
| `thickness` | `integer` (int64) | REQUIRED | Layer thickness in nanometers. |
| `dielectric_constant` | `number` (float64) | Conditional | Relative permittivity (Er). REQUIRED for dielectric layers. Omitted for copper layers. |
| `loss_tangent` | `number` (float64) | OPTIONAL | Dielectric loss tangent. Relevant only for dielectric layers. |
| `copper_weight` | `string` | OPTIONAL | Copper weight specification (e.g., `"1oz"`, `"0.5oz"`). Relevant only for copper layers. |

**Example stackup (4-layer):**

```json
{
  "layers": [
    { "layer": "<F.Cu UID>", "material": "Copper", "thickness": 35000, "copper_weight": "1oz" },
    { "material": "Prepreg 2116", "thickness": 200000, "dielectric_constant": 4.29, "loss_tangent": 0.018 },
    { "layer": "<In1.Cu UID>", "material": "Copper", "thickness": 35000, "copper_weight": "1oz" },
    { "material": "FR4 Core", "thickness": 1100000, "dielectric_constant": 4.6, "loss_tangent": 0.02 },
    { "layer": "<In2.Cu UID>", "material": "Copper", "thickness": 35000, "copper_weight": "1oz" },
    { "material": "Prepreg 2116", "thickness": 200000, "dielectric_constant": 4.29, "loss_tangent": 0.018 },
    { "layer": "<B.Cu UID>", "material": "Copper", "thickness": 35000, "copper_weight": "1oz" }
  ]
}
```

#### 4.5.4. `track`

A PCB trace segment — a straight copper line on a single layer connecting two
points.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `start` | `object` | REQUIRED | Starting point. `{"x": <int64>, "y": <int64>}` in nanometers. |
| `end` | `object` | REQUIRED | Ending point. `{"x": <int64>, "y": <int64>}` in nanometers. |
| `width` | `integer` (int64) | REQUIRED | Track width in nanometers. |
| `layer` | `string` (UID) | REQUIRED | UID of the `layer` node this track is routed on. MUST reference a copper layer. |
| `net` | `string` (UID) | REQUIRED | UID of the `net` node this track belongs to. |

#### 4.5.5. `via`

A via — a plated hole connecting copper on two or more layers.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `position` | `object` | REQUIRED | Via center position. `{"x": <int64>, "y": <int64>}` in nanometers. |
| `diameter` | `integer` (int64) | REQUIRED | Via outer (annular ring) diameter in nanometers. |
| `drill` | `integer` (int64) | REQUIRED | Via drill hole diameter in nanometers. |
| `start_layer` | `string` (UID) | REQUIRED | UID of the starting (top) copper layer. |
| `end_layer` | `string` (UID) | REQUIRED | UID of the ending (bottom) copper layer. |
| `net` | `string` (UID) | REQUIRED | UID of the `net` node this via belongs to. |
| `type` | `string` (enum) | REQUIRED | Via type. One of: `"through"`, `"blind"`, `"buried"`, `"micro"`. |

**Via Type Enum Values:**

| Value | Description |
|---|---|
| `through` | Through-hole via spanning the entire board thickness. |
| `blind` | Blind via connecting an outer layer to one or more inner layers. |
| `buried` | Buried via connecting two or more inner layers only. |
| `micro` | Microvia (laser-drilled), typically spanning only one dielectric layer. |

#### 4.5.6. `zone`

A copper fill zone (copper pour) on a single layer.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `polygon` | `array` of `object` | REQUIRED | Zone boundary polygon. Array of `{"x": <int64>, "y": <int64>}` points in nanometers. Explicitly closed (first point = last point). |
| `net` | `string` (UID) | REQUIRED | UID of the `net` node this zone is connected to (e.g., `GND`). |
| `layer` | `string` (UID) | REQUIRED | UID of the `layer` node this zone is on. MUST reference a copper layer. |
| `fill_type` | `string` (enum) | REQUIRED | Fill pattern. One of: `"solid"`, `"hatched"`. |
| `priority` | `integer` | REQUIRED | Zone fill priority. Higher values fill first (higher priority zones override lower). Non-negative integer. |
| `min_thickness` | `integer` (int64) | REQUIRED | Minimum copper thickness for filled areas in nanometers. Defines the thinnest copper connection the zone may create. |

#### 4.5.7. `keepout`

A keepout area restricting certain objects from a region of the board.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `polygon` | `array` of `object` | REQUIRED | Keepout boundary polygon. Array of `{"x": <int64>, "y": <int64>}` points in nanometers. Explicitly closed. |
| `layers` | `array` of `string` (UIDs) | REQUIRED | UIDs of the `layer` nodes this keepout applies to. |
| `restrictions` | `array` of `string` (enum) | REQUIRED | What is prohibited within this keepout. Array of one or more of: `"no_copper"`, `"no_via"`, `"no_track"`, `"no_component"`. MUST contain at least one entry. |

**Restriction Enum Values:**

| Value | Description |
|---|---|
| `no_copper` | No copper fill (zones) allowed in this area. |
| `no_via` | No vias allowed in this area. |
| `no_track` | No tracks (traces) allowed in this area. |
| `no_component` | No component placement allowed in this area. |

#### 4.5.8. `component_placement`

The physical placement of a component on the PCB board, linking a logical
component to its footprint at a specific position and orientation.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `component` | `string` (UID) | REQUIRED | UID of the `component` node being placed. |
| `footprint` | `string` (UID) | REQUIRED | UID of the `footprint` node defining the physical land pattern. |
| `position` | `object` | REQUIRED | Placement position on the board. `{"x": <int64>, "y": <int64>}` in nanometers. |
| `rotation` | `integer` | REQUIRED | Rotation angle in millidegrees (0-359999). 0 = no rotation; 90000 = 90 degrees counter-clockwise. |
| `layer` | `string` (enum) | REQUIRED | Board side. One of: `"front"`, `"back"`. |
| `locked` | `boolean` | REQUIRED | Whether this placement is locked against automatic movement (e.g., by auto-placer). |

---

### 4.6. Rules Domain

Rules define design constraints that tools MUST enforce during design rule
checking (DRC). Each rule node targets specific objects via the `scope` and
`target_refs` mechanism.

**Scope Enum Values (shared across all rule types):**

| Value | Description |
|---|---|
| `all` | Rule applies to all objects of the relevant type in the design. `target_refs` MUST be empty. |
| `net_class` | Rule applies to all objects associated with the referenced net classes. `target_refs` contains `net_class` UIDs. |
| `net` | Rule applies to all objects associated with the referenced nets. `target_refs` contains `net` UIDs. |
| `component` | Rule applies to the referenced components. `target_refs` contains `component` UIDs. |

#### 4.6.1. `clearance_rule`

Minimum clearance (spacing) rule between copper objects.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | REQUIRED | Human-readable rule name (e.g., `"Default Clearance"`, `"High Voltage Clearance"`). |
| `clearance` | `integer` (int64) | REQUIRED | Minimum clearance distance in nanometers. |
| `scope` | `string` (enum) | REQUIRED | Scope of application. See scope enum above. |
| `target_refs` | `array` of `string` (UIDs) | REQUIRED | UIDs of target objects. Empty array when `scope` is `"all"`. |

#### 4.6.2. `trace_width_rule`

Trace width constraints defining minimum, preferred, and maximum widths.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | REQUIRED | Rule name (e.g., `"Default Width"`, `"Power Trace Width"`). |
| `min_width` | `integer` (int64) | REQUIRED | Minimum allowed trace width in nanometers. |
| `preferred_width` | `integer` (int64) | REQUIRED | Preferred (default) trace width in nanometers. MUST be >= `min_width` and <= `max_width`. |
| `max_width` | `integer` (int64) | REQUIRED | Maximum allowed trace width in nanometers. |
| `scope` | `string` (enum) | REQUIRED | Scope of application. |
| `target_refs` | `array` of `string` (UIDs) | REQUIRED | UIDs of target objects. |

#### 4.6.3. `impedance_rule`

Controlled impedance rule for a specific layer and trace width configuration.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | REQUIRED | Rule name (e.g., `"50 ohm single-ended"`, `"USB 90 ohm differential"`). |
| `target_impedance` | `integer` (int64) | REQUIRED | Target impedance in milliohms (e.g., `50000` for 50 ohm). |
| `tolerance` | `integer` (int64) | REQUIRED | Allowed tolerance in milliohms (e.g., `5000` for +/-5 ohm). |
| `layer` | `string` (UID) | REQUIRED | UID of the copper `layer` node this rule applies to. |
| `trace_width` | `integer` (int64) | REQUIRED | Trace width in nanometers that achieves the target impedance on the specified layer. |
| `target_refs` | `array` of `string` (UIDs) | REQUIRED | UIDs of `net` or `net_class` nodes this rule applies to. |

#### 4.6.4. `diff_pair_rule`

Differential pair routing constraints.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | REQUIRED | Rule name (e.g., `"USB 2.0 DP/DM"`, `"LVDS Pair"`). |
| `spacing` | `integer` (int64) | REQUIRED | Edge-to-edge spacing between the two traces in nanometers. |
| `impedance` | `integer` (int64) | REQUIRED | Target differential impedance in milliohms. |
| `tolerance` | `integer` (int64) | REQUIRED | Impedance tolerance in milliohms. |
| `skew_limit` | `integer` (int64) | REQUIRED | Maximum allowed intra-pair length mismatch (skew) in nanometers. |
| `target_refs` | `array` of `string` (UIDs) | REQUIRED | UIDs of `differential_pair` nodes this rule applies to. |

#### 4.6.5. `length_match_rule`

Length matching constraint ensuring multiple nets have similar routed lengths.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | REQUIRED | Rule name (e.g., `"DDR3 DQ Group 0"`, `"Clock Matching"`). |
| `max_mismatch` | `integer` (int64) | REQUIRED | Maximum allowed length difference between the longest and shortest net in nanometers. |
| `target_refs` | `array` of `string` (UIDs) | REQUIRED | UIDs of `net` nodes that must be length-matched against each other. MUST contain at least two entries. |

---

### 4.7. Manufacturing Domain

#### 4.7.1. `bom_entry`

A Bill of Materials (BOM) entry, linking a component to supplier and cost
information.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `component` | `string` (UID) | REQUIRED | UID of the `component` node. |
| `quantity` | `integer` | REQUIRED | Number of this component in the design. Positive integer. |
| `manufacturer` | `string` | OPTIONAL | Manufacturer name (may differ from `component.manufacturer` for approved alternates). |
| `mpn` | `string` | OPTIONAL | Manufacturer part number. |
| `supplier` | `string` | OPTIONAL | Supplier/distributor name (e.g., `"Digi-Key"`, `"Mouser"`). |
| `supplier_pn` | `string` | OPTIONAL | Supplier part number / SKU. |
| `unit_cost` | `number` (float64) | OPTIONAL | Unit cost in the project's base currency. No currency symbol; currency is specified at the project level. |

#### 4.7.2. `pick_place_entry`

Assembly pick-and-place data for automated placement machines.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `component` | `string` (UID) | REQUIRED | UID of the `component` node. |
| `designator` | `string` | REQUIRED | Reference designator (e.g., `"R1"`). MUST match the corresponding `component.designator`. |
| `position` | `object` | REQUIRED | Placement position. `{"x": <int64>, "y": <int64>}` in nanometers. |
| `rotation` | `integer` | REQUIRED | Rotation angle in millidegrees (0-359999). |
| `layer` | `string` (enum) | REQUIRED | Board side. One of: `"front"`, `"back"`. |
| `package` | `string` | REQUIRED | Package type (e.g., `"0402"`, `"SOT-23"`). |

#### 4.7.3. `testpoint`

A test point for electrical testing and debugging.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `net` | `string` (UID) | REQUIRED | UID of the `net` node this test point provides access to. |
| `position` | `object` | REQUIRED | Test point position. `{"x": <int64>, "y": <int64>}` in nanometers. |
| `layer` | `string` (enum) | REQUIRED | Board side. One of: `"front"`, `"back"`. |
| `type` | `string` (enum) | REQUIRED | Test point implementation type. One of: `"via"`, `"pad"`, `"dedicated"`. |
| `accessible_from` | `string` (enum) | REQUIRED | Physical accessibility. One of: `"top"`, `"bottom"`, `"both"`. |

**Test Point Type Enum Values:**

| Value | Description |
|---|---|
| `via` | Test point implemented as an exposed via. |
| `pad` | Test point implemented as an exposed pad on an existing component. |
| `dedicated` | Test point implemented as a dedicated test point component. |

#### 4.7.4. `fabrication_note`

A manufacturing note attached to the design or to a specific location on the
board.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `text` | `string` | REQUIRED | The note text. |
| `category` | `string` (enum) | REQUIRED | Note category. One of: `"material"`, `"finish"`, `"tolerance"`, `"marking"`, `"general"`. |
| `position` | `object \| null` | OPTIONAL | Position on the board for location-specific notes. `{"x": <int64>, "y": <int64>}` in nanometers. `null` or omitted for design-level notes. |

**Fabrication Note Category Enum Values:**

| Value | Description |
|---|---|
| `material` | Material specification (e.g., `"FR4 TG170"`). |
| `finish` | Surface finish specification (e.g., `"ENIG"`, `"HASL Lead-Free"`). |
| `tolerance` | Dimensional or positional tolerance note. |
| `marking` | Board marking instruction (e.g., serial number, date code placement). |
| `general` | General fabrication instruction. |

---

### 4.8. Variant Domain

#### 4.8.1. `assembly_variant`

An assembly variant representing a different configuration of the design (e.g.,
different feature sets, regional configurations, or debug/production builds).

| Attribute | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | REQUIRED | Variant name (e.g., `"Production"`, `"Debug"`, `"EU_Config"`). MUST be unique. |
| `description` | `string` | OPTIONAL | Human-readable description of this variant. |
| `base_variant` | `string` (UID) \| `null` | OPTIONAL | UID of the base variant this variant inherits from. `null` or omitted if this is a standalone variant. Overrides are applied on top of the base variant's overrides. |

#### 4.8.2. `variant_override`

An override that modifies a specific component within an assembly variant.

| Attribute | Type | Required | Description |
|---|---|---|---|
| `variant` | `string` (UID) | REQUIRED | UID of the `assembly_variant` node this override belongs to. |
| `component` | `string` (UID) | REQUIRED | UID of the `component` node being overridden. |
| `action` | `string` (enum) | REQUIRED | Override action. One of: `"dnp"`, `"substitute"`, `"modify"`. |
| `substitute_component` | `string` (UID) \| `null` | Conditional | UID of the substitute `component` node. REQUIRED when `action` is `"substitute"`. MUST be `null` or omitted otherwise. |
| `modified_attributes` | `object` \| `null` | Conditional | Object containing attribute key-value pairs to override on the component. REQUIRED when `action` is `"modify"`. MUST be `null` or omitted when `action` is `"dnp"`. |

**Variant Override Action Enum Values:**

| Value | Description |
|---|---|
| `dnp` | Do Not Populate. The component is excluded from this variant's assembly. |
| `substitute` | Substitute with a different component. `substitute_component` MUST be provided. |
| `modify` | Modify specific attributes of the component. `modified_attributes` MUST be provided. |

---

## 5. Edge Schema

Every edge in the design graph conforms to the following base schema.

### 5.1. Base Edge Structure

```json
{
  "uid": "019abc12-3def-7000-8000-0000000000ff",
  "type": "pin_to_net",
  "source": "019abc12-3def-7000-8000-000000000010",
  "target": "019abc12-3def-7000-8000-000000000020",
  "attributes": {},
  "metadata": {
    "created_at": "2024-01-15T10:30:00Z",
    "created_by": "human:designer@example.com",
    "modified_at": "2024-01-15T10:30:00Z",
    "modified_by": "human:designer@example.com",
    "tags": [],
    "intent": null
  }
}
```

### 5.2. Base Edge Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `uid` | `string` (UUIDv7) | REQUIRED | Globally unique identifier for this edge. Same rules as node UIDs (see Section 7). |
| `type` | `string` | REQUIRED | The edge type identifier. MUST be one of the types defined in Section 6. |
| `source` | `string` (UID) | REQUIRED | UID of the source node. MUST reference an existing node of the type specified by the edge type's source constraint. |
| `target` | `string` (UID) | REQUIRED | UID of the target node. MUST reference an existing node of the type specified by the edge type's target constraint. |
| `attributes` | `object` | REQUIRED | Type-specific attributes. MAY be `{}` if the edge type defines no attributes. |
| `metadata` | `object` | REQUIRED | Provenance and annotation data. Same schema as node metadata (Section 8). |

---

## 6. Edge Type Catalog

This section defines every edge type in the IEDF object model.

### 6.1. Edge Type Summary

| Edge Type | Source Node Type | Target Node Type | Cardinality | Description |
|---|---|---|---|---|
| `pin_to_net` | `pin` | `net` | N:1 | Connects a pin to a net. |
| `component_to_footprint` | `component` | `footprint` | 1:1 | Links a component to its PCB footprint. |
| `symbol_to_component` | `symbol` | `component` | N:1 | Links a schematic symbol to its logical component. |
| `net_to_net_class` | `net` | `net_class` | N:1 | Assigns a net to a net class. |
| `rule_to_target` | any rule node | any node | N:M | Applies a rule to its target object(s). |
| `variant_override` | `assembly_variant` | `component` | N:M | Variant modifies a component. |
| `hierarchy_parent` | `sheet` (child) | `sheet` (parent) | N:1 | Hierarchical containment of schematic sheets. |

### 6.2. Edge Type Definitions

#### 6.2.1. `pin_to_net`

Connects a pin to an electrical net, establishing that the pin is part of the
net's connectivity.

| Property | Value |
|---|---|
| **Source constraint** | Node type MUST be `pin`. |
| **Target constraint** | Node type MUST be `net`. |
| **Cardinality** | Many pins to one net (N:1). A pin MUST connect to at most one net. A net MAY have zero or more connected pins. |
| **Required attributes** | None. `attributes` MUST be `{}`. |

#### 6.2.2. `component_to_footprint`

Links a logical component to its physical PCB footprint, establishing which land
pattern is used for the component on the board.

| Property | Value |
|---|---|
| **Source constraint** | Node type MUST be `component`. |
| **Target constraint** | Node type MUST be `footprint`. |
| **Cardinality** | One component to one footprint (1:1). A component MUST have at most one `component_to_footprint` edge. A footprint MAY be referenced by multiple components if they share the same land pattern definition. |
| **Required attributes** | None. `attributes` MUST be `{}`. |

#### 6.2.3. `symbol_to_component`

Links a schematic symbol to its logical component, establishing that the symbol
graphically represents the component on the schematic.

| Property | Value |
|---|---|
| **Source constraint** | Node type MUST be `symbol`. |
| **Target constraint** | Node type MUST be `component`. |
| **Cardinality** | Many symbols to one component (N:1). Multi-unit components (e.g., a quad op-amp) MAY have multiple symbols pointing to one component. A symbol MUST link to exactly one component. |
| **Required attributes** | `unit` (integer, OPTIONAL): Unit number within a multi-unit component (e.g., 1, 2, 3, 4 for a quad op-amp). |

| Attribute | Type | Required | Description |
|---|---|---|---|
| `unit` | `integer` | OPTIONAL | Unit number within a multi-unit component. Positive integer. Omitted for single-unit components. |

#### 6.2.4. `net_to_net_class`

Assigns a net to a net class, applying the net class's default routing rules to
the net.

| Property | Value |
|---|---|
| **Source constraint** | Node type MUST be `net`. |
| **Target constraint** | Node type MUST be `net_class`. |
| **Cardinality** | Many nets to one net class (N:1). A net MUST belong to at most one net class. |
| **Required attributes** | None. `attributes` MUST be `{}`. |

#### 6.2.5. `rule_to_target`

Applies a design rule to its target object(s). This is the general mechanism by
which rules are associated with the objects they constrain.

| Property | Value |
|---|---|
| **Source constraint** | Node type MUST be one of the rule types: `clearance_rule`, `trace_width_rule`, `impedance_rule`, `diff_pair_rule`, `length_match_rule`. |
| **Target constraint** | Node type MAY be any type, but typically: `net`, `net_class`, `component`, `differential_pair`, `layer`. |
| **Cardinality** | Many-to-many (N:M). A single rule may target multiple objects, and a single object may be targeted by multiple rules. |
| **Required attributes** | None. `attributes` MUST be `{}`. |

**Note:** The `rule_to_target` edge provides an explicit, traversable link in
addition to the `target_refs[]` array within rule node attributes. Both
representations MUST be kept consistent: for every UID in a rule's
`target_refs[]`, a corresponding `rule_to_target` edge MUST exist, and vice
versa.

#### 6.2.6. `variant_override`

Connects an assembly variant to a component it modifies, establishing that the
variant changes the component's behavior or presence.

| Property | Value |
|---|---|
| **Source constraint** | Node type MUST be `assembly_variant`. |
| **Target constraint** | Node type MUST be `component`. |
| **Cardinality** | Many-to-many (N:M). A variant may override multiple components. A component may be overridden by multiple variants. |
| **Required attributes** | None. `attributes` MUST be `{}`. The override details are stored in the `variant_override` node, not in this edge. |

**Note:** Each `variant_override` edge corresponds to a `variant_override` node
that describes the specific modification. The edge provides a direct
traversable relationship between the variant and the component.

#### 6.2.7. `hierarchy_parent`

Establishes hierarchical containment between schematic sheets in a hierarchical
design.

| Property | Value |
|---|---|
| **Source constraint** | Node type MUST be `sheet` (the child sheet). |
| **Target constraint** | Node type MUST be `sheet` (the parent sheet). |
| **Cardinality** | Many children to one parent (N:1). A sheet MUST have at most one parent. The root sheet has no `hierarchy_parent` edge. |
| **Required attributes** | None. `attributes` MUST be `{}`. |

**Constraint:** The hierarchy MUST form a directed acyclic graph (DAG). No
circular parent-child relationships are permitted.

---

## 7. Identity Rules

All nodes and edges in an IEDF design graph are identified by UUIDv7 identifiers
as defined in [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562), Section 5.7.

### 7.1. UID Format

UIDs MUST conform to the UUIDv7 format:

```
019abc12-3def-7000-8000-000000000001
```

Structure:
- Bits 0-47: Unix timestamp in milliseconds (provides time-ordering)
- Bits 48-51: Version field (always `0111` = 7)
- Bits 52-63: Random or counter bits
- Bits 64-65: Variant field (always `10`)
- Bits 66-127: Random bits

The canonical string representation is lowercase hexadecimal with hyphens in the
standard 8-4-4-4-12 grouping.

### 7.2. UID Lifecycle Rules

1. **Assignment:** UIDs are assigned at the moment of object creation. The
   timestamp component of the UUIDv7 MUST reflect the actual creation time.

2. **Immutability:** Once assigned, a UID MUST NEVER change for the lifetime of
   the object. Renaming, moving, or modifying an object does not change its UID.

3. **Copy semantics:** Copying an object (e.g., copy-paste of a component)
   MUST create a new UID for the copy. The copy is a distinct object.

4. **Deletion:** Deleting an object retires its UID. Retired UIDs MUST NOT be
   reused for new objects in the same design or any design derived from it.

5. **Global uniqueness:** UIDs are globally unique across all IEDF files. The
   combination of millisecond timestamp and random bits provides sufficient
   uniqueness for independent generation without coordination.

### 7.3. Referential Integrity

All UID references MUST resolve to existing nodes or edges within the same
design graph. Specifically:

- Every `edge.source` MUST reference an existing node UID.
- Every `edge.target` MUST reference an existing node UID.
- Every UID in a node's `attributes` that references another object (e.g.,
  `pad.net`, `track.layer`, `component_placement.component`) MUST reference an
  existing node UID.
- Every UID in `metadata.intent.constraint_refs[]` MUST reference an existing
  node or edge UID.

Implementations MUST validate referential integrity on load and MUST reject
design files with dangling references.

---

## 8. Metadata Schema

Every node and every edge carries a `metadata` object providing provenance
tracking, categorization, and design-intent annotation.

### 8.1. Metadata Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `created_at` | `string` (ISO 8601) | REQUIRED | Timestamp when the object was created. Format: `YYYY-MM-DDTHH:MM:SSZ` (UTC). |
| `created_by` | `string` | REQUIRED | Author who created this object. See Section 8.2 for format. |
| `modified_at` | `string` (ISO 8601) | REQUIRED | Timestamp of the most recent modification. Updated on ANY change to the object's `attributes` or `metadata` (excluding `modified_at` and `modified_by` themselves). |
| `modified_by` | `string` | REQUIRED | Author who last modified this object. See Section 8.2 for format. |
| `tags` | `array` of `string` | REQUIRED | Freeform string tags for categorization and filtering. MAY be empty (`[]`). Tags SHOULD be lowercase, hyphen-separated (e.g., `"high-speed"`, `"analog-front-end"`). |
| `intent` | `object \| null` | OPTIONAL | Design intent annotation. `null` or omitted if not provided. Schema defined in Section 8.3. |

### 8.2. Author String Format

The `created_by` and `modified_by` fields use a prefixed format to distinguish
between human and AI authors:

| Format | Example | Description |
|---|---|---|
| `human:<identifier>` | `human:designer@example.com` | A human author. The identifier SHOULD be an email address. |
| `ai:<model-name>` | `ai:claude-3.5-sonnet` | An AI model. The identifier SHOULD be the model name/version. |
| `tool:<tool-name>` | `tool:iedf-import-v2.1` | An automated tool or script. |

The prefix MUST be one of `human:`, `ai:`, or `tool:`. The identifier portion
MUST NOT contain whitespace.

### 8.3. Intent Object

The `intent` object captures the design rationale — the "why" behind a design
decision. This is critical for AI-human collaboration, enabling both parties to
understand the reasoning behind each object in the design.

| Field | Type | Required | Description |
|---|---|---|---|
| `rationale` | `string` | REQUIRED | Human-readable explanation of why this object exists or why this design decision was made. |
| `constraint_refs` | `array` of `string` (UIDs) | OPTIONAL | UIDs of related constraint/rule nodes that motivated or govern this object. MAY be empty. |

**Example:**

```json
{
  "rationale": "USB-C CC pull-down resistor per USB Type-C spec Table 4-25. 5.1k value identifies port as UFP (Upstream Facing Port).",
  "constraint_refs": ["019abc12-3def-7000-8000-000000000042"]
}
```

---

## 9. Graph Invariants

A valid IEDF design graph MUST satisfy all of the following invariants.
Implementations MUST validate these invariants on load and SHOULD validate
incrementally during editing.

### 9.1. Structural Invariants

| ID | Invariant | Severity |
|---|---|---|
| INV-001 | Every `edge.source` MUST reference the UID of an existing node. | ERROR |
| INV-002 | Every `edge.target` MUST reference the UID of an existing node. | ERROR |
| INV-003 | No two nodes MAY share the same UID. | ERROR |
| INV-004 | No two edges MAY share the same UID. | ERROR |
| INV-005 | No node and edge MAY share the same UID. | ERROR |
| INV-006 | Every edge's `source` node type MUST satisfy the edge type's source constraint (Section 6). | ERROR |
| INV-007 | Every edge's `target` node type MUST satisfy the edge type's target constraint (Section 6). | ERROR |

### 9.2. Component Invariants

| ID | Invariant | Severity |
|---|---|---|
| INV-010 | Every `component` node MUST have at least one `symbol_to_component` edge targeting it (i.e., every component must have a schematic representation). | ERROR |
| INV-011 | Every `pin` node MUST belong to exactly one component. Belonging is established through a `symbol_to_component` edge from the pin's parent symbol to the component. | ERROR |
| INV-012 | Component `designator` values MUST be unique across all `component` nodes in the design. | ERROR |
| INV-013 | Every `component_placement` node's `component` attribute MUST reference an existing `component` node. | ERROR |
| INV-014 | Every `component_placement` node's `footprint` attribute MUST reference an existing `footprint` node. | ERROR |

### 9.3. Net Invariants

| ID | Invariant | Severity |
|---|---|---|
| INV-020 | Every `net` node `name` MUST be unique across all `net` nodes. | ERROR |
| INV-021 | Every `pad.net` attribute (when not null) MUST reference an existing `net` node. | ERROR |
| INV-022 | Every `wire.net` attribute MUST reference an existing `net` node. | ERROR |
| INV-023 | Every `port.net` attribute MUST reference an existing `net` node. | ERROR |
| INV-024 | A `net` MUST have at most one `net_to_net_class` edge (a net belongs to at most one class). | ERROR |

### 9.4. PCB Invariants

| ID | Invariant | Severity |
|---|---|---|
| INV-030 | Every `track.net` attribute MUST reference an existing `net` node. | ERROR |
| INV-031 | Every `via.net` attribute MUST reference an existing `net` node. | ERROR |
| INV-032 | Every `zone.net` attribute MUST reference an existing `net` node. | ERROR |
| INV-033 | Every `track.layer` attribute MUST reference an existing `layer` node of type `"copper"`. | ERROR |
| INV-034 | Every `via.start_layer` and `via.end_layer` MUST reference existing `layer` nodes of type `"copper"`. | ERROR |
| INV-035 | Every `zone.layer` attribute MUST reference an existing `layer` node of type `"copper"`. | ERROR |
| INV-036 | The `board_outline.polygon` MUST be a closed polygon (first point = last point). | ERROR |
| INV-037 | The `board_outline.polygon` MUST NOT self-intersect. | ERROR |
| INV-038 | The stackup `layers[]` MUST form a valid top-to-bottom sequence with alternating copper and dielectric layers. | WARNING |
| INV-039 | The design MUST contain at most one `board_outline` node. | ERROR |
| INV-040 | For `via` nodes: `start_layer.order` MUST be less than `end_layer.order` (start is above end). | ERROR |

### 9.5. Hierarchy Invariants

| ID | Invariant | Severity |
|---|---|---|
| INV-050 | The `hierarchy_parent` edges MUST form a directed acyclic graph (no circular sheet nesting). | ERROR |
| INV-051 | A `sheet` MUST have at most one `hierarchy_parent` edge (at most one parent). | ERROR |
| INV-052 | There MUST be exactly one root `sheet` (a sheet with no `hierarchy_parent` edge) if any sheets exist. | ERROR |

### 9.6. Rule Invariants

| ID | Invariant | Severity |
|---|---|---|
| INV-060 | For every UID in a rule node's `target_refs[]`, a corresponding `rule_to_target` edge MUST exist. | ERROR |
| INV-061 | For every `rule_to_target` edge, the source rule's `target_refs[]` MUST contain the target node's UID. | ERROR |
| INV-062 | When a rule's `scope` is `"all"`, its `target_refs[]` MUST be empty. | ERROR |
| INV-063 | A `length_match_rule.target_refs` MUST contain at least two `net` UIDs. | ERROR |

### 9.7. Variant Invariants

| ID | Invariant | Severity |
|---|---|---|
| INV-070 | `assembly_variant` names MUST be unique across all variant nodes. | ERROR |
| INV-071 | A `variant_override` with `action` = `"substitute"` MUST have a non-null `substitute_component` referencing an existing `component` node. | ERROR |
| INV-072 | A `variant_override` with `action` = `"modify"` MUST have a non-null `modified_attributes` object. | ERROR |
| INV-073 | Variant `base_variant` chains MUST NOT form cycles. | ERROR |

### 9.8. Referential Integrity (General)

| ID | Invariant | Severity |
|---|---|---|
| INV-080 | Every UID reference in any node attribute MUST resolve to an existing node of the expected type. | ERROR |
| INV-081 | Every UID reference in `metadata.intent.constraint_refs[]` MUST resolve to an existing node or edge. | WARNING |

### 9.9. Project Invariants

| ID | Invariant | Severity |
|---|---|---|
| INV-090 | The design MUST contain exactly one `project` node. | ERROR |
| INV-091 | The design SHOULD contain exactly one `version` node. | WARNING |

---

## 10. Coordinate System

All physical coordinates in IEDF use nanometer int64 values.

### 10.1. Position Object

```json
{"x": 25400000, "y": 12700000}
```

| Field | Type | Description |
|---|---|---|
| `x` | `integer` (int64) | Horizontal coordinate in nanometers. Positive = right. |
| `y` | `integer` (int64) | Vertical coordinate in nanometers. Positive = down (screen coordinates). |

### 10.2. Size Object

```json
{"w": 1000000, "h": 500000}
```

| Field | Type | Description |
|---|---|---|
| `w` | `integer` (int64) | Width in nanometers. |
| `h` | `integer` (int64) | Height in nanometers. |

### 10.3. Common Conversions

| Unit | Nanometers |
|---|---|
| 1 nm | 1 |
| 1 um | 1,000 |
| 1 mil (thou) | 25,400 |
| 1 mm | 1,000,000 |
| 1 inch | 25,400,000 |

### 10.4. Angle Representation

Angles are represented as integers in millidegrees:

| Angle | Millidegrees |
|---|---|
| 0 degrees | 0 |
| 45 degrees | 45000 |
| 90 degrees | 90000 |
| 180 degrees | 180000 |
| 270 degrees | 270000 |
| 360 degrees | 360000 |

Rotation direction: counter-clockwise positive (mathematical convention).

---

## 11. Serialization Rules

### 11.1. JSON Encoding

- All JSON files MUST use UTF-8 encoding without BOM.
- Numbers MUST NOT use leading zeros (except `0` itself and `0.xxx`).
- Integer values (coordinates, sizes, angles) MUST be serialized as JSON
  integers, not strings or floats.
- UID values MUST be serialized as lowercase strings with hyphens.
- `null` MUST be used (not omitted) for explicitly empty optional UID
  references. For optional non-UID fields, omission is preferred over `null`.

### 11.2. Canonical Form

When computing hashes or signatures, the design MUST be serialized using JCS
(JSON Canonicalization Scheme, RFC 8785):

- Object keys sorted lexicographically by Unicode code point.
- No insignificant whitespace.
- Numbers in their shortest representation.

### 11.3. Pretty-Print Form

For human readability and version control diffing, implementations SHOULD
store `design.json` in pretty-printed form:

- 2-space indentation.
- One array element per line for `nodes[]` and `edges[]`.
- Keys in declaration order (not alphabetical) for readability.

The canonical form is used only for hash computation, not for storage.

---

## Appendix A. Complete Node Type Index

| Type Identifier | Domain | Section |
|---|---|---|
| `project` | Project | 4.1.1 |
| `metadata` | Project | 4.1.2 |
| `version` | Project | 4.1.3 |
| `component` | Component | 4.2.1 |
| `symbol` | Component | 4.2.2 |
| `footprint` | Component | 4.2.3 |
| `pin` | Component | 4.2.4 |
| `pad` | Component | 4.2.5 |
| `net` | Net | 4.3.1 |
| `net_class` | Net | 4.3.2 |
| `differential_pair` | Net | 4.3.3 |
| `bus` | Net | 4.3.4 |
| `sheet` | Schematic | 4.4.1 |
| `port` | Schematic | 4.4.2 |
| `wire` | Schematic | 4.4.3 |
| `board_outline` | PCB | 4.5.1 |
| `layer` | PCB | 4.5.2 |
| `stackup` | PCB | 4.5.3 |
| `track` | PCB | 4.5.4 |
| `via` | PCB | 4.5.5 |
| `zone` | PCB | 4.5.6 |
| `keepout` | PCB | 4.5.7 |
| `component_placement` | PCB | 4.5.8 |
| `clearance_rule` | Rules | 4.6.1 |
| `trace_width_rule` | Rules | 4.6.2 |
| `impedance_rule` | Rules | 4.6.3 |
| `diff_pair_rule` | Rules | 4.6.4 |
| `length_match_rule` | Rules | 4.6.5 |
| `bom_entry` | Manufacturing | 4.7.1 |
| `pick_place_entry` | Manufacturing | 4.7.2 |
| `testpoint` | Manufacturing | 4.7.3 |
| `fabrication_note` | Manufacturing | 4.7.4 |
| `assembly_variant` | Variant | 4.8.1 |
| `variant_override` | Variant | 4.8.2 |

## Appendix B. Complete Edge Type Index

| Type Identifier | Source Type | Target Type | Cardinality | Section |
|---|---|---|---|---|
| `pin_to_net` | `pin` | `net` | N:1 | 6.2.1 |
| `component_to_footprint` | `component` | `footprint` | 1:1 | 6.2.2 |
| `symbol_to_component` | `symbol` | `component` | N:1 | 6.2.3 |
| `net_to_net_class` | `net` | `net_class` | N:1 | 6.2.4 |
| `rule_to_target` | rule node | any node | N:M | 6.2.5 |
| `variant_override` | `assembly_variant` | `component` | N:M | 6.2.6 |
| `hierarchy_parent` | `sheet` | `sheet` | N:1 | 6.2.7 |

## Appendix C. JSON Schema Reference

The normative JSON Schema files for this specification are located in the IEDF
archive at:

```
schemas/
  node_base.schema.json          -- Base node schema
  edge_base.schema.json          -- Base edge schema
  metadata.schema.json           -- Metadata object schema
  design.schema.json             -- Top-level design.json schema
  nodes/
    project.schema.json          -- Per-type attribute schemas
    component.schema.json
    pin.schema.json
    pad.schema.json
    net.schema.json
    net_class.schema.json
    ...                          -- One schema file per node type
  edges/
    pin_to_net.schema.json       -- Per-type edge schemas
    component_to_footprint.schema.json
    ...                          -- One schema file per edge type
```

All schemas conform to JSON Schema Draft 2020-12 and use the
`https://iedf.org/schemas/0.1.0/` base URI.
