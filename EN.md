```markdown
## Quick Start

A brief guide to get started in 1 minute.

### 1. Canvas Basics
- **Panning**: Drag with the **right** mouse button.
- **Zooming**: Mouse wheel.

### 2. Creating and Connecting Nodes
1. **Add a node** – Use the buttons on the toolbar (`Number`, `Group`, `Output`, etc.).
2. **Connect** – Hold the left mouse button on the **output port** (circle) of one node and release it over the area of another node.
3. **Delete connection** – Right-click on the connection line → confirm.

### 3. Data Types
- **Number** – A single value (`Number` node).
- **Array** – A list of numbers (`Group` node or calculation result).
- **Output** – Displays any array as a table.

### 4. Main Calculation Nodes
- **Uncertainty**.
- **Mapping Table** – An `x → y` correspondence table (modes: passthrough or separate output for unmatched values).

### 5. Saving and Importing
- **Auto-save** – Works automatically in the browser.
- **Export/Import** – Buttons on the toolbar, `.amnk` format.

### 6. Undo Actions
- **Undo/Redo** buttons on the toolbar (history up to 50 steps).

### 💡 Tip
Drag nodes by their **colored title bar**, not by input fields or tables.

> For more details about each node and optimizations, read the full documentation.

---

# Documentation

## Introduction

Amenodes is a web application for visual construction of computational schemes, focused on processing numerical data, including multi-valued arrays, and calculating metrological characteristics – measurement and rounding uncertainties. The system is implemented as an interactive graph where nodes perform specific transformations and edges (connections) define the data flow direction.

**General Application Structure**

- **Workspace (Viewport)** – An infinite field with panning (drag with right mouse button) and zooming (mouse wheel) capabilities.
- **Toolbar** – Buttons for history management (Undo/Redo), creating basic nodes, exporting/importing the scheme, and clearing auto-saves.
- **Nodes** – Rectangular elements containing calculation logic and user settings. Each node has one or more ports (small circles) located on its edges. Ports are used to create connections.
- **Connections** – Colored lines connecting the output port of one node to the input of another. The data flow direction is from source to receiver.
- **Optimizations Panel** – Contains a list of technical techniques for performance improvement, including an FPS meter and a design quality slider.
- **Status Indicators** – Frames per second (FPS) counter, auto-save notifications, performance test progress indicator.

**How It Works**

Data is transferred via connections as **arrays of numbers** (double-precision floating point). The `Number` node outputs a single value, the `Group` node outputs an array created from a user-entered list of numbers. Computational nodes receive one or more arrays as input and perform element-wise or reduced operations, returning a new array. All calculations are performed automatically upon every change to the graph structure (adding/removing nodes, changing parameters, reconnecting). Results are displayed in `Output` nodes, which show a "parameter – value" table.

**Data Types**

The system operates exclusively with numbers. Any non-numeric value (`NaN`) is ignored or treated as missing data. Empty inputs cause the node to produce no results (`--` state).

**Important Node**

Each node can be marked as "important" (via the context menu invoked by clicking a port). Visually, such a node is highlighted in blue. Functionally, the mark does not affect calculations but serves to draw attention in complex schemes.

---

## 1. Basic Concepts

### Ports and Connections

Each node has one or more output ports (circular markers) and has no explicit input ports – inputs are represented by the node itself: any connection entering a node is considered a data source for it. Output ports differ in color:
- **Orange port** – Main output. Present on all nodes (on the right edge, sometimes on other sides for connection convenience). It transmits the standard result of the node's operation.
- **Blue port** – Special output, available only on the `Mapping Table` node when the "Separate blue output" mode is enabled. It transmits values for which no mapping rule is defined.

A connection is created by dragging from the source node's output port to anywhere on the destination node. After releasing the mouse button, the application checks connection feasibility (no cycle and type compatibility) and, if successful, displays a line with an arrow indicating direction.

Deleting a connection is done via the context menu, invoked by right-clicking on the line. After confirmation, the connection disappears, and the data flow is restructured.

### Data Flow

Data propagates through the graph according to topological order based on connections. Upon any change (value change in a node, node addition/removal, mapping table edit), a full recalculation of all nodes is triggered, starting from sources (`Number`, `Group` nodes) and ending with consumers (`Output`, `Uncertainty`, `Mapping Table`). Recalculation is recursive: if a node depends on another, it will be recalculated after its dependencies are updated.

**Feature**: `Output` nodes do not participate in the calculations of other nodes unless they are sources for others. However, the system allows connecting the output of an `Output` node to the input of another node – in this case, the values displayed in the output table will be transmitted as data. This construct is useful for debugging or cascading tables.

### Arrays and Scalars

As mentioned, all nodes operate on arrays. The `Number` node outputs a single-element array. The `Group` node outputs an array composed of listed elements. Computational nodes (including `Mapping Table` and `Uncertainty`) accept arrays and return arrays. The `Output` node accepts arrays and displays each element as a separate row in the table.

For operations requiring paired values (e.g., total uncertainty for two inputs), the following rules apply:
- If both inputs are arrays of the same length, an element-wise operation is performed: result[i] = f(input1[i], input2[i]).
- If one input is an array (length N) and the other is a scalar (single-element array), the scalar is extended to length N, and the operation is applied to each pair.
- If array lengths differ and neither is a scalar, the smaller array is padded with zeros to the length of the larger one, and a warning is issued (visually absent, but zero-padding is used in calculations).

For basic computational nodes, each input array is processed independently: the resulting array is built from the results of applying the operation to each element of the input array. If there are multiple inputs, the union (concatenation) of all input arrays is taken.

### Recalculation and Update

Recalculation is triggered in the following cases:
- Changing a value in a `Number` or `Group` node.
- Adding/removing an element in a `Group` node.
- Editing the table in a `Mapping Table` node or changing its mode.
- Creating or deleting a connection.
- Adding or deleting a node.
- Undo/Redo action.
- Loading a scheme from a file or from auto-save.

All visual elements (node positions, connection lines, table contents) are updated after each recalculation. To improve performance, rendering may be deferred or virtualization applied (see Optimizations section).

---

## 2. Number Node

**Purpose**: Source of a single numeric value. Used for setting constants, initial parameters, coefficients.

**Appearance**: Rectangle with an editable title "Number", a number input field, and a standard orange output port.

**Parameters**:
- Title (text) – can be changed by double-clicking the title or through inline editing. Supports Greek letters (entering `$alpha` → α, etc.).
- Numeric value – entered in the input field. Supports integers, fractions, negative values, exponential notation.

**Usage**:
1. Create a node via the "Number" button on the toolbar. The new node appears in the center of the visible area.
2. Drag the node by its title to change its position.
3. Change the value – the result is immediately propagated to all connected nodes.
4. Change the title – useful for documentation (e.g., "Confidence interval", "Division value").

**Connections**:
- Multiple outgoing connections from a single `Number` node to different receivers can be created – all will receive the same value.
- Incoming connections are prohibited (the node has no input ports). Attempting to connect anything to a `Number` node will be ignored.

**Features and Unusual Techniques**:
- Use as a scalar expander: if you connect a `Number` node to a `Total Uncertainty` node simultaneously with an array (e.g., from a `Group`), the number will be expanded to the array's length, and the root sum square will be calculated for each pair.
- By creating several `Number` nodes with the same values, you can model constant reuse without creating extra connections (although this increases the number of objects).

**Exceptions and Errors**:
- Entering non-numeric values (letters, empty string) results in the value 0.
- For very large or very small numbers, standard JavaScript limitations (IEEE 754) may cause loss of precision, but this is usually sufficient for metrological tasks.

**Tips**:
- Name nodes meaningfully so that in complex schemes it's clear what each constant represents.
- Use short names for Greek letters: `$mu`, `$sigma`, `$Delta`.

---

## 3. Group Node

**Purpose**: Providing a list of values (an ordered set of numbers) as a single array. Convenient for passing multiple measurements or a set of coefficients simultaneously.

**Appearance**: Title "Group of numbers" (editable), below it a table of rows, each row contains an editable value name and a numeric field, and a delete button (except for the last row). At the bottom, an "+ Add value" button.

**Parameters**:
- Row name – arbitrary text, supports Greek symbols. Displayed in the parameter label if the group is connected to an output.
- Value – number.

**Usage**:
1. Create via the "Group" button.
2. Add elements using the "+" button. A new element appears with a default name "Value N".
3. Change values – each element dynamically changes the output array.
4. Delete elements (except the last) – using the "✕" button in the row.

**Output Array**: The order of elements corresponds to the row order from top to bottom. Array length equals the number of rows.

**Connections**:
- Outgoing connections transmit the entire array.
- Incoming connections are not accepted.

**Features and Extended Usage**:
- Can be used to store measurement results, which are then processed by uncertainty nodes.
- Row names are displayed in the `Output` node as parameter names if the group is connected directly to the output. However, for outputting all array elements, the output does not use names – it only displays values numbered "value 1", "value 2", etc. Group row names only have meaning within the group.
- When connecting `Group` → `Mapping Table`, each array element will be passed through the mapping table.

**Tips**:
- For a large number of values (more than 10–20), it is preferable to use several `Group` nodes or combine them with a `Mapping Table` to avoid cluttering the interface. The node's height grows with each element, which may hinder overview.
- Use meaningful row names if you plan to connect the group to a mapping table (although the map doesn't use them) – for documentation purposes.

---

## 4. Output Node

**Purpose**: Visualizing data arrays in a "Parameter – Value" table. Allows observing calculation results.

**Appearance**: Bluish title (editable), below it a table with two columns. Rows are automatically updated depending on the received data. The node has an orange output port, through which displayed data can be passed further.

**Parameters**:
- Title – automatically updates to show the number of values (e.g., "Output (3 values)") if at least one input value exists. When there are no inputs, the title becomes "Output (empty)".
- Table – not manually editable. The "Parameter" column contains strings like "value 1", "value 2", etc. The "Value" column contains numeric values formatted to 6 decimal places.

**Usage**:
1. Create a node via the "Output" button.
2. Connect one or more sources to it (number, group, calculation results, mapping table, etc.).
3. Observe the combined list of values: all numbers from all sources are concatenated into one array and displayed in the order of incoming connections (first values from the first connection, then from the second, etc.). Within a single connection, the order is preserved (for a group – top to bottom, for an array from calculations – by index order).

**Connections**:
- Multiple inputs are allowed. Upon each update, the output recalculates the combined array.
- Outgoing connections transmit the same combined array displayed in the table. This allows chaining outputs or passing data to further calculations.

**Features**:
- If there are no connections, the table displays one row "No connections" with a "—" value.
- If any connection results in an empty array (e.g., an `Uncertainty` node with no inputs), it adds no elements.
- Number formatting: uses `toFixed(6)`. For very large or very small numbers, this might be inconvenient, but all signs remain in memory accurately; only 6 decimal places are displayed.

**Non-standard Applications**:
- Connecting an `Output` node's output to another output's input (cascading) allows combining tables. For example, you could have an "Intermediate Output" and a "Final Output", where the final one aggregates data from the intermediate and some other sources.
- Feeding output data into a mapping table or uncertainty node is equivalent to feeding the original data, but with the ability to see exactly what is being transmitted.

**Tips**:
- Place outputs on the right side of the scheme to visually separate sources and processing from results.
- For debugging, connect a temporary output to key points in the graph, then remove it after checking.

---

## 5. Uncertainty Node (Calc)

**Purpose**: Calculating metrological characteristics based on input arrays. Implements three formulas used in metrology and measurement theory.

**Appearance**: Editable title, below it a block with the selected formula name, the calculation result (array), and information about the number of inputs. The node has an orange output port.

**Formula Types**:

| Name | Scalar Formula |
|-------------------------------|---------------------------|
| Measurement Uncertainty | x / 3 |
| Rounding Uncertainty | x / √12 |
| Total Uncertainty | √(x₁² + x₂²) (pairwise operation) |

**Selecting a Formula**:
When creating a node via the context menu (click on another node's port), the user is prompted to choose one of the three uncertainty types. If the node is created separately (not via the menu), the type is set during creation and cannot be changed later. It is recommended to delete the node and create a new one with the desired formula.

**Behavior for Basic Uncertainties**:
- Accept any number of inputs (1 or more).
- For each input, the array of values is extracted; all numbers from all inputs are combined into one large array (order: all values of the first input, then the second, etc.).
- The operation is applied to each element of the combined array.
- The result is an array of the same length as the combined array.
- If input data is absent (no connections), the result will be `null`, and the block displays "--".

**Behavior for Total Uncertainty**:
- Accepts exactly 1 or 2 inputs. With more inputs, no calculation is performed (result "--").
- **One input**: Expects this input to provide an array of two numbers [a, b]. Then the result is a single number √(a² + b²). If the array has a different length, no result is generated.
- **Two inputs**: Applies the element-wise processing rules described in the "Arrays and Scalars" section. The result is an array whose length equals the maximum length of the two input arrays, with element-wise calculation of √(x_i² + y_i²). In case of length mismatch, the smaller array is padded with zeros.
- If one or both inputs are missing, the result is "--".

**Connections**:
- Multiple inputs are allowed, all are processed according to the formula's logic. For `sqrt_sum_sq`, more than two inputs are not supported (result undefined).
- Outgoing connections transmit the resulting array.

**Features and Non-obvious Possibilities**:
- Despite the metrological focus, formulas can be used for other purposes: calculating Euclidean norm, scaling, normalization.
- The node can serve as an intermediate transformer for changing array dimensionality.

**Tips**:
- To calculate total systematic uncertainty, always use two inputs: the first for measurement uncertainty, the second for rounding uncertainty.
- To calculate total uncertainty for multiple channels, feed each channel as a pair of numbers or use several nodes in cascade.

---

## 6. Mapping Table Node (Map)

**Purpose**: Transforming numbers according to a correspondence table. Each input value `x` is mapped to an output `y` based on a user-defined rule. Unmapped values can either be passed through unchanged or directed to a separate output.

**Appearance**: Title "Mapping Table" (editable), a table with two columns (headers also editable – default "x" and "y"), rows with numeric fields, delete row buttons. At the bottom, an "+ Add rule" button and a mode switch: "Passthrough" / "Separate blue output".

**Parameters**:
- Column headers – allow assigning meaningful names to the input and output parameters (e.g., "Voltage, V" and "Current, A"). Do not affect calculations.
- Rule rows: each defines a pair (x, y). x values must be unique within the table. When attempting to enter a duplicate x, the change is blocked and the value reverts to the previous one.
- Modes for handling unmapped values:
  - **Passthrough**: Values not found in the table are passed through the main orange output unchanged.
  - **Separate blue output**: Unmapped values are directed to an additional blue port (located on the right side, slightly below the main one). The main output only emits mapped values (y for matched x). If a value is mapped, it goes to the main output and is not duplicated to the blue output.

**Usage**:
1. Create a node via the mapping table context menu.
2. Add rules: enter x and y. Integers and fractions are allowed.
3. Connect a data source to the input (any connection entering the `Mapping Table` node).
4. Select the operating mode using the switch.
5. If the separate output mode is selected, the blue port can be used to connect to another node.

**Output Arrays**:
- In Passthrough mode: An array obtained as follows – for each input value `v`:
   - If `v` matches any x in the table, the corresponding y is placed in the output.
   - Otherwise, v is placed.
- Separate output mode:
   - Main output: Array of y values for those v that matched an x.
   - Blue output: Array of v values that did not match any x.
   The order of elements in both outputs corresponds to the order of incoming input values.

**Example**:
Table: (x=0 → y=10), (x=1 → y=20). Input: [0, 2, 1, 0]. Passthrough → output [10, 2, 20, 10]. Separate output: main [10, 20, 10], blue [2].

**Connections**:
- Can have multiple inputs (each input represents an array of values to be processed sequentially).
- Main output (orange) is always present.
- Blue output appears only in "Separate blue output" mode and disappears when switching back to "Passthrough". When switching modes, existing connections using the blue port are automatically deleted to avoid dangling connections.

**Features and Advanced Techniques**:
- Can be used for piecewise linear approximation by setting discrete points.
- Via the mapping table, you can implement value filtering, discarding unwanted ones (separate output mode plus ignoring the main output).
- If you need to transform all values according to a single law, it's better to use uncertainties (division by a constant) or create multiple map rules.
- Editable headers allow documenting physical meaning: e.g., "Measured value" (x) and "True value" (y).

**Caveats**:
- Uniqueness of x is strictly controlled. When attempting to create a duplicate, the change is rolled back. If several identical x values are needed, use grouping or multiple mapping tables.
- With a large number of rules (tens), the node's height becomes significant, which may hinder work. It is recommended to split into several mapping tables.
- Switching mode from separate output to passthrough deletes the blue port and all edges connected to it. Be careful: if you were using the blue output in calculations, they will be disrupted.

**Tips**:
- Use separate output mode for detecting anomalous values (outside the table range).
- For simple reassignment of a single value (e.g., replacing 0 with 1), add one rule and let other values pass through.
- When working with arrays where performance matters, note that the mapping table performs a linear search through the table (O(N rules) per element). For very large tables (hundreds of rules) and millions of elements, performance may decrease, but this is unnoticeable in typical scenarios.

---

## 7. Working with Connections

### Creating a Connection
1. Hover the cursor over the output port (circle) of the source node.
2. Press the left mouse button on the port and, without releasing, drag towards the destination node.
3. Release the button when the cursor is over the area of the destination node (any part of the rectangle).
4. Upon successful connection, a line with an arrow appears, and the system recalculates values.

**Note**: If you simply click on a port without dragging, after a short delay a context menu will open for creating a new node and automatically connecting it.

### Deleting a Connection
1. Hover the cursor over the connection line. It will highlight by thickening.
2. Press the right mouse button.
3. The connection disappears, and the nodes recalculate.

### Port Context Menu
If you click (without dragging) on a port, a menu appears allowing you to:
- Create a new node (`Number`, `Group`, `Output`, `Uncertainty` of any type, `Mapping Table`) and automatically connect the original node to the new one.
- Mark the current node as "important" or unmark it.
- Auxiliary functions.

The menu is useful for quickly expanding the scheme without manually adding nodes via the toolbar and then creating connections.

### Limitations
- Multiple connections between the same ports are not allowed (only one connection can exist from source to receiver).
- Creation of cyclic dependencies is not allowed (see the "Problem of Cyclic Dependencies" section).
- A node cannot be connected to itself.
- The receiver must be one of the types: `calc`, `map`, `output`. The source can be any type, including `output`.

---

## 8. History and Auto-saving

**History (Undo/Redo)**:
- Every action that changes the graph state (adding/deleting a node or connection, moving a node, editing values, changing tables) is saved in the history stack.
- The default maximum history depth is 50 steps. It can be reduced (via optimizations) to 20 to save memory.
- The "Undo" and "Redo" buttons on the toolbar allow rolling back/reapplying changes.
- Node movements are also saved in history (each movement after releasing the mouse creates a save point).

**Auto-saving**:
- Upon each graph change, the state is automatically saved to the browser's `localStorage`.
- When loading the page, if data exists in storage, it is restored.
- The viewport position (offset and zoom) and current design quality are also saved.
- An auto-save indicator appears in the bottom left corner for 1.5 seconds.
- The "Clear saved" button deletes the auto-save from `localStorage`. After this, the scheme will not be restored upon page reload (unless an export was made).

**Export and Import**:
- Scheme files have the extension `.amnk` (JSON format).
- Export saves all nodes, connections, their positions, states (importance, titles, values, tables), viewport settings, and design quality.
- Import replaces the current scheme with the loaded one. Before importing, it is recommended to save the current scheme via export, as Undo after import works, but only within the new scheme (the old one is lost).

---

## 9. Problem of Cyclic Dependencies

**Cycle Definition**: The presence of a path along connections from node A to node B and back to A (e.g., A → B → C → A). Under such conditions, node A's value depends on itself, leading to infinite recalculation or indeterminacy.

**Why Cycles Are Dangerous**:
- In an uncontrolled environment, a cycle would cause infinite recursion, stack overflow, or interface freeze.

If a cycle already exists (e.g., when loading from a file where it was recorded due to manual editing or error), the system will not automatically break it, but calculations may behave unpredictably (some nodes may not receive values, as recursion is limited by traversing visited vertices). Thus, a cyclic scheme will not cause a crash, but the data will be incorrect. It is recommended to avoid cycles and, when importing, check the scheme for cycles.

**Tip**: Always design the scheme as a directed acyclic graph. If you need feedback, implement it through explicit value copying or external calculation.

---

## 10. Typical User Errors

1.  **Creating a cycle** – The user tries to connect a node so that it depends on itself. The system blocks with a warning. Solution: redesign the data flow.
2.  **Empty output due to missing connections** – The `Output` node shows "No connections". The user forgot to create a connection. A simple connection solves the problem.
3.  **Misinterpreting uncertainties** – It is important to understand the metrological meaning.
4.  **Forgetting to save the scheme before clearing auto-save** – Pressing "Clear saved" deletes the data, and the scheme is lost after reload. Always export important schemes to a file.
5.  **Moving a node by its control element** – If you start dragging from a number input field or a table header, the node does not move. You need to drag specifically by the title area (the colored bar with the name).
6.  **Trying to connect a node to an incompatible type** – For example, connecting an uncertainty output to a number. The system silently does not create the connection. The user might think the connection isn't working. In reality, allowed receivers are only `calc`, `map`, `output`.
7.  **Using a `Group` node to pass values through a map with loss of names** – Group row names are not passed to the map and are not preserved in the output. For identification, use separate outputs after the map.
8.  **Unsuccessful zooming and panning** – The user may accidentally move the workspace far beyond the nodes. Tip: place new nodes in the center of the visible area.
9.  **Large number of nodes without virtualization** – With 100+ nodes, the interface may slow down. Enable the "Virtualization (culling invisible nodes)" optimization in the optimizations panel.
10. **Expecting the value in an output port to be editable** – Ports are not editable; they are only for creating connections.

---

## 11. Performance Optimizations

The Optimizations panel ("⚡" button at the bottom right) provides 19 methods for performance improvement. Some of them are applied immediately after enabling, others require recalculating the impact via the "Recalculate optimization impact" button.

### Complete List of Methods

| # | Name | How It Works | Effectiveness | When to Enable |
|---|----------------------|----------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------|
| 0 | Virtualization (culling invisible nodes) | Only nodes falling within the visible area of the screen plus a small margin (300 pixels) are rendered. Others are removed from the DOM. | High. With 200+ nodes, FPS can increase by 200–500%. | Schemes with a large number of nodes (more than 50). |
| 1 | GPU transforms (translate3d) | Uses `transform: translate3d()` CSS property for canvas panning, leveraging GPU hardware acceleration. | Medium. Makes panning smoother, especially on mobile devices. | Always, if no artifacts (rare). |
| 2 | Mouse event throttling | Limits mouse movement processing frequency to approximately 60 times per second. Not fully implemented in code (only in benchmark, not main logic). | - | UNDER DEVELOPMENT |
| 3 | Batch updates via RAF | Groups DOM changes and applies them once per frame. | - | Used forcibly |
| 4 | Node height caching | After the first calculation of a node's height (depending on the number of elements), the result is saved in `cachedNodeHeights`. On subsequent `getNodeHeight` calls, the cache is used. Height is recalculated only when node content changes (invalidation). | High. Speeds up rendering and visibility determination. | Always useful. Enabled by default. |
| 5 | will-change: transform | Adds the CSS property `will-change: left, top` to each node, warning the browser about upcoming position changes. The browser may promote the node to a separate layer. | Medium on modern browsers. May worsen memory with very many nodes. | During active node movement; can be disabled if FPS drops. |
| 6 | Passive event listeners | Wheel, touchstart events with `{ passive: true }` flag to improve scrolling. | - | UNDER DEVELOPMENT |
| 7 | Simplify shadows while dragging | Disables CSS shadows during node dragging. In the current version, shadows are controlled via classes, but there is no specific switch. | - | UNDER DEVELOPMENT |
| 8 | Deferred edge rendering | Lines are drawn with lower priority. | - | UNDER DEVELOPMENT |
| 9 | CSS containment (contain: layout) | Adds `contain: layout paint` to each node, isolating its layout and repaint. | Medium. Particularly useful with many independent blocks. | With 50+ nodes. |
| 10 | Render debouncing | Delays rendering until user actions cease. | - | UNDER DEVELOPMENT |
| 11 | getBoundingClientRect cache | Stores element coordinates for fast access. | - | UNDER DEVELOPMENT |
| 12 | Pointer-events on edge layer | Connection lines have `pointer-events` set to `visibleStroke` so they respond to right-clicks but do not block clicks on nodes. | Very low. | Can always be enabled. |
| 13 | Lazy computations (setTimeout) | Heavy recalculations are performed in the next tick. | - | UNDER DEVELOPMENT |
| 14 | Typed arrays for positions | Uses Float32Array to store coordinates. | - | UNDER DEVELOPMENT |
| 15 | History limitation | Reduces the maximum Undo/Redo history depth from 50 to 20 steps. Reduces memory consumption. | Low. Useful on weak devices with limited memory. | If the scheme is very large (hundreds of nodes) or the device is weak. |
| 16 | Text caching | Caches string values for faster operation. | - | UNDER DEVELOPMENT |
| 17 | WebGL instancing | Uses WebGL for mass rendering of thousands of nodes. | - | UNDER DEVELOPMENT |
| 18 | Design quality | Slider from 0 to 100%. At lower values, CSS decoration is simplified/removed: shadows, rounding, gradients, blur, transparency. At 0%, class `design-quality-extreme` is activated – black-and-white style without shadows, borders, roundings, all backgrounds become solid. | Maximum. On weak devices, can increase FPS by 3–5 times by reducing repaints. | If baseline performance is low (FPS < 30) and the scheme is complex. |

### Design Quality Slider

This slider (#18) controls the visual style of the entire page. Values:
- 100% – Full style: rounded corners, shadows, gradients, semi-transparent backgrounds, blur.
- 81–99% – Medium quality (class `design-quality-2`): minimal shadows, slight rounding.
- 51–80% – Low quality (class `design-quality-1`): virtually no shadows, flat corners.
- 0–50% – Extreme mode (`design-quality-extreme`): completely flat black-and-white style, all decorative elements removed, backgrounds solid, even connection lines become bright orange without shadows.

Changing the quality is applied immediately after moving the slider. Affects visual perception but can significantly increase FPS on weak devices.

### Optimizations Panel Controls

- **Checkboxes** – Enable/disable the corresponding method.
- **Quality slider** – Applied independently when moved.
- **"APPLY SELECTED" button** – Applies all selected methods (including history limitation, CSS properties, virtualization, etc.).
- **"Recalculate optimization impact" button** – Runs a benchmark: measures baseline FPS without optimizations, then sequentially enables each method (if marked as implemented) and measures the gain. Results are displayed in the panel as "Real FPS gain: +X%". After the test completes, optimizations can be applied.
- **Progress indicator** in the top right corner shows test status.

**Tip**: On first launch, it's recommended to wait for the automatic testing to finish (about 5-10 seconds) and then see which methods yield the greatest gain on your device. Enable them. On weak devices, be sure to set design quality to 20–50% and enable virtualization.

---

Certainly. Here is the text to be added to the wiki article as a new section "Data Types and Type System". It is written in an official, technical style, suitable for developers, and is fully based on your project's architecture.

---

## 12. Data Types and Type System

The explicit typing system was added in standards 1.1.0-rc1-TYP (Type System Release Candidate | Improved type checking & performance profiling)

### Purpose of the Type System

The Type System (module `core/DataType.js`) is designed to control the integrity of the computation graph at the node connection stage. Its main task is **to prevent the creation of semantically incorrect or logically contradictory connections** between different types of nodes.

Unlike cycle checking (which tracks topological correctness), the type system analyzes the **nature of the data** that can be transferred from source to receiver, as well as the **allowed directions** of data flow (input/output) for each node type.

Important: The type system **does not participate in calculations** and **does not transform data**. It merely allows or prohibits the creation of a connection, issuing an understandable message about type incompatibility to the user. All value transformations (e.g., array to scalar or vice versa) are performed at the node logic level, independent of types.

### Data Type Definitions

Six basic data types are defined in the system, represented by constants in the `DataType` namespace:

| Type | Constant | Purpose | Example Node |
|---|---|---|---|
| **Number** (NUM) | `DataType.NUM` | Single scalar value. Cannot have incoming connections. | `NumberNode` |
| **Array** (ARRAY) | `DataType.ARRAY` | Ordered set of numbers. Cannot have incoming connections. | `GroupNode` |
| **Automatic** (AUTO) | `DataType.AUTO` | Display or relay of data. Can have incoming connections, has no outgoing (except special case). | `OutputNode`, but the output itself as a receiver |
| **Uncertainty** (UNCERT) | `DataType.UNCERT` | Result of a metrological calculation. Can have incoming and outgoing connections. | `CalcNode` |
| **List** (LIST) | `DataType.LIST` | Unordered set of numbers. Can have both incoming and outgoing connections. | `MapNode` in **"Passthrough"** mode |
| **Map** (WLIST) | `DataType.WLIST` | Unordered set of numbers with exclusive keys. | `MapNode` in **"Separate blue output"** mode |

### Determining Type for an Existing Node

The method returns the corresponding type for any node instance, analyzing its `node.type` and, in special cases, property values:

| `node.type` | Condition | Returned Type |
|---|---|---|
| `'number'` | always | `DataType.NUM` |
| `'group'` | always | `DataType.ARRAY` |
| `'output'` | always | `DataType.AUTO` |
| `'calc'` | always | `DataType.UNCERT` |
| `'map'` | `unmappedMode === 'passthrough'` | `DataType.LIST` |
| `'map'` | `unmappedMode === 'separate'` | `DataType.WLIST` |

### Registered Types and Their Characteristics

Below is the complete table of connections allowed by the type system after initialization (method `registerBuiltinTypes()` in the `TypeSystem` constructor).

- **Input** – whether a node of this type can be the target of a connection.
- **Output** – whether it can be a source of a connection.
- **Allowed Source Types** – which types can be connected to this node's input.
- **Allowed Target Types** – which types this node can transmit data to. Included for completeness, but the check is performed from the receiver's side.

| Node Type | Input | Output | Allowed Source Types | Allowed Target Types |
|---|---|---|---|---|
| **NUM** | No | Yes | - | NUM, ARRAY, AUTO, UNCERT, LIST, WLIST |
| **ARRAY** | No | Yes | - | NUM, ARRAY, AUTO, UNCERT, LIST, WLIST |
| **AUTO** | Yes | No | NUM, ARRAY, UNCERT, LIST, WLIST | - |
| **UNCERT** | Yes | Yes | NUM, ARRAY | NUM, ARRAY |
| **LIST** | Yes | Yes | NUM, ARRAY | NUM, ARRAY |
| **WLIST** | Yes | Yes | NUM, ARRAY | NUM, ARRAY |

**Explanations for the table:**

1.  **NUM and ARRAY** are **sources only**. They cannot be connection targets, as they have no meaning as data receivers. Their outputs can be connected to any types capable of accepting data (AUTO, UNCERT, LIST, WLIST).

2.  **AUTO** as a **receiver** can display any data that are numbers or arrays (UNCERT, LIST, WLIST ultimately also return arrays of numbers). However, AUTO **cannot be a source** for other nodes, except the special case of forwarding data through the output port of an output node. The output is intended for display, not for further calculations (although technically its output port exists, it should not be used).

3.  **UNCERT** can receive data **only from NUM and ARRAY**, because uncertainty formulas work with numbers and their arrays. It cannot process results from other uncertainties or mapping tables without losing metrological meaning. The output of UNCERT (array of numbers) can be fed to AUTO (for display) or to other UNCERT, LIST, WLIST (for further processing). **UNCERT cannot be directly connected to another UNCERT**. This is intentional to avoid cascading uncertainties, which could lead to misinterpretation. If sequential application of formulas is necessary, an intermediate output should be used.

4.  **LIST and WLIST** have the same input and output permissions: they only accept NUM and ARRAY, and only output NUM and ARRAY. This follows from the nature of the mapping table: it transforms scalars or arrays into scalars/arrays according to a table. The difference between LIST and WLIST only affects the flow splitting logic, but the type system uses the same connection rules for both modes.

---

## 13. Syntax for Greek and Mathematical Symbols

In **node titles**, **value names in groups**, **column headers in mapping tables**, and **parameter names in outputs**, a special syntax is supported for displaying Greek letters and mathematical notations.

The system automatically replaces control sequences starting with the `$` symbol with the corresponding Unicode characters. This allows making schemes more visual and closer to standard mathematical and metrological notations.

### 13.1. Greek Letters (Lowercase)

| Code | Symbol | Name |
|---|---|---|
| `$alpha` | α | alpha |
| `$beta` | β | beta |
| `$gamma` | γ | gamma |
| `$delta` | δ | delta |
| `$epsilon` | ε | epsilon |
| `$zeta` | ζ | zeta |
| `$eta` | η | eta |
| `$theta` | θ | theta |
| `$iota` | ι | iota |
| `$kappa` | κ | kappa |
| `$lambda` | λ | lambda |
| `$mu` | μ | mu |
| `$nu` | ν | nu |
| `$xi` | ξ | xi |
| `$omicron` | ο | omicron |
| `$pi` | π | pi |
| `$rho` | ρ | rho |
| `$sigma` | σ | sigma |
| `$tau` | τ | tau |
| `$upsilon` | υ | upsilon |
| `$phi` | φ | phi |
| `$chi` | χ | chi |
| `$psi` | ψ | psi |
| `$omega` | ω | omega |

### 13.2. Greek Letters (Uppercase)

| Code | Symbol | Name |
|---|---|---|
| `$Alpha` | Α | Alpha |
| `$Beta` | Β | Beta |
| `$Gamma` | Γ | Gamma |
| `$Delta` | Δ | Delta |
| `$Epsilon` | Ε | Epsilon |
| `$Zeta` | Ζ | Zeta |
| `$Eta` | Η | Eta |
| `$Theta` | Θ | Theta |
| `$Iota` | Ι | Iota |
| `$Kappa` | Κ | Kappa |
| `$Lambda` | Λ | Lambda |
| `$Mu` | Μ | Mu |
| `$Nu` | Ν | Nu |
| `$Xi` | Ξ | Xi |
| `$Omicron` | Ο | Omicron |
| `$Pi` | Π | Pi |
| `$Rho` | Ρ | Rho |
| `$Sigma` | Σ | Sigma |
| `$Tau` | Τ | Tau |
| `$Upsilon` | Υ | Upsilon |
| `$Phi` | Φ | Phi |
| `$Chi` | Χ | Chi |
| `$Psi` | Ψ | Psi |
| `$Omega` | Ω | Omega |

### 13.3. Mathematical Symbols

| Code | Symbol | Meaning |
|---|---|---|
| `$e` | e | Euler's number (non-italic) |
| `$inf` | ∞ | Infinity |
| `$sqrt` | √ | Square root |
| `$sum` | ∑ | Sum |
| `$int` | ∫ | Integral |
| `$partial` | ∂ | Partial derivative |
| `$nabla` | ∇ | Nabla (gradient) |
| `$in` | ∈ | Belongs to set |
| `$notin` | ∉ | Does not belong |
| `$subset` | ⊂ | Subset |
| `$supset` | ⊃ | Superset |
| `$union` | ∪ | Set union |
| `$intersect` | ∩ | Set intersection |
| `$emptyset` | ∅ | Empty set |
| `$degree` | ° | Degree |
| `$plusmn` | ± | Plus-minus |
| `$times` | × | Multiplication (cross) |
| `$div` | ÷ | Division (obelus) |
| `$leq` | ≤ | Less than or equal |
| `$geq` | ≥ | Greater than or equal |
| `$neq` | ≠ | Not equal |
| `$approx` | ≈ | Approximately equal |

*Documentation is current as of the application version dated April 26, 2026.*
```