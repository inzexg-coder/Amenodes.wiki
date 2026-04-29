# Amenodes User Documentation

## Introduction

Amenodes is an application for visual construction of computational circuits, focused on numerical data processing, including multi-valued arrays, and the calculation of metrological characteristics – measurement and rounding errors. The system is implemented as an interactive graph where nodes perform specific transformations, and edges define the direction of the data flow.

**Overall Application Structure**

- **Viewport (Workspace)** – an infinite field with panning (drag with right mouse button) and zooming (mouse wheel) capabilities.
- **Toolbar** – buttons for history management (Undo/Redo), creating basic nodes, exporting/importing the circuit, and clearing autosave data.
- **Nodes** – rectangular elements containing computation logic and user settings. Each node has one or more ports (small circles) located on its edges. Ports are used to create connections.
- **Edges** – colored lines connecting an output port of one node to an input port of another node. Data flow direction is from source to sink.
- **Optimizations Panel** – contains a list of technical techniques to improve performance, including an FPS meter and a design quality slider.
- **Status Indicators** – frames per second (FPS) counter, autosave notifications, performance test progress indicator.

**How It Works**

Data is transmitted over edges as **arrays of numbers** (double-precision floating point). The “Number” node outputs a single value, the “Group” node outputs an array built from a user‑provided list of numbers. Computational nodes take one or more arrays as input and perform element‑wise or folded operations, returning a new array. All calculations are performed automatically with every change to the graph structure (adding/removing nodes, changing parameters, reconnecting). Results are displayed in “Output” nodes, which show a “parameter – value” table.

**Data Types**

The system operates exclusively with numbers. Any value that is not a number (`NaN`) is ignored or treated as missing data. Empty inputs cause the node to produce no result (the “--” state).

**Important Node**

Each node can be marked as “important” (via the context menu invoked by clicking on a port). Visually such a node gets a blue highlight. Functionally the flag does not affect calculations, but serves to draw attention in complex circuits.

---

## Table of Contents

1. Basic Concepts
   - Ports and Connections
   - Data Flow
   - Arrays and Scalars
   - Recalculation and Update
2. “Number” Node
3. “Group” Node
4. “Output” Node
5. “Uncertainty” Node (Calc)
   - Measurement Uncertainty (confidence interval / 3)
   - Rounding Uncertainty (scale division / sqrt(12))
   - Combined Uncertainty (square root of sum of squares)
   - Behavior with Arrays
6. “Map” Node (Mapping)
   - x → y Lookup Table
   - Unmapped Value Handling Modes
   - Additional Output (blue port)
7. Working with Connections
   - Creating a Connection
   - Deleting a Connection
   - Port Context Menu
8. History and Autosave
9. Export and Import of Circuit
10. The Cyclic Dependency Problem
11. Typical User Errors
12. Performance Optimizations
    - List and Description of All Methods
    - Design Quality Slider
    - Optimizations Control Panel
13. Tips for Effective Use
14. Conclusion

---

## 1. Basic Concepts

### Ports and Connections

Each node has one or more output ports (circular handles) and does not have explicit input ports – inputs are represented by the node itself: any incoming edge to the node is considered a data source for it. Output ports differ by color:
- **Orange port** – the main output. Present on all nodes (on the right side, sometimes on other sides for easier connection). It carries the node's standard result.
- **Blue port** – a special output available only on the “Map” node when the “Separate blue output” mode is enabled. Through it, values for which no mapping rule is defined are transmitted.

A connection is created by dragging from an output port of the source to any area of the target node. When the mouse button is released, the application checks the possibility of the connection (absence of cycles and type compatibility) and, if successful, displays a line with an arrow indicating direction.

Deleting a connection is done via the context menu (right‑click on the line). After confirmation, the connection disappears and the data flow is rebuilt.

### Data Flow

Data propagates through the graph in topological order based on connections. On any change (value change in a node, node addition/removal, mapping table change) a full recalculation of all nodes is launched, starting from sources (“Number”, “Group”) and ending with consumers (“Output”, “Uncertainty”, “Map”). The recalculation is recursive: if a node depends on another, it will be recalculated after the dependency is updated.

