# Documentation

## Introduction

Amenodes is a web application for visual construction of computational circuits, focused on processing numerical data, including multi-valued arrays, and calculating metrological characteristics – measurement and rounding errors. The system is implemented as an interactive graph in which nodes perform specific transformations, and edges define the direction of data flow.

**General Application Structure**

- **Viewport** – an infinite field with panning (drag with right mouse button) and zooming (mouse wheel) capabilities.
- **Toolbar** – buttons for history management (Undo/Redo), creating basic nodes, exporting/importing schemas, and clearing autosave.
- **Nodes** – rectangular elements containing computation logic and user settings. Each node has one or more ports (small circles) located on the edges. Ports are used to create connections.
- **Edges** – colored lines connecting the output port of one node to the input port of another. The direction of data flow is from source to receiver.
- **Optimizations Panel** – contains a list of technical techniques for performance improvement, including an FPS meter and a design quality slider.
- **Status Indicators** – frames per second (FPS) counter, autosave notifications, performance test progress indicator.

**Operating Principle**

Data is transmitted over connections as **arrays of numbers** (double-precision floating point numbers). The "Number" node outputs a single value, the "Group" node outputs an array created from a user-entered list of numbers. Computational nodes accept one or more arrays as input and perform element-wise or folded operations, returning a new array. All calculations are performed automatically with each change to the graph structure (adding/removing nodes, changing parameters, reconnecting). Results are output in "Output" nodes, which display a "parameter – value" table.

**Data Types**

The system operates exclusively with numbers. Any non-numeric value (`NaN`) is ignored or treated as missing data. Empty inputs cause the node not to produce results (the "--" state).

**Important Node**

Each node can be marked as "important" (via the context menu invoked by clicking on a port). Visually, such a node is highlighted in blue. Functionally, the mark does not affect calculations but serves to draw attention in complex schemas.

---

## 1. Basic Concepts

### Ports and Edges

Each node has one or more output ports (circular markers) and no explicit input ports – inputs are represented by the node itself: any edge entering a node is considered a data source for it. Output ports differ in color:
- **Orange port** – main output. Present in all nodes (on the right edge, sometimes on other sides for connection convenience). The standard result of the node's operation is transmitted through it.
- **Blue port** – special output, available only in the "Map" node when the "Separate blue output" mode is enabled. Values for which no mapping rule is defined are transmitted through it.

An edge is created by dragging from the source's output port to any location on the destination node. After releasing the mouse button, the application checks the possibility of connection (absence of cycles and type compatibility) and, if successful, displays a line with an arrow indicating the direction.

Edge deletion is performed through the context menu invoked by right-clicking on the line. After confirmation, the edge disappears, and the data flow is restructured.

### Data Flow

Data propagates through the graph in topological sort order based on connections. Upon any change (change in node value, node addition/deletion, mapping table change), a full recalculation of all nodes is triggered, starting from sources ("Number", "Group" nodes) and ending with consumers ("Output", "Calc", "Map"). Recalculation is recursive: if a node depends on another, it will be recalculated after its dependencies are updated.

**Feature**: "Output" nodes do not participate in calculations of other nodes unless they are sources for others. However, the system allows connecting an "Output" node's output to another node's input – in this case, the values displayed in the output table will be transmitted as data. This design is useful for debugging or for cascading tables.

### Arrays and Scalars

As mentioned, all nodes operate with arrays. The "Number" node outputs an array of one element. The "Group" node outputs an array composed of listed elements. Computational nodes (including "Map" and "Calc") accept arrays and return arrays. The "Output" node accepts arrays and displays each element as a separate row in the table.

For operations requiring paired values (e.g., combined error for two inputs), the following rules apply:
- If both inputs are arrays of equal length, an element-wise operation is performed: result[i] = f(input1[i], input2[i]).
- If one input is an array (length N) and the second is a scalar (array of one element), the scalar is expanded to length N, and the operation is applied to each pair.
- If the array lengths differ but neither is a scalar, the smaller array is padded with zeros to the length of the larger array, and a warning is issued (visually absent, but zero padding is used in calculations).

