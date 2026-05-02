## Quick Start

A quick guide to get started in 1 minute.

### 1. Canvas Basics
- **Panning**: drag with the **right** mouse button.
- **Zooming**: mouse wheel.

### 2. Creating and Connecting Nodes
1. **Add a node** – buttons on the toolbar (`Number`, `Group`, `Output`, etc.).
2. **Connect** – hold the left mouse button on the **output port** (circle) of one node and release over the area of another node.
3. **Delete a connection** – right-click on the connection line → confirm.

### 3. Data Types
- **Number** – a single value (`Number` node).
- **Constant** – a fixed number, the value is set upon creation and cannot be changed by clicking on the node.
- **Array** – a list of numbers (`Group` node or calculation result).
- **Output** – displays any array as a table.

### 4. Main Nodes for Calculations
- **Uncertainties**.
- **Mapping** – `x → y` lookup table (modes: passthrough or separate output for unmatched values).

### 5. Saving and Importing
- **Autosave** – works automatically in the browser.
- **Export/Import** – buttons on the toolbar, `.amnk` format.

### 6. Undo Actions
- **Undo/Redo** buttons on the toolbar (history up to 50 steps).

### 💡 Tip
Drag nodes by the **colored title bar**, not by the input fields or tables.

> Read more about each node and optimizations in the full documentation.

---

# Documentation

## Introduction

Amenodes is a web application for visually constructing computational schemes, focused on processing numerical data, including multi-valued arrays, and calculating metrological characteristics – measurement and rounding uncertainties. The system is implemented as an interactive graph, where nodes perform specific transformations and edges (connections) define the direction of the data flow.

**Application Structure**

- **Work Area (Viewport)** – an infinite field with panning (right mouse button drag) and zooming (mouse wheel).
- **Toolbar** – buttons for history management (Undo/Redo), creating basic nodes, exporting/importing the scheme, and clearing autosave.
- **Nodes** – rectangular elements containing computation logic and user settings. Each node has one or more ports (small circles) located on the edges. Ports are used to create connections.
- **Connections** – colored lines connecting the output port of one node to the input port of another. The direction of data flow is from source to receiver.
- **Optimizations Panel** – contains a list of techniques to improve performance, including an FPS meter and a design quality slider.
- **Status Indicators** – frames per second (FPS) counter, autosave notifications, performance test progress indicator.

**How It Works**

Data is transmitted over connections as **arrays of numbers** (double-precision floating point number). The `Number` node outputs a single value, the `Group` node outputs an array created from a user-entered list of numbers. Computational nodes take one or more arrays as input and perform element-wise or folded operations, returning a new array. All calculations are performed automatically with every change to the graph structure (adding/deleting nodes, changing parameters, reconnecting). Results are displayed in `Output` nodes, which show a `parameter – value` table.

**Data Types**

The system operates exclusively on numbers. Any non-numeric value (`NaN`) is ignored or treated as missing data. Empty inputs cause the node to produce no results (`--` state).

**Important Node**

Each node can be marked as "important" (via the context menu invoked by clicking on a port). Visually, such a node is highlighted with a blue glow. Functionally, the flag does not affect calculations but serves to draw attention in complex schemes.

---

## Basic Concepts

### Ports and Connections

Each node has one or more output ports (round markers) and no explicit input ports – inputs are represented by the node itself: any connection entering a node is considered a data source for it. Output ports differ in color:
- **Orange port** – main output. Present on all nodes (on the right edge, sometimes on other sides for connection convenience). The standard result of the node is transmitted through it.
- **Blue port** – special output, available only for the `Mapping` node when "Separate blue output" mode is enabled. Values for which no mapping rule is defined are transmitted through it.

A connection is created by dragging from the source node's output port to any area of the destination node. Upon releasing the mouse button, the application checks the possibility of the connection (no cycles and type compatibility) and, if successful, displays a line with an arrow indicating direction.

Deleting a connection is done through the context menu invoked by right-clicking on the line. After confirmation, the connection disappears and the data flow is restructured.

### Data Flow

