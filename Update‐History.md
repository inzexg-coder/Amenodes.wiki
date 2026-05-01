## Development History

<a href="https://next.ossinsight.io/widgets/official/compose-recent-active-contributors?repo_id=1224446727&limit=30" target="_blank" style="display: block" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://next.ossinsight.io/widgets/official/compose-recent-active-contributors/thumbnail.png?repo_id=1224446727&limit=30&image_size=auto&color_scheme=dark" width="655" height="auto">
    <img alt="Active Contributors of inzexg-coder/Amenodes - Last 28 days" src="https://next.ossinsight.io/widgets/official/compose-recent-active-contributors/thumbnail.png?repo_id=1224446727&limit=30&image_size=auto&color_scheme=light" width="655" height="auto">
  </picture>
</a>

### Project Inception (MVP)

The first working version of Amenodes was implemented as a Minimum Viable Product (MVP), establishing the foundation for visual computational graph design. This version included:

- Basic viewport with panning (right‑mouse drag) and zooming (mouse wheel)
- Core node types: Number, Group, Output
- Simple connection mechanism and array‑based data flow
- Manual graph recalculation

**Key limitation**: No type system existed, allowing invalid connections (e.g., Output → Number), and no Undo/Redo history was available.

### 1.0.0 (Stable Release)

**Key features:**

- Computational nodes: Uncertainty (three formula types) and Map (two operation modes)
- Full Undo/Redo history with up to 50 steps
- Auto‑save to `localStorage` and manual export/import in `.amnk` (JSON) format
- Port context menu for quick node creation and connection
- Greek letter and mathematical symbol support using `$name` syntax
- Basic optimizations: virtualization, design quality slider, node height caching

### 1.1.0-rc1-TYP (Type System Release Candidate)

A release candidate focused on graph integrity control and internal typing.

**Key changes:**

- **Implemented a full type system** (`core/DataType.js`) defining six data types (`NUM`, `ARRAY`, `AUTO`, `UNCERT`, `LIST`, `WLIST`) and connection rules (see Section 12)
- **Enhanced connection validation** – semantically invalid links (e.g., Output → Uncertainty) are now blocked with clear user messages
- **Added performance profiler** – the "Optimization Impact" test in the optimizations panel measures real FPS gain per method
- Fixed Map node mode switching: connections using the blue port are now automatically removed when switching away from separate mode
- Optimized edge rendering using `pointer-events: visibleStroke`

### 1.1.0-TYP

Stable release of the type system.

**Fixes since 1.1.0-rc1-TYP:**
- Fixed UNCERT→NUM conversion errors
- Corrected WLIST connection validation rules  
- Improved error message clarity
- Profiler no longer causes micro-stutters
- Optimized edge rendering for low-end GPUs

**No breaking changes from 1.0.0.** All RC1 features included.