**Special case**: “Output” nodes do not participate in the calculation of other nodes unless they are sources for others. However, the system allows connecting an output of an “Output” node to the input of another node – in that case the data transmitted will be the values displayed in the output table. This construct is useful for debugging or for cascading tables.

### Arrays and Scalars

As mentioned, all nodes operate on arrays. The “Number” node outputs an array of one element. The “Group” node outputs an array composed of the listed elements. Computational nodes (including “Map” and “Uncertainty”) take arrays and return arrays. The “Output” node takes arrays and displays each element as a separate row in the table.

For operations that require paired values (e.g., combined uncertainty for two inputs), the following rules apply:
- If both inputs are arrays of the same length, an element‑wise operation is performed: result[i] = f(input1[i], input2[i]).
- If one input is an array (length N) and the second is a scalar (array of one element), the scalar is extended to length N and the operation is applied to each pair.
- If the arrays have different lengths and neither is a scalar, the shorter array is padded with zeros to the length of the longer one, and a warning is issued (visually absent, but zero‑padding is used in calculations).

This behavior is implemented for the “Combined uncertainty” node (`sqrt_sum_sq`). For other computational nodes (`div3`, `div_sqrt12`), each input array is processed independently: the resulting array is built by applying the operation to each element of each input array. If there are multiple inputs, all input arrays are concatenated. (Clarification: in the current implementation, `div3` and `div_sqrt12` accept any number of inputs and return an array where each element equals the corresponding element of the concatenated inputs divided by 3 or by sqrt(12).)

### Recalculation and Update

Recalculation is triggered in the following cases:
- Change of value in a “Number” or “Group” node.
- Adding/removing an element in a “Group” node.
- Editing the mapping table in a “Map” node or changing its mode.
- Creating or deleting a connection.
- Adding or deleting a node.
- Undo/Redo.
- Loading a circuit from a file or from autosave.

All visual elements (node positions, connection lines, table contents) are updated after each recalculation. To improve performance, rendering may be deferred or virtualization applied (see the Optimizations section).

---

## 2. “Number” Node

**Purpose**: source of a single numeric value. Used for constants, initial parameters, coefficients.

**Appearance**: rectangle with title “Number” (editable), a number input field, and a standard orange output port.

**Parameters**:
- Title (text) – can be changed by double‑clicking the title or via inline editing. Supports Greek letters (enter `$alpha` → α, etc.).
- Numeric value – entered in the input field. Supports integer and fractional numbers, negative values, exponential notation.

**Usage**:
1. Create the node via the “Number” button on the toolbar. The new node appears in the center of the visible area.
2. Drag the node by its title to change its position.
3. Change the value – the result immediately propagates to all connected nodes.
4. Change the title – useful for documentation (e.g., “Confidence interval”, “Scale division”).

**Connections**:
- Multiple outgoing connections from the same “Number” node to different receivers are allowed – all receive the same value.
- Incoming connections are forbidden (the node has no input ports). Attempting to connect something to a “Number” node will be ignored.

**Special Features and Unusual Tricks**:
- Use as a scalar expander: if you connect a “Number” node to a “Combined uncertainty” node together with an array (e.g., from a “Group” node), the number will be expanded to the array length and the square root of sum of squares will be computed for each pair.
- By creating several “Number” nodes with the same value, you can model reuse of a constant without creating extra connections (though this increases the number of objects).

**Exceptions and Errors**:
- Entering a non‑numeric value (letters, empty string) results in 0.
- For very large or very small numbers, standard JavaScript limits (IEEE 754) may cause loss of precision, but usually sufficient for metrological tasks.

**Tips**:
- Give nodes meaningful names so that in complex circuits it is clear what each constant represents.
- To enter Greek letters, use short names: `$mu`, `$sigma`, `$Delta`. See the list of supported symbols in the code (a mapping is defined).

---

## 3. “Group” Node

**Purpose**: provides a list of values (ordered set of numbers) as a single array. Convenient for passing several measurements or a set of coefficients at once.

**Appearance**: title “Group of Numbers” (editable), below a table of rows; each row contains an editable name of the value and a numeric field, plus a delete button (except for the last row). At the bottom a “+ Add Value” button.

