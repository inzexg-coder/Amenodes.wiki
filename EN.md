# Quick Start

A quick guide to get started in 1 minute.

### 1. Canvas Basics
- **Panning**: drag with the **right** mouse button.
- **Zooming**: mouse wheel.

### 2. Creating and Connecting Nodes
1. **Add a node** – click the **"+"** button on the toolbar. A node selection menu with search by names and descriptions will open. Choose the desired type.
2. **Connect** – hold the left mouse button on the **output port** (circle) of one node and release over the area of another node.
3. **Delete a connection** – right-click on the connection line → confirm.

### 3. Data Types
- **Number** – a single value ("Number" node).
- **Constant** – a fixed number, the value is set upon creation and cannot be changed by clicking on the node.
- **Array** – a list of numbers ("Group" node or calculation result).
- **Output** – displays any array in a table format.

### 4. Main Nodes for Calculations
- **Uncertainties**.
- **Transformation Map** – `x → y` mapping table (modes: passthrough or separate output for unmapped values).

### 5. Saving and Importing
- **Autosave** – works automatically in the browser.
- **Export/Import** – buttons on the toolbar, `.amnk` format.

### 6. Undo Actions
- **Undo/Redo** buttons on the toolbar (history up to 50 steps).

### 7. Changing Language
- On the right side of the toolbar there is a button with a language code (e.g., `RU` or `EN`). Click to switch the interface between Russian and English. All headers, node descriptions, and messages will be translated automatically.

### 💡 Tip
Drag nodes by the **colored title bar**, not by the input fields or tables.

> Read more about each node and optimizations in the full documentation.

---

# Documentation

## Introduction

Amenodes is a web application for visual construction of computational schemes, focused on processing numerical data, including multi-valued arrays, and calculating metrological characteristics – measurement and rounding uncertainties. The system is implemented as an interactive graph, where nodes perform specific transformations and edges (connections) define the data flow direction.

**General application structure**

- **Viewport** – an infinite field with panning (drag with right mouse button) and zooming (mouse wheel) capabilities.
- **Toolbar** – buttons for history management (Undo/Redo), exporting/importing the scheme, clearing autosave, and language selection, as well as the **"+"** button to open the node addition menu.
- **Nodes** – rectangular elements containing calculation logic and user settings. Each node has one or more ports (small circles) located on its edges. Ports are used to create connections.
- **Connections** – colored lines connecting the output port of one node to the input port of another. The data flow direction is from source to receiver.
- **Optimizations panel** – contains a list of technical techniques for improving performance, including an FPS meter and a design quality slider.
- **Status indicators** – frames per second (FPS) counter, autosave notifications, performance test progress indicator.

**Operating principle**

Data is transmitted via connections as **arrays of numbers** (double-precision floating-point numbers). The "Number" node outputs a single value, the "Group" node outputs an array created from a list of numbers entered by the user. Computational nodes take one or more arrays as input and perform element-wise or folded operations, returning a new array. All calculations are performed automatically with every change to the graph structure (adding/deleting nodes, changing parameters, reconnecting). Results are displayed in "Output" type nodes, which show a "parameter – value" table.

**Data Types**

The system operates exclusively with numbers. Any non-numerical value (`NaN`) is ignored or treated as missing data. Empty inputs result in the node not producing results (`--` state).

**Important Node**

Each node can be marked as "important" (via the context menu invoked by clicking on a port). Visually, such a node is highlighted in blue. Functionally, the mark does not affect calculations but serves to draw attention in complex schemes.

---

## Core Concepts

### Ports and Connections

Each node has one or more output ports (circular markers) and no explicit input ports – inputs are represented by the node itself: any connection entering a node is considered a data source for it. Output ports differ in color:
- **Orange port** – main output. Present for all nodes (on the right edge, sometimes on other sides for connection convenience). The standard result of the node's work is transmitted through it.
- **Blue port** – special output, available only for the "Transformation Map" node when the "Separate blue output" mode is enabled. Values for which no mapping rule is defined are transmitted through it.

A connection is created by dragging from the source node's output port to any location on the destination node. After releasing the mouse button, the application checks the possibility of connection (absence of cycles and type compatibility) and, if successful, displays a line with an arrow indicating the direction.

Deleting a connection is done via the context menu, invoked by right-clicking on the line. After confirmation, the connection disappears and the data flow is rearranged.

### Data Flow