For basic computational nodes, each input array is processed independently: the resulting array is constructed from the results of applying the operation to each element of the input array. If there are multiple inputs, the union (concatenation) of all input arrays is taken.

### Recalculation and Update

Recalculation is triggered in the following cases:
- Value change in "Number" or "Group" node.
- Adding/removing an element in "Group".
- Editing the table in "Map" or changing the operating mode.
- Creating or deleting an edge.
- Adding or deleting a node.
- Undo/Redo actions.
- Loading a schema from a file or from autosave.

All visual elements (node positions, edge lines, table contents) are updated after each recalculation. To improve performance, rendering may be deferred or virtualization applied (see Optimization section).

---

## 2. Number Node

**Purpose**: source of a single numeric value. Used for setting constants, initial parameters, coefficients.

**Appearance**: rectangle with an editable "Number" title, a numeric input field, and a standard orange output port.

**Parameters**:
- Title (text) – can be changed by double-clicking on the title or through in-place editing. Displayed with support for Greek letters (entering `$alpha` → α, etc.).
- Numeric value – entered in the input field. Supports integers and fractional numbers, negative values, exponential notation.

**Usage**:
1. Create a node via the "Number" button on the toolbar. The new node appears in the center of the visible area.
2. Drag the node by its title to change position.
3. Change the value – the result is immediately propagated to all connected nodes.
4. Change the title – useful for documentation (e.g., "Confidence interval", "Division value").

**Connections**:
- Multiple outgoing connections from one "Number" node to different receivers can be created – they all receive the same value.
- Incoming connections are prohibited (the node has no input ports). Attempting to connect anything to the "Number" node will be ignored.

**Features and Unusual Techniques**:
- Use as a scalar expander: if you connect the "Number" node to the "Combined error" node simultaneously with an array (e.g., from "Group"), the number will be expanded to the array's length, and the root of the sum of squares will be calculated for each pair.
- By creating several "Number" nodes with the same values, you can model constant reuse without creating extra connections (although this increases the number of objects).

**Exceptions and Errors**:
- Entering a non-numeric value (letters, empty string) results in the value 0.
- For very large or very small numbers, standard JavaScript limitations (IEEE 754) may cause loss of precision, but this is usually sufficient for metrological tasks.

**Tips**:
- Name nodes meaningfully so that in complex schemas it is clear what each constant means.
- To input Greek letters, use short names: `$mu`, `$sigma`, `$Delta`.

---

## 3. Group Node

**Purpose**: providing a list of values (ordered set of numbers) as a single array. Convenient for transmitting several measurements or a set of coefficients simultaneously.

**Appearance**: title "Group of numbers" (editable), below – a table of rows, each row contains an editable value name and a numeric field, and a delete button (except for the last row). At the bottom, a "+ Add value" button.

**Parameters**:
- Row name – arbitrary text, supports Greek characters. Displayed in the parameter label if the group is connected to an output.
- Value – number.

**Usage**:
1. Create via the "Group" button.
2. Add elements with the "+" button. A new element appears with the default name "Value N".
3. Change values – each element dynamically changes the output array.
4. Delete elements (except the last) – with the "✕" button in the row.

**Output Array**: the order of elements corresponds to the order of rows from top to bottom. The array length equals the number of rows.

**Connections**:
- Outgoing connections transmit the entire array as a whole.
- Incoming connections are not accepted.

**Features and Extended Usage**:
- Can be used to store measurement results, which are then processed by errors.
- Row names are displayed in the "Output" node as parameter names if the group is directly connected to the output. However, for displaying all array elements, the output does not use names – it only displays values with numbering "value 1", "value 2", etc. Group row names only have meaning within the group.
- When connecting "Group" → "Map", each array element will be passed through the mapping table.

**Tips**:
- For a large number of values (more than 10–20), it is preferable to use several "Group" nodes or combine with "Map" to avoid cluttering the interface. The node height grows with each element, which may impair visibility.
- Use meaningful row names if you plan to connect the group to a map (although the map does not use them) – for documentation.

---

## 4. Output Node