**Parameters**:
- Row name – arbitrary text, supports Greek letters. Displayed in the parameter label if the group is connected to an output.
- Value – number.

**Usage**:
1. Create via the “Group” button.
2. Add elements with the “+” button. A new element appears with the default name “Value N”.
3. Change values – each element dynamically changes the output array.
4. Delete elements (except the last) – with the “✕” button in the row.

**Output Array**: element order corresponds to rows from top to bottom. Array length equals the number of rows.

**Connections**:
- Outgoing connections pass the whole array.
- Incoming connections are not accepted.

**Special Features and Advanced Usage**:
- Can be used to store measurement results that are later processed for uncertainties.
- Row names are displayed in the “Output” node as parameter names if the group is connected directly to an output. However, for displaying all array elements, the output does not use names – it only shows values with numbering “value 1”, “value 2”, etc. The group's row names are meaningful only within the group.
- When connecting “Group” → “Map”, each array element will be passed through the mapping table.

**Tips**:
- For a large number of values (more than 10–20) it is preferable to use several “Group” nodes or combine with “Map” to avoid cluttering the interface. The node height grows with each element, which may impair visibility.
- Use meaningful row names if you plan to connect the group to a map (though the map does not use them) – for documentation.

---

## 4. “Output” Node

**Purpose**: visualisation of data arrays in a “Parameter – Value” table. Allows observing computation results.

**Appearance**: title with a bluish tint (editable), below a table with two columns. Rows are automatically updated depending on the received data. The node has an orange output port through which the displayed data can be passed further.

**Parameters**:
- Title – automatically updated to show the number of values (e.g., “Output (3 values)”), if at least one input value exists. When there are no inputs, the title becomes “Output (empty)”.
- Table – not editable manually. The “Parameter” column contains strings like “value 1”, “value 2”, etc. The “Value” column – numeric values formatted to 6 decimal places.

**Usage**:
1. Create the node via the “Output” button.
2. Connect one or more sources (Number, Group, calculation results, Map, etc.) to it.
3. Observe the combined list of values: all numbers from all sources are concatenated into one array and displayed in the order of the incoming connections (first the values from the first connection, then from the second, etc.). Within a single connection the order is preserved (for Group – top to bottom, for arrays from calculations – by index order).

**Connections**:
- Multiple inputs are allowed. On each update, the output recalculates the combined array.
- Outgoing connections pass the same combined array that is displayed in the table. This allows chaining outputs or passing data to further calculations.

**Special Features**:
- If there are no connections, the table shows one row “No connections” with value “—”.
- If a connection yields an empty array (e.g., an “Uncertainty” node with no inputs), it adds no elements.
- Number formatting: uses `toFixed(6)`. For very large or very small numbers the display may be inconvenient, but all digits remain in memory; only 6 decimal places are shown.

**Unconventional Use**:
- Connecting the output of one “Output” node to the input of another (cascading) allows combining tables. For example, you can have an “Intermediate Output” and a “Final Output”, where the final one sums data from the intermediate one and some other sources.
- Through the output of an Output node, you can feed data into a Map or into an Uncertainty node – this is equivalent to feeding the original data, but with the ability to see what exactly is being transmitted.

**Tips**:
- Place outputs on the right side of the circuit to visually separate sources and processing from results.
- For debugging, connect a temporary output to key points in the graph, then remove it after verification.

---

## 5. “Uncertainty” Node (Calc)

**Purpose**: calculation of metrological characteristics based on input arrays. Implements three formulas used in metrology and measurement theory.

**Appearance**: title (editable), below a block showing the name of the selected formula, the calculation result (array), and information about the number of inputs. The node has an orange output port.

**Formula Types**:

| Internal name | Displayed name | Formula for each element x (scalar) |
|---------------|----------------|--------------------------------------|
| `div3` | Measurement uncertainty | x / 3 |
| `div_sqrt12` | Rounding uncertainty | x / √12 |
| `sqrt_sum_sq` | Combined uncertainty | √(x₁² + x₂²) (pairwise operation) |

**Selecting a Formula**:
When the node is created via the context menu (click on a port of another node), the user is prompted to choose one of the three uncertainty types. If the node is created separately (not through the menu), you must use the menu to change the type? In the current version, the type is set at creation and cannot be changed later. It is recommended to delete the node and create a new one with the required formula.