Data propagates through the graph according to topological sorting based on connections. Upon any change (changing a value in a node, adding/deleting a node, changing the mapping table), a full recalculation of all nodes is triggered, starting from the sources ("Number", "Group" nodes) and ending with consumers ("Output", "Uncertainties", "Map"). Recalculation is recursive: if a node depends on another, it will be recalculated after its dependencies are updated.

**Feature**: "Output" nodes do not participate in calculations of other nodes if they are not sources for others. However, the system allows connecting an "Output" node's output to another node's input – in this case, the values displayed in the output table will be transmitted as data. This construct is useful for debugging or cascading tables.

### Arrays and Scalars

As mentioned, all nodes operate on arrays. The "Number" node outputs an array of one element. The "Group" node outputs an array composed of the listed elements. Computational nodes (including "Map" and "Uncertainties") take arrays and return arrays. The "Output" node takes arrays and displays each element as a separate row in the table.

For operations requiring paired values (e.g., total uncertainty for two inputs), the following rules apply:
- If both inputs are arrays of the same length, an element-wise operation is performed: result[i] = f(input1[i], input2[i]).
- If one input is an array (length N) and the second is a scalar (array of one element), then the scalar is expanded to length N, and the operation is applied to each pair.
- If the array lengths differ but neither is a scalar, the smaller array is padded with zeros to the length of the larger one, and a warning is issued (visually absent, but zero padding is used in calculations).

For basic computational nodes, each input array is processed independently: the resulting array is built from the results of applying the operation to each element of the input array. If there are multiple inputs, the union (concatenation) of all input arrays is taken.

### Recalculation and Update

Recalculation is triggered in the following cases:
- Changing a value in a "Number" or "Group" node.
- Adding/deleting an element in a "Group".
- Editing the table in a "Map" or changing the operation mode.
- Creating or deleting a connection.
- Adding or deleting a node.
- Undo/Redo action.
- Loading a scheme from a file or from autosave.

All visual elements (node positions, connection lines, table contents) are updated after each recalculation. To improve performance, rendering may be deferred or virtualization applied (see Optimizations section).

---

## Node "Number"

**Purpose**: source of a single numerical value. Used for setting constants, initial parameters, coefficients.

**Appearance**: rectangle with an editable "Number" title, a number input field, and a standard orange output port.

**Parameters**:
- Title (text) – can be changed by double-clicking the title or through in-place editing. Display supports Greek letters (enter `$alpha` → α, etc.).
- Numerical value – entered in the input field. Supports integers, fractions, negative values, exponential notation.

**Usage**:
1. Create a node via the **"+"** button → select "Number". A new node appears in the center of the visible area.
2. Drag the node by its title to change its position.
3. Change the value – the result is immediately propagated to all connected nodes.
4. Change the title – useful for documentation (e.g., "Confidence Interval", "Division Value").

**Connections**:
- Multiple outgoing connections can be created from a single "Number" node to different destinations – they will all receive the same value.
- Incoming connections are forbidden (the node has no input ports). Attempting to connect something to a "Number" node will be ignored.

**Features and unusual techniques**:
- Use as a scalar expander: if you connect a "Number" node to the "Total uncertainty" node simultaneously with an array (e.g., from a "Group"), the number will be expanded to the array's length, and the square root of the sum of squares will be calculated for each pair.
- By creating multiple "Number" nodes with the same values, you can model reusing a constant without creating extra connections (although this increases the number of objects).

**Exceptions and errors**:
- Entering a non-numerical value (letters, empty string) results in the value 0.
- For very large or very small numbers, standard JavaScript (IEEE 754) limitations may cause loss of precision, but this is usually sufficient for metrological tasks.

**Tips**:
- Name nodes meaningfully so that in complex schemes it is clear what each constant represents.
- For entering Greek letters, use short names: `$mu`, `$sigma`, `$Delta`.

> Note: If you need a value that won't change often, consider using the "Constant" node.

---

## Node "Constant"

**Purpose**: source of a fixed numerical value that is not intended to be changed frequently. It differs from the "Number" node in its visual presentation: the value is displayed in a large font in the center of the node, rather than in an input field.

**Appearance**: title "Constant" (editable), below it a large centered number in a frame. The node has an orange output port.

**Parameters**:
- Title – editable by double-clicking, supports Greek symbols.
- Value – set upon creation via a modal window.

**Usage**:
1. Create via the **"+"** button → select "Constant".
2. In the pop-up window, enter a value (integer or fractional). Pressing Enter or the OK button creates the node with the specified number.

**Connections**:
- Can have multiple outgoing connections (like the "Number" node).
- Incoming connections are forbidden.

