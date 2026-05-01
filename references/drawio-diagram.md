# Draw.io Diagram Generation Guide

> This reference supplements `executor-base.md` for pages whose `render_engine` is `drawio` in `charts_index.json`. Data charts (bar / line / pie / radar / scatter / area / heatmap / treemap / funnel / gauge / progress / KPI / waterfall / pareto / bullet / dumbbell / box plot / donut / stacked) remain SVG.

---

## 1. When to Use Draw.io

The Executor checks `charts_index.json` for each chart's `render_engine` field:

| `render_engine` | Action |
|-----------------|--------|
| `svg` (or absent) | Generate raw SVG as before — no change |
| `drawio` | Generate `.drawio` XML, export to PNG, copy PNG to `svg_output/` |

**Diagram types routed to drawio** (structural / relational / flow diagrams):

`process_flow`, `org_chart`, `layered_architecture`, `module_composition`, `pipeline_with_stages`, `client_server_flow`, `cycle_diagram`, `fishbone_diagram`, `hub_spoke`, `mind_map`, `snake_flow`, `flywheel_diagram`, `venn_diagram`, `concentric_circles`, `isometric_stairs`, `okr_tree`, `matrix_2x2`, `swot_analysis`, `porter_five_forces`, `pest_analysis`, `value_chain`, `bcg_matrix`, `ansoff_matrix`, `journey_map`

---

## 2. Prerequisites

Before the first drawio page, verify the CLI is available:

```bash
# Windows
"C:\Program Files\draw.io\draw.io.exe" --version

# macOS
draw.io --version

# Linux
draw.io --version
```

If missing, emit a warning and fall back to SVG generation for diagram pages.

---

## 3. Draw.io XML Structure

### File skeleton

```xml
<?xml version="1.0" encoding="UTF-8"?>
<mxfile host="drawio" version="26.0.0">
  <diagram name="Page-1">
    <mxGraphModel>
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <!-- shapes start at id="2" -->
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

**Rules:**
- `id="0"` and `id="1"` are required root cells
- User shapes start at `id="2"` and increment sequentially
- All shapes have `parent="1"` (unless inside a container)
- All text uses `html=1` in style
- Multi-line text: use `&#xa;` for line breaks in `value` attributes
- Never use `--` inside XML comments
- Snap all coordinates to multiples of 10

### Shape types (vertex)

| Style keyword | Use for |
|--------------|---------|
| `rounded=0` | plain rectangle |
| `rounded=1` | rounded rectangle — services, modules, process steps |
| `ellipse;` | circles/ovals — start/end states, databases |
| `rhombus;` | diamond — decision points |
| `shape=cylinder3;` | cylinder — databases |
| `swimlane;` | group/container with title bar |
| `shape=parallelogram;` | I/O, data flow |

### Required vertex properties

```xml
<mxCell id="2" value="Label" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1">
  <mxGeometry x="100" y="100" width="160" height="60" as="geometry" />
</mxCell>
```

### Connector (edge)

**CRITICAL:** Every edge must contain a `<mxGeometry relative="1" as="geometry" />` child.

```xml
<mxCell id="10" value="" style="edgeStyle=orthogonalEdgeStyle;rounded=1;orthogonalLoop=1;jettySize=auto;html=1;" edge="1" parent="1" source="2" target="3">
  <mxGeometry relative="1" as="geometry" />
</mxCell>
```

**Edge rules:**
- Always include `rounded=1;orthogonalLoop=1;jettySize=auto` for clean routing
- Pin `exitX/exitY/entryX/entryY` when a node has 2+ connections
- Add `<Array as="points">` waypoints when edges must detour
- Label edges for decision branches: `value="Yes"` / `value="No"`
- Leave room for arrowheads: final segment >= 20px

### Containers

```xml
<!-- Swimlane container -->
<mxCell id="svc1" value="Service Layer" style="swimlane;startSize=30;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1">
  <mxGeometry x="100" y="100" width="300" height="200" as="geometry"/>
</mxCell>
<!-- Child — coordinates relative to parent -->
<mxCell id="api1" value="REST API" style="rounded=1;whiteSpace=wrap;html=1;" vertex="1" parent="svc1">
  <mxGeometry x="20" y="40" width="120" height="60" as="geometry"/>
</mxCell>
```

---

## 4. Color Integration with spec_lock

Drawio diagrams MUST use the project's color scheme from `spec_lock.md`. Map project colors to drawio fill/stroke attributes:

| spec_lock role | drawio attribute |
|---------------|-----------------|
| Primary color | `fillColor` for main shapes, `strokeColor` for borders |
| Secondary color | `fillColor` for secondary shapes |
| Accent color | `fillColor` for highlights, emphasis shapes |
| Background | Page background rect (if needed) |
| Text primary | `fontColor=#XXXXXX` |
| Text secondary | `fontColor=#XXXXXX` on secondary labels |