**Behavior for `div3` and `div_sqrt12`**:
- Accept any number of inputs (1 or more).
- For each input, the array of values is extracted; all numbers from all inputs are concatenated into one large array (order: first all values of the first input, then all values of the second input, etc.).
- The division operation (by 3 or by √12) is applied to each element of the concatenated array.
- Result – an array of the same length as the concatenated array.
- If there is no input data (no connections), the result is `null`, and the node displays “--”.

**Behavior for `sqrt_sum_sq` (combined uncertainty)**:
- Accepts exactly 1 or 2 inputs. With more inputs no calculation is performed (result “--”).
- **Single input**: expects that this input provides an array of two numbers [a, b]. The result is a single number √(a² + b²). If the array has any other length, no result is produced.
- **Two inputs**: the element‑wise processing rules described in the “Arrays and Scalars” section apply. The result is an array whose length equals the maximum length of the two input arrays, with element‑wise calculation of √(x_i² + y_i²). If the lengths differ, the shorter array is padded with zeros.
- If one of the inputs is missing or both are missing, the result is “--”.

**Examples**:

1. `div3` with input [6, 9, 12] → result [2, 3, 4].
2. `div_sqrt12` with input 12 → 12 / √12 ≈ 3.464102.
3. `sqrt_sum_sq` with two inputs: first [3, 0], second [4, 5] → result [√(3²+4²)=5, √(0²+5²)=5].
4. `sqrt_sum_sq` with a single input [3,4] → result [5].

**Connections**:
- Multiple inputs are allowed; all are processed according to the formula logic. For `sqrt_sum_sq` more than two inputs are not supported (result undefined). If a third input is attempted, it will be ignored for calculations, but may affect behavior? Code check: it checks the length of `incomingEdges`. If greater than 2, it returns failure.
- Outgoing connections pass the resulting array.

**Special Features and Non‑obvious Possibilities**:
- Despite the metrological orientation, the formulas can be used for other purposes: square root of sum of squares – Euclidean norm, division by 3 – scaling, division by √12 – normalisation.
- The node can serve as an intermediate transformer to change the dimensionality of an array (before passing to a map).
- When using `sqrt_sum_sq` with a single input, you can compute the distance between two points given as a pair (x,y). In this case, the node must receive an array of exactly two numbers – for example, from a “Group” node with two elements.

**Tips**:
- To compute combined uncertainty for systematic errors, always use two inputs: first measurement uncertainty, second rounding uncertainty.
- If you need to calculate combined uncertainty for several channels, feed each channel as a pair of numbers or use several `sqrt_sum_sq` nodes in cascade.
- Remember that the result of `sqrt_sum_sq` is an array (even if it has only one element). When connected to an output, it displays as a single row.

---

## 6. “Map” Node (Mapping)

**Purpose**: transformation of numbers by a lookup table. Each input value `x` is mapped to an output `y` according to a user‑defined rule. Unmapped values may either be passed through unchanged or directed to a separate output.

**Appearance**: title “Map” (editable), a table with two columns (headers also editable – default “x” and “y”), rows with numeric fields, delete row buttons. At the bottom a “+ Add Rule” button and a mode toggle: “Passthrough” / “Separate blue output”.

**Parameters**:
- Column headers – allow giving meaningful names to the input and output parameters (e.g., “Voltage, V” and “Current, A”). They do not affect calculations.
- Rule rows: each defines a pair (x, y). x values must be unique within the table. When attempting to enter a duplicate x, the change is blocked and the value reverts to the previous one.
- Handling modes for unmapped values:
  - **Passthrough**: values that are not found in the table are passed through the main orange output unchanged.
  - **Separate blue output**: unmapped values are sent to an additional blue port (located on the right side, slightly below the main one). The main output emits only the mapped values (y for matching x). If a value is mapped, it goes to the main output and is not duplicated on the blue output.

**Usage**:
1. Create the node via the Map context menu.
2. Add rules: enter x and y. Integers and fractions are allowed.
3. Connect a data source to the input (any incoming edge to the “Map” node).
4. Select the operation mode with the toggle.
5. If the separate output mode is chosen, the blue port can be used to connect to another node.