**Difference from the "Number" node**:
- Number has an input field that can be edited.
- Constant is more compact and visually stands out, suitable for immutable parameters (coefficients, thresholds, reference values).
- Constant does not allow entering a non-numerical value – on input error, 0 is set.

**Tips**:
- Use Constant for values that won't be adjusted frequently during scheme debugging.
- For dynamic parameters (e.g., measurement result), use the "Number" node – it's more convenient to change.

---

## Node "Group"

**Purpose**: providing a list of values (an ordered set of numbers) as a single array. Convenient for passing multiple measurements or a set of coefficients simultaneously.

**Appearance**: title "Group of numbers" (editable), below a table of rows, each row contains an editable value name and a number field, as well as a delete button (except for the last row). At the bottom, a "+ Add value" button.

**Parameters**:
- Row name – arbitrary text, supports Greek symbols. Displayed in the parameter label if the group is connected to an output.
- Value – number.

**Usage**:
1. Create via the **"+"** button → select "Group".
2. Add elements using the "+" button. A new element appears with a default name "Value N".
3. Change values – each element dynamically changes the output array.
4. Delete elements (except the last one) – using the "✕" button in the row.

**Output array**: the order of elements corresponds to the order of rows from top to bottom. The array length equals the number of rows.

**Connections**:
- Outgoing connections transmit the entire array as a whole.
- Incoming connections are not accepted.

**Features and advanced usage**:
- Can be used to store measurement results that are then processed by uncertainties.
- Row names are displayed in the "Output" node as parameter names if the group is connected directly to the output. However, to output all array elements, the output does not use the names – it only displays values with numbering "value 1", "value 2", etc. Group row names only make sense within the group.
- When connecting "Group" → "Transformation Map", each array element will be passed through the mapping table.