**Purpose**: visualization of data arrays in the form of a "Parameter – Value" table. Allows observing computation results.

**Appearance**: bluish title (editable), below it a table with two columns. Rows are automatically updated depending on the received data. The node has an orange output port through which the displayed data can be passed further.

**Parameters**:
- Title – automatically updates, showing the number of values (e.g., "Output (3 values)") if there is at least one input value. When there are no inputs, the title becomes "Output (empty)".
- Table – not manually editable. The "Parameter" column contains strings like "value 1", "value 2", etc. The "Value" column contains numeric values formatted to 6 decimal places.

**Usage**:
1. Create a node via the "Output" button.
2. Connect one or more sources to it (number, group, calculation results, map, etc.).
3. Observe the combined list of values: all numbers from all sources are concatenated into one array and displayed in the order of incoming connections (first values from the first connection, then from the second, etc.). Within one connection, the order is preserved (for a group – top to bottom, for an array from calculations – in index order).

**Connections**:
- There can be multiple inputs. Upon each update, the output recalculates the combined array.
- Outgoing connections transmit the same combined array that is displayed in the table. This allows organizing a chain of outputs or transferring data to further calculations.

**Features**:
- If there are no connections, the table displays one row "No connections" with the value "—".
- If any connection results in an empty array (e.g., "Calc" node without inputs), it does not add elements.
- Number formatting: `toFixed(6)` is used. For very large or very small numbers, this may be inconvenient, but all digits remain in memory exactly; only 6 decimal places are displayed.

**Unconventional Application**:
- Connecting an "Output" node's output to another output's input (cascade) allows combining tables. For example, you can make an "Intermediate Output" and a "Final Output", where the final one sums data from the intermediate one and some other sources.
- Through the output's outgoing connection, you can feed data into a map or into errors – this is equivalent to feeding the source data, but with the ability to see exactly what is being transmitted.

**Tips**:
- Place outputs on the right side of the schema to visually separate sources and processing from results.
- For debugging, connect a temporary output to key points in the graph, then delete it after verification.

---

## 5. Calc Node (Errors)

**Purpose**: calculation of metrological characteristics based on input arrays. Implements three formulas used in metrology and measurement theory.

**Appearance**: title (customizable), below – a block with the selected formula name, calculation result (array), and information about the number of inputs. The node has an orange output port.

**Formula Types**:

| Name | Scalar |
|-----------------------|------------------------------------------|
| Measurement error | x / 3 |
| Rounding error | x / √12 |
| Combined error | √(x₁² + x₂²) pairwise operation |