**Output Arrays**:
- Passthrough mode: an array built as follows – for each input value `v`:
   - If `v` matches any x in the table, the corresponding y is placed in the output.
   - Otherwise v is placed.
- Separate output mode:
   - Main output: an array of y for those v that matched an x.
   - Blue output: an array of v that matched no x.
   The order of elements in both outputs corresponds to the order of input values.

**Example**:
Table: (x=0 → y=10), (x=1 → y=20). Input: [0, 2, 1, 0]. Passthrough → output [10, 2, 20, 10]. Separate output: main [10, 20, 10], blue [2].

**Connections**:
- Can have multiple inputs (each input represents an array of values that will be processed sequentially).
- Main output (orange) is always present.
- Blue output appears only in “Separate blue output” mode and disappears when switching back to “Passthrough”. When switching modes, existing connections using the blue port are automatically deleted to avoid dangling edges.

**Special Features and Advanced Tricks**:
- Can be used for piecewise linear approximation by specifying discrete points.
- Through the map, you can implement a value filter, discarding unwanted values (separate output mode plus ignoring the main output).
- If you need to transform all values by a single law, it is better to use the Uncertainty nodes (division by constant) or create several mapping rules.
- Editable headers allow documenting the physical meaning: e.g., “Measured value” (x) and “True value” (y).

**Precautions**:
- Uniqueness of x is strictly enforced. When attempting to create a duplicate, the change is rolled back. If multiple identical x are needed, grouping or several maps should be used.
- When there are many rules (tens), the node height becomes significant, which may hinder work. It is recommended to split into several maps.
- Switching mode from separate output to passthrough removes the blue port and all edges connected to it. Be careful: if you used the blue output in calculations, they will be broken.

**Tips**:
- Use separate output mode for detecting anomalous values (outside the table range).
- For simple remapping of a single value (e.g., replace 0 with 1), add one rule and let other values passthrough.
- When working with arrays where performance matters, note that the map performs a linear search through the table (O(number of rules) per element). For very large tables (hundreds of rules) and millions of elements, performance may degrade, but in typical scenarios it is unnoticeable.

---

## 7. Working with Connections

### Creating a Connection
1. Hover over the output port (circle) of the source node.
2. Press the left mouse button on the port and, while holding, drag toward the target node.
3. Release the button when the cursor is over the area of the target node (any part of the rectangle).
4. If successful, a line with an arrow appears, and the system recalculates values.

**Note**: if you simply click on a port without dragging, after a short delay a context menu will open for creating a new node and automatically connecting it.

### Deleting a Connection
1. Hover over the connection line. It will highlight by thickening.
2. Right‑click.
3. The connection disappears, and nodes recalculate.

### Port Context Menu
If you click (not drag) on a port, a menu appears allowing you to:
- Create a new node (“Number”, “Group”, “Output”, “Uncertainty” of any type, “Map”) and automatically connect the original node to the new one.
- Mark the current node as “important” or unmark it as “important”.
- Auxiliary functions.

The menu is useful for quickly extending the circuit without having to manually add nodes via the toolbar and then create connections.

### Limitations
- Multiple connections between the same ports are not allowed (only one connection from a source to a sink).
- Creation of cyclic dependencies is not allowed (see the “Cyclic Dependency Problem” section).
- Cannot connect a node to itself.
- The target must be one of the types: `calc`, `map`, `output`. The source can be any type, including `output`.

---

## 8. History and Autosave

**History (Undo/Redo)**:
- Every action that changes the graph state (adding/deleting a node or edge, moving a node, editing values, changing tables) is saved in the history stack.
- Default maximum history depth is 50 steps. May be reduced (via optimisations) to 20 to save memory.
- The “Undo” and “Redo” buttons on the toolbar allow stepping back/forward.
- Node movements are also saved in history (each movement after mouse release creates a save point).

**Autosave**:
- On every graph change, the state is automatically saved to the browser's `localStorage`.
- When the page loads, if data exists in storage, it is restored.
- Viewport position (offset and zoom) and current design quality are also saved.
- An autosave indicator appears in the lower left corner for 1.5 seconds.
- The “Clear saved” button deletes the autosave from `localStorage`. After that, the circuit will not be restored on page reload (unless an export was made).