**Color palette fallback** (when spec_lock colors don't map well to diagram shapes):

| Semantic | fillColor | strokeColor |
|----------|-----------|-------------|
| Success / Start / End | `#d5e8d4` | `#82b366` |
| Process / Service | `#dae8fc` | `#6c8ebf` |
| Decision / Queue | `#fff2cc` | `#d6b656` |
| I/O / Gateway | `#ffe6cc` | `#d79b00` |
| Error / Alert | `#f8cecc` | `#b85450` |
| External / Neutral | `#f5f5f5` | `#666666` |
| Security / Auth | `#e1d5e7` | `#9673a6` |

---

## 5. Layout Guidelines

**Spacing scales with complexity:**

| Nodes | Horizontal gap | Vertical gap |
|-------|---------------|--------------|
| <=5 | 200px | 150px |
| 6-10 | 280px | 200px |
| >10 | 350px | 250px |

**Routing corridors:** leave ~80px between rows/columns for edge routing.

**General rules:**
- Plan a grid before assigning coordinates
- Group related nodes in the same band
- Place hub nodes centrally
- Center-align children under parents
- Use `swimlane` for logical grouping

---

## 6. Export to PNG

After generating the `.drawio` XML, export to PNG and place in `svg_output/`:

```bash
# Windows
"C:\Program Files\draw.io\draw.io.exe" -x -f png -e -s 2 -b 10 -o <project_path>/svg_output/<NN>_<page_name>.drawio.png <project_path>/svg_output/<NN>_<page_name>.drawio

# macOS
draw.io -x -f png -e -s 2 -b 10 -o <project_path>/svg_output/<NN>_<page_name>.drawio.png <project_path>/svg_output/<NN>_<page_name>.drawio

# Linux
xvfb-run -a draw.io -x -f png -e -s 2 -b 10 -o <project_path>/svg_output/<NN>_<page_name>.drawio.png <project_path>/svg_output/<NN>_<page_name>.drawio
```

**Export rules:**
- Use `-s 2` for 2x scale (high quality)
- Use `-b 10` for border padding
- Use `-e` to embed diagram XML (remains editable)
- Output filename: `<NN>_<page_name>.drawio.png` (double extension signals embedded XML)
- The `.drawio` source file stays in `svg_output/` for later editing

**After export, verify:**
```bash
ls -la <project_path>/svg_output/<NN>_<page_name>.drawio.png
```

---

## 7. Diagram-Type Specific Presets

### Flowchart / Process Flow

| Element | Style |
|---------|-------|
| Start/End | `ellipse;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#82b366;` |
| Process | `rounded=0;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;` |
| Decision | `rhombus;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#d6b656;` |
| I/O | `shape=parallelogram;perimeter=parallelogramPerimeter;whiteSpace=wrap;html=1;fillColor=#ffe6cc;strokeColor=#d79b00;` |
| Layout | TB, 200px vertical gap |

### Organization Chart

| Element | Style |
|---------|-------|
| Node | `rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;` |
| Layout | TB, hierarchical tree |

### Architecture Diagram

| Element | Style |
|---------|-------|
| Layer | `swimlane;startSize=30;` |
| Service | `rounded=1;whiteSpace=wrap;html=1;` + tier color |
| Database | `shape=cylinder3;whiteSpace=wrap;html=1;` |
| External | `rounded=1;dashed=1;fillColor=#f5f5f5;strokeColor=#666666;` |
| Layout | TB or LR by tier count |

### State Diagram

| Element | Style |
|---------|-------|
| State | `ellipse;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;` |
| Initial/Final | `ellipse;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#82b366;` |
| Transition | Edge with label |
| Layout | LR or TB |

### Mind Map

| Element | Style |
|---------|-------|
| Root | `rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;fontStyle=1;` |
| Branch | `rounded=1;whiteSpace=wrap;html=1;` + branch-specific color |
| Layout | Radial or tree |

### Cycle Diagram

| Element | Style |
|---------|-------|
| Stage | `rounded=1;whiteSpace=wrap;html=1;` + stage color |
| Arrow | Curved edge connecting stages in a loop |
| Layout | Circular arrangement |

### Fishbone Diagram

| Element | Style |
|---------|-------|
| Problem | `rounded=1;whiteSpace=wrap;html=1;fillColor=#f8cecc;strokeColor=#b85450;` |
| Category | `rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;` |
| Cause | `rounded=0;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#666666;` |
| Layout | Horizontal spine with diagonal branches |

---

## 8. Quality Check for Drawio Pages

After generating all drawio pages, verify:

1. **Export success**: all `.drawio` files exported to `.drawio.png`
2. **File presence**: all PNGs exist in `svg_output/`
3. **File size**: PNGs are > 1KB (not empty)
4. **Naming**: follows `<NN>_<page_name>.drawio.png` convention

```bash
# Verify all drawio exports
for f in <project_path>/svg_output/*.drawio; do
  png="${f}.png"
  if [ ! -f "$png" ] || [ $(stat -c%s "$png" 2>/dev/null || stat -f%z "$png" 2>/dev/null) -lt 1024 ]; then
    echo "MISSING or EMPTY: $png"
  fi
done
```

---

## 9. Integration with Post-processing Pipeline

Drawio-generated PNGs in `svg_output/` are handled by the existing pipeline:

1. `finalize_svg.py` — copies `svg_output/` to `svg_final/`; PNG files pass through unchanged
2. `svg_to_pptx.py` — detects `.drawio.png` files and embeds them as images on slides

No changes needed to the post-processing scripts. The PNGs are treated as regular image files.

**Speaker notes** — drawio pages get speaker notes the same way as SVG pages. Write notes to `notes/total.md` with matching page numbers.
