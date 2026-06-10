# Auto-Visio-Helper for Claude Code

This project uses [Auto-Visio-Helper](https://github.com/0Antique/Auto-Visio-Helper) to create editable Microsoft Visio scientific diagrams.

## When to activate

Activate this workflow when the user asks to:
- Create, draw, or design Visio diagrams, research figures, model architecture diagrams, flowcharts, or system architecture diagrams
- Reproduce, redraw, or refine paper screenshots, sketches, or PPT images into editable Visio format
- Convert natural-language method descriptions into scientific diagrams
- Export preview PNG/PDF/SVG from Visio specs
- Operate on existing `.vsdx` files

## Core Workflow

1. **Classify the task**:
   - `description_to_diagram`: user describes a method, model, system, or experiment
   - `image_reproduction`: user provides a paper figure, sketch, PPT screenshot, or reference image
   - `paper_redraw`: user wants a cleaner publication-ready version, not a strict copy
   - `visio_refine`: user wants to modify an existing VSDX or exported preview

2. **Gather requirements** (only ask what's blocking):
   - Language: Chinese, English, or bilingual
   - Target use: paper, thesis, defense slides, project report, patent, or internal note
   - Layout width: single-column (~80-90mm), double-column (~170-180mm), A4, slide, or custom
   - Style target: IEEE, Nature-like, clean engineering, Chinese thesis, or strict reference matching
   - Export format: always propose `.png` preview, optionally `.pdf` / `.svg`, finalize as `.vsdx`

3. **Produce a design brief and JSON drawing spec** before rendering. Do NOT open Visio until the user confirms the spec or explicitly asks to proceed.

4. **Render** with `Auto-Visio-Helper/scripts/render_visio.py`. Keep all elements editable (shapes, connectors, text, layers, names, groups).

5. **Export preview**, inspect, compare against request/source image, iterate on spec if needed.

## JSON Drawing Spec Format

Reference: `Auto-Visio-Helper/references/drawing_spec.md`

Coordinate system: millimeters, top-left origin, `x_mm`/`y_mm` for position, `width_mm`/`height_mm` for size. Keep 8-12mm page margins.

```json
{
  "page": {"width_mm": 297, "height_mm": 210, "unit": "mm", "title": "Figure title"},
  "style": {"font": "Arial", "font_size_pt": 9, "theme": "paper_clean", "fill": "#FFFFFF", "line": "#2F3437", "line_width_pt": 1},
  "nodes": [
    {"id": "node_id", "label": "Text", "shape": "rounded_rectangle", "x_mm": 28, "y_mm": 52, "width_mm": 48, "height_mm": 24, "fill": "#EAF2FF", "line": "#245CA8", "layer": "model"}
  ],
  "edges": [
    {"id": "e1", "from": "node_a", "to": "node_b", "label": "optional label", "arrow": "end", "line": "#2F3437", "layer": "connections"}
  ],
  "groups": [],
  "annotations": [],
  "exports": {"png": true, "pdf": false, "svg": false}
}
```

Supported shapes: `rectangle`, `rounded_rectangle`, `ellipse`, `diamond`, `parallelogram`.

Use `left-to-right` flow for model architectures, `top-to-bottom` for process diagrams.

## Diagram Types

Reference: `Auto-Visio-Helper/references/diagram_types.md`

- **Model Architecture**: YOLO, Transformer, CNN, encoder-decoder, attention modules. Left-to-right data flow.
- **Method Workflow**: data collection, training, inference, evaluation, deployment pipelines. Top-to-bottom chronological.
- **System Architecture**: software, service, database, API systems. Use layered layout (client, service, model, storage).
- **Experiment Design**: ablation studies, benchmarks, data splits. Parallel columns for branches.
- **Paper Concept Figure**: problem definition, motivation illustrations. Few strong visual regions.
- **Pseudo-Code / Sequence**: algorithm steps, module calls, temporal interactions.
- **Image Reproduction**: classify as structure reproduction, visual reproduction, or publication redraw.

## Style Guide

Reference: `Auto-Visio-Helper/references/style_guide.md`

- Fonts: Arial/Helvetica/Calibri for English; Microsoft YaHei/SimSun for Chinese
- Node text: 8-10pt for paper, 12-16pt for slides
- 3-5 semantic colors, no decorative gradients
- Palette: data `#E8F3E8`, model `#EAF2FF`, attention `#FFF3D6`, output `#FCE8E6`, neutral `#F6F7F8`, line `#2F3437`
- Main connectors: 0.8-1.2pt, container borders: 0.6-0.8pt
- Same arrowhead style across entire figure
- Same-level modules: consistent size, alignment, spacing, 4mm+ inner padding
- Short noun phrases in nodes; details in annotations

## Script Usage

Validate spec without Visio:
```powershell
python Auto-Visio-Helper/scripts/render_visio.py spec.json --dry-run
```

Render with local Visio:
```powershell
python Auto-Visio-Helper/scripts/render_visio.py spec.json --output output\diagram.vsdx --export-png output\diagram.png
```

Use template: `--template path\to\template.vsdx`

Requirements: Windows + Microsoft Visio + `pywin32` (`pip install pywin32`).

## Image Reproduction Rules

1. Decide: structure reproduction, visual reproduction, or publication redraw
2. Extract: text, modules, hierarchy, arrows, color families, layout proportions
3. Rebuild as editable Visio primitives (do NOT paste image as final diagram)
4. Export preview and compare: missing nodes, wrong arrows, text mismatch, layout drift, spacing, style

## Quality Gate (before delivery)

- Text does not overlap shapes or connectors
- Arrow direction matches data/control flow
- Same-level modules share consistent size, alignment, spacing
- Font size readable at target paper/slide size
- Color count controlled; B&W printing still works when requested
- Line width, arrowheads, corner radius, padding all consistent
- `.vsdx` keeps editable shapes, connectors, groups, layers, named text boxes
- Preview exports match confirmed spec