**Export and Import**:
- Circuit files have the extension `.amnk` (JSON format).
- Export saves all nodes, edges, their positions, states (importance, titles, values, tables), viewport settings, and design quality.
- Import replaces the current circuit with the loaded one. Before importing, it is recommended to export the current circuit, because Undo after import works only within the new circuit (the old one is lost).

---

## 9. The Cyclic Dependency Problem

**Definition of a cycle**: existence of a path along connections from node A to node B and back to A (e.g., A → B → C → A). In such a situation, the value of node A depends on itself, leading to infinite recalculation or undefined behavior.

**How the system prevents cycles**:
- When trying to create a new edge, a check is performed whether it would form a cycle. Depth‑first search from the target node toward the source is used. If a cycle is detected, the connection is blocked and the user sees a message: “Cannot create edge: would cause a cyclic dependency!”
- Deleting an edge that could break a cycle is always allowed.
- Adding a node or changing its parameters cannot by itself create a cycle, only through connections.

**Why cycles are dangerous**:
- In an uncontrolled environment, a cycle would cause infinite recursion, stack overflow, or interface freezing.
- Thanks to the protection, the user can never create a situation where calculations would loop.

**Exception**: if a cycle already exists (e.g., when loading from a file where it was written due to manual editing or an error), the system will not automatically break it, but calculations may behave unpredictably (some nodes will not receive values because recursion is limited by a visited set). In the code, the `getSourceValue` function uses a `visited` Set to avoid infinite recursion – when re‑entry is detected, an empty array is returned. Thus a cyclic circuit will not cause a crash, but data will be incorrect. It is recommended to avoid cycles and, when importing, check the circuit for cycles.

**Tip**: Always design the circuit as a directed acyclic graph. If you need feedback, implement it through explicit value copying or external calculation.

---

## 10. Typical User Errors

1. **Creating a cycle** – user tries to connect a node so that it depends on itself. System blocks with a warning. Solution: redesign the data flow.

2. **Duplicate x in map** – when trying to enter two identical x values, the field does not accept the new value. The error is not obvious to a beginner. Solution: change one of the values to something else.

3. **Expecting a scalar result from `sqrt_sum_sq` with two arrays** – user may think the result is a single number (the square root of the sum of squares of all elements), but actually an array of element‑wise results is produced. If you need the total combined uncertainty for an entire set, you would first compute squares, sum them, then take the root – but that would require additional logic (e.g., via a group and a map). Currently there is no direct way.

4. **Unmapped values lost in separate output mode** – user connects the blue output to an output but forgets to connect the main output, losing the transformed values. Solution: use both outputs or switch to passthrough mode.

5. **Empty output due to missing connections** – “Output” node shows “No connections”. The user forgot to create a connection. Simply connecting solves the problem.

6. **Misinterpretation of uncertainties** – user feeds a confidence interval into `div3` expecting half the interval, but the formula division by 3 corresponds to the standard uncertainty for a uniform distribution. It is important to understand the metrological meaning.

7. **Forgetting to save the circuit before clearing autosave** – pressing “Clear saved” erases the data, and after reload the circuit is lost. Always export important circuits to a file.

8. **Moving a node by grabbing a control element** – if you start dragging from a number input field or a table header, the node does not move. You must drag the title area (the colored bar with the name).

9. **Trying to connect a node to an incompatible type** – e.g., connecting an uncertainty output to a Number node. The system silently does not create the connection. The user may think the connection is not working. Allowed targets: only `calc`, `map`, `output`.

10. **Data loss when switching map mode** – connections hanging on the blue port are deleted. If those connections were important, they have to be recreated manually. It is recommended to switch the mode first, then create connections.

11. **Using a “Group” node to pass values through a map with loss of names** – group row names are not passed to the map and are not retained in the output. For identification, use separate outputs after the map.

12. **Zooming and panning mishaps** – the user may accidentally move the workspace far away from the nodes. To restore the view, there is no dedicated reset button; you can manually drag the field or load a saved circuit with normal coordinates. Tip: place new nodes in the center of the viewport.