**Tips**:
- For a large number of values (more than 10–20), it's preferable to use several "Group" nodes or combine with a "Map" to avoid cluttering the interface. The node height grows with each element, which may hinder overview.
- Use meaningful row names if you plan to connect the group to a map (although the map doesn't use them) – for documentation purposes.

---

## Node "Output"

**Purpose**: visualization of data arrays in a "Parameter – Value" table. Allows observing calculation results.

**Appearance**: bluish title (editable), below a table with two columns. Rows are automatically updated depending on the received data. The node has an orange output port through which displayed data can be passed further.

**Parameters**:
- Title – automatically updated, showing the number of values (e.g., "Output (3 values)") if at least one input value exists. When there are no inputs, the title becomes "Output (empty)".
- Table – not manually editable. The "Parameter" column contains strings like "value 1", "value 2", etc. The "Value" column contains numerical values formatted to 6 decimal places.

**Usage**:
1. Create a node via the **"+"** button → select "Output".
2. Connect one or more sources to it (number, group, calculation results, map, etc.).
3. Observe the combined list of values: all numbers from all sources are concatenated into one array and displayed in the order connections are received (first values from the first connection, then from the second, etc.). Within a single connection, the order is preserved (for a group – top to bottom, for an array from calculations – by index order).

**Connections**:
- Can have multiple inputs. Upon each update, the output recalculates the combined array.
- Outgoing connections transmit the same combined array displayed in the table. This allows chaining outputs or passing data to further calculations.

**Features**:
- If there are no connections, the table displays one row "No connections" with value "—".
- If any connection results in an empty array (e.g., an "Uncertainties" node with no inputs), it adds no elements.
- Number formatting: uses `toFixed(6)`. For very large or small numbers, this may be inconvenient, but all digits remain in memory exactly; only 6 decimal places are displayed.

**Non-standard application**:
- Connecting the output of an "Output" node to the input of another output (cascading) allows combining tables. For example, you can make an "Intermediate Output" and a "Final Output", where the final output sums data from the intermediate one and some other sources.
- Through the output's exit, you can feed data into a transformation map or uncertainties – this is equivalent to feeding the original data, but with the ability to see what exactly is being transmitted.

**Tips**:
- Place outputs on the right side of the scheme to visually separate sources and processing from results.
- For debugging, connect a temporary output to key points in the graph, then delete it after verification.

---

## Node "Uncertainties" (Calc)

**Purpose**: calculation of metrological characteristics based on input arrays. Implements three formulas used in metrology and measurement theory.

**Appearance**: editable title, below a block with the name of the selected formula, the calculation result (array), and information about the number of inputs. The node has an orange output port.

**Formula Types**:

| Name | Formula |
|------------------------|------------------------------------------|
| Measurement uncertainty | x / 3 |
| Rounding uncertainty | x / √12 |
| Total uncertainty | √(x₁² + x₂²) pairwise operation |

**Formula Selection**:
When creating a node via the context menu (click on another node's port) or via the "+" menu → "Uncertainties" with a submenu, the user is prompted to choose one of three uncertainty types. In the current version, the type is set upon creation and cannot be changed later. It is recommended to delete the node and create a new one with the desired formula.

**Behavior for basic uncertainties**:
- Accept any number of inputs (1 and more).
- For each input, the array of values is extracted; all numbers from all inputs are combined into one large array (order: first all values of the first input, then the second, etc.).
- The operation is applied to each element of the combined array.
- The result is an array of the same length as the combined array.
- If input data is missing (no connections), the result will be `null`, and `--` is displayed in the block.

**Behavior for total uncertainty**:
- Accepts exactly 1 or 2 inputs. With more inputs, calculations are not performed (result `--`).
- **One input**: expects that this input provides an array of two numbers [a, b]. Then the result is a single number √(a² + b²). If the array has a different length, no result is produced.
- **Two inputs**: the element-wise processing rules described in the "Arrays and Scalars" section apply. The result is an array whose length equals the maximum length of the two input arrays, with element-wise calculation of √(x_i² + y_i²). When lengths mismatch, the smaller array is padded with zeros.
- If one of the inputs is missing or both are missing, result is `--`.

**Connections**:
- Can have multiple inputs, all processed according to the formula's logic. For `sqrt_sum_sq`, more than two inputs are not supported (result undefined).
- Outgoing connections transmit the resulting array.

**Features and non-obvious capabilities**:
- Despite the metrological orientation, the formulas can be used for any other purposes: computing Euclidean norm, scaling, normalization.
- The node can serve as an intermediate converter for changing array dimensionality.
- **According to the current type system**, uncertainties can be connected to other uncertainties, allowing chains of calculations.

**Tips**:
- To calculate systematic uncertainty, always use two inputs: first – measurement uncertainty, second – rounding uncertainty.
- If you need to calculate total uncertainty for multiple channels, feed each channel as a pair of numbers or use several nodes in cascade.

### Confidence Interval

**Purpose**: calculating the product of uncertainty and a number.

**Formula**: result = uncertainty × number

**Behavior**:
- Accepts exactly 2 inputs.
- One input must be of type UNCERT or INTERVAL.
- The second input must be numeric (Number, Constant, Group).
- Supports element-wise multiplication with broadcasting.

**Example**: uncertainty 0.5 × number 10 = 5.0

**Creation**: via the "+" menu → "Uncertainties" → "Confidence interval" or via the port context menu.

---

## Node "Transformation Map" (Map)

**Purpose**: transforming numbers according to a mapping table. Each input value `x` is assigned an output `y` according to a user-defined rule. Unmapped values can either be passed through unchanged or directed to a separate output.

**Appearance**: title "Map" (editable), a table with two columns (whose headers are also editable – default "x" and "y"), rows with number fields, delete row buttons. At the bottom, a "+ Add rule" button and a mode switch: "Passthrough" / "Separate blue output".

**Parameters**:
- Column headers – allow giving meaningful names to the input and output parameters (e.g., "Voltage, V" and "Current, A"). Do not affect the calculations themselves.
- Rule rows: each defines a pair (x, y). x values must be unique within the table. Attempting to enter a duplicate x blocks the change and the value reverts to the previous one.
- Unmapped value processing modes:
  - **Passthrough**: values not found in the table are passed through the main orange output unchanged.
  - **Separate blue output**: unmapped values are directed to an additional blue port (located on the right side, slightly below the main one). The main output only emits mapped values (y for matched x). If a value is mapped, it goes to the main output and is not duplicated in the blue output.

**Usage**:
1. Create a node via the "+" menu → "Map".
2. Add rules: enter x and y. Integers and fractions are allowed.
3. Connect a data source to the input (any connection entering the "Map" node).
4. Select the operation mode using the switch.
5. If the mode with a separate output is selected, you can use the blue port to connect to another node.

**Output arrays**:
- In passthrough mode: an array obtained as follows – for each input value `v`:
   - If `v` matches some x in the table, the corresponding y is placed in the output.
   - Otherwise, v is placed.
- Separate output mode:
   - Main output: an array of y's for those v that matched an x.
   - Blue output: an array of v's that did not match any x.
   The order of elements in both outputs corresponds to the order of incoming input values.

**Example**:
Table: (x=0 → y=10), (x=1 → y=20). Input: [0, 2, 1, 0]. Passthrough → output [10, 2, 20, 10]. Separate output: main [10, 20, 10], blue [2].

**Connections**:
- Can have multiple inputs (each input represents an array of values that will be processed sequentially).
- The main output (orange) is always present.
- The blue output appears only in "Separate blue output" mode and disappears when switching back to "Passthrough". When switching modes, existing connections using the blue port are automatically deleted to avoid dangling connections.

**Features and advanced techniques**:
- Can be used for piecewise linear approximation by defining discrete points.
- Through a map, you can implement a value filter, discarding unwanted ones (separate output mode plus ignoring the main output).
- If you need to transform all values according to a single law, it's better to use uncertainties (division by a constant) or create multiple map rules.
- Editable headers allow documenting the physical meaning: e.g., "Measured value" (x) and "True value" (y).
- **According to the current type system**, maps can accept inputs from other maps and uncertainties, and also pass results to other maps and uncertainties, allowing transformation chains.

**Caveats**:
- x uniqueness is strictly controlled. If you attempt to create a duplicate, the change is rolled back. If you need several identical x's, you should use grouping or multiple maps.
- With a large number of rules (tens), the node height becomes significant, which can hinder work. It is recommended to split into several maps.
- Switching from separate output mode to passthrough removes the blue port and all edges connected to it. Be careful: if you used the blue output in calculations, they will be disrupted.

**Tips**:
- Use separate output mode to detect anomalous values (falling outside the table).
- For simple reassignment of a single value (e.g., replacing 0 with 1), add one rule and let other values pass through.
- When working with arrays where performance is important, be aware that the map performs a linear search through the table (O(number of rules) per element). With very large tables (hundreds of rules) and millions of elements, performance may decrease, but this is unnoticeable in typical scenarios.

---

## Working with Connections

### Creating a Connection
1. Hover the cursor over the output port (circle) of the source node.
2. Press the left mouse button on the port and, without releasing, drag towards the destination node.
3. Release the button when the cursor is over the area of the destination node (any part of the rectangle).
4. Upon successful connection, a line with an arrow will appear, and the system will recalculate values.

**Note**: if you simply click on a port without dragging, after a short delay a context menu will open for creating a new node and automatically connecting it.

### Deleting a Connection
1. Hover the cursor over the connection line. It will be highlighted by thickening.
2. Press the right mouse button.
3. The connection will disappear, and the nodes will recalculate.

### Port Context Menu
If you click (without dragging) on a port, a menu appears allowing you to:
- Create a new node ("Number", "Group", "Output", "Uncertainties" of any type, "Map", "Confidence interval") and automatically connect the original node to the new one.
- Mark the current node as "important" or unmark it as "important".
- Helper functions.

The menu is useful for quickly expanding the scheme without having to manually add nodes via the toolbar and then create connections.

### Restrictions
- Multiple connections between the same ports are not allowed (only one connection from source to destination can be created).
- Creating cyclic dependencies is not allowed (see the "Cyclic Dependencies Issue" section).
- You cannot connect a node to itself.
- The destination must be one of the allowed types. You cannot connect a source to a "Number" or "Group" node, as they are not receivers.
- The type system may prohibit a connection if the types are incompatible (see section 12).

---

## History and Autosave

**History (Undo/Redo)**:
- Every action that changes the graph state (adding/deleting a node or connection, moving a node, editing values, changing tables) is saved in the history stack.
- The maximum history depth by default is 50 steps. It can be reduced (via optimizations) to 20 to save memory.
- The "Undo" and "Redo" buttons on the toolbar allow rolling back/reapplying changes.
- Moving nodes is also saved in history (each movement after releasing the mouse creates a save point).

**Autosave**:
- Upon every graph change, the state is automatically saved to the browser's `localStorage`.
- When loading the page, if data exists in storage, it is restored.
- The viewport position (pan and zoom) and current design quality are also saved.
- An autosave indicator appears in the lower left corner for 1.5 seconds.
- The "Clear save" button deletes the autosave from `localStorage`. After this, when reloading the page, the scheme will not be restored (unless an export was made).

**Export and Import**:
- Scheme files have the extension `.amnk` (JSON format).
- Export saves all nodes, connections, their positions, states (importance, titles, values, tables), viewport settings, and design quality.
- Import replaces the current scheme with the loaded one. Before importing, it is recommended to save the current scheme via export, as Undo after import works, but only within the new scheme (the old one is lost).

---

## Cyclic Dependencies Issue

**Cycle definition**: existence of a path via connections from node A to node B and back to A (e.g., A → B → C → A). Under such conditions, node A's value depends on itself, leading to infinite recalculation or indeterminacy.

**Why cycles are dangerous**:
In an uncontrolled environment, a cycle would cause infinite recursion, stack overflow, or interface freeze.

If a cycle already exists (e.g., when loading from a file where it was saved due to manual editing or an error), the system will not automatically break it, but calculations may behave unpredictably (some nodes may not receive values, as recursion is limited by a visited vertex traversal). Thus, a cyclic scheme will not cause a crash, but the data will be incorrect. It is recommended to avoid cycles and check the scheme for cycles when importing.

**Tip**: Always design the scheme as a directed acyclic graph. If you need feedback, implement it through explicit value copying or external calculation.

---

## Typical User Errors

1. **Creating a cycle** – the user attempts to connect a node such that it depends on itself. The system blocks with a warning. Solution: redesign the data flow.

2. **Empty output due to missing connections** – the "Output" node shows "No connections". The user forgot to create a connection. Simply connecting solves the problem.

3. **Incorrect interpretation of uncertainties** – it is important to understand the metrological meaning.

4. **Forgetting to save the scheme before clearing autosave** – pressing "Clear save" deletes the data, and after reloading, the scheme is lost. Always export important schemes to a file.

5. **Moving a node by its control element** – if you start dragging from a number input field or a table header, the node does not move. You need to drag specifically by the title area (the colored bar with the name).

6. **Attempting to connect a node to an incompatible type** – e.g., connecting an uncertainty output to a number. The system does not create the connection because the number is not a receiver. Allowed receivers: `calc`, `map`, `output`.

7. **Using a "Group" node to pass values through a map with loss of names** – group row names are not passed to the map and are not preserved in the output. For identification, use separate outputs after the map.

8. **Unsuccessful zooming and panning** – the user may accidentally move the workspace far beyond the nodes. Tip: place new nodes in the center of the view.

9. **Large number of nodes without virtualization** – with 100+ nodes, the interface may slow down. Enable the "Virtualization (culling invisible nodes)" optimization in the optimizations panel.

10. **Expecting that a port's output value can be edited** – ports are not editable; they are only for creating connections.

---

## Performance Optimizations

The optimizations panel ("⚡" button at the bottom right) provides 19 methods for improving performance. Some of them are applied immediately after enabling, others require recalculating the impact via the "Recalculate optimizations impact" button.

### Complete List of Methods

| # | Name | Operating Principle | Effectiveness | When to enable |
|---|----------|---------------------|---------------|-----------------|
| 0 | Virtualization (culling invisible nodes) | Only nodes falling within the visible screen area plus a small margin (300 pixels) are rendered. Others are removed from the DOM. | High. With 200+ nodes, FPS can increase by 200–500%. | Schemes with a large number of nodes (more than 50). |
| 1 | GPU transforms (translate3d) | Uses CSS `transform: translate3d()` property for canvas panning, engaging GPU hardware acceleration. | Medium. Makes panning smoother, especially on mobile devices. | Always, if there are no artifacts (rare). |
| 2 | Mouse event throttling | Limits mouse movement processing frequency to about 60 times per second. Not fully implemented in code (only in benchmark, not in main logic). | - | UNDER DEVELOPMENT |
| 3 | Batch update via RAF | Groups DOM changes and applies them once per frame. | - | Used forcibly |
| 4 | Caching node heights | After the first calculation of node height (depending on the number of elements), the result is saved in `cachedNodeHeights`. On subsequent `getNodeHeight` calls, the cache is used. Height is recalculated only when node content changes (invalidation). | High. Speeds up rendering and visibility determination. | Always useful. Enabled by default. |
| 5 | will-change: transform | Adds CSS `will-change: left, top` property to each node, warning the browser about upcoming position changes. The browser may move the node to a separate layer. | Medium on new browsers. May worsen memory usage with many nodes. | When actively moving nodes; can be turned off if FPS drops. |
| 6 | Passive event listeners | Wheel, touchstart events with `{ passive: true }` flag for improved scrolling. | - | UNDER DEVELOPMENT |
| 7 | Simplifying shadows during drag | Disables CSS shadows while dragging nodes. In the current version, shadows are managed via classes, but there is no specific toggle. | - | UNDER DEVELOPMENT |
| 8 | Deferred connection rendering | Lines are drawn with low priority. | - | UNDER DEVELOPMENT |
| 9 | CSS containment (contain: layout) | Adds `contain: layout paint` to each node, isolating its layout and repaint. | Medium. Especially useful with many independent blocks. | With 50+ nodes. |
| 10 | Render debounce | Delays rendering until user actions cease. | - | UNDER DEVELOPMENT |
| 11 | getBoundingClientRect cache | Stores element coordinates for fast access. | - | UNDER DEVELOPMENT |
| 12 | Pointer-events on connection layer | Connection lines have `pointer-events` set to `visibleStroke` so they respond to right-clicks but do not block clicks on nodes. | Very low. | Can always be enabled. |
| 13 | Lazy calculations (setTimeout) | Heavy recalculations are performed in the next tick. | - | UNDER DEVELOPMENT |
| 14 | Typed arrays for positions | Uses Float32Array to store coordinates. | - | UNDER DEVELOPMENT |
| 15 | History limitation | Reduces the maximum Undo/Redo history depth from 50 to 20 steps. Reduces memory consumption. | Low. Useful on weak devices with limited memory. | If the scheme is very large (hundreds of nodes) or the device is weak. |
| 16 | Text caching | Caches string values for faster processing. | - | UNDER DEVELOPMENT |
| 17 | WebGL instancing | Uses WebGL for mass rendering of thousands of nodes. | - | UNDER DEVELOPMENT |
| 18 | Design quality | Slider from 0 to 100%. At lower values, CSS decoration is simplified/removed: shadows, rounded corners, gradients, blur, transparency. At 0%, the `design-quality-extreme` class is activated – black-and-white style without shadows, borders, rounded corners, all backgrounds become solid. This mode also affects the node selection menu and other interface elements. | Maximum. On weak devices, it can increase FPS by 3–5 times by reducing repaints. | If baseline performance is low (FPS < 30) and the scheme is complex. |

### Design Quality Slider

This slider (#18) controls the visual style of the entire page. Values:
- 100% – full style: rounded corners, shadows, gradients, semi-transparent backgrounds, blur.
- 81–99% – medium quality (`design-quality-2` class): minimal shadows, small rounded corners.
- 51–80% – low quality (`design-quality-1` class): practically no shadows, flat corners.
- 0–50% – extreme mode (`design-quality-extreme` class): completely flat black-and-white style, all decorative elements removed, backgrounds solid, even connection lines become bright orange without shadows, and the node selection menu and optimizations panel also lose rounded corners and shadows.

Changing quality is applied immediately after moving the slider. It affects visual perception but can significantly increase FPS on weak devices.

### Optimizations Panel Controls

- **Checkboxes** – enable/disable the corresponding method.
- **Quality slider** – applies independently when moved.
- **"APPLY SELECTED" button** – applies all selected methods (including history limitation, CSS properties, virtualization, etc.).
- **"Recalculate optimizations impact" button** – starts a benchmark: measures baseline FPS without optimizations, then sequentially enables each method (if marked as implemented) and measures the gain. Results are displayed in the panel as "Real FPS gain: +X%". After the test completes, optimizations can be applied.
- **Progress indicator** in the top right corner shows the test status.

**Tip**: On first launch, it is recommended to wait for the automatic testing to finish (about 5–10 seconds) and then see which methods give the greatest gain on your device. Enable them. On weak devices, be sure to set the design quality to 20–50% and enable virtualization.

---

## Data Types and Type System

An explicit typing system was added in standards 1.1.0-rc1-TYP (Type System Release Candidate | Improved type checking & performance profiling)

### Purpose of the Type System

The type system (module `core/DataType.js`) is designed to control the integrity of the computation graph at the connection stage. Its main task is to **prevent the creation of semantically incorrect or logically contradictory connections** between different node types.

Unlike cycle checking (which tracks topological correctness), the type system analyzes the **nature of the data** that can be transferred from source to destination, as well as the **allowed directions** of data flow (input/output) for each node type.

Important: the type system **does not participate in calculations** and **does not transform data**. It only allows or prohibits the creation of a connection, displaying an understandable message about type incompatibility to the user. All value transformations (e.g., array to scalar or vice versa) are performed at the node logic level, independently of types.

### Data Type Definitions

Six basic data types are defined in the system, represented by constants in the `DataType` namespace:

| Type | Constant | Purpose | Example Node |
|---|---|---|---|
| **Number** (NUM) | `DataType.NUM` | Single scalar value. Cannot have incoming connections. | `NumberNode` `ConstantNode` |
| **Array** (ARRAY) | `DataType.ARRAY` | Ordered set of numbers. Cannot have incoming connections. | `GroupNode` |
| **Automatic** (AUTO) | `DataType.AUTO` | Display or relay of data. Can have incoming connections, has no outgoing. | `OutputNode` |
| **Uncertainty** (UNCERT) | `DataType.UNCERT` | Result of a metrological calculation. Can have incoming and outgoing connections. | `CalcNode` |
| **List** (LIST) | `DataType.LIST` | Result of a map in passthrough mode. Can have incoming and outgoing connections. | `MapNode` (Passthrough mode) |
| **Weighted List** (WLIST) | `DataType.WLIST` | Result of a map in separate output mode. Can have incoming and outgoing connections. | `MapNode` (Separate blue output mode) |
| **Confidence Interval** (INTERVAL) | `DataType.INTERVAL` | Result of multiplying an uncertainty by a number. | `ConfidenceIntervalNode` |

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

Below is the complete table of connections allowed by the type system after initialization (method `registerBuiltinTypes()` in the `TypeSystem` constructor).

- **Input** – can a node of this type be a connection target.
- **Output** – can it be a connection source.
- **Allowed Sources** – which types can be connected to this node's input.
- **Allowed Destinations** – to which types this node can transmit data.

| Node Type | Input | Output | Allowed Sources | Allowed Destinations |
|-----------|-------|--------|-----------------|----------------------|
| NUM | No | Yes | — | AUTO, UNCERT, LIST, WLIST, INTERVAL |
| ARRAY | No | Yes | — | AUTO, UNCERT, LIST, WLIST, INTERVAL |
| AUTO | Yes | No | NUM, ARRAY, UNCERT, LIST, WLIST, INTERVAL | — |
| UNCERT | Yes | Yes | NUM, ARRAY, UNCERT, INTERVAL | AUTO, UNCERT, LIST, WLIST, INTERVAL |
| LIST | Yes | Yes | NUM, ARRAY, UNCERT, LIST, WLIST, INTERVAL | AUTO, UNCERT, LIST, WLIST, INTERVAL |
| WLIST | Yes | Yes | NUM, ARRAY, UNCERT, LIST, WLIST, INTERVAL | AUTO, UNCERT, LIST, WLIST, INTERVAL |
| INTERVAL | Yes | Yes | NUM, ARRAY, UNCERT, LIST, WLIST | AUTO, NUM, UNCERT |

**Explanations for the table:**

1. **NUM and ARRAY** are **sources only**. They cannot be connection targets because they have no meaning as data receivers. Their outputs can connect to AUTO (for display), UNCERT (for uncertainty calculation), LIST and WLIST (for transformation via a map).

2. **AUTO** as a **destination** can display any data that is numbers or arrays (UNCERT, LIST, WLIST ultimately also return arrays of numbers). AUTO **cannot be a source** for other nodes (except for the special case of forwarding data through the output's output port, but this is not recommended).

3. **UNCERT** can receive data **from NUM, ARRAY and other UNCERT**. This allows cascading uncertainties – for example, feeding the result of a total uncertainty to the input for further calculations. The output of UNCERT (an array of numbers) can be fed to AUTO (for display), to another UNCERT, as well as to LIST and WLIST (for additional transformation). UNCERT **cannot be connected to NUM or ARRAY**, since numbers and groups are not receivers.

4. **LIST and WLIST** (maps) have extended capabilities: they can receive data from NUM, ARRAY, UNCERT, as well as from other LIST and WLIST. This allows building chains of sequential transformations. At the output, they send data to AUTO, UNCERT, LIST, and WLIST, but **cannot transmit data to NUM or ARRAY**, as they are not receivers.

---

## Syntax for Greek and Mathematical Symbols

In **node titles**, **value names in a group**, **column headers in a map**, and **parameter names in output**, a special syntax for displaying Greek letters and mathematical notations is supported.

The system automatically replaces control sequences starting with the `$` character with the corresponding Unicode symbols. This allows making schemes more visual and closer to standard mathematical and metrological notations.

### Greek Letters (lowercase)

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

### Greek Letters (uppercase)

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

### Mathematical Symbols

| Code | Symbol | Meaning |
|------|--------|---------|
| `$e` | e | Euler's number (not italic) |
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
| `$leq` | ≤ | Less than or equal |
| `$geq` | ≥ | Greater than or equal |
| `$neq` | ≠ | Not equal |
| `$approx` | ≈ | Approximately equal |

---

*Documentation is current for application version dated May 17, 2026 (1.2.0)*