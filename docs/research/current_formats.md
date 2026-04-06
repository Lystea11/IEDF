# Analysis of Existing Electronics Design File Formats

**IEDF Research Document -- Format Landscape Survey**
**Version:** 1.0
**Date:** 2026-03-06
**Status:** Research Draft

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Format Analysis](#2-format-analysis)
   - 2.1 [Gerber (RS-274X / X2 / X3)](#21-gerber-rs-274x--x2--x3)
   - 2.2 [Excellon Drill Format](#22-excellon-drill-format)
   - 2.3 [Pick and Place Files (.pos/.csv)](#23-pick-and-place-files-poscsv)
   - 2.4 [IPC-2581](#24-ipc-2581)
   - 2.5 [ODB++](#25-odb)
   - 2.6 [KiCad File Formats](#26-kicad-file-formats)
   - 2.7 [Altium Design Formats](#27-altium-design-formats)
   - 2.8 [EDIF (Electronic Design Interchange Format)](#28-edif-electronic-design-interchange-format)
   - 2.9 [SPICE Netlists](#29-spice-netlists)
3. [Comparison Table](#3-comparison-table)
4. [Modern Approaches](#4-modern-approaches)
5. [Gap Analysis](#5-gap-analysis)
6. [Conclusion](#6-conclusion)

---

## 1. Introduction

The electronics design ecosystem relies on a fragmented collection of file formats that span multiple decades of development, diverse design philosophies, and incompatible assumptions about what constitutes a "complete" design representation. From the Gerber format's origins in photoplotter control to modern XML-based transfer standards, each format reflects the technological constraints and workflow assumptions of its era.

This document surveys nine prominent formats used across schematic capture, PCB layout, manufacturing output, and circuit simulation. The analysis is conducted through the lens of a new set of requirements that no existing format was designed to address: **machine-interpretable design intent**, **deterministic round-trip fidelity**, **semantic richness for AI/ML workflows**, and **unified representation across the design-to-manufacturing pipeline**.

The electronics industry currently operates with a fundamental structural problem: design information flows predominantly in one direction (from design tool to manufacturing output), losing semantic context at every translation boundary. A schematic captures connectivity and component selection but discards spatial constraints. A PCB layout encodes physical geometry but strips the rationale behind routing decisions. Manufacturing outputs (Gerber, drill, pick-and-place) reduce the design to bare mechanical instructions, losing all electrical and design-intent metadata. No single format in widespread use today preserves the full chain of reasoning from design specification through physical implementation.

This survey establishes the technical baseline from which the Intelligent Electronics Design Format (IEDF) specification will be developed.

---

## 2. Format Analysis

### 2.1 Gerber (RS-274X / X2 / X3)

#### Overview

Gerber is the de facto universal format for communicating PCB layer artwork to manufacturers. Originally developed by Gerber Scientific as a photoplotter control language, the format has evolved through several generations:

- **RS-274-D** (legacy): Required separate aperture definition files; largely obsolete.
- **RS-274X** (Extended Gerber): Self-contained with embedded aperture definitions via AM (Aperture Macro) commands. This is the dominant production format today.
- **Gerber X2** (2014): Adds structured metadata attributes to RS-274X using `%TF`, `%TA`, `%TO`, and `%TD` commands. Attributes encode layer function, file polarity, part identification, net names, and component references. Fully backward-compatible: X2 files are valid RS-274X files (non-X2-aware readers simply ignore the attribute commands).
- **Gerber X3** (proposal stage): Extends X2 with a component-level bill of materials and pick-and-place data embedded as file attributes, aiming to bundle assembly information alongside artwork.

Each physical layer of a PCB (copper, soldermask, silkscreen, paste) is represented as a separate Gerber file. A typical four-layer board generates 12 to 16 Gerber files plus associated drill and assembly outputs.

#### Design Goals

Gerber was designed to drive photoplotters -- devices that expose photoresist on film or directly on copper-clad laminates. The format's primary purpose is to describe 2D vector artwork: lines, arcs, flashes of aperture shapes, and region fills. It is intentionally a rendering format, not a design format.

#### Strengths

- **Universal manufacturer support**: Virtually every PCB fabrication house on Earth accepts Gerber files. This is the format's defining advantage and the primary reason it persists despite its limitations.
- **Self-contained apertures (RS-274X)**: Extended Gerber eliminated the error-prone separate aperture list of RS-274-D, making files self-describing for geometry.
- **Backward-compatible evolution**: X2 attributes are ignored by legacy readers, allowing gradual adoption without breaking existing workflows.
- **Mature tooling**: Gerber viewers, DRC tools, and CAM processors are widely available from multiple vendors (GC-Prevue, CAM350, ViewMate, the open-source gerbv, and dozens of web-based viewers).
- **Simple core language**: The instruction set is small (D01 draw, D02 move, D03 flash, G01/G02/G03 interpolation modes), making basic parsers straightforward to implement.
- **Compact file sizes**: ASCII-encoded vector data is typically small, even for complex boards.

#### Weaknesses

- **Multiple files per design**: A single PCB requires a collection of files with no standardized naming convention. Manufacturers rely on customer-provided file naming or readme files to identify which Gerber corresponds to which layer. Errors in file assignment are a significant source of manufacturing defects.
- **No electrical connectivity**: Gerber files contain geometry only. There is no net information in RS-274X (X2 adds optional net attributes, but adoption is not universal). A manufacturer cannot verify that copper geometry implements the intended netlist.
- **No design intent**: The format records the result of routing decisions but not the constraints, priorities, impedance targets, differential pair relationships, or design rules that governed them. If a trace was routed at a specific width for impedance control, that context is lost.
- **Non-deterministic output**: Different EDA tools (and different versions of the same tool) export the same design to different Gerber representations. Arc vs. line segment approximation, polygon fill strategies, aperture selection, and coordinate precision vary across exporters. This makes binary diff comparison between exports meaningless.
- **One-way data flow**: Gerber is strictly a design-to-manufacturing format. Reconstructing a design from Gerber files (back-annotation, reverse engineering) is unreliable and lossy. Round-trip workflows are not supported.
- **No stackup information**: Layer ordering, dielectric materials, copper weights, and impedance profiles are not encoded. These must be communicated separately (typically via email, specification sheets, or fabrication notes).
- **Limited Z-axis awareness**: Gerber is purely 2D. Blind/buried via relationships, back-drill requirements, and controlled-depth routing must be inferred from file context or communicated out-of-band.

#### Machine Readability

Gerber parsing is well-understood and extensively implemented. The grammar is regular and context-free for geometry extraction. **Geometric machine readability is high.** However, semantic machine readability is sparse: an algorithm can reconstruct shapes and aperture flashes but cannot determine why a pad has a specific shape, which pads form a component footprint, or what electrical function a trace serves. X2 attributes improve this for X2-aware parsers, but most production Gerber files in circulation today are RS-274X without X2 metadata.

#### Determinism

**Non-deterministic.** The same logical design produces different Gerber output depending on the export tool, export settings (coordinate format, unit system, zero suppression mode, arc interpolation), and even the order of operations within the exporter. This makes Gerber unsuitable as a canonical representation.

#### Round-Trip Capability

**None.** Gerber is a terminal output format. While "Gerber-to-PCB" reverse engineering tools exist (e.g., in CAM350), they produce incomplete reconstructions that cannot recover net names, component references, design rules, or hierarchical structure.

#### Design Intent Preservation

**Minimal to none.** RS-274X preserves zero design intent. X2 adds layer-function attributes and optional net/component attributes, which represent a marginal improvement. No version of Gerber encodes design rules, constraints, impedance requirements, signal integrity parameters, or manufacturing process preferences.

#### AI/ML Suitability

Gerber files can be parsed into geometric primitives (line segments, arcs, polygons, pad flashes) suitable for computer vision and geometric deep learning. Several research efforts have used Gerber data for ML-based DRC, component recognition, and defect detection. However, the absence of semantic structure limits Gerber's utility for design-space exploration, automated design review, or generative design. An ML model trained on Gerber data learns geometry patterns but not design reasoning.

---

### 2.2 Excellon Drill Format

#### Overview

The Excellon drill format (also called NC Drill or CNC Drill) is the standard file format for specifying hole locations and sizes in PCB manufacturing. Named after Excellon Automation, a manufacturer of CNC drilling machines, the format provides tool definitions (drill bit diameters) and coordinate lists specifying where each tool should drill.

A typical PCB generates at least two drill files: one for plated through-holes (PTH) and one for non-plated through-holes (NPTH). Complex designs with blind or buried vias may produce additional drill files for each via span.

#### Design Goals

The format was designed as CNC machine control language: specify a tool, move to a coordinate, drill. The focus is on mechanical operations, not design semantics.

#### Strengths

- **Established standard**: Every PCB manufacturer accepts Excellon drill files. The format has been in continuous production use since the 1970s.
- **Simplicity**: The core format is a list of coordinates grouped by tool number, making basic parsing trivial.
- **Wide EDA support**: All major EDA tools export Excellon drill files.

#### Weaknesses

- **Ambiguous specification**: The Excellon format lacks a rigorous, versioned specification document in the manner of modern standards. Different EDA tools interpret and generate the format differently, leading to widespread compatibility problems.
- **Unit and coordinate ambiguity**: The format does not always unambiguously specify units. The classic conflict is between 2:4 inch format (two integer digits, four decimal digits) and 3:3 metric format (three integer digits, three decimal digits). Without explicit headers, manufacturers must guess or rely on context. Leading/trailing zero suppression adds another axis of ambiguity.
- **No semantic information**: Drill files encode hole coordinates and diameters. They do not indicate whether a hole is a via, a component mounting hole, a tooling hole, a test point, or a fiducial. The electrical purpose of the hole (connecting specific nets across specific layers) is entirely absent.
- **No via span information**: Standard Excellon does not encode which layers a via connects. Blind and buried via assignments must be communicated through file naming conventions or separate documentation.
- **Slot ambiguity**: Routed slots (milled holes) are handled inconsistently across tool implementations. Some use G85 for routed slots, others use sequences of drill hits; the representation varies.
- **One-way data flow**: Like Gerber, Excellon is a terminal manufacturing output with no round-trip capability.

#### Machine Readability

**High for coordinate extraction, low for semantics.** Parsing drill coordinates from a well-formed Excellon file is straightforward. However, correctly interpreting units, zero suppression, and coordinate format requires heuristics or external metadata. Automated parsers commonly misinterpret drill files from unfamiliar EDA tools.

#### Determinism

**Non-deterministic.** The same set of holes can be represented with different unit systems, coordinate formats, zero suppression modes, and tool numbering schemes. Two Excellon files describing identical drill patterns may differ substantially in textual content.

#### Round-Trip Capability

**None.** Drill files are output-only.

#### Design Intent Preservation

**None.** The electrical, mechanical, and thermal purposes of holes are not recorded. A 0.3mm drill hit could be a signal via, a thermal via, or a mechanical through-hole; the format does not distinguish.

#### AI/ML Suitability

Drill files contribute point-cloud data (hole locations and sizes) useful for spatial analysis but provide no semantic labels. ML applications using drill data typically require correlation with Gerber copper layers to infer via connectivity, and even then the inference is heuristic.

---

### 2.3 Pick and Place Files (.pos/.csv)

#### Overview

Pick and place (PnP) files, also called component placement files or centroid files, provide the data required by surface-mount technology (SMT) assembly machines to position components on a PCB. Each line in the file typically specifies a component reference designator, its X/Y coordinates (center of the component or pin 1 reference), rotation angle, and the board side (top or bottom).

Common file extensions include `.pos`, `.csv`, `.txt`, and `.xy`. The format is fundamentally CSV or whitespace-delimited tabular data, but column ordering, header naming, coordinate origin, rotation convention, and unit system vary significantly across EDA tools and assembly houses.

#### Design Goals

The format exists to drive SMT placement machines: each row tells the machine which component to pick from a feeder and where to place it on the board. The format is tightly coupled to the physical assembly process.

#### Strengths

- **Human-readable**: Plain-text tabular data that can be opened, inspected, and edited in any text editor or spreadsheet application.
- **Editable**: Assembly engineers routinely modify PnP files manually to adjust for machine-specific requirements, feeder assignments, or panelization offsets.
- **Lightweight**: Small file sizes even for complex assemblies.
- **Flexible**: The loose format accommodates custom columns for part numbers, package descriptions, and machine-specific metadata.

#### Weaknesses

- **No standardization**: There is no governing specification for PnP file format. Every EDA tool produces a different column layout, and every assembly house expects a different variant. Translation scripts and manual reformatting are routine.
- **No electrical context**: PnP files list component positions but not their connectivity, function, or role in the circuit. A resistor's value, tolerance, and the net it connects to are either absent or included only as free-text fields with no enforced schema.
- **No design rationale**: Why a component was placed at a specific location (thermal considerations, signal integrity, mechanical constraints) is not recorded.
- **Rotation ambiguity**: Different tools and machines define 0-degree rotation differently (relative to pin 1, relative to package body, clockwise vs. counterclockwise). This is a persistent source of assembly errors.
- **Coordinate origin ambiguity**: The reference point for X/Y coordinates (board origin, lower-left corner, drill origin) varies and is not always documented in the file.
- **One-way data flow**: PnP files are export-only. Changes made at the assembly house are not propagated back to the design tool.

#### Machine Readability

**Moderate.** CSV parsing is trivial, but the lack of a standardized schema means that every parser must handle multiple column orderings, header variations, unit conventions, and delimiter styles. Robust PnP parsers rely on heuristics and configuration profiles per EDA tool.

#### Determinism

**Non-deterministic.** Column order, header names, precision, delimiter character, and coordinate reference vary across exporters. The same assembly produces different PnP files from different tools.

#### Round-Trip Capability

**None.** PnP files are terminal manufacturing outputs.

#### Design Intent Preservation

**Minimal.** Component reference designators and (sometimes) part values are included, but the relationship between components, their functional roles, and the rationale for their placement are absent.

#### AI/ML Suitability

PnP data provides labeled spatial data (component type + location + rotation) that has been used for ML-based placement optimization research. However, the lack of connectivity and functional context limits the training signal. An ML model cannot learn placement strategies from PnP files alone without supplementary netlist and constraint data.

---

### 2.4 IPC-2581

#### Overview

IPC-2581 is an open, XML-based standard developed by the IPC (Association Connecting Electronics Industries) for transferring PCB design data to manufacturing. First released as IPC-2581A in 2004, with significant revisions in IPC-2581B (2013) and IPC-2581C (Rev C, 2021), the standard aims to replace the multi-file Gerber workflow with a single, comprehensive, machine-readable data package.

IPC-2581 is formally titled "Generic Requirements for Printed Board Assembly Products Manufacturing Description Data and Transfer Methodology." It is supported by the IPC-2581 Consortium, which includes members from major EDA vendors (Cadence, Siemens, Zuken), fabricators, and assemblers.

#### Design Goals

IPC-2581 was designed to consolidate all manufacturing-relevant PCB data into a single XML file, eliminating the ambiguity and fragmentation of multi-file Gerber packages. The standard aims to be vendor-neutral, comprehensive, and suitable for automated manufacturing process planning.

#### Strengths

- **Comprehensive data model**: IPC-2581 encodes layer artwork (equivalent to Gerber), drill data (equivalent to Excellon), component placement (equivalent to PnP), netlist/connectivity, layer stackup with material properties, test point locations, impedance specifications, and design rules. It is the most data-rich transfer format in the PCB industry.
- **Single-file consolidation**: One `.cvg` (or `.xml`) file replaces the 15+ file Gerber package. Layer identification is explicit (no file-naming ambiguity).
- **Open standard**: Developed under IPC governance with no licensing fees for implementation. The specification is publicly available.
- **Material and dielectric encoding**: Stackup definitions include material types, dielectric constants (Dk/Df), copper weights, and layer thicknesses -- data critical for impedance-controlled designs that Gerber cannot carry.
- **Netlist with connectivity**: Electrical net information is embedded, allowing manufacturers to perform design rule checking and electrical test correlation against the designer's intended connectivity.
- **Bilateral DfX/DFM (Rev C)**: IPC-2581C introduced mechanisms for manufacturers to communicate DFM (Design for Manufacturing) feedback back to the designer within the same data framework. This is a significant step toward closing the design-manufacturing feedback loop, though adoption of this capability is in its early stages.
- **Test point and inspection data**: Dedicated structures for ICT (In-Circuit Test) and AOI (Automated Optical Inspection) data, reducing separate file handoffs.

#### Weaknesses

- **Limited manufacturer adoption**: Despite being an open standard since 2004, IPC-2581 has not displaced Gerber as the primary transfer format. The majority of PCB fabrication houses still require Gerber files. Adoption is strongest among large-volume manufacturers and in aerospace/defense supply chains.
- **Expensive workflow migration**: Switching from Gerber to IPC-2581 requires investment in CAM software upgrades, operator retraining, process validation, and customer communication. The return on investment is difficult to justify for shops with established Gerber-based workflows.
- **Large file sizes**: XML verbosity means IPC-2581 files are substantially larger than equivalent Gerber packages. A complex board that generates 2 MB of Gerber data may produce a 50+ MB IPC-2581 file. While compression mitigates storage concerns, parsing performance is affected.
- **XML parsing overhead**: Processing large IPC-2581 files requires substantial memory and CPU time compared to Gerber. DOM-based XML parsers struggle with files exceeding hundreds of megabytes; SAX/streaming parsers add implementation complexity.
- **No native schematic representation**: IPC-2581 is a manufacturing transfer format. It does not capture schematic structure, hierarchical design, or pre-layout design intent. It represents the post-layout result, not the design process.
- **Specification complexity**: The full IPC-2581 schema is extensive, and implementing a complete parser/generator is a significant engineering effort compared to Gerber.

#### Machine Readability

**High.** XML is inherently machine-parseable with a well-defined schema (XSD). The structured, tagged format allows direct extraction of specific data elements (nets, components, layers) without the positional parsing required by Gerber. This is the strongest machine-readability profile among widely-adopted PCB transfer formats.

#### Determinism

**Improved over Gerber but not fully deterministic.** The XML schema constrains representation, but different EDA tools may encode equivalent geometry differently (e.g., polygon vertex ordering, arc representation, attribute inclusion). The standard does not mandate a canonical form.

#### Round-Trip Capability

**Partial (Rev C).** IPC-2581C's bilateral DfX mechanism introduces a feedback path from manufacturer to designer, but this is limited to DFM annotations and does not support full design reconstruction from the IPC-2581 file. The format remains predominantly one-way.

#### Design Intent Preservation

**Moderate.** IPC-2581 preserves significantly more context than Gerber: net names, component references, stackup materials, impedance targets, and layer functions are all encoded. However, it does not capture design rules (trace-to-trace clearance specifications, via rules, differential pair constraints), signal integrity simulation parameters, or the reasoning behind design decisions.

#### AI/ML Suitability

IPC-2581's XML structure and semantic richness make it substantially more useful for ML applications than Gerber. Net-labeled geometry, stackup data, and component-to-pad associations provide training signal for design analysis, DFM prediction, and manufacturing optimization models. The primary barrier to ML use is the limited corpus: far fewer designs are available in IPC-2581 than in Gerber format.

---

### 2.5 ODB++

#### Overview

ODB++ (Open Database++) is a comprehensive PCB manufacturing data format originally developed by Valor Computerized Systems (now part of Siemens Digital Industries Software, via the Mentor Graphics acquisition). First introduced in 1995, ODB++ was designed as a complete alternative to the Gerber file collection, packaging all manufacturing data into a single hierarchical directory structure distributed as a TAR, GZIP, or ZIP archive.

ODB++ has achieved significant market penetration, particularly among high-volume manufacturers in Asia, and is supported as an export format by most major EDA tools. In 2019, Siemens made the ODB++ specification available under a royalty-free license, though Siemens retains ownership and governance of the standard.

#### Design Goals

ODB++ was designed to solve the same problem as IPC-2581: replacing the fragmented Gerber file collection with a consolidated, unambiguous, comprehensive manufacturing data package. Its design reflects the specific needs of Valor's CAM and DFM tools, with an emphasis on automated manufacturability analysis.

#### Strengths

- **Comprehensive data model**: Like IPC-2581, ODB++ encodes layer images, drill data, netlist, component placement, stackup, test points, and manufacturing specifications in a single package.
- **De facto standard in high-volume manufacturing**: Since 1995, ODB++ has built substantial adoption, particularly among contract manufacturers (CMs) and EMS (Electronics Manufacturing Services) companies. It is a standard input format for Siemens Valor and many competing CAM tools.
- **Structured directory hierarchy**: The archive contains a well-defined directory tree (`steps/`, `symbols/`, `layers/`, `matrix/`, etc.) that organizes data by function. Each layer, step, and symbol is stored as a separate file within the hierarchy, allowing selective access.
- **Profile and panelization support**: ODB++ natively represents multi-up panelization (step-and-repeat), board outlines, and tooling features, reducing ambiguity in panel layout communication.
- **Embedded netlist**: Full netlist data with pin-to-net associations, enabling electrical verification at the manufacturer.
- **Feature-rich attribute system**: Supports custom and standardized attributes on geometric features, components, and nets, providing extensible metadata encoding.

#### Weaknesses

- **Proprietary governance**: While the specification is now available royalty-free, Siemens retains control over the standard's evolution. Third-party implementers have no formal governance role. The standard's roadmap is driven by Siemens' commercial interests.
- **Historical licensing restrictions**: Before the 2019 open release, access to the full specification required a licensing agreement with Mentor Graphics/Siemens. This legacy limits the depth of third-party implementations and community tooling.
- **Vendor lock-in risk**: Deep ODB++ integration often implies adoption of Siemens Valor CAM tools, which represent a significant cost commitment. The format's feature set is closely aligned with Valor's capabilities.
- **Less human-readable**: Unlike XML-based IPC-2581, ODB++ uses a mix of structured text files with custom syntax. While not binary, the format requires specialized knowledge to read and interpret manually. It is not self-documenting.
- **Complex directory structure**: The hierarchical file layout, while logical, adds complexity to archiving, extraction, and file management compared to single-file formats.
- **Limited community tooling**: Compared to Gerber (which has dozens of open-source parsers) and IPC-2581 (which benefits from standard XML tooling), ODB++ has fewer independent open-source implementations. Most high-quality ODB++ processing is done by commercial tools.

#### Machine Readability

**Moderate to high.** The structured directory layout and feature files can be parsed programmatically, but the custom text format is less accessible than XML. Feature files use a domain-specific syntax that requires a dedicated parser. The hierarchical organization allows selective access to specific data domains (e.g., reading only netlist data without parsing layer images).

#### Determinism

**Improved over Gerber but not fully deterministic.** The more structured format reduces representation ambiguity compared to Gerber, but different EDA exporters still produce varying ODB++ outputs for the same design. Symbol definitions, feature ordering, and attribute encoding vary across implementations.

#### Round-Trip Capability

**Minimal.** ODB++ is primarily a design-to-manufacturing format. While the rich data model could theoretically support manufacturer-to-designer feedback, the workflow in practice is one-way. Some CAM tools can modify ODB++ data for panelization and add DFM markers, but these modifications do not flow back into the design tool.

#### Design Intent Preservation

**Moderate.** Similar to IPC-2581, ODB++ preserves net names, component associations, stackup data, and layer functions. The attribute system can carry additional metadata. However, design rules, constraint definitions, signal integrity requirements, and design rationale are not part of the format's data model.

#### AI/ML Suitability

ODB++ provides richer training data than Gerber (net labels, component data, stackup) but is less accessible to ML pipelines than XML-based formats. The custom text format and directory hierarchy require specialized parsing infrastructure. The proprietary history limits the availability of large public datasets in ODB++ format.

---

### 2.6 KiCad File Formats

#### Overview

KiCad is an open-source EDA suite that uses a family of text-based file formats built on S-expressions (symbolic expressions, the parenthesized list syntax originating from Lisp). The primary file types are:

- **`.kicad_sch`**: Schematic files (S-expression format; replaced the older `.sch` EESchema format in KiCad 6).
- **`.kicad_pcb`**: PCB layout files.
- **`.kicad_sym`**: Symbol library files.
- **`.kicad_mod`**: Footprint library files.
- **`.kicad_pro`**: Project configuration files (JSON format since KiCad 6).
- **`.kicad_dru`**: Custom design rules (DSL-based constraint language).

KiCad 6 (2021) and KiCad 7/8 (2023-2024) standardized on S-expression formats across all file types, replacing the legacy mixed-format approach of earlier versions.

#### Design Goals

KiCad's file formats were designed for transparency, version-controllability, and human readability. The open-source project explicitly prioritizes formats that can be understood, diff'd, and merged using standard text tools.

#### Strengths

- **Human-readable**: S-expression syntax is structured, indented, and self-describing. A human can open a `.kicad_pcb` file, identify components by reference designator, read net names, examine coordinates, and understand the design structure without any specialized tool.
- **Git-friendly**: Text-based formats produce meaningful diffs in version control. Designers can track design changes at the element level (which trace moved, which component was added) through standard VCS tools. This is a critical advantage for collaborative development and design history.
- **Open-source with community governance**: The file format specification evolves through the KiCad project's open development process. There are no licensing restrictions on parsing, generating, or extending the format.
- **Complete design capture**: KiCad formats span the full design flow from schematic through PCB layout. Schematic hierarchy, net classes, design rules, footprint assignments, and 3D model references are all represented.
- **Design rules as structured data**: The `.kicad_dru` custom design rules file uses a domain-specific language that encodes constraints (clearance, trace width, via size) as parseable structured rules, not just numeric parameters.
- **Growing ecosystem**: KiCad's adoption has accelerated significantly, producing an expanding corpus of publicly available designs on GitHub, GitLab, and community repositories. This creates a valuable dataset for ML research.

#### Weaknesses

- **Tool-specific**: KiCad formats are native to KiCad. While the format is open and documented, no other major EDA tool reads or writes `.kicad_pcb` or `.kicad_sch` natively. Interchange with Altium, Cadence, or Siemens tools requires export to intermediate formats (Gerber, IPC-2581, or netlist-level interchange).
- **Smaller third-party ecosystem**: Compared to formats like Gerber (universal) or ODB++ (supported by major CAM tools), the tooling ecosystem for KiCad formats is concentrated in the open-source community. Commercial CAM, DFM, and analysis tools have limited native KiCad support.
- **Format evolution**: The KiCad file format has undergone significant changes across major versions (the KiCad 5 to KiCad 6 transition was particularly disruptive). Forward and backward compatibility is not guaranteed, and parsers must handle version-specific variations.
- **Limited interoperability with commercial tools**: While KiCad can import some commercial formats (Eagle, Altium), the reverse path is generally unsupported. This isolates KiCad users from commercial tool ecosystems.
- **No manufacturing output consolidation**: KiCad's native formats are design formats, not manufacturing transfer formats. Manufacturing output still requires export to Gerber, Excellon, and PnP files, inheriting all the limitations of those formats.

#### Machine Readability

**Excellent.** S-expressions are among the most parser-friendly text formats. The grammar is context-free, unambiguous, and can be parsed with a simple recursive descent parser. Every element is explicitly tagged with its type, and the hierarchical nesting directly represents the design structure. For ML/NLP applications, S-expressions offer tokenization, tree structure, and semantic labels in a single representation.

#### Determinism

**High within KiCad, variable across versions.** KiCad's save operation produces consistent output for the same design state within a given KiCad version. However, round-tripping through different KiCad versions may reorder elements, change formatting, or add/remove attributes. The format does not define a canonical serialization.

#### Round-Trip Capability

**Full within KiCad ecosystem.** KiCad formats support complete round-trip read/write within KiCad. Schematic-to-PCB forward annotation and PCB-to-schematic back annotation are both supported. However, round-trip capability is limited to the KiCad toolchain; no external tool can round-trip through KiCad formats without data loss.

#### Design Intent Preservation

**Good within the tool's scope.** KiCad formats capture schematic hierarchy, net classes, design rules, component selections, footprint assignments, and (since KiCad 6) custom constraint rules. This represents substantially more design intent than any manufacturing output format. However, the format does not encode higher-level design rationale (why a particular topology was chosen, what the thermal budget is, what the signal integrity margins are).

#### AI/ML Suitability

**Excellent.** KiCad's S-expression format is arguably the most ML-friendly PCB design representation currently available:

- The S-expression tree structure maps naturally to graph neural networks and tree-structured models.
- Semantic labels (net names, component types, design rules) provide supervised training signal.
- The large and growing corpus of public KiCad designs enables dataset construction at scale.
- Text-based format supports NLP-style tokenization and embedding approaches.
- Version-controlled repositories provide design history sequences useful for learning design evolution patterns.

Multiple academic research projects have selected KiCad as their primary data source for ML-based EDA research, including automated routing, DRC prediction, and design quality scoring.

---

### 2.7 Altium Design Formats

#### Overview

Altium Designer, one of the most widely used commercial PCB design tools, stores designs in proprietary binary formats:

- **`.SchDoc`**: Schematic documents using OLE Compound File Format (the same binary container used by legacy Microsoft Office documents).
- **`.PcbDoc`**: PCB layout documents, also OLE Compound File Format.
- **`.SchLib` / `.PcbLib`**: Schematic and PCB footprint libraries.
- **`.PrjPcb`**: Project files (text-based, DXP configuration format).

The OLE Compound File Format (also known as Microsoft Compound Document File or Structured Storage) stores data as a FAT-like filesystem within a single file, containing multiple streams and storages. Altium encodes design data as binary records within these streams.

Altium also supports its cloud-based Altium 365 platform, which uses additional proprietary formats for collaboration and data management, and offers limited interoperability through STEP, IPC-2581, and ODB++ export.

#### Design Goals

Altium's formats were designed for performance and feature richness within the Altium Designer environment. Binary storage enables fast read/write of complex designs with rich graphical, electrical, and mechanical data. The format was not designed for interchange, transparency, or external access.

#### Strengths

- **Feature-rich**: Altium's formats capture an extensive set of design data: multi-sheet hierarchical schematics, multi-layer PCB layouts with full design rule sets, embedded simulation parameters, 3D board models, mechanical layer definitions, variant management, and supply chain data (Altium's integrated component database).
- **Wide industry adoption**: Altium Designer holds significant market share in the professional PCB design market, particularly among small-to-medium enterprises and product companies. A large body of professional designs exists in Altium format.
- **Integrated design rules**: Altium's `.PcbDoc` format stores a comprehensive set of design rules (clearance, width, via, plane connect, manufacturing, and signal integrity rules) as structured binary records within the file. This is one of the richest constraint encodings in any PCB format.
- **Multi-domain integration**: Altium formats can reference MCAD models, simulation parameters, and component sourcing data, providing cross-domain design context.
- **Performance**: Binary storage allows efficient random access and partial loading of large designs.

#### Weaknesses

- **Opaque binary format**: The OLE Compound File Format wraps binary-encoded records that require reverse-engineered or proprietary knowledge to parse. There is no official public specification for the internal binary record structures. Third-party parsing relies on community reverse-engineering efforts (notably the `altium.js` and `pyaltium` open-source projects), which are incomplete and fragile across Altium versions.
- **Expensive proprietary tool dependency**: Accessing design data reliably requires an Altium Designer license, which represents a significant cost. This creates a hard dependency on a commercial vendor for any workflow that needs to read or write design data.
- **Poor version control**: Binary OLE files produce opaque diffs in Git and other VCS tools. A one-character change to a component value can alter large portions of the binary file. Meaningful change tracking requires Altium's own version comparison tools or the Altium 365 cloud platform.
- **Difficult to parse**: Even with reverse-engineering knowledge, parsing Altium files requires handling OLE structured storage, binary record decoding with version-specific variations, compressed data streams, and undocumented record types. This is orders of magnitude more difficult than parsing text-based formats.
- **Format instability**: Altium periodically updates internal binary record structures across major versions. Files saved in newer versions may not open in older versions, and third-party parsers may break after Altium updates.
- **Vendor lock-in**: The opaque format creates strong vendor lock-in. Migrating a design portfolio away from Altium requires re-entry or unreliable automated conversion.

#### Machine Readability

**Low without proprietary tools.** The binary OLE format is hostile to general-purpose parsing. With Altium's own API (or the Altium 365 cloud API), programmatic access is possible but tool-dependent. Community reverse-engineering efforts provide partial parsing but cannot guarantee completeness or correctness across all Altium versions.

#### Determinism

**Non-deterministic at the file level.** Binary OLE files contain internal timestamps, stream ordering variations, and allocation table structures that change across save operations even when the design has not changed. Two saves of an identical design may produce bitwise-different files.

#### Round-Trip Capability

**Full within Altium ecosystem.** Altium Designer supports complete round-trip between schematic and PCB, including forward and back annotation. However, this round-trip capability is entirely locked to the Altium toolchain. External access is limited to export formats (Gerber, ODB++, IPC-2581), which are one-way.

#### Design Intent Preservation

**High within the tool.** Altium's format captures design rules, constraints, net classes, matched-length groups, differential pairs, impedance profiles, and variant configurations. This is among the richest design-intent encoding in the industry -- but it is accessible only through Altium tools.

#### AI/ML Suitability

**Poor.** The binary, proprietary, undocumented format is hostile to ML pipelines. Building training datasets from Altium files requires either expensive Altium licenses for batch export or unreliable reverse-engineering parsers. The large corpus of professional Altium designs is effectively locked away from the research community. This represents a significant lost opportunity for the field: some of the highest-quality professional PCB designs are trapped in an inaccessible format.

---

### 2.8 EDIF (Electronic Design Interchange Format)

#### Overview

EDIF (Electronic Design Interchange Format) is a vendor-neutral format for exchanging electronic design data between EDA tools. Standardized as ANSI/EIS-632 and IEC 61690-2, EDIF uses S-expression syntax (like Lisp) to represent design data hierarchically.

EDIF has evolved through several versions:

- **EDIF 2 0 0** (1987): Basic netlist and schematic interchange.
- **EDIF 3 0 0** (1993): Added support for PCB and semiconductor layout, behavioral descriptions, and technology data. However, EDIF 3 0 0 saw limited implementation.
- **EDIF 4 0 0** (2000): Aligned with the VHDL data model for behavioral and structural descriptions.

In practice, EDIF 2 0 0 remains the most widely implemented version, used primarily for schematic/netlist interchange between EDA tools (e.g., transferring a design from one vendor's schematic capture to another vendor's synthesis or simulation tool).

#### Design Goals

EDIF was designed to solve the EDA tool interoperability problem: enabling designers to move electronic design data between tools from different vendors without re-entering the design. The format aspired to be a universal interchange medium for all electronic design domains (IC, PCB, FPGA, simulation).

#### Strengths

- **Vendor-neutral standard**: EDIF is an ANSI/IEC standard developed through an industry consortium process. No single vendor controls the format.
- **Multiple design views**: EDIF supports multiple representations of the same design entity: schematic (graphical), netlist (connectivity), behavioral (simulation), and (in EDIF 3 0 0) physical (layout). This multi-view architecture is conceptually advanced and influenced subsequent standards.
- **Human-readable**: S-expression syntax is text-based and structured, allowing manual inspection and editing.
- **Hierarchical design support**: EDIF natively represents hierarchical designs with library cells, instances, and design hierarchy, matching the way designers organize complex systems.
- **Formal standard**: The specification is thorough and formally defined, reducing ambiguity in compliant implementations.

#### Weaknesses

- **Primarily schematic/netlist scope**: While EDIF 3 0 0 specifies PCB layout interchange, this capability was never widely implemented. In practice, EDIF is used almost exclusively for schematic and netlist transfer. It does not serve the PCB manufacturing data transfer role addressed by Gerber, ODB++, or IPC-2581.
- **Declining adoption**: EDIF's usage has contracted significantly since the 2000s. Many modern EDA tools have dropped EDIF support or maintain it only for legacy compatibility. The industry has moved toward tool-specific formats and alternative interchange mechanisms.
- **Complex specification**: The full EDIF specification (particularly EDIF 3 0 0 and 4 0 0) is extensive and difficult to implement completely. Most implementations support only a subset of the standard, leading to interoperability gaps.
- **Limited tooling**: Active EDIF parser/generator development has largely ceased. The community of EDIF tool developers has dispersed.
- **No modern maintenance**: The standard has not been significantly updated since EDIF 4 0 0 in 2000. It does not address modern design concerns: high-speed signal integrity, RF/microwave design, multi-physics simulation, or embedded component technologies.
- **Verbose syntax**: EDIF files tend to be very verbose, with deeply nested S-expressions that are technically readable but practically unwieldy for large designs.

#### Machine Readability

**High for syntax, moderate for semantics.** The S-expression format is easily parsed (similar advantages to KiCad's format). However, the semantic complexity of the full EDIF data model, combined with version-specific variations and implementation subsets, makes robust semantic interpretation challenging.

#### Determinism

**Moderate.** The specification defines structure but not canonical serialization. Different tools producing EDIF output for the same design may order elements differently, use different naming conventions, and include different optional attributes.

#### Round-Trip Capability

**Limited.** EDIF was designed for one-time interchange (moving a design from Tool A to Tool B), not for continuous round-trip editing. In practice, EDIF transfer is lossy: tool-specific attributes, graphical formatting, and proprietary extensions are lost in translation.

#### Design Intent Preservation

**Moderate for netlists, limited for layout.** EDIF preserves structural hierarchy, connectivity, and component attributes. It does not capture physical design rules, manufacturing constraints, or implementation-level design intent.

#### AI/ML Suitability

**Low practical utility despite good syntax.** While EDIF's S-expression format is technically ML-friendly, the declining corpus of EDIF files, limited modern tooling, and narrow practical scope (mostly netlist interchange) make it a poor choice for ML dataset construction. The format's conceptual contributions (multi-view representation, hierarchical structure) are more valuable as design inspiration for new formats than as a data source.

---

### 2.9 SPICE Netlists

#### Overview

SPICE (Simulation Program with Integrated Circuit Emphasis) netlists are the standard input format for analog and mixed-signal circuit simulation. Developed at UC Berkeley in the early 1970s, SPICE and its netlist format have become the universal language for circuit simulation, supported by Berkeley SPICE, HSPICE, PSpice, LTspice, ngspice, Xyce, and dozens of other simulators.

A SPICE netlist is a text file describing a circuit as a flat list of component instances with their terminal connections and parameter values. Each line defines one component: the component name (with a type-indicating prefix letter), the nodes it connects to, and its value or model reference.

```
* Example SPICE netlist
R1 VCC BASE 10k
Q1 VCC BASE EMITTER NPN_MODEL
C1 EMITTER GND 100n
.model NPN_MODEL NPN (BF=100 IS=1e-14)
.tran 0 10ms
.end
```

#### Design Goals

SPICE netlists were designed to describe circuit topology and component parameters for simulation. The format prioritizes compact, unambiguous specification of what to simulate, not how the circuit should be physically implemented.

#### Strengths

- **Industry standard since the 1970s**: SPICE netlist syntax is understood by every analog circuit designer and supported by every circuit simulator. It is the lingua franca of circuit simulation.
- **Portable**: SPICE netlists are plain ASCII text, trivially shared, versioned, and processed. A circuit described in SPICE syntax can be simulated on virtually any platform.
- **Complete electrical description**: For simulation purposes, SPICE netlists fully describe circuit connectivity and component behavior (through model references). Every node and component relationship is explicit.
- **Subcircuit hierarchy**: The `.subckt` directive supports modular, hierarchical design, allowing complex circuits to be built from reusable blocks.
- **Parameterized models**: SPICE model cards (`.model`) and subcircuits can be parameterized, supporting design sweeps and optimization.
- **Extensive model ecosystem**: Decades of SPICE model development have produced comprehensive model libraries for transistors, diodes, ICs, and passive components from virtually every semiconductor manufacturer.

#### Weaknesses

- **Verbose and flat by default**: While subcircuits provide hierarchy, large SPICE netlists (particularly those extracted from layout) can be extremely verbose -- millions of lines for complex ICs. The flat component listing does not reveal circuit topology or functional organization.
- **No design intent**: A SPICE netlist records what components are connected where, but not why. The functional purpose of a subcircuit (amplifier, filter, bias network), the performance specifications it must meet, and the design decisions that led to specific component values are entirely absent.
- **No physical layout information**: SPICE is a purely electrical format. Physical placement, routing, mechanical constraints, and manufacturing data are out of scope. Parasitic-aware simulation requires separate extraction tools to annotate the netlist with layout-derived parasitics.
- **Inflexible syntax**: The SPICE netlist format has evolved through accretion rather than design. Different simulators extend the syntax in incompatible ways (HSPICE vs. PSpice vs. Spectre syntax differences). There is no single authoritative grammar specification, and edge cases in syntax interpretation vary across tools.
- **Limited structured metadata**: SPICE comments (`*` lines) are free text. There is no structured mechanism for encoding design metadata, version information, or documentation beyond informal comment conventions.
- **No constraint encoding**: SPICE cannot express design constraints (minimum gain, maximum noise figure, timing requirements) as structured data. These exist only as comments or external documentation.

#### Machine Readability

**High for core syntax, fragmented across dialects.** Basic SPICE netlist parsing (component lines, node connections, subcircuit boundaries) is straightforward and well-implemented by many tools. However, simulator-specific extensions, include-file handling, parameterized expressions, and behavioral source syntax create a fragmented parsing landscape. A parser targeting one SPICE dialect may fail on netlists from a different simulator.

#### Determinism

**Moderate.** The same circuit can be described by different SPICE netlists (different node naming, component ordering, subcircuit structuring). There is no canonical form. Extracted netlists (from layout tools) vary significantly based on extraction settings and tool version.

#### Round-Trip Capability

**Not applicable in the traditional sense.** SPICE netlists describe circuits for simulation, not for manufacturing or physical implementation. There is no direct manufacturing output path. The "round trip" in SPICE's context is between schematic capture and simulation, which is handled within EDA tools rather than through the netlist format itself.

#### Design Intent Preservation

**Low.** SPICE captures connectivity and component values but not design specifications, performance targets, or design rationale. A SPICE netlist tells you that a resistor is 10 kohms but not that it sets a gain of 10 in an inverting amplifier configuration with a target bandwidth of 1 MHz and 3% gain accuracy.

#### AI/ML Suitability

**Moderate.** SPICE netlists have been used as input for ML-based circuit design, including:

- Graph neural networks operating on netlist connectivity graphs.
- Automated circuit topology synthesis (reinforcement learning on component placement and connectivity).
- Performance prediction models trained on SPICE simulation results.

The text-based format is parseable, and the large corpus of published SPICE netlists provides training data. However, the lack of semantic labels (functional purpose, performance specifications) limits supervised learning applications. ML models trained on SPICE data learn circuit topology patterns but not design reasoning.

---

## 3. Comparison Table

| Dimension | Gerber (RS-274X/X2) | Excellon Drill | Pick and Place | IPC-2581 | ODB++ | KiCad | Altium | EDIF | SPICE |
|---|---|---|---|---|---|---|---|---|---|
| **Encoding** | Text (ASCII) | Text (ASCII) | Text (CSV) | Text (XML) | Text (custom) | Text (S-expr) | Binary (OLE) | Text (S-expr) | Text (ASCII) |
| **Deterministic** | No | No | No | Partial | Partial | High (within tool) | No | Moderate | Moderate |
| **Round-Trip** | None | None | None | Partial (Rev C) | Minimal | Full (within KiCad) | Full (within Altium) | Limited | N/A |
| **Design Intent** | None (minimal w/X2) | None | Minimal | Moderate | Moderate | Good | High (tool-locked) | Moderate | Low |
| **AI/ML Readability** | Geometry only | Point cloud only | Tabular, no context | High (XML + semantics) | Moderate | Excellent | Poor (binary) | Low (limited corpus) | Moderate |
| **Open Standard** | Yes (Ucamco) | De facto | No standard | Yes (IPC) | Royalty-free (Siemens-governed) | Yes (open source) | No (proprietary) | Yes (ANSI/IEC) | De facto |
| **Mfg Coverage** | Artwork only | Drill only | Assembly only | Comprehensive | Comprehensive | Design only | Design only | Netlist focus | Simulation only |
| **Schematic + PCB** | PCB artwork only | No | No | PCB mfg only | PCB mfg only | Both | Both | Schematic focus | Schematic/simulation |
| **File Structure** | Multiple files/layer | 1-2 files | 1-2 files | Single XML file | Directory archive | Multiple (per sheet/board) | Single file/doc | Single file | Single file |
| **Typical File Size** | Small (KB-few MB) | Small (KB) | Small (KB) | Large (MB-100s MB) | Moderate-Large | Moderate (MB) | Moderate (MB) | Moderate | Varies widely |
| **Primary Domain** | Manufacturing | Manufacturing | Assembly | Manufacturing | Manufacturing | Design | Design | Interchange | Simulation |
| **Active Development** | X2/X3 ongoing | Stagnant | No standard body | Rev C (2021) | Siemens-driven | Active (open source) | Active (proprietary) | Stagnant | Dialect-fragmented |

---

## 4. Modern Approaches

Beyond the established formats analyzed above, several modern initiatives are exploring alternative representations that address subsets of the identified limitations.

### 4.1 JSON/YAML-Based Formats

#### Circuit JSON (tscircuit)

Circuit JSON is an open-source JSON-based format developed as part of the tscircuit project. It represents electronic circuits as structured JSON objects with explicit component types, pin definitions, connectivity (nets), and physical placement data. The format prioritizes web compatibility, programmatic generation, and integration with modern software development toolchains (TypeScript, React-based EDA).

**Relevance:** Circuit JSON demonstrates that modern serialization formats (JSON) can represent electronic designs with richer structure than legacy formats. Its typed component model and explicit pin-to-net mapping provide a template for semantic-aware design representation. However, Circuit JSON is currently focused on the tscircuit ecosystem and lacks manufacturing output coverage, constraint encoding, and broad industry adoption.

#### EasyEDA Format

EasyEDA (JLCPCB/LCSC ecosystem) uses a JSON-based internal format for its web-based EDA tool. The format stores schematic and PCB data as JSON documents with component instances, wire segments, copper geometry, and layer definitions. EasyEDA's tight integration with JLCPCB's manufacturing services demonstrates a vertically-integrated design-to-manufacturing data flow.

**Relevance:** EasyEDA's approach shows the viability of JSON for PCB design storage and the value of design-to-manufacturing data continuity. However, the format is tightly coupled to the EasyEDA/JLCPCB ecosystem, lacks formal specification, and does not address AI/ML interoperability.

### 4.2 Graph-Based Representations

#### CktGNN and Graph Neural Network Approaches

Academic research (e.g., CktGNN from various university research groups) has explored representing electronic circuits as graphs for machine learning, where components are nodes and connections are edges. These graph representations enable:

- **Graph neural networks (GNNs)** for circuit classification, performance prediction, and topology synthesis.
- **Graph isomorphism** for subcircuit recognition and design pattern matching.
- **Reinforcement learning** over graph-structured action spaces for automated topology exploration.

**Relevance:** Graph-based circuit representations are the natural data structure for ML-based EDA. However, current graph representations are typically derived from SPICE netlists or schematics and do not encode physical layout, manufacturing constraints, or design intent. They represent circuit topology but not the full design space. An ideal format would natively support efficient graph extraction while also carrying the geometric, manufacturing, and semantic data that graph-only representations discard.

### 4.3 Container Format Patterns

#### EPUB and OOXML as Architectural Precedents

The document publishing world solved a structurally similar problem: representing complex, multi-layer, multi-media documents in a single, open, machine-readable package. Two container format architectures are instructive:

- **EPUB**: A ZIP archive containing XHTML content files, CSS stylesheets, images, metadata (OPF), navigation (NCX/nav), and a manifest. The container bundles multiple representations (text, visual, structural) with explicit relationships.
- **OOXML (Office Open XML)**: A ZIP archive containing XML parts for content, styles, relationships, and metadata. The `[Content_Types].xml` manifest and relationship parts (`_rels/*.rels`) establish a discoverable, typed part system.

**Relevance:** Both formats demonstrate how a ZIP-based container with a manifest, typed parts, and explicit relationships can package complex, multi-representation data in a format that is both machine-parseable and open-standard. The ODB++ directory-in-archive approach is a precedent within electronics, but lacks the formal manifest and relationship typing of EPUB/OOXML. An electronics design format could adopt the container pattern to bundle schematic data, PCB layout, manufacturing outputs, constraint definitions, simulation parameters, and design intent metadata in a single, self-describing package.

### 4.4 Semantic Web and Ontology Approaches

Emerging research explores using RDF (Resource Description Framework) and ontologies to represent electronic design knowledge. By defining component types, connection patterns, design rules, and manufacturing constraints as formal ontologies, designs could be reasoned over by knowledge-graph engines and AI systems. While no production format has adopted this approach, the conceptual framework informs how design intent and domain knowledge might be formally encoded.

---

## 5. Gap Analysis

No existing format adequately supports AI-driven electronics design interchange. This section identifies the specific structural gaps that collectively prevent any current format from serving as an AI-native design representation.

### 5.1 Design Intent vs. Implementation Mismatch

Every existing format captures either design specification (schematic/netlist) or physical implementation (layout/manufacturing output), but none captures the **mapping between intent and implementation** -- the reasoning that transforms requirements into design decisions.

- **What existing formats store**: "R1 is 10 kohms on net VCC_SENSE between U1 pin 3 and the ADC input, placed at coordinates (45.2, 23.1) mm."
- **What they do not store**: "R1 forms the upper element of a voltage divider that scales a 12V rail to the ADC's 3.3V reference range, selected to minimize current draw while maintaining noise immunity, with a 1% tolerance to achieve 0.5% system accuracy. The placement is constrained by the ADC's input trace length limit of 15mm for signal integrity."

This gap means that an AI system examining any existing format can observe what was done but not why, making it impossible to evaluate, optimize, or modify the design intelligently without external context.

### 5.2 Missing Semantic Structure

Current formats lack structured, machine-queryable semantic encoding at multiple levels:

- **Functional hierarchy**: No format encodes that a group of components constitutes a "3.3V buck converter" or a "differential USB receiver." Component grouping is implicit (inferred from connectivity) rather than explicit and labeled.
- **Performance specifications**: Target bandwidth, noise floor, power efficiency, thermal limits, and other specifications that define a functional block's requirements are not part of any format's data model.
- **Design alternatives and trade-offs**: The options considered and rejected during design are not recorded. An AI system cannot learn from the design space exploration process.
- **Cross-domain constraints**: Interactions between electrical, thermal, mechanical, and manufacturing domains (e.g., "this trace must be wide for current capacity but narrow to fit between these pads") are not structurally encoded.

### 5.3 Determinism Issues

Non-deterministic formats undermine three key AI/ML requirements:

- **Training data consistency**: If the same design produces different file representations depending on the export tool, ML models cannot learn stable feature mappings. The representation becomes a confounding variable.
- **Diff-based learning**: AI systems that learn from design revisions (e.g., reinforcement learning from designer edits) require deterministic serialization to isolate meaningful changes from representational noise.
- **Verification**: If a format cannot guarantee that a parsed-then-serialized design produces an identical file, automated verification of AI-generated designs becomes unreliable.

No existing format guarantees a canonical, deterministic serialization where identical designs always produce bit-for-bit identical files.

### 5.4 Round-Trip Data Loss

The electronics design workflow involves multiple handoffs (schematic to layout, layout to manufacturing, manufacturing back to design for respins), and every handoff discards information:

- **Schematic to netlist**: Graphical organization, annotation, and documentation are lost.
- **Design to Gerber**: Net names, design rules, component associations, stackup parameters, and all design intent are lost.
- **Gerber to CAM**: Manufacturer interpretations, panelization decisions, and process adjustments create untracked modifications.
- **Manufacturing feedback to design**: DFM issues, yield data, and process recommendations are communicated informally (email, PDF markups) rather than through structured data channels.

An AI-native format must support **lossless round-trip** across the entire design-manufacturing-feedback cycle, so that every participant in the workflow can read, modify, and return the design without information loss.

### 5.5 Vendor Lock-In

The most design-intent-rich formats (Altium, OrCAD/Allegro) are proprietary and binary. This creates a paradox: the formats with the most valuable training data for AI/ML are the least accessible to AI/ML systems. The open formats (Gerber, SPICE) are accessible but semantically impoverished. This lock-in prevents:

- Construction of large, diverse, high-quality ML training datasets.
- Tool-agnostic AI design assistants that work across EDA ecosystems.
- Open research into AI-driven electronics design.

### 5.6 Fragmented Constraint Encoding

Design constraints -- the rules and requirements that govern a valid design -- are encoded inconsistently or not at all across formats:

| Constraint Type | Where Encoded | Format Support |
|---|---|---|
| Electrical clearance | EDA tool design rules | Altium (binary), KiCad (.kicad_dru) |
| Impedance targets | Stackup calculator / notes | IPC-2581 (partial), ODB++ (partial) |
| Thermal limits | Simulation setup | Not in any layout format |
| Manufacturing capabilities | Separate spec sheet | IPC-2581 (partial, Rev C) |
| Signal integrity | SI tool configuration | Not in any interchange format |
| Component derating | Engineering spec | Not in any format |
| Mechanical envelope | MCAD exchange (STEP) | Not in any EDA format |
| EMC requirements | Test spec / standard ref | Not in any format |

No format provides a unified constraint model. This fragmentation means an AI system cannot access the complete set of design requirements from any single source.

### 5.7 Inconsistent Abstraction Levels

Existing formats operate at fixed abstraction levels that do not map to how AI systems or human designers think about electronics:

- **Too low (Gerber, Excellon)**: Raw geometry with no semantic context. An AI sees copper shapes, not circuits.
- **Too specific (SPICE)**: Circuit-level detail without physical implementation context. An AI sees components and connections, not boards and assemblies.
- **Too monolithic (IPC-2581, ODB++)**: Comprehensive but flat data models that do not support hierarchical reasoning at multiple abstraction levels (system > subsystem > functional block > component > pin).
- **Too tool-coupled (KiCad, Altium)**: Full design data but inextricably tied to a specific tool's data model, UI paradigms, and operational assumptions.

An AI-native format needs to support **multi-level abstraction** -- allowing a system to reason about a design at the system architecture level, the functional block level, the component level, and the physical implementation level, with explicit traceability between levels.

---

## 6. Conclusion

This survey reveals a fundamental structural limitation in the electronics design format landscape: **no existing format was designed for bidirectional, semantic-rich, tool-independent, AI-accessible design interchange.**

The formats that achieve broad adoption (Gerber, Excellon, PnP) do so by reducing design data to the minimum needed for a specific manufacturing process step, discarding the design intelligence in the process. The formats that preserve richer design data (Altium, KiCad) tie that data to a specific tool's ecosystem. The formats designed for interchange (IPC-2581, ODB++, EDIF) address the manufacturing handoff or netlist transfer but do not capture the full design-intent-to-implementation chain. Simulation formats (SPICE) operate in a parallel domain disconnected from physical implementation.

### Requirements for an AI-Native Design Format

Based on this analysis, an ideal format for AI-driven electronics design interchange (the IEDF) would need to provide:

1. **Semantic design intent encoding**: Structured representation of why design decisions were made, not just what they are. Functional block identification, performance specifications, constraint rationale, and design trade-off documentation as first-class data elements.

2. **Multi-level abstraction with traceability**: Support for system, subsystem, functional block, component, and physical implementation views with explicit bidirectional references between abstraction levels.

3. **Deterministic canonical serialization**: A well-defined canonical form that guarantees identical designs produce identical byte-level output, enabling reliable diff, hash, and verification operations.

4. **Lossless round-trip fidelity**: Full read-write-read cycle without information loss across the design-manufacturing-feedback pipeline, including constraint preservation, metadata retention, and annotation round-tripping.

5. **Tool-independent open specification**: A format governed by an open standards process, with no vendor lock-in, no proprietary dependencies, and freely available specification and reference implementations.

6. **Unified constraint model**: A single structured system for encoding all constraint types (electrical, thermal, mechanical, manufacturing, signal integrity, EMC) with explicit priority, scope, and rationale annotations.

7. **Machine-first, human-readable design**: Optimized for programmatic parsing and generation (JSON/S-expression structure, formal schema, typed fields) while maintaining text-based readability for human inspection and debugging.

8. **Graph-native connectivity**: Design connectivity represented as a first-class graph structure suitable for direct consumption by graph neural networks and graph-based algorithms, without requiring format-specific preprocessing.

9. **Container architecture**: A self-describing package format (ZIP-based with manifest) that bundles multiple representations (schematic, layout, simulation, manufacturing output, design history) with explicit typed relationships between parts.

10. **Version history and provenance**: Built-in support for recording design evolution, authorship, tool provenance, and decision history, enabling ML training on design trajectories rather than static snapshots.

These requirements define the design space for the IEDF specification. No single existing format satisfies more than three or four of these requirements. The IEDF aims to address all ten, creating the foundation for a new generation of AI-augmented electronics design workflows.

---

*This document was prepared as part of the IEDF (Intelligent Electronics Design Format) research phase. It establishes the technical baseline for the format specification work that follows.*
