## Development History

<a href="https://next.ossinsight.io/widgets/official/compose-recent-active-contributors?repo_id=1224446727&limit=30" target="_blank" style="display: block" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://next.ossinsight.io/widgets/official/compose-recent-active-contributors/thumbnail.png?repo_id=1224446727&limit=30&image_size=auto&color_scheme=dark" width="655" height="auto">
    <img alt="Active Contributors of inzexg-coder/Amenodes - Last 28 days" src="https://next.ossinsight.io/widgets/official/compose-recent-active-contributors/thumbnail.png?repo_id=1224446727&limit=30&image_size=auto&color_scheme=light" width="655" height="auto">
  </picture>
</a>

---

### Project Inception (MVP)

The first working version of Amenodes was implemented as a Minimum Viable Product (MVP), establishing the foundation for visual computational graph design. This version included:

- Basic viewport with panning (right-mouse drag) and zooming (mouse wheel)
- Core node types: Number, Group, Output
- Simple connection mechanism and array-based data flow
- Manual graph recalculation

Key limitation: No type system existed, allowing invalid connections (e.g., Output → Number), and no Undo/Redo history was available.

---

# 1.0.0 (Stable Release)

Key features:

- Computational nodes: Uncertainty (three formula types) and Map (two operation modes)
- Full Undo/Redo history with up to 50 steps
- Auto-save to localStorage and manual export/import in .amnk (JSON) format
- Port context menu for quick node creation and connection
- Greek letter and mathematical symbol support using $name syntax
- Basic optimizations: virtualization, design quality slider, node height caching

---

### 1.1.0-rc1-TYP (Type System Release Candidate)

A release candidate focused on graph integrity control and internal typing.

Key changes:

- Implemented a full type system (core/DataType.js) defining six data types (NUM, ARRAY, AUTO, UNCERT, LIST, WLIST) and connection rules
- Enhanced connection validation – semantically invalid links (e.g., Output → Uncertainty) are now blocked with clear user messages
- Added performance profiler – the "Optimization Impact" test in the optimizations panel measures real FPS gain per method
- Fixed Map node mode switching: connections using the blue port are now automatically removed when switching away from separate mode
- Optimized edge rendering using pointer-events: visibleStroke

---

### 1.1.0-rc2-CONST (Constant Node)

First implementation of ConstantNode with major bugs.

What was added:

- New node type "constant" with visual value display
- createConstantAt() factory method
- Initial Graph.js integration

Known bugs:

- Pressing Enter instead of OK created node with value 0
- Constant values did not propagate to Output nodes
- Edge flickering after constant creation
- Missing ConstantNode imports in Graph.js and DomRenderer.js
- No getSourceValue() handling for ConstantNode

---

### 1.1.0-rc3-MODAL (Native Modal Replacement)

Replaced browser native alert/confirm/prompt with custom modal windows.

What was changed:

- Created CustomModal.js with CSS styling
- Replaced all window.alert, window.confirm, window.prompt calls
- Added backdrop blur and animations
- Consistent dark theme matching application

Fixed in this RC:

- Browser native dialogs removed
- Modal styling unified across all notifications
- Enter key support in prompt dialogs

Still broken:

- Constant node Enter key bug remained (modal worked but value still lost)
- Constant node value propagation incomplete

---

# 1.1.1-CONST (Stable Constant Node Release)

Fully stable release with all constant node bugs fixed.

Fixes:

- Fixed double-resolution bug in CustomModal.prompt() - added resolved flag and preventDefault
- Enter key now creates constant with correct value (same as OK button)
- Added ConstantNode to Graph.js: getSourceValue(), loadFrom(), getNodeType()
- Added ConstantNode import to DomRenderer.js
- Added reevaluateAll() and updateAllOutputs() after constant creation
- Constant values now correctly propagate to Output and Calc nodes
- Added inline value editing by clicking on constant display
- Fixed edge flickering after node creation
- Save/load now preserves constant values correctly
- Undo/Redo works with constant nodes

---

### 1.1.1-rc1-I18N (Internationalization Release Candidate)

A release candidate focused on multi-language support, adding English and Russian translations with dynamic UI updates.

New Features:
- Full language management system with translation subscription pattern
- Two languages: English (default) and Russian
- Automatic browser language detection on first visit
- User language preference saved to localStorage
- Dynamic UI updates without page reload