**Formula Selection**:
When creating a node via the context menu (click on another node's port), the user is prompted to select one of three error types. If the node is created separately (not via the menu), the menu must be used to change the type? In the current version, the type is set during creation and cannot be changed later. It is recommended to delete the node and create a new one with the desired formula.

**Behavior for Basic Errors**:
- Accept any number of inputs (1 or more).
- For each input, the array of values is extracted; all numbers from all inputs are combined into one large array (order: first all values of the first input, then the second, etc.).
- The operation is applied to each element of the combined array.
- The result is an array of the same length as the combined array.
- If there are no input data (no connections), the result will be `null`, and "--" is displayed in the block.

**Behavior for Combined Error**:
- Accepts exactly 1 or 2 inputs. With more inputs, calculations are not performed (result "--").
- **One input**: expects this input to provide an array of two numbers [a, b]. Then the result is a single number √(a² + b²). If the array has a different length, no result is formed.
- **Two inputs**: the element-wise processing rules described in the "Arrays and Scalars" section apply. The result is an array whose length equals the maximum length of the two input arrays, with element-wise calculation of √(x_i² + y_i²). When lengths do not match, the smaller array is padded with zeros.
- If one of the inputs is missing or both are missing, the result is "--".

**Connections**:
- There can be several inputs, all are processed according to the formula logic. For `sqrt_sum_sq`, more than two inputs are not supported (result undefined).
- Outgoing connections transmit the resulting array.

**Features and Non-obvious Possibilities**:
- Despite the metrological orientation, formulas can be used for any other purposes: for calculating Euclidean norm, for scaling, for normalization.
- The node can serve as an intermediate transformer for changing array dimensions.

**Tips**:
- To calculate systematic error, always use two inputs: first – measurement error, second – rounding error.
- If you need to calculate combined error for several channels, feed each channel as a pair of numbers or use several nodes in cascade.

---

## 6. Map Node

**Purpose**: transforming numbers according to a lookup table. Each input value `x` is mapped to an output `y` according to a user-defined rule. Unmapped values can either be passed through unchanged or directed to a separate output.

**Appearance**: title "Map" (editable), a table with two columns (headers also editable – default "x" and "y"), rows with numeric fields, row deletion buttons. At the bottom, a "+ Add rule" button and a mode switch: "Passthrough" / "Separate blue output".

**Parameters**:
- Column headers – allow giving meaningful names to input and output parameters (e.g., "Voltage, V" and "Current, A"). They do not affect calculations.
- Rule rows: each defines a pair (x, y). x values must be unique within the table. When attempting to enter a duplicate x, the change is blocked and the value reverts to the previous one.
- Unmapped value processing modes:
  - **Passthrough**: values not found in the table are passed through the main orange output unchanged.
  - **Separate blue output**: unmapped values are directed to an additional blue port (located on the right side, slightly below the main one). The main output only emits mapped values (y for matching x). If a value is mapped, it goes to the main output and is not duplicated in the blue output.

**Usage**:
1. Create a node via the map context menu.
2. Add rules: enter x and y. Integers and fractional numbers are allowed.
3. Connect a data source to the input (any edge entering the "Map" node).
4. Select the operating mode with the switch.
5. If the mode with separate output is selected, the blue port can be used to connect to another node.

**Output Arrays**:
- In passthrough mode: an array obtained as follows – for each input value `v`:
   - If `v` matches some x in the table, the corresponding y is placed in the output.
   - Otherwise, v is placed.
- Separate output mode:
   - Main output: an array of y for those v that matched x.
   - Blue output: an array of v that did not match any x.
   The order of elements in both outputs corresponds to the order of input values.

**Example**:
Table: (x=0 → y=10), (x=1 → y=20). Input: [0, 2, 1, 0]. Passthrough → output [10, 2, 20, 10]. Separate output: main [10, 20, 10], blue [2].

**Connections**:
- Can have multiple inputs (each input represents an array of values that will be processed sequentially).
- Main output (orange) is always present.
- Blue output appears only in "Separate blue output" mode and disappears when switching back to "Passthrough". When switching modes, existing connections using the blue port are automatically deleted to avoid dangling connections.

**Features and Advanced Techniques**:
- Can be used for piecewise linear approximation by setting discrete points.
- Through the map, you can implement a value filter, discarding unnecessary ones (separate output mode plus ignoring the main output).
- If you need to transform all values according to a single law, it is better to use errors (division by a constant) or create multiple map rules.
- Editable headers allow documenting physical meaning: for example, "Measured value" (x) and "True value" (y).

**Precautions**:
- Uniqueness of x is strictly controlled. When attempting to create a duplicate, the change is rolled back. If several identical x are needed, grouping or multiple maps should be used.
- With a large number of rules (tens), the node height becomes significant, which may impede work. It is recommended to split into several maps.
- Switching mode from separate output to passthrough deletes the blue port and all edges connected to it. Be careful: if you used the blue output in calculations, they will be disrupted.

**Tips**:
- Use separate output mode for detecting anomalous values (outside the table range).
- For simple reassignment of a single value (e.g., replacing 0 with 1), add one rule and pass the remaining values through passthrough.
- When working with arrays where performance is important, note that the map performs a linear search through the table (O(N rules) per element). With very large tables (hundreds of rules) and millions of elements, performance may degrade, but in typical scenarios this is unnoticeable.

---

## 7. Working with Connections

### Creating an Edge
1. Hover the cursor over the output port (circle) of the source node.
2. Press the left mouse button on the port and, without releasing, drag towards the destination node.
3. Release the button when the cursor is over the area of the destination node (any part of the rectangle).
4. Upon successful connection, a line with an arrow appears, and the system recalculates values.

**Note**: if you simply click on the port without dragging, after a short delay a context menu will open for creating a new node and automatically connecting it.

### Deleting an Edge
1. Hover the cursor over the edge line. It will highlight with thickening.
2. Press the right mouse button.
3. The edge disappears, and nodes are recalculated.

### Port Context Menu
If you click on a port (without dragging), a menu appears allowing you to:
- Create a new node ("Number", "Group", "Output", any type of "Calc", "Map") and automatically connect the original node to the new one.
- Mark the current node as "important" or remove the "important" mark.
- Auxiliary functions.

The menu is useful for quickly extending the schema without having to manually add nodes through the toolbar and then create connections.

### Limitations
- Multiple connections between the same ports are not allowed (only one connection from source to destination can be created).
- Creation of cyclic dependencies is not allowed (see "Cyclic Dependency Problem" section).
- A node cannot be connected to itself.
- The destination must be one of the types: `calc`, `map`, `output`. The source can be any type, including `output`.

---

## 8. History and Autosave

**History (Undo/Redo)**:
- Each action that changes the graph state (adding/deleting a node or edge, moving a node, editing values, changing tables) is saved in the history stack.
- The maximum history depth by default is 50 steps. It can be reduced (via optimizations) to 20 to save memory.
- "Undo" and "Redo" buttons on the toolbar allow rolling back/repeating changes.
- Node movements are also saved in history (each movement after mouse release creates a save point).

**Autosave**:
- Upon each graph change, the state is automatically saved to the browser's `localStorage`.
- When loading the page, if data exists in storage, it is restored.
- Viewport position (offset and zoom) and current design quality are also saved.
- The autosave indicator appears in the lower left corner for 1.5 seconds.
- The "Clear saved" button deletes the autosave from `localStorage`. After that, upon page reload, the schema will not be restored (unless an export was made).

**Export and Import**:
- Schema files have the extension `.amnk` (JSON format).
- Export saves all nodes, edges, their positions, states (importance, titles, values, tables), viewport settings, and design quality.
- Import replaces the current schema with the loaded one. Before importing, it is recommended to save the current schema via export, since undo after import works, but only within the new schema (the old one is lost).

---

## 9. Cyclic Dependency Problem

**Cycle Definition**: the presence of a path along edges from node A to node B and back to A (e.g., A → B → C → A). Under such conditions, node A's value depends on itself, leading to infinite recalculation or undefined behavior.

**Why cycles are dangerous**:
- In an uncontrolled environment, a cycle would cause infinite recursion, stack overflow, or interface freeze.

If a cycle already exists (for example, when loading from a file where it was recorded due to manual editing or an error), the system will not automatically break it, but calculations may behave unpredictably (some nodes may not receive values because recursion is limited by traversing visited vertices). Thus, a cyclic schema will not cause a crash, but the data will be incorrect. It is recommended to avoid cycles and check the schema for cycles when importing.

**Tip**: Always design the schema as a directed acyclic graph. If you need feedback, implement it through explicit value copying or external calculation.

---

## 10. Typical User Errors

1. **Creating a cycle** – the user attempts to connect a node so that it depends on itself. The system blocks with a warning. Solution: redesign the data flow.

2. **Empty output due to lack of connections** – the "Output" node shows "No connections". The user forgot to create a connection. Simple connection solves the problem.

3. **Misinterpretation of errors** – it is important to understand the metrological meaning.

4. **Forgetting to save the schema before clearing autosave** – pressing "Clear saved" deletes the data, and after reload the schema is lost. Always export important schemas to a file.

5. **Moving a node by a control element** – if you start dragging from a number input field or table header, the node does not move. You need to drag the title area (the colored strip with the name).

6. **Attempting to connect a node to an incompatible type** – for example, connecting an error output to a number. The system silently does not create the connection. The user may think the connection is not working. In fact, allowed destinations are only `calc`, `map`, `output`.

7. **Using the "Group" node to transmit values through a map with loss of names** – group row names are not transmitted to the map and are not preserved in the output. For identification, use separate outputs after the map.

8. **Unsuccessful zooming and panning** – the user may accidentally move the workspace far beyond the nodes. Tip: place new nodes in the center of visibility.

9. **Large number of nodes without virtualization** – with 100+ nodes, the interface may slow down. Enable the "Virtualization (culling invisible nodes)" optimization in the optimizations panel.

10. **Expecting that the value in a port can be edited** – ports are not editable; they are only for creating connections.

---

## 11. Performance Optimizations

The Optimizations panel ("⚡" button at the bottom right) provides 19 methods for performance improvement. Some of them are applied immediately after enabling, others require recalculation of the impact via the "Recalculate optimization impact" button.

### Complete List of Methods

| # | Name | Operating Principle | Effectiveness | When to Enable |
|---|------|---------------------|---------------|----------------|
| 0 | Virtualization (culling invisible nodes) | Only nodes that fall into the visible area of the screen plus a small margin (300 pixels) are rendered. The rest are removed from the DOM. | High. With 200+ nodes, FPS can increase by 200–500%. | Schemas with a large number of nodes (more than 50). |
| 1 | GPU transforms (translate3d) | Uses CSS `transform: translate3d()` property for canvas shifting, utilizing GPU hardware acceleration. | Medium. Makes panning smoother, especially on mobile devices. | Always, if no artifacts (rare). |
| 2 | Mouse event throttling | Limits mouse movement processing frequency to about 60 times per second. Not fully implemented in code (only in benchmark, not in main logic). | - | IN DEVELOPMENT |
| 3 | RAF batch update | Groups DOM changes and applies them once per frame. | - | Used forcibly |
| 4 | Node height caching | After the first calculation of node height (depending on the number of elements), the result is saved in `cachedNodeHeights`. On subsequent `getNodeHeight` calls, the cache is used. Height is recalculated only when node content changes (invalidation). | High. Speeds up rendering and visibility determination. | Always useful. Enabled by default. |
| 5 | will-change: transform | Adds CSS `will-change: left, top` property to each node, warning the browser about upcoming position changes. The browser may promote the node to a separate layer. | Medium on new browsers. May worsen memory with very many nodes. | When actively moving nodes; can be turned off if FPS drops. |
| 6 | Passive event listeners | wheel, touchstart events with `{ passive: true }` flag for improved scrolling. | - | IN DEVELOPMENT |
| 7 | Simplify shadows during dragging | Disables CSS shadows while dragging nodes. In the current version, shadows are controlled via classes, but there is no special toggle. | - | IN DEVELOPMENT |
| 8 | Deferred edge rendering | Lines are drawn with low priority. | - | IN DEVELOPMENT |
| 9 | CSS containment (contain: layout) | Adds `contain: layout paint` to each node, isolating its layout and repaint. | Medium. Especially useful with a large number of independent blocks. | With 50+ nodes. |
| 10 | Render debouncing | Delays rendering until user actions cease. | - | IN DEVELOPMENT |
| 11 | getBoundingClientRect cache | Stores element coordinates for quick access. | - | IN DEVELOPMENT |
| 12 | Pointer-events on edge layer | Edges have `pointer-events` set to `visibleStroke` so they respond to right clicks but do not block node clicks. | Very low. | Can always be enabled. |
| 13 | Lazy calculations (setTimeout) | Heavy recalculations are performed in the next tick. | - | IN DEVELOPMENT |
| 14 | Typed arrays for positions | Uses Float32Array to store coordinates. | - | IN DEVELOPMENT |
| 15 | History limit | Reduces the maximum Undo/Redo history depth from 50 to 20 steps. Reduces memory consumption. | Low. Useful on weak devices with limited memory. | If the schema is very large (hundreds of nodes) or the device is weak. |
| 16 | Text cache | Caches string values for faster operation. | - | IN DEVELOPMENT |
| 17 | WebGL instancing | Uses WebGL for mass rendering of thousands of nodes. | - | IN DEVELOPMENT |
| 18 | Design quality | Slider from 0 to 100%. At lower values, CSS decoration is simplified/removed: shadows, rounding, gradients, blur, transparency. At 0%, the `design-quality-extreme` class is enabled – a black-and-white style without shadows, borders, rounding, all backgrounds become solid. | Maximum. On weak devices, can increase FPS by 3–5 times by reducing repaints. | If baseline performance is low (FPS < 30) and the schema is complex. |

### Design Quality Slider

This slider (#18) controls the visual style of the entire page. Values:
- 100% – full style: rounded corners, shadows, gradients, semi-transparent backgrounds, blur.
- 81–99% – medium quality (`design-quality-2` class): minimal shadows, small rounding.
- 51–80% – low quality (`design-quality-1` class): almost no shadows, flat corners.
- 0–50% – extreme mode (`design-quality-extreme`): completely flat black style, all decorative elements removed, backgrounds solid, even edge lines become bright orange without shadows.

Changing quality is applied immediately after moving the slider. Affects visual perception but can significantly increase FPS on weak devices.

### Optimizations Panel Controls

- **Checkboxes** – enable/disable the corresponding method.
- **Quality slider** – applied independently when moved.
- **"APPLY SELECTED" button** – applies all selected methods (including history limit, CSS properties, virtualization, etc.).
- **"Recalculate optimization impact" button** – runs a benchmark: measures baseline FPS without optimizations, then sequentially enables each method (if marked as implemented) and measures the gain. Results are displayed in the panel as "Real FPS gain: +X%". After the test completes, optimizations can be applied.
- **Progress indicator** in the upper right corner shows test status.

**Tip**: On first launch, it is recommended to wait for the automatic testing to complete (about 5–10 seconds) and then see which methods provide the greatest gain on your device. Enable them. On weak devices, be sure to set design quality to 20–50% and enable virtualization.

---

## 12. Tips for Effective Use

1. **Use data grouping** – instead of a dozen "Number" nodes for each value, combine them into one "Group" node. This reduces the number of elements on the screen and simplifies connections.

2. **Design flow from left to right** – place sources (numbers, groups) on the left, transformations (maps, errors) in the center, outputs on the right. This improves readability.

3. **Document the schema** – change node titles to meaningful names (e.g., "Channel 1 error", "Temperature coefficient"). Titles are saved in the file.

4. **Avoid cycles** – always check that connections form an acyclic graph. If you need to use an output value back, copy the data through a second similar node or use a separate output for observation.

5. **Export important schemas** – autosave may be accidentally cleared or overwritten. Regularly save copies via "Export".

6. **For debugging** – temporarily connect an output to the interesting point of the graph to see intermediate values. After debugging, you can disconnect the output or leave it for monitoring.

7. **Optimize when necessary** – if the interface starts to slow down, open the optimizations panel, run the recalculation, and enable recommended methods. Most often useful are virtualization, design quality (set to 20–50%), and `contain: layout`.

8. **Don't be afraid to experiment** – thanks to history (Undo/Redo) and autosave, you can always go back a step. Try different map configurations, different error types.

---

## 13. Syntax for Greek and Mathematical Symbols

In **node titles**, **value names in groups**, **map column headers**, and **parameter names in output**, a special syntax is supported for displaying Greek letters and mathematical notations.

The system automatically replaces control sequences starting with the `$` symbol with the corresponding Unicode characters. This allows making schemas more visual and closer to standard mathematical and metrological notations.

### 13.1. Greek Letters (Lowercase)

| Code | Symbol | Name |
|------|--------|------|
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
|------|--------|------|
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
|------|--------|---------|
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
| `$union` | ∪ | Union of sets |
| `$intersect` | ∩ | Intersection |
| `$emptyset` | ∅ | Empty set |
| `$degree` | ° | Degree |
| `$plusmn` | ± | Plus-minus |
| `$times` | × | Multiplication (cross) |
| `$div` | ÷ | Division (obelus) |
| `$leq` | ≤ | Less than or equal to |
| `$geq` | ≥ | Greater than or equal to |
| `$neq` | ≠ | Not equal to |
| `$approx` | ≈ | Approximately equal to |

*Documentation is current as of the application version dated April 26, 2026.*