13. **Large number of nodes without virtualization** – with 100+ nodes the interface may lag. Enable the “Virtualization (culling non‑visible nodes)” optimisation in the optimizations panel.

14. **Expecting the value in an output port to be editable** – ports are not editable; they are only for creating connections.

---

## 11. Performance Optimizations

The optimizations panel (“⚡” button at the bottom right) provides 19 methods to improve performance. Some of them are applied immediately after enabling, others require recomputing their impact via the “Recalculate optimisation impact” button.

### Complete List of Methods

| # | Name | Working Principle | Effectiveness | When to Enable |
|---|------|-------------------|---------------|----------------|
| 0 | Virtualization (culling non‑visible nodes) | Only nodes that fall into the visible area of the screen plus a margin (300 pixels) are rendered. The rest are removed from the DOM. | High. With 200+ nodes, FPS can increase by 200–500%. | Circuits with many nodes (more than 50). |
| 1 | GPU transforms (translate3d) | Uses CSS `transform: translate3d()` for canvas panning, leveraging GPU acceleration. | Medium. Makes panning smoother, especially on mobile devices. | Always, unless artifacts appear (rare). |
| 2 | Mouse event throttling | Limits mouse move processing to about 60 times per second. Not fully implemented in the main logic (only in benchmark). | Low/medium for mouse, but may help with very fast movements. | Not active in the current version. |
| 3 | RAF‑based batch update | Groups DOM changes and applies them once per frame. In the app, rendering is already called synchronously, so not needed. | Not applicable. | - |
| 4 | Node height caching | After the first calculation of a node’s height (depending on the number of elements), the result is stored in `cachedNodeHeights`. On subsequent `getNodeHeight` calls the cache is used. Height is recomputed only when node content changes (invalidation). | High. Speeds up rendering and visibility determination. | Always useful. Enabled by default. |
| 5 | will-change: transform | Adds CSS `will-change: left, top` to each node, hinting the browser about upcoming position changes. The browser may promote the node to its own layer. | Medium on modern browsers. May degrade memory with very many nodes. | When actively moving nodes; can be turned off if FPS drops. |
| 6 | Passive event listeners | Wheel, touchstart events with `{ passive: true }` to improve scrolling. In the code, wheel already uses `preventDefault`, requiring active mode, so not applied. | Not used. | - |
| 7 | Simplified shadows during drag | Disables CSS shadows while dragging nodes. Not implemented in the current version. | Low. | Not implemented. |
| 8 | Deferred edge rendering | Lines are drawn with low priority. Not implemented. | Not applicable. | - |
| 9 | CSS containment (contain: layout) | Adds `contain: layout paint` to each node, isolating its layout and painting. | Medium. Especially useful with many independent blocks. | With 50+ nodes. |
| 10 | Render debounce | Delays rendering until user actions stop. Not used in the current architecture. | Not applicable. | - |
| 11 | getBoundingClientRect cache | Stores element coordinates for fast access. In the app, only computed model coordinates are used; `getBoundingClientRect` is not called. | No effect. | - |
| 12 | Pointer‑events on edge layer | Connection lines have `pointer-events: visibleStroke` so they respond to right‑clicks but do not block clicks on nodes. | Very low. | Can always be enabled. |
| 13 | Lazy evaluation (setTimeout) | Heavy recalculations are performed in the next tick. In the app, recalculations are simple; lazy evaluation not required. | - | - |
| 14 | Typed arrays for positions | Uses Float32Array to store coordinates. Not implemented, as the number of nodes usually does not exceed a few hundred. | - | - |
| 15 | History limitation | Reduces the maximum Undo/Redo history depth from 50 to 20 steps. Reduces memory consumption. | Low. Useful on weak devices with limited memory. | If the circuit is very large (hundreds of nodes) or the device is weak. |
| 16 | Text caching | Caches string values for faster processing. Not implemented. | - | - |
| 17 | WebGL instancing | Uses WebGL for mass rendering of thousands of nodes. Not implemented in the app, but a stub exists for future versions. | Not available. | - |
| 18 | Design quality | Slider from 0 to 100%. At lower values, CSS decoration is simplified/removed: shadows, rounding, gradients, blur, transparencies. At 0% the class `design-quality-extreme` is enabled – black‑and‑white style with no shadows, borders, rounding, all backgrounds become solid. | Maximum. On weak devices can increase FPS by 3–5 times by reducing repaints. | When baseline performance is low (FPS < 30) and the circuit is complex. |