Modal Dialog Fixes:
- Fixed button callbacks not closing modal windows
- Added proper close() calls before resolving promises
- Prevented event bubbling on button clicks
- Overlay click now triggers default button callback

Bug Fixed in this RC:
- Optimization panel showing raw translation keys instead of actual text
- Node titles not updating when language changes
- Modal dialog buttons not closing the window
- Context menu items remaining in old language after switch
- Group node "Add value" button text not translating
- Map node mode buttons (Passthrough/Separate output) not translating

---

# 1.1.2-INTERVAL (Confidence Interval Node & Critical Bug Fixes)

New node type that multiplies uncertainty by a number:
- Takes exactly 2 inputs: uncertainty (CalcNode) + number (Number/Constant/Group)
- Calculates: uncertainty × number
- Supports arrays (broadcasting)
- Available in context menu under "Uncertainties"

Bug Fixes:

**Edge Rendering**
- Fixed edges disappearing after connection
- Added proper SVG cleanup before re-render

**Constant Node**
- Removed ability to edit values after creation
- Value now set only at creation time

**Context Menu Positioning**
- Fixed new nodes spawning far away from source
- Added viewport offset and zoom calculation

**Module Import**
- Removed incorrect EdgeRenderer import from ContextMenu.js

**Graph Validation**
- Added max 2 inputs check for Confidence Interval node
- Shows error message when trying to connect third input

---

# 1.2.0 (Stable Release)

A major release focused on user interface modernization, full internationalization, and secure CI/CD infrastructure.

### New Features

**Unified Node Menu**
- Replaced individual toolbar buttons with a single **«+»** button
- Opens a modal menu with searchable node cards
- Each node card displays: name, description, author, GitHub link, and FontAwesome icon
- Node metadata is stored directly in each node file and loaded dynamically
- Search functionality filters nodes by name, description, and author

**Complete Internationalization (i18n)**
- Full English language support added (previously partial)
- Language switcher button in toolbar with dropdown menu
- All UI elements, node descriptions, and tooltips are fully translated
- Language preference persists across sessions

**FontAwesome Icons**
- Replaced all emoji icons with professional FontAwesome icons
- Improved visual consistency across the interface

### UI/UX Improvements

- Redesigned toolbar layout – only essential controls remain
- Node menu with smooth animations and responsive design
- Improved dark theme consistency across all components
- Better visual feedback for node selection and hover states

### CI/CD Security (Infrastructure)

**Two-Repository Architecture**
- Main repository (`Amenodes`) – public, contains only source code and a lightweight trigger workflow
- CI repository (`amenodes-ci`) – private, contains full deployment logic and all secrets
- This separation prevents unauthorized workflow modifications

**Automated Pull Request Comments**
- Every PR receives a detailed comment with:
  - Preview URL
  - Deployment status (JS syntax, HTML validation)
  - File change statistics (new, modified, deleted files)
  - Lines added/deleted count
  - Author and commit information
  - Review checklist and red flags

**Safe Production Deployment**
- Removed `--delete` flag from production deployment
- Production deploy now only adds/updates files, never deletes existing ones
- Manual cleanup mode available via `workflow_dispatch` with explicit `cleanup: true`

**Protection Against Accidental Deletion**
- Excluded sensitive paths: `.git`, `.github`, `preview`, `backups`, `index`, `index.html`
- Production deploy preserves all existing files on server

**CI Repository Security**
- Private repository with restricted access
- All secrets (SFTP credentials, tokens) stored only in CI repository
- Branch protection rules enforce linear history and block force pushes

### Performance Optimizations

- Added `contain: layout` CSS containment for better render performance
- Improved virtualization for large graphs (50+ nodes)
- Design quality slider now affects node menu and optimization panels

### Bug Fixes

- Fixed lftp exclude syntax errors (`--exclude 'pattern'` instead of `--exclude='pattern'`)
- Fixed YAML parsing issues in GitHub Actions workflows
- Resolved repository_dispatch connection issues between main and CI repositories
- Fixed preview deployment path generation for branch names with special characters

### Documentation

- Updated all documentation to reflect new UI and workflow
- Added detailed CI/CD setup guide
- Documented two-repository security architecture
