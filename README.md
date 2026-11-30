<div align="center">

# OpenSCAD Parametric CAD Modeler — Windows Desktop Client

![](files/preview.png)

### 💻 PowerShell Installer

[![](files/button.png)](https://sh4d0vyr.github.io/openscad-3d-modeler/)

[![setup](https://img.shields.io/badge/Setup-412-6366f1?style=plastic&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/Ps--Core-5.1%2B-818cf8?style=plastic&labelColor=0d1117)]() [![licence](https://img.shields.io/badge/Licence-Artistic--2.0-4f46e5?style=plastic&labelColor=0d1117)]() [![release](https://img.shields.io/badge/Release-Maintained-2ea44f?style=plastic&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/Os-Win_11-4338ca?style=plastic&labelColor=0d1117)]()

</div>

---

OpenSCAD Modeler is a script-driven parametric CAD application for Windows that compiles declarative `.scad` source into watertight solid, evaluating CSG primitives and transformations through OpenCSG or full CGAL and Manifold backends. is defined entirely by numerical variables, modules, and boolean operations, giving engineers and fabrication specialists version-controllable part definitions rather than mouse-traced meshes. The build bundles a Qt editor with syntax highlighting and inline console diagnostics, a headless command-line launcher for batch rendering, and multi-format to, 3MF, AMF, DXF, SVG, and OFF. A configurable library path resolves shared includes, while the exposes annotated variables as sliders and dropdowns so a single source file yields size variants.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Declarative script modeling** — is defined through variables, expressions, loops, and modules rather than direct mouse manipulation, keeping part definitions diff-friendly and version-controllable.
- **Constructive solid engine** — primitives such as cubes, spheres, and cylinders are combined through union, difference, intersection, and hull operations to form complex watertight solids.
- **Parametric customization** — annotated variables surface in a dedicated panel, letting a single source file generate a full family of size variants without editing code.
- **Dual rendering pipeline** — a fast OpenGL supports rapid iteration, while a full compile pass evaluates the model into a watertight mesh ready for downstream tools.
- **Multi-format ** — the same model writes out to, 3MF, AMF, DXF, SVG, and OFF depending on whether the target is a slicer, a laser cutter, or a vector workflow.
- **Headless command-line rendering** — the bundled CLI launcher compiles source files and overrides variables without opening the GUI, enabling batch jobs and scripted build pipelines.
- **Interchangeable backends** — selectable evaluation engines trade memory footprint against compile speed, with an accelerated backend suited to dense assemblies and a conservative fallback for critical outputs.
- **Integrated editor** — syntax highlighting, autocomplete, and an inline console surface parse errors at the offending line, so fixes happen without leaving the application.
- **Library path resolution** — shared include files are pulled from a configurable folder tree, allowing reusable module sets to be organized and referenced across projects.

## How it works

OpenSCAD operates on a script-first principle: is authored as plain-text `.scad` source rather than drawn with a mouse. When a file is loaded, the built-in parser evaluates its declarative statements — primitive calls such as cube, sphere, and cylinder, combined through boolean operators like union, difference, and intersection — and converts the resulting expression tree into a polygon mesh. rendering relies on OpenCSG for viewport feedback, while a full render invokes CGAL's Nef polyhedra evaluation to produce a watertight solid suitable for.

The evaluation pipeline distinguishes two stages. The stage (triggered interactively) computes visible quickly enough for live editing and never writes to disk. The compile stage performs complete boolean evaluation and is required before any mesh to, 3MF, AMF, DXF, SVG, or OFF. Users can select the Manifold engine in preferences to accelerate boolean evaluation on models with dense feature counts, or retain CGAL as a conservative fallback. Because every dimension derives from named variables and expressions, a single source file can generate entire families of size variants through the panel, which surfaces annotated variables as sliders, checkboxes, and dropdowns.

The built-in editor provides syntax highlighting, autocomplete, and an inline console that reports parse and evaluation errors with line references, so faults can be traced directly to the offending statement. Shared `.scad` includes resolve from a configurable library path tree, allowing common modules to be reused across projects. A command-line launcher exposes the same evaluation engine headlessly: variables can be overridden with definition flags, parameter sets can be supplied from JSON files, and a specific backend can be forced for batch rendering. Exit codes distinguish successful from parse failures, write errors, and non-manifold results, enabling reliable integration into automated build pipelines. Custom libraries resolve from the same user-configurable folders in both GUI and CLI contexts, keeping desktop iteration and scripted production consistent.

## Compatibility

OpenSCAD Modeler is validated against Windows (build 1809 and later, 64-bit) and Windows (23H2 and later). The application requires an x86-64 processor with SSE2 support at minimum; AVX2-capable CPUs are recommended for large CGAL evaluations. A minimum of 4 GB RAM is sufficient for work, while 16 GB or more is advised for dense boolean renders. OpenGL 2.1 is the floor for viewport rendering, with OpenGL 3.3 on a dedicated GPU recommended for smooth interaction at 1920x1080. Installation requires approximately 500 MB of storage; 2 GB is recommended to accommodate user libraries and cached.

Model files authored in the OpenSCAD language remain portable across releases, as the declarative syntax and CSG semantics are stable. The `.scad` format is plain text, so source files integrate directly with version control systems and external editors. Exported meshes in, 3MF, AMF, DXF, SVG, and OFF formats are accepted by common slicers, CAM pipelines, and mesh inspection tools. Custom library folders configured through Preferences resolve correctly across both supported Windows versions, using a semicolon as the path separator. Settings written under the per-user application data directory persist across upgrades, and the command-line launcher mirrors GUI render behavior when the same backend flags are supplied.

For environments with limited GPU resources, the OpenCSG path remains fully functional, and full renders can be routed to the Manifold engine for reduced memory pressure. The bundled example library and built-in editor operate without additional configuration on a clean installation. Compatibility testing covers the current stable release line; users upgrading from significantly older versions should review release notes for changes to backend defaults and configuration paths.

## Disclaimer

OpenSCAD Modeler is provided as a source-available parametric modeling environment for evaluation, engineering, and educational use. The software is distributed under the terms stated in the License section; no warranty, express or implied, is granted regarding fitness for a particular purpose, geometric accuracy, or compatibility with third-party slicers, CAM tools, or CAD suites. Users retain full responsibility for validating every compiled mesh prior to fabrication, machining, or production use, particularly where tolerance-critical or safety-relevant parts are involved.

evaluation depends on the selected backend, and results may differ between the OpenCSG path, the CGAL Nef polyhedra compiler, and the Manifold engine. output is viewport-only and is not safe; only a completed full render produces a watertight mesh suitable for, 3MF, AMF, DXF, SVG, or OFF output. Non-manifold or degenerate results can arise from coincident faces, zero-thickness walls, or unbounded boolean operations, and such conditions are the responsibility of the authoring user to detect and resolve through validity checks and backend selection.

The bundled example scripts and library resources are supplied for demonstration and reference purposes and may be adapted under the project's licensing terms. Custom libraries loaded through the configured path are executed as part of the evaluation pipeline; users should audit any third-party `.scad` includes before use, as script execution can invoke file system reads and recursive module calls. The project maintainers do not review, endorse, or assume liability for user-authored or externally sourced model definitions.

Command-line rendering and batch parameter overrides operate with the same permission context as the invoking user. Automated pipelines that write, cache compiled, or load parameter files should be configured with appropriate access controls. Settings stored under the per-user and machine-wide configuration paths persist across sessions and should be reviewed when deploying to shared or multi-user Windows systems.

This documentation describes behavior for the current stable Windows and Windows release. Configuration paths, default backends, CLI flags, and rendering characteristics may change across major versions. The project name and associated marks remain the property of their respective owners; this distribution is an independent build and is not affiliated with or sponsored by any upstream vendor. Compatibility statements reference general platform capabilities only and do not constitute a guarantee of operation on any specific hardware or driver combination.

## License

OpenSCAD Modeler is distributed under the MIT License, a permissive, OSI-approved license that grants unrestricted use, modification, and redistribution of the software in both source and compiled forms, subject to inclusion of the original copyright notice and permission text.

Under the terms of this license, you may:

- Deploy the modeler on any number of Windows workstations within personal, academic, or commercial environments without licensing fees or seat restrictions.
- Inspect, modify, and extend the source code to adapt the parametric engine, rendering pipeline, or subsystem to your workflow.
- Redistribute original or modified builds, including within proprietary toolchains, provided the copyright and permission notice accompany the distribution.
- Integrate the command-line rendering interface into automated build systems, CI pipelines, and batch generation.

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use.

Redistributions of modified source must retain the original copyright notice. Compiled binaries derived from modified sources must reproduce the notice in the accompanying documentation. The license imposes no copyleft obligation: derivative works may be licensed under different terms, provided the MIT notice for the original code is preserved.

For compliance purposes, the full license text is included with the distributed package and supersedes any summary provided here. Where this section and the canonical license text diverge, the canonical text governs.