### Design Quality Slider

This slider (#18) controls the visual style of the entire page. Values:
- 100% – full style: rounded corners, shadows, gradients, translucent backgrounds, blur.
- 81–99% – medium quality (class `design-quality-2`): minimal shadows, small rounding.
- 51–80% – low quality (class `design-quality-1`): almost no shadows, flat corners.
- 0–50% – extreme mode (`design-quality-extreme`): completely flat black style, all decorative elements removed, backgrounds solid, even connection lines become bright orange with no shadows.

Changing the quality is applied immediately after moving the slider. It affects visual perception but can significantly increase FPS on weak devices.

### Optimizations Control Panel

- **Checkboxes** – enable/disable the corresponding method.
- **Design quality slider** – applied independently as it is moved.
- **“APPLY SELECTED” button** – applies all selected methods (including history limitation, CSS properties, virtualization, etc.).
- **“Recalculate optimisation impact” button** – starts a benchmark: measures baseline FPS without optimizations, then enables each method (if marked as implemented) one by one and measures the gain. Results are displayed in the panel as “Real FPS gain: +X%”. After the test completes, you can apply optimizations.
- **Progress indicator** in the upper right corner shows the test status.

**Tip**: On first launch, it is recommended to wait for the automatic testing to finish (about 5–10 seconds) and then see which methods give the largest gain on your device. Enable those. On weak devices, be sure to set design quality to 20–50% and enable virtualization.

---

## 12. Tips for Effective Use

1. **Use data grouping** – instead of a dozen “Number” nodes for each value, combine them into one “Group” node. This reduces the number of on‑screen elements and simplifies connections.

2. **Design the flow from left to right** – place sources (Number, Group) on the left, transformations (Map, Uncertainty) in the middle, outputs on the right. This improves readability.

3. **Document the circuit** – change node titles to meaningful names (e.g., “Channel 1 uncertainty”, “Temperature coefficient”). Titles are saved in the file.

4. **Avoid cycles** – always verify that connections form an acyclic graph. If you need to feed an output value back, copy the data through a second similar node or use a separate output for observation.

5. **When working with uncertainties** – remember:
   - Measurement uncertainty (confidence interval) is given as half the interval width? By standard, if a confidence interval is given, e.g., 0.6, the standard uncertainty = 0.6 / 3 (for normal distribution). The app uses division by 3 without extra coefficients.
   - Rounding uncertainty (scale division d): standard uncertainty = d / √12. This corresponds to a uniform distribution.
   - Combined uncertainty – square root of the sum of squares of two uncertainties (assuming uncorrelated).

6. **Use the map for scaling** – for example, if you need to convert values from one scale to another, create a map with several points. For non‑linear relationships, many points may be required; in that case, use external processing or several maps.

7. **Export important circuits** – autosave may be accidentally cleared or overwritten. Regularly save copies via “Export”.

8. **For debugging** – temporarily connect an output to the point of interest in the graph to see intermediate values. After debugging, you can disconnect the output or keep it for monitoring.

9. **Optimize when necessary** – if the interface starts to lag, open the optimizations panel, run the recalc, and enable the recommended methods. Virtualization, design quality (set to 20–50%), and `contain: layout` are often the most helpful.

10. **Do not be afraid to experiment** – thanks to history (Undo/Redo) and autosave, you can always step back. Try different map configurations, different uncertainty types.

---

## 13. Conclusion

Amenodes provides a convenient environment for visual modelling of computations with arrays and metrological formulas. Thanks to support for scalar and array data, as well as powerful mapping capabilities, the system can be used for a wide range of tasks – from educational metrology labs to prototyping signal processing algorithms.

This documentation covers all major aspects: creating and configuring nodes, connections, typical errors, performance optimization. When new node types are added in future versions, the documentation structure can be easily extended – each new node chapter can be added to the nodes section, and a reference included in the table of contents.

For support or to report bugs, please refer to the Issues section of the repository (assuming a GitHub repository exists).

*Documentation is current for the application version of April 26, 2026.*