Data propagates through the graph according to topological order based on connections. Upon any change (changing a node's value, adding/deleting a node, changing the mapping table), a complete recalculation of all nodes is triggered, starting from sources (`Number`, `Group` nodes) and ending with consumers (`Output`, `Uncertainties`, `Mapping`). Recalculation is recursive: if a node depends on another, it will be recalculated after its dependencies are updated.

**Peculiarity**: `Output` nodes do not participate in the calculations of other nodes unless they are sources for others. However, the system allows connecting the output of an `Output` node to the input of another node – in this case, the values displayed in the output table will be transmitted as data. This design is useful for debugging or for cascading tables.

### Arrays and Scalars

As mentioned, all nodes operate on arrays. The `Number` node outputs an array of one element. The `Group` node outputs an array composed of the listed elements. Computational nodes (including `Mapping` and `Uncertainties`) take arrays and return arrays. The `Output` node takes arrays and displays each element as a separate row in a table.

For operations requiring paired values (e.g., combined uncertainty for two inputs), the following rules apply:
- If both inputs are arrays of the same length, an element-wise operation is performed: result[i] = f(input1[i], input2[i]).
- If one input is an array (length N) and the second is a scalar (array of one element), the scalar is expanded to length N, and the operation is applied to each pair.
- If the lengths of the arrays differ, but neither is a scalar, the smaller array is padded with zeros to the length of the larger one, and a warning is issued (visually absent, but zero padding is used in calculations).

For basic computational nodes, each input array is processed independently: the resulting array is built from the results of applying the operation to each element of the input array. If there are multiple inputs, the union (concatenation) of all input arrays is taken.

### Recalculation and Update

Recalculation is triggered in the following cases:
- Changing the value in a `Number` or `Group` node.
- Adding/deleting an element in a `Group`.
- Editing the table in a `Mapping` node or changing its mode.
- Creating or deleting a connection.
- Adding or deleting a node.
- Undo/Redo.
- Loading a scheme from a file or from autosave.

All visual elements (node positions, connection lines, table contents) are updated after each recalculation. To improve performance, rendering may be deferred or virtualization applied (see the Optimizations section).

---

## Node `Number`

**Purpose**: source of a single numeric value. Used to set constants, initial parameters, coefficients.

**Appearance**: rectangle with editable header `Number`, a number input field, and a standard orange output port.

**Parameters**:
- Header (text) – can be changed by double-clicking the header or through in-place editing. Displayed with support for Greek letters (entering `$alpha` → α, etc.).
- Numeric value – entered in the input field. Integer and fractional numbers, negative values, and exponential notation are supported.

**Usage**:
1. Create a node using the `Number` button on the toolbar. A new node appears in the center of the visible area.
2. Drag the node by its header to change its position.
3. Change the value – the result is immediately propagated to all connected nodes.
4. Change the header – useful for documentation (e.g., "Confidence interval", "Resolution").

**Connections**:
- Multiple outgoing connections can be created from a single `Number` node to different receivers – they will all receive the same value.
- Incoming connections are forbidden (the node has no input ports). Attempting to connect something to the `Number` node will be ignored.

**Features and Unusual Techniques**:
- Use as a scalar expander: if you connect a `Number` node to a `Combined Uncertainty` node together with an array (e.g., from a `Group`), the number will be expanded to the length of the array and the root sum square will be computed for each pair.
- By creating several `Number` nodes with same values, you can model reuse of a constant without creating extra connections (although this increases the number of objects).

**Exceptions and Errors**:
- Entering a non-numeric value (letters, empty string) results in the value 0.
- For very large or very small numbers, standard JavaScript limits (IEEE 754) may cause loss of precision, but this is usually sufficient for metrological tasks.

**Tips**:
- Name nodes meaningfully so that in complex schemes it is clear what each constant means.
- To enter Greek letters, use short names: `$mu`, `$sigma`, `$Delta`.

> Note: if you need a value that will not be changed frequently, consider using the `Constant` node.

---

## Node `Constant`

**Purpose**: source of a fixed numeric value that is not intended to be changed often. It differs from the `Number` node in visual presentation: the value is displayed in a large font in the center of the node, not in an input field. Editing the value occurs by clicking on the number itself.

**Appearance**: header `Constant` (editable), below it a large centered number in a frame. The node has an orange output port.

**Parameters**:
- Header – editable by double-clicking, supports Greek symbols.
- Value – set upon creation through a modal window.

**Usage**:
1. Create using the `Constant` button on the toolbar.
2. In the pop-up window, enter a value (integer or fractional). Pressing Enter or the OK button creates the node with the specified number.

**Connections**:
- Can have multiple outgoing connections (like the `Number` node).
- Incoming connections are forbidden.

**Difference from the `Number` node**:
- Number has an input field that can be edited.
- Constant is more compact and visually distinct, suitable for immutable parameters (coefficients, thresholds, reference values).
- Constant does not allow entering non-numeric values – on input error, 0 is set.

**Tips**:
- Use constant for values that will not be adjusted frequently during scheme debugging.
- For dynamic parameters (e.g., measurement result), use the `Number` node – it is more convenient to change.

---

## Node `Group`

**Purpose**: providing a list of values (ordered set of numbers) as a single array. Convenient for transmitting multiple measurements or a set of coefficients simultaneously.

**Appearance**: header `Group of numbers` (editable), below it a table of rows, each row contains an editable value name and a numeric field, as well as a delete button (except for the last row). At the bottom there is an `+ Add value` button.

**Parameters**:
- Row name – arbitrary text, supports Greek symbols. Displayed in the parameter label if the group is connected to an output.
- Value – number.

**Usage**:
1. Create using the `Group` button.
2. Add elements using the `+` button. A new element appears with the default name `Value N`.
3. Change values – each element dynamically changes the output array.
4. Delete elements (except the last) – using the `✕` button in the row.

**Output array**: the order of elements corresponds to the order of rows from top to bottom. The array length equals the number of rows.

**Connections**:
- Outgoing connections transmit the entire array.
- Incoming connections are not accepted.

**Features and Advanced Usage**:
- Can be used to store measurement results that are then processed by uncertainties.
- Row names are displayed in the `Output` node as parameter names if the group is connected directly to the output. However, for outputting all array elements, the output does not use names – it only displays values with numbering `value 1`, `value 2`, etc. The group's row names only have meaning inside the group.
- When connecting `Group` → `Mapping`, each array element will be passed through the lookup table.

**Tips**:
- For a large number of values (more than 10–20), it is preferable to use several `Group` nodes or combine with `Mapping` to avoid cluttering the interface. The node height grows with each element, which can impair visibility.
- Use meaningful row names if you plan to connect the group to a map (although the map does not use them) – for documentation.

---

## Node `Output`

**Purpose**: visualization of data arrays as a `Parameter – Value` table. Allows observing calculation results.

**Appearance**: bluish header (editable), below it a table with two columns. Rows are automatically updated depending on the received data. The node has an orange output port through which the displayed data can be transmitted further.

**Parameters**:
- Header – automatically updated, showing the number of values (e.g., `Output (3 values)`), if there is at least one input value. When there are no inputs, the header becomes `Output (empty)`.
- Table – not manually editable. The `Parameter` column contains strings like `value 1`, `value 2`, etc. The `Value` column contains numeric values formatted to 6 decimal places.

**Usage**:
1. Create a node using the `Output` button.
2. Connect one or more sources to it (number, group, calculation results, mapping, etc.).
3. Observe the combined list of values: all numbers from all sources are concatenated into a single array and displayed in the order of connections (first values from the first connection, then from the second, etc.). Within a single connection, the order is preserved (for a group – top to bottom, for an array from calculations – by index order).

**Connections**:
- There can be multiple inputs. On each update, the output recalculates the combined array.
- Outgoing connections transmit the same combined array displayed in the table. This allows chaining outputs or passing data to further calculations.

**Features**:
- If there are no connections, the table displays one row `No connections` with value `—`.
- If any connection results in an empty array (e.g., `Uncertainties` node with no inputs), it adds no elements.
- Number formatting: `toFixed(6)` is used. For very large or small numbers, this may be inconvenient, but all digits remain exactly in memory; only 6 digits after the decimal point are displayed.

**Unconventional Use**:
- Connecting the output of an `Output` node to the input of another output (cascading) allows combining tables. For example, you can make an `Intermediate Output` and a `Final Output`, where the final output aggregates data from the intermediate one and some other sources.
- Via the output node's output, you can feed data into a mapping node or into uncertainties – this is equivalent to feeding the original data, but with the ability to see exactly what is being transmitted.

**Tips**:
- Place outputs on the right side of the scheme to visually separate sources and processing from results.
- For debugging, connect a temporary output to key points in the graph, then delete it after verification.

---

## Node `Uncertainties` (Calc)

**Purpose**: calculation of metrological characteristics based on input arrays. Implements three formulas used in metrology and measurement theory.

**Appearance**: customizable header, below it a block with the name of the selected formula, the calculation result (array), and information about the number of inputs. The node has an orange output port.

**Formula Types**:

| Name | Formula |
|------------------------|------------------------------------------|
| Measurement uncertainty | x / 3 |
| Rounding uncertainty | x / √12 |
| Combined uncertainty | √(x₁² + x₂²) pairwise operation |

**Selecting a Formula**:
When creating a node via the context menu (click on another node's port), the user is prompted to select one of the three uncertainty types. If the node is created separately (not via the menu), you need to use the menu to change the type? In the current version, the type is set upon creation and cannot be changed later. It is recommended to delete the node and create a new one with the desired formula.

**Behavior for Basic Uncertainties**:
- Accept any number of inputs (1 and more).
- For each input, the array of values is extracted; all numbers from all inputs are concatenated into one large array (order: first all values of the first input, then the second, etc.).
- The operation is applied to each element of the concatenated array.
- The result is an array of the same length as the concatenated array.
- If there are no input data (no connections), the result will be `null`, and `--` is displayed in the block.

**Behavior for Combined Uncertainty**:
- Accepts exactly 1 or 2 inputs. With more inputs, no calculations are performed (result `--`).
- **One input**: this input is expected to provide an array of two numbers [a, b]. Then the result is a single number √(a² + b²). If the array has a different length, no result is formed.
- **Two inputs**: the element-wise processing rules described in the "Arrays and Scalars" section apply. The result is an array whose length equals the maximum length of the two input arrays, with element-wise calculation of √(x_i² + y_i²). If lengths differ, the smaller array is padded with zeros.
- If one of the inputs is absent or both are absent, the result is `--`.

**Connections**:
- There can be several inputs; all are processed according to the formula's logic. For `sqrt_sum_sq`, more than two inputs are not supported (result undefined).
- Outgoing connections transmit the resulting array.

**Features and Non-obvious Possibilities**:
- Despite the metrological focus, the formulas can be used for any other purpose: for calculating Euclidean norm, scaling, normalization.
- The node can serve as an intermediate transformer to change the dimensionality of an array.
- **According to the current type system**, uncertainties can be connected to other uncertainties, allowing chains of calculations.

**Tips**:
- To calculate systematic uncertainty, always use two inputs: first – measurement uncertainty, second – rounding uncertainty.
- If you need to calculate combined uncertainty for several channels, feed each channel as a pair of numbers or use several nodes in cascade.

---

## Node `Mapping` (Map)

**Purpose**: transforming numbers according to a lookup table. Each input value `x` is mapped to an output `y` according to a user-defined rule. Unmapped values can either be passed through unchanged or directed to a separate output.

**Appearance**: header `Mapping` (editable), a table with two columns (the headers are also editable – by default `x` and `y`), rows with numeric fields, delete row buttons. At the bottom there is a `+ Add rule` button and a mode switch: `Passthrough` / `Separate blue output`.

**Parameters**:
- Column headers – allow giving meaningful names to the input and output parameters (e.g., "Voltage, V" and "Current, A"). Do not affect the calculations themselves.
- Rule rows: each defines a pair (x, y). x values must be unique within the table. When attempting to enter a duplicate x, the change is blocked and the value reverts to the previous one.
- Modes for processing unmapped values:
  - **Passthrough**: values not found in the table are passed through the main orange output unchanged.
  - **Separate blue output**: unmapped values are directed to an additional blue port (located on the right side, slightly below the main one). The main output outputs only mapped values (y for matching x). If a value is mapped, it goes to the main output and is not duplicated in the blue output.

**Usage**:
1. Create a node via the mapping context menu.
2. Add rules: enter x and y. Integers and fractional numbers are allowed.
3. Connect a data source to the input (any connection entering the `Mapping` node).
4. Select the operation mode using the switch.
5. If the mode with separate output is selected, you can use the blue port to connect to another node.

**Output Arrays**:
- In passthrough mode: an array obtained as follows – for each input value `v`:
   - If `v` matches some x in the table, the corresponding y is placed in the output.
   - Otherwise, v is placed.
- Separate output mode:
   - Main output: an array of y for those v that matched x.
   - Blue output: an array of v that did not match any x.
   The order of elements in both outputs corresponds to the order of incoming input values.

**Example**:
Table: (x=0 → y=10), (x=1 → y=20). Input: [0, 2, 1, 0]. Passthrough → output [10, 2, 20, 10]. Separate output: main [10, 20, 10], blue [2].

**Connections**:
- Can have multiple inputs (each input represents an array of values that will be processed sequentially).
- The main output (orange) is always present.
- The blue output appears only in `Separate blue output` mode and disappears when switching back to `Passthrough`. When switching modes, existing connections using the blue port are automatically deleted to avoid dangling connections.

**Features and Advanced Techniques**:
- Can be used for piecewise linear approximation by setting discrete points.
- Through a mapping node, you can filter values, discarding unwanted ones (separate output mode plus ignoring the main output).
- If you need to transform all values according to a single law, it is better to use uncertainties (division by a constant) or create several mapping rules.
- Editable headers allow documenting the physical meaning: e.g., "Measured value" (x) and "True value" (y).
- **According to the current type system**, mappings can receive inputs from other mappings and uncertainties, and pass results to other mappings and uncertainties, allowing chains of transformations.

**Caveats**:
- Uniqueness of x is strictly controlled. When attempting to create a duplicate, the change is rolled back. If multiple identical x are needed, grouping or several mapping nodes should be used.
- With a large number of rules (tens), the node height becomes significant, which can hinder work. It is recommended to split into several maps.
- Switching mode from separate output to passthrough deletes the blue port and all edges connected to it. Be careful: if you used the blue output in calculations, they will be disrupted.

**Tips**:
- Use separate output mode to detect anomalous values (those outside the table).
- For simple remapping of a single value (e.g., replacing 0 with 1), add one rule, and let other values pass through.
- When working with arrays where performance matters, keep in mind that the mapping node performs a linear search through the table (O(N rules) per element). With very large tables (hundreds of rules) and millions of elements, performance may decrease, but in typical scenarios this is unnoticeable.

---

## Working with Connections

### Creating a Connection
1. Hover the cursor over the output port (circle) of the source node.
2. Press the left mouse button on the port and, without releasing, drag towards the receiver node.
3. Release the button when the cursor is over the area of the receiver node (any part of the rectangle).
4. If the connection is successful, a line with an arrow will appear, and the system will recalculate the values.

**Note**: if you simply click on a port without dragging, after a short delay a context menu will open to create a new node and automatically connect it.

### Deleting a Connection
1. Hover the cursor over the connection line. It will be highlighted by thickening.
2. Right-click.
3. The connection will disappear, and the nodes will recalculate.

### Port Context Menu
If you click (not drag) on a port, a menu appears allowing you to:
- Create a new node (`Number`, `Group`, `Output`, `Uncertainties` of any type, `Mapping`) and automatically connect the original node to the new one.
- Mark the current node as "important" or unmark it as "important".
- Auxiliary functions.

The menu is useful for quickly expanding the scheme without having to manually add nodes via the toolbar and then create connections.

### Restrictions
- Multiple connections between the same ports are not allowed (only one connection can be created from source to receiver).
- Creating cyclic dependencies is not allowed (see the "Problem of Cyclic Dependencies" section).
- You cannot connect a node to itself.
- The receiver must be of an allowed type. You cannot connect a source to a `Number` or `Group` node, as they are not receivers.
- The type system may prohibit a connection if types are incompatible (see section 12).

---

## History and Autosave

**History (Undo/Redo)**:
- Every action that changes the graph state (adding/deleting a node or connection, moving a node, editing values, changing tables) is saved in the history stack.
- The maximum history depth by default is 50 steps. Can be reduced (via optimizations) to 20 to save memory.
- The `Undo` and `Redo` buttons on the toolbar allow rolling back/reapplying changes.
- Moving nodes is also saved in history (each movement after releasing the mouse creates a save point).

**Autosave**:
- On every graph change, the state is automatically saved to the browser's `localStorage`.
- When loading the page, if data exists in storage, it is restored.
- The viewport position (pan and zoom) and the current design quality are also saved.
- The autosave indicator appears in the lower left corner for 1.5 seconds.
- The `Clear saved` button deletes the autosave from `localStorage`. After that, when reloading the page, the scheme will not be restored (unless an export was made).

**Export and Import**:
- Scheme files have the extension `.amnk` (JSON format).
- Export saves all nodes, connections, their positions, states (importance, headers, values, tables), viewport settings, and design quality.
- Import replaces the current scheme with the loaded one. Before importing, it is recommended to save the current scheme via export, since undo after import works, but only within the new scheme (the old one is lost).

---

## The Problem of Cyclic Dependencies

**Definition of a cycle**: the existence of a path via connections from node A to node B and back to A (e.g., A → B → C → A). Under such conditions, the value of node A depends on itself, leading to infinite recalculation or indeterminacy.

**Why cycles are dangerous**:
In an uncontrolled environment, a cycle would cause infinite recursion, stack overflow, or interface freeze.

If a cycle already exists (e.g., when loading from a file where it was written due to manual editing or error), the system will not automatically break it, but calculations may behave unpredictably (some nodes will not receive values, as recursion is limited by traversing visited vertices). Thus, a cyclic scheme will not cause a crash, but the data will be incorrect. It is recommended to avoid cycles and, when importing, check the scheme for cycles.

**Tip**: Always design the scheme as a directed acyclic graph. If you need feedback, implement it through explicit copying of values or external calculation.

---

## Typical User Errors

1. **Creating a cycle** – the user tries to connect a node so that it depends on itself. The system blocks with a warning. Solution: redesign the data flow.

2. **Empty output due to missing connections** – the `Output` node shows "No connections". The user forgot to create a connection. Simple connection solves the problem.

3. **Incorrect interpretation of uncertainties** – it is important to understand the metrological meaning.

4. **Forgetting to save the scheme before clearing autosave** – pressing `Clear saved` deletes the data, and after reloading the scheme is lost. Always export important schemes to a file.

5. **Moving a node by an element of control** – if you start dragging from a number input field or from a table header, the node does not move. You need to drag exactly by the header area (the colored bar with the name).

6. **Trying to connect a node to an incompatible type** – for example, connecting an uncertainty output to a number. The system does not create the connection, because a number is not a receiver. Allowed receivers: `calc`, `map`, `output`.

7. **Using the `Group` node to pass values through a mapping with loss of names** – group row names are not transmitted to the mapping and are not preserved in the output. For identification, use separate outputs after the mapping.

8. **Unsuccessful zooming and panning** – the user may accidentally move the work area far beyond the nodes. Tip: place new nodes in the center of the visible area.

9. **Large number of nodes without virtualization** – with 100+ nodes, the interface may slow down. Enable the `Virtualization (clipping invisible nodes)` optimization in the optimizations panel.

10. **Expecting that the value in an output port can be edited** – ports are not editable; they are only for creating connections.

---

## Performance Optimizations

The Optimizations panel (`⚡` button at the bottom right) provides 19 methods to improve performance. Some of them are applied immediately after enabling; others require recalculating the impact via the `Recalculate optimization impact` button.

### Full List of Methods

| # | Name | How It Works | Effectiveness | When to Enable |
|---|----------|----------------|---------------|----------------|
| 0 | Virtualization (clipping invisible nodes) | Only nodes falling into the visible screen area plus a small margin (300 pixels) are rendered. The rest are removed from the DOM. | High. With 200+ nodes, FPS can increase by 200–500%. | Schemes with many nodes (more than 50). |
| 1 | GPU transforms (translate3d) | Uses CSS property `transform: translate3d()` to shift the canvas, leveraging GPU hardware acceleration. | Medium. Makes panning smoother, especially on mobile devices. | Always, if no artifacts (rare). |
| 2 | Mouse event throttling | Limits the frequency of mouse move processing to about 60 times per second. Not fully implemented in code (only in the benchmark, not in the main logic). | - | IN DEVELOPMENT |
| 3 | Batch update via RAF | Groups DOM changes and applies them once per frame. | - | Used forcibly |
| 4 | Caching node heights | After the first calculation of a node's height (depending on the number of elements), the result is saved in `cachedNodeHeights`. On repeated calls to `getNodeHeight`, the cache is used. Height is recalculated only when the node's content changes (invalidation). | High. Speeds up rendering and visibility determination. | Always useful. Enabled by default. |
| 5 | will-change: transform | Adds the CSS property `will-change: left, top` to each node, warning the browser about upcoming position changes. The browser may promote the node to a separate layer. | Medium on new browsers. May worsen memory with very many nodes. | When actively moving nodes; can be turned off if FPS drops are observed. |
| 6 | Passive event listeners | Wheel, touchstart events with the `{ passive: true }` flag to improve scrolling. | - | IN DEVELOPMENT |
| 7 | Simplify shadows while dragging | Disables CSS shadows during node dragging. In the current version, shadows are controlled via classes, but there is no special toggle. | - | IN DEVELOPMENT |
| 8 | Deferred rendering of connections | Lines are drawn with low priority. | - | IN DEVELOPMENT |
| 9 | CSS containment (contain: layout) | Adds `contain: layout paint` to each node, isolating its layout and repaint. | Medium. Especially useful with many independent blocks. | With 50+ nodes. |
| 10 | Render debouncing | Delays rendering until user actions cease. | - | IN DEVELOPMENT |
| 11 | getBoundingClientRect cache | Stores element coordinates for quick access. | - | IN DEVELOPMENT |
| 12 | Pointer-events on connection layer | Connection lines have `pointer-events` set to `visibleStroke` so they respond to right-click but do not block clicks on nodes. | Very low. | Can always be enabled. |
| 13 | Lazy computations (setTimeout) | Heavy recalculations are performed in the next tick. | - | IN DEVELOPMENT |
| 14 | Typed arrays for positions | Uses Float32Array to store coordinates. | - | IN DEVELOPMENT |
| 15 | History limiting | Reduces the maximum depth of Undo/Redo history from 50 to 20 steps. Reduces memory consumption. | Low. Useful on weak devices with limited memory. | If the scheme is very large (hundreds of nodes) or the device is weak. |
| 16 | Text caching | Caches string values to speed up work. | - | IN DEVELOPMENT |
| 17 | WebGL instancing | Uses WebGL for mass rendering of thousands of nodes. | - | IN DEVELOPMENT |
| 18 | Design quality | Slider from 0 to 100%. At lower values, CSS decoration is simplified/removed: shadows, rounding, gradients, blur, transparencies. At 0%, the class `design-quality-extreme` is enabled – black-and-white style without shadows, borders, rounding, all backgrounds become solid. | Maximum. On weak devices, can increase FPS by 3–5 times by reducing repaints. | If baseline performance is low (FPS < 30) and the scheme is complex. |

### Design Quality Slider

This slider (#18) controls the visual style of the entire page. Values:
- 100% – full style: rounded corners, shadows, gradients, semi-transparent backgrounds, blur.
- 81–99% – medium quality (class `design-quality-2`): minimal shadows, small rounding.
- 51–80% – low quality (class `design-quality-1`): virtually no shadows, flat corners.
- 0–50% – extreme mode (`design-quality-extreme`): completely flat black style, all decorative elements removed, solid backgrounds, even connection lines become bright orange without shadows.

Changing the quality is applied immediately after moving the slider. Affects visual perception but can significantly increase FPS on weak devices.

### Optimizations Panel Control

- **Checkboxes** – enable/disable the corresponding method.
- **Quality slider** – independently applied when moved.
- **`APPLY SELECTED` button** – applies all selected methods (including history limiting, CSS properties, virtualization, etc.).
- **`Recalculate optimization impact` button** – starts a benchmark: measures baseline FPS without optimizations, then successively enables each method (if it is marked as implemented) and measures the improvement. Results are displayed in the panel as `Real FPS boost: +X%`. After the test completes, optimizations can be applied.
- **Progress indicator** in the upper right corner shows the test status.

**Tip**: At first launch, it is recommended to wait for the automatic testing to finish (about 5–10 seconds) and then see which methods give the biggest boost on your device. Enable them. On weak devices, be sure to set the design quality to 20–50% and enable virtualization.

---

## Data Types and Type System

An explicit typing system was added in standards 1.1.0-rc1-TYP (Type System Release Candidate | Improved type checking & performance profiling)

### Purpose of the Type System

The type system (module `core/DataType.js`) is designed to control the integrity of the computation graph at the connection stage. Its main task is **to prevent the creation of semantically incorrect or logically contradictory connections** between different types of nodes.

Unlike cycle checking (which tracks topological correctness), the type system analyzes the **nature of the data** that can be transmitted from source to receiver, as well as the **permitted directions** of data flow (input/output) for each node type.

Important: the type system **does not participate in calculations** and **does not transform data**. It merely allows or prohibits the creation of a connection, displaying an understandable message about type incompatibility to the user. All value transformations (e.g., array to scalar or vice versa) are performed at the node logic level, independently of types.

### Definition of Data Types

Six basic data types are defined, represented by constants in the `DataType` namespace:

| Type | Constant | Purpose | Example Node |
|---|---|---|---|
| **Number** (NUM) | `DataType.NUM` | Single scalar value. Cannot have incoming connections. | `NumberNode` `ConstantNode` |
| **Array** (ARRAY) | `DataType.ARRAY` | Ordered set of numbers. Cannot have incoming connections. | `GroupNode` |
| **Auto** (AUTO) | `DataType.AUTO` | Display or relay data. Can have incoming connections, has no outgoing connections. | `OutputNode` |
| **Uncertainty** (UNCERT) | `DataType.UNCERT` | Result of a metrological calculation. Can have incoming and outgoing connections. | `CalcNode` |
| **List** (LIST) | `DataType.LIST` | Result of a map in passthrough mode. Can have incoming and outgoing connections. | `MapNode` (Passthrough mode) |
| **Weighted list** (WLIST) | `DataType.WLIST` | Result of a map in separate output mode. Can have incoming and outgoing connections. | `MapNode` (`Separate blue output` mode) |

### Determining the Type for an Existing Node

The method returns the appropriate type for any node instance, analyzing its `node.type` and, in special cases, the value of properties:

| `node.type` | Condition | Returned Type |
|-------------|---------|------------------|
| `'number'` | always | `DataType.NUM` |
| `'constant'` | always | `DataType.NUM` |
| `'group'` | always | `DataType.ARRAY` |
| `'output'` | always | `DataType.AUTO` |
| `'calc'` | always | `DataType.UNCERT` |
| `'map'` | `unmappedMode === 'passthrough'` | `DataType.LIST` |
| `'map'` | `unmappedMode === 'separate'` | `DataType.WLIST` |

### Registered Types and Their Characteristics

Below is the complete table of connections allowed by the type system after initialization (the `registerBuiltinTypes()` method in the `TypeSystem` constructor).

- **Input** – can a node of this type be a connection target.
- **Output** – can it be a connection source.
- **Allowed sources** – which types can be connected to this node's input.
- **Allowed receivers** – to which types this node can transmit data.

| Node Type | Input | Output | Allowed Sources | Allowed Receivers |
|----------------------|------|-------|------------------------------------------------------|------------------------------------------------------|
| **NUM** | No | Yes | — | AUTO, UNCERT, LIST, WLIST |
| **ARRAY** | No | Yes | — | AUTO, UNCERT, LIST, WLIST |
| **AUTO** | Yes | No | NUM, ARRAY, UNCERT, LIST, WLIST | — |
| **UNCERT** | Yes | Yes | NUM, ARRAY, **UNCERT** | AUTO, UNCERT, LIST, WLIST |
| **LIST** | Yes | Yes | NUM, ARRAY, **UNCERT, LIST, WLIST** | **AUTO, UNCERT, LIST, WLIST** |
| **WLIST** | Yes | Yes | NUM, ARRAY, **UNCERT, LIST, WLIST** | **AUTO, UNCERT, LIST, WLIST** |

**Explanations of the table:**

1. **NUM and ARRAY** are **sources only**. They cannot be targets of connections because they have no meaning as data receivers. Their outputs can be connected to AUTO (for display), UNCERT (for uncertainty calculation), LIST and WLIST (for transformation via mapping).

2. **AUTO** as a **receiver** can display any data that are numbers or arrays (UNCERT, LIST, WLIST ultimately also return arrays of numbers). AUTO **cannot be a source** for other nodes (except the special case of forwarding data via the output node's output port, but this is not recommended).

3. **UNCERT** can receive data **from NUM, ARRAY and other UNCERT**. This allows cascading uncertainties – for example, feeding the result of a combined uncertainty into the input for further calculations. The output of UNCERT (array of numbers) can be fed to AUTO (for display), to another UNCERT, as well as to LIST and WLIST (for additional transformation). UNCERT **cannot be connected to NUM or ARRAY**, since numbers and groups are not receivers.

4. **LIST and WLIST** (maps) have extended capabilities: they can receive data from NUM, ARRAY, UNCERT, as well as from other LIST and WLIST. This allows building chains of sequential transformations. At the output, they give data to AUTO, UNCERT, LIST and WLIST, but **cannot transmit data to NUM or ARRAY**, since those are not receivers.

---

## Syntax of Greek and Mathematical Symbols

In **node headers**, **value names in groups**, **column headers in maps**, and **parameter names in outputs**, a special syntax is supported for displaying Greek letters and mathematical notation.

The system automatically replaces control sequences starting with the symbol `$` with the corresponding Unicode symbols. This allows making schemes more visual and closer to standard mathematical and metrological notations.

### 13.1. Greek Letters (lowercase)

| Code | Symbol | Name |
|-----|--------|----------|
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

### 13.2. Greek Letters (uppercase)

| Code | Symbol | Name |
|-----|--------|----------|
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
|-----|--------|----------|
| `$e` | e | Euler's number (not italic) |
| `$inf` | ∞ | Infinity |
| `$sqrt` | √ | Square root |
| `$sum` | ∑ | Sum |
| `$int` | ∫ | Integral |
| `$partial` | ∂ | Partial derivative |
| `$nabla` | ∇ | Nabla (gradient) |
| `$in` | ∈ | Belongs to a set |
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
| `$leq` | ≤ | Less than or equal |
| `$geq` | ≥ | Greater than or equal |
| `$neq` | ≠ | Not equal |
| `$approx` | ≈ | Approximately equal |

---

*Documentation is current for the application version as of May 2, 2026 (1.1.1-CONST)*