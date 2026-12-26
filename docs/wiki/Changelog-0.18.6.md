# Changelog Feature Release 0.18.6

Released 2026-12-24.

This release bakes folded Lofts into **one solid** and adds a list of **passes** to Loft baking. A new **History** panel lists every undo step, a **Layer** can act as a Boolean tool, and meshes and clay now share the same **lighting**.

## Clay

Wiki: [Sculpt with Clay](Workflow-Sculpt-with-Clay)

- Opening the Array tool on a clay body keeps the body on screen while its instances' shaders compile, which takes a few seconds on Windows. Before, the body vanished until they were ready.
- A clay body shows a soft fog where it will be while its shaders compile for the first time, instead of nothing. On Windows that compile takes seconds, and tens of seconds for a body with a displacement map and a color map.
- A **Layer** picked as a clay Boolean's tool cuts, joins or intersects with every clay body on that layer, as those bodies picked one by one do. A body on the layer that is the clay itself, or uses it as a tool, is left out, and the Boolean card names it.
- Clay in the viewport has the same surface as the mesh **Bake** makes from it and as an exported file, so a body reads the same before and after Bake. The viewport's clay is a little glossier than before; baked and exported clay is unchanged.
- Clay made from a mesh, with no modifier that reshapes it, shows its mesh's own color, roughness and metalness in the viewport, so a glossy, matte or colored mesh looks the same as clay as it does after **Bake** and in an exported file. The Inspector's color swatch sets the mesh's color too.
  ![A green mesh, the clay made from it on the previous build in another color, and the same clay now in the mesh's green](images/changelog/0.18.6/mesh-clay-colored-source-mesh-dev-branch.png)

### Profile

- A clay Profile or a clay Sweep blended into another body with a wide **Round** blends smoothly all the way around the joint, where a Round wider than a fifth of the section's size showed a flat panel.
- A **Round** on a clay polygon or star rounds every edge, the vertical ones too, and keeps the walls where the section puts them; an Outline's Round can do the same with **Exact** on its card.

### Sweep

- Lowering the **Round** a clay Sweep is blended with draws it as fast again as before the Round was widened.
- A clay Sweep unioned into another body with a Round wider than a quarter of its section's radius blends smoothly into the body, where it showed a flat panel at the joint.
  ![A clay Sweep handle blended into a clay ball by a Round of 2.5](images/changelog/0.18.6/clay-sweep-round-after.png)

### Displacement

- Bake's GPU meshing no longer leaves a fine grain over the relief of a displaced clay body whose field reaches tens of millimeters from its own origin. The relief keeps its shape: 74% fewer vertices land more than 0.05 mm off a 36 mm ball's surface, and the largest miss falls from 0.21 mm to 0.14 mm.
  ![A triplanar-displaced clay ball of radius 18 baked with Bake's defaults, without the grain dev left on it](images/changelog/0.18.6/disp-normal-r18-branch.png)

## Loft

Wiki: [Loft Between Shapes](Workflow-Loft-Between-Shapes)

- While Add Section waits for a pick, a click on a Clone's row in Objects picks that Clone, as a click on the Clone in the view does.
- A Loft between dense SVG or Wire outlines keeps up with a drag, as one between dense Traces does. During a drag that changes the Loft, an SVG outline or hole, or a closed Wire, of more than 64 points is drawn from a copy of about 64 of its points, each dropped point within 0.1 mm; the Loft is built from the whole outline when the drag ends. Preferences › Tools' **Simplify Loft outlines while dragging** sets the point count for all three.
- A Loft between Traces of many points keeps up with a drag. During a drag that changes the Loft (a slider, or Move on a body under it), a Trace of more than 64 points is drawn from a copy of about 64 of its points, each dropped point within 0.1 mm, with its corners shaded sharp; the Loft is built from the whole Trace when the drag ends. Preferences › Tools sets the point count and the bound.
- A Loft that ends on a Trace updates faster in the viewport: it no longer closes that end while you edit, since the surface under the Trace covers it. Bake and export close the end as before. With the Trace's body hidden, the open end shows as a hole until you bake.
- Add Section on a face group of a copy of the Loft's mesh adds that group's outline. Before, it was refused as the Trace the Loft is on, since the copy's outline sits at the same points on its own mesh.

### Bake

- A Loft whose **Live body** is Clay bakes its Clay form. Bake's Loft row shows the clay mesher's card, previews the mesh with its wireframe, and shows the live clay faint behind it.
- Bake's Loft row has a list of **passes** for the baked mesh: add Refine, Regularize or Decimate, set each pass's own values, reorder and remove them. Bake previews the result, remembers the list, and undoes each edit.
- More folded Lofts bake as one solid after a pin is moved or a section is turned or scaled. Where two walls fold within a step of each other's edges, Bake no longer stops and bakes the Loft as built.
- With Sliver cleanup off, a folded Loft whose walls cross again after rounding to Bake's grid bakes as built, and the notice says why. The baked solid had those walls crossing, with no notice.
- Where rounding to Bake's grid makes two folded walls cross, Bake moves a point of a wall a few grid steps to part them and bakes the Loft as one solid.
- Baking a Loft whose walls fold through themselves makes it one solid: every part the sections sweep is kept, and the inside-out regions where the walls cross are removed. Faces no longer cross anywhere in the baked mesh, and its face groups and materials carry over.
- Gaps between the folded walls narrower than the **Gap width** (0.25 mm by default) are filled, since a printer prints them solid.
- A folded Loft's chip in the Bake panel has three new controls: **Clean up slivers**, **Close thin gaps** and **Gap width**. Each is saved with the Loft and can be undone. **Close thin gaps** needs **Clean up slivers**.
- Where Bake cannot make a folded Loft one solid, it bakes the Loft as built, and the alert says why. The alert after a bake says how many gaps closed and where two parts of the Loft touch.
- **Bake** makes a Combined Loft whose walls fold through themselves one solid before it joins it to the mesh, when the join goes through Manifold: a section that is an SVG, a Wire or text, or a Trace end with holes. Where it cannot, Bake joins the walls as they are, crossing, and an alert says why.
- **Bake** joins a Loft whose walls dip back into the mesh it starts on. It cuts the walls and the mesh where they cross and keeps one closed surface, where it refused the join before. The live Loft is unchanged.
- **Bake** makes a Loft whose walls fold through themselves one solid with the mesh its Trace sits on when it joins them. Where it cannot, it says why and bakes the Loft as a mesh of its own.
- A folded Loft whose section corners pair a fraction of a micron apart bakes as one solid, where Bake declined it for two wall tracks sharing a grid point.
- Bake joins a Loft to the body it ends on where the Loft's walls fold over each other right at that body's surface, as they can at a sharp corner of a Trace. Bake had baked such a Loft as a mesh of its own and said its walls could not be cut.
- Bake fills the thin gaps a Loft's folded walls leave where they meet the body it ends on, at a sharp corner of a Trace. Bake had left some of them open and said that closing them would change the shape elsewhere.
- Where Bake makes a joined Loft with folded walls one solid, its notice says the walls fold. It had said the Loft crossed itself along 0 segments.

### Resolution

- The Loft card's **Rings** row places rings between sections by the chord **Tolerance**, or by a **Count** per span. **Walls** divides each interval between rings, and **Across** divides each interval between points around a section, the sections' own outlines included. A Trace end on a mesh keeps the mesh's own vertices.

## Modifiers

Wiki: [Modifiers](Tool-Modifiers)

- A body whose booleans could not be computed because their worker failed now names the body and the error in an alert. Before, it showed without its booleans and said nothing.

### Array

- With **Show face groups** on, an Array's copies show their mesh's face-group colors, as the mesh itself does. A copy of a mesh in **X-Ray** is see-through, with its groups at X-Ray's opacity; X-Ray with the wireframe shows no groups on the copies, as on the mesh.
  ![An Array of nine banded tori with Show face groups on, every copy colored by the same face groups as the source](images/changelog/0.18.6/array-face-groups-branch-opaque-light.png)

### Clone

- Baking clay that a Clone copies keeps the Clone: it copies the mesh Bake makes and stays where it stood, instead of saying its target is gone. Clay with an Array bakes into several bodies of one shape, and its Clones copy the body at the clay's own place.
- A Clone follows the rule a Loft's body follows: when its Wire, Pin or Trace is on a hidden layer or inside a hidden group, the Clone is hidden in the viewport and left out of exports. Hiding the Wire, Pin or Trace itself still leaves its Clones in view and in the export.

### Constraints

- A constraint starts with the same settings whether it is added from **Add Modifier** or chosen in a constraint card's type switch: a new **Orientation** aims at the Y axis, a new **Wire Orient** starts **Parallel**, and a new **Wire Length** takes the wire's length as it stands.

### Booleans

- The bodies on a **Layer** picked as a Boolean's tool act as tools, on clay and on meshes: the Object Browser marks them as tools, the result follows one while it is dragged, and hiding the layer draws them as faint, unpickable ghosts.
  ![A cut sphere with its cutter, on a hidden tool layer, drawn as a faint ghost beside the cut](images/changelog/0.18.6/layer-tool-mesh-hidden-branch-light.png)
- A tool body on a hidden layer draws as a faint ghost instead of disappearing, clay included.

## Bake

Wiki: [Bake an SDF to a Mesh](Workflow-Bake-an-SDF-to-a-Mesh)

- **Decimate** keeps fine grooves on GPU dual contouring: vertices on creases and corners stay where they are, so a narrow slot keeps its lips. Decimate's row on the Bake card turns this off with **Lock**.
  ![The Bake card's Decimate row with Lock, Ceiling and Quality](images/changelog/0.18.6/bake-card-decimate-light.png)
- Decimated flats keep well-shaped triangles: no collapse leaves a triangle with an angle under 15°. Decimate's row turns this off with **Quality**.
- **Ceiling**, on Decimate's row, refuses any collapse that would move the surface more than 0.15 of a cell from the shape. It is off to start.
- Bake's Loft row has the same Rings, Walls and Across rows, starting from the Loft card's values. A change there applies to that bake alone, and the Loft draws at it while Bake is open, so the body shown is the body baked.
- Bake keeps sharp corners where three or more faces meet: a Star's points at its caps, an icosahedron's tips, and the corners of a cube or other solid turned off the axes. Dual contouring places a vertex on each such corner, and the faces around it meet at that vertex even at coarse sizes, such as an icosahedron baked to 500 or 1000 triangles. Keep edges places the corner vertex for surface nets and marching cubes too.
- Dual contouring meshes walls and gaps thinner than a cell with no edge shared by more than two triangles, on the GPU and the CPU, so Regularize runs on the mesher's own triangles instead of separating vertices first. A nested smooth difference that left 75 such edges now leaves none.
- A decal's preview shows its progress in Bake's status line ("Computing... 2 of 3"), and closing Bake or changing a setting stops it at its next step.
- **Clean slivers** on the pose card runs the same cleanup on a pose's union and on Patch and union's solid. It is on by default; off keeps the union as the boolean made it.
- Dual contouring on the CPU gives every corner a triangle edge along each of its ridges where several mesh cells reach that corner, as on an icosahedron turned off the grid's axes near 68 mm at 5.5 mm cells, so no triangle beside the corner cuts across a ridge.
- Dual contouring on the CPU keeps the ridges beside a corner straight where the corner lies inside a mesh cell and a cell beside it reaches it too, as on the icosahedron near 67 mm at 5.5 mm cells.
- Dual contouring no longer draws a crease twice with thin triangles between the two lines: **Collapse crease slivers**, on the Bake card and on by default, merges them into one line. Turn it off for the mesh as Bake made it before.
- **Split at face groups** no longer cuts needle-thin triangles beside a crease, which made a Loft from a baked face fold its cap.
- **Split at face groups** cuts an edge the same way whichever triangle reaches it first, and cuts an edge that crosses three groups (a cylinder's, from cap to cap across its side) at both crossings, so no group is lost.
- GPU dual contouring numbers a mesh's vertices and triangles the same way on every Bake, so baking the same clay twice gives the same mesh, word for word.
- GPU dual contouring gives the same mesh on every bake of clay with a stepped displacement map, and settles every corner there: its table of corner points no longer fills on bodies where most vertices are corners.
- Dual contouring, on the GPU and the CPU, no longer turns triangles over beside the corners of a body baked at coarse cells: an icosahedron had up to 13 such triangles from 1.4 to 3 mm cells, and now has none.
  ![GPU dual contouring's icosahedron at a 3 mm cell, seen down a corner, with no triangle turned over](images/changelog/0.18.6/icosahedron-3mm-gpu-branch.png)
- Dual contouring leaves no vertex that no triangle uses, so a baked solid with sharp corners passes the mesh analysis and opens in Split without a repair, on the GPU and the CPU.
- Baking a decal in Wrap, Spherical or Cylindrical projection uses the layout its preview already worked out, instead of working it out again, which took about a minute on a 1M-triangle mesh.
- GPU dual contouring treats a corner vertex sent back onto its crease as a vertex of that crease, so the passes after it merge the thin triangles it leaves along the ridge.
- GPU dual contouring no longer leaves triangles facing inward beside a sharp corner at coarse cells: a corner's neighbor is not moved where that would turn a triangle over.
- **Decimate** on the GPU keeps the mesh manifold: it skips any collapse that would put an edge on three or more triangles. On a nested smooth difference at depth 8 the decimated mesh went from 1,280 such edges to none, at about the same triangle count.
- GPU dual contouring sends a corner vertex back onto the crease through its cell, as the CPU does, where it reached past its cell to a corner another vertex holds, so the ridges beside the corner keep a vertex on their line.
- Dual contouring, on the GPU and the CPU, no longer leaves dents beside the corners of a body baked at coarse cells, which Regularize made deeper: an icosahedron at Bake's 1000-triangle target had up to 0.5 mm dents one cell from a corner, and now has none. Short slivers along its edges are merged on the GPU as on the CPU.
  ![GPU dual contouring's icosahedron with Regularize at a 5.5 mm cell, seen down a corner, with an even tiling and no dent](images/changelog/0.18.6/icosahedron-5-5mm-branch-light.png)
- GPU dual contouring keeps every ridge straight into a corner where several mesh cells reach that corner, as on a 66.5 mm icosahedron at Bake's 1000-triangle target: the corner gets one vertex with a triangle edge along each ridge, so no triangle cuts across two ridges beside it.
- Clay made from a mesh gets a Collapse ridges pass for GPU dual contouring, on to start: two vertices on one ridge at a corner merge into one, so no sliver triangle stays between them.
- The result line says how many corners could not be merged, when the mesher leaves any.
- On iPhone and iPad, dual contouring and BCC no longer drop to the CPU over a GPU shader those devices cannot compile.
- A Loft whose path turns tighter than its section is wide bakes to one solid mesh instead of one whose walls fold through each other. Bake keeps what the section sweeps moving forward and leaves out the part past the turn's center, and an alert says in how many places the walls folded. A Loft joined to a body by a union keeps its folds.
- Bake with **Regularize** gives the same mesh every time for the same shape. With GPU dual contouring the triangle count and the mesh could differ from one Bake to the next (an icosahedron at Bake's 1000-triangle target came out with 958 to 982 triangles), and now and then a triangle came out turned over.
- **Regularize triangles** on a large displaced clay body no longer moves a vertex farther from the surface than it was before the pass.
- A clay body stretched unevenly, such as the Profile tool's Star at 20 × 10 × 20 mm, bakes with a vertex on every corner where three faces meet, at any size: dual contouring left its cap corners a few hundredths of a cell short. A corner of such a body whose vertex would turn a triangle beside it inward keeps its place.

### Preview

- Bake's clay preview follows the Cell slider faster: a body's corners are found on the graphics card, so a fine preview of a body without corners no longer waits on them, and one with corners waits less.
- Bake's preview of a clay sweep, a drilled body or a sphere displaced by a stepped map follows the Cell slider: the work at its corners runs on the graphics card, and a step that took seconds takes a fraction of one.

## Split and Combine

Wiki: [Split and Cut a Model](Workflow-Split-and-Cut-a-Model)

- A Combine body's crossing lines while its tool is moved, and the closed lines drawn when the move settles, now appear on a device where the app's WebAssembly module cannot load. They are computed in slower plain JavaScript there, with the same result.
- A mesh Boolean keeps up with a drag of its tool. While the tool moves, the viewport draws the Boolean without cleaning its slivers; once the drag stops, it draws the cleaned result, which is the mesh Bake writes.
- **Clean slivers**, on a mesh boolean's card, removes the thin slivers that near-coincident faces leave in a boolean's result, which a slicer welding by position turns into non-manifold edges. It is on by default, and the viewport shows the cleaned result Bake writes. An Array's and a Clone's copies, an Array's Bake and export, and Move's snapping use the cleaned result too. A boolean whose result the cleanup can't clean is left out and says why, and a Skeleton built on an uncleaned body says so.

### Trace

- **Loft split bodies** is on the Trace card too. A cut along closed Traces then puts a pin and a Trace on each cut face and joins each loop's two faces with a Loft, as a plane cut's checked row does. A body cut along two loops, such as a torus cut round its tube twice, gets a Loft for each.

## Trace

Wiki: [Construction and Rigging](Tool-Construction-and-Rigging#trace)

- A Trace's snapped edge path draws in the construction blue instead of green.
- A closed Trace whose points sit on the middles of mesh edges, such as one around a thin tube, closes for Split more often: the cut no longer runs along an edge to a corner the Trace never reaches.
- A Trace that runs along a body's edge draws as a straight line of its full width, selected or not, instead of a thinner line with a tick at each of its points.
  ![A selected Trace along a cube's top edge, before with a tick at each point and after as one full-width line](images/changelog/0.18.6/trace-edge-selected-light-before-after.png)
- When several new traces are accepted at once, each new Trace keeps the smoothing settings of the trace it came from, and the mesh splits only along the traces marked **Split mesh on apply**.
- A face-group boundary removed from the Trace tool's list stays removed when another face group is picked, and the new face group's boundary comes out whole. The other boundaries keep the settings they were given.
- A piece of an existing Trace removed from the Trace tool's list stays out when you accept: the Trace's other pieces are written in its place without it, and picking another face group doesn't bring it back.
  ![A cube after Accept: the existing top Trace was split by the +X boundary and its far piece deleted, so only the +X edges carry Traces](images/changelog/0.18.6/trace-piece-3-accepted-viewport-crop-light.png)

## Pin and Wire

Wiki: [Construction and Rigging](Tool-Construction-and-Rigging)

- A pin's up, north and right lines draw in the scene's axis colors, the same blue, green and red as the axes elsewhere in the viewport, and a hidden pin's dot in the gray of hidden and locked things.
- With a Wire of many pins selected, an edit elsewhere in the scene no longer redraws the Info panel's whole list of pins or remeasures the Object Browser's links to each pin. On a Loft between two Wires of 160 and 128 pins, an edit with the Wire selected takes about a third of the time it did, and dragging the Loft's Twist or scaling its far Wire keeps up much closer to the display's rate.

## Crack and Scribe

Wiki: [Surface and Refine](Tool-Surface-and-Refine)

- On Windows, the crease lines drawn while Crack's angle is dragged no longer break into dashes where the faces they border hid them.
  ![Crack's crease lines on a faceted sphere on Windows, dashed before and continuous after](images/changelog/0.18.6/crease-lines-windows-dark-before-after.png)

### Scribe

- Changing Scribe's cluster count, smoothing or weight, or its seeds, no longer stops the page while the regions are worked out: on a large mesh the old regions stay on screen until the new ones are ready, and the status line says **Clustering** if it takes longer than a moment.

## Rig and Pose

Wiki: [Rig and Pose a Character](Workflow-Rig-and-Pose-a-Character)

### Fast skinning

- **Fast skinning**, in Preferences › Performance, poses skinned meshes with fused multiply-adds, which takes a few percent off the skinning of each settled pose. Positions differ from exact skinning in the last bits and between computers, so it is off by default. Bake and export use the same setting. In a browser without relaxed SIMD (Safari, Firefox), the switch is unavailable and says why.
  ![Preferences › Performance with Fast skinning on](images/changelog/0.18.6/preferences-fast-skinning-on.png)

## Paint

Wiki: [Paint Decals and Texture Maps](Workflow-Paint-Decals-and-Texture-Maps)

- Bake's preview of a Wrap decal finishes in seconds at 200k triangles, where it stayed on "Computing preview..." for more than 15 minutes. Only the faces under the decal's shapes are re-cut; the rest of the mesh keeps its triangles.

## Objects and the interface

- The arrow keys in Objects stop on the rows of Loft bodies and Clones, without selecting their Trace, Wire or Pin. Tab then reaches the row's X-Ray and eye, Enter clicks the row, and the menu key or Shift+F10 opens its menu.
- A node hovered in a panel row shows in the hover yellow, as the rest of the interface does: its bounding box, a pin's diamond and a Trace's line, instead of orange.
- Screen readers announce each tool button in the tool bar by its tool name.
- **Update to v…** shows the new version's download as a bar and "x of n files", in About and on the title bar. A download with no file arriving for 15 seconds shows as stalled. A failed one says what failed (the file, or the browser's reason) and reloads after a 10-second countdown, once any running operation finishes and the document is saved; **Cancel** stops the countdown and leaves **Reload**.

### Undo

- The Undo and Redo tooltips and history menus show when each edit was made, such as "Undo Paste 1m ago", or "just now" under a minute, in the interface language. A time stays with its step through Undo and Redo and a reload, and updates each minute while it is on screen.
  ![The Undo history menu listing each edit with its age, from just now to 4d ago](images/changelog/0.18.6/undo-menu-light.png)
- The new **History** panel (⇧⌘H, or **Show history** in the Undo menu) lists every step you can undo or redo, with when each was made. A run of many edits shows as one row with its step count; open it to see each step and show the scene as it was after one, read-only, then press Esc or **Latest** to return. While a step is shown, edits wait, ⌘Z and ⇧⌘Z move one step inside the run, and the session is not saved. On a phone the touch bar's buttons are 44 px, a button names the next undo and when, and History is a full-screen page with a step bar over the scene.
  ![The History panel with the Zoetrope run expanded and step 3 shown on the scene](images/changelog/0.18.6/history-step-light.png)
- One drag of a slider or scrub field undoes in one step, however slowly the model updates while it moves. Two drags of the same setting undo separately, even back to back.

## Files and the tour

Wiki: [Getting Started](Workflow-Getting-Started#the-demo-tour)

- When a newer version of Kelcite opens in another tab, an open document reconnects to its storage and keeps saving. Where the newer version stores documents in a way this one can't write, an alert says the document is no longer being saved. An alert also says so when the browser's storage is full. Before, autosave failed with no message, and edits made after it were lost on reload.

### The tour

- Click the background to clear your selection while keeping the current tour stop’s notes in the Info panel. Open the **Demo** tool or play a stop from a flag to bring back the tour controls.

## Rendering and performance

- Meshes and clay are lit by the same lights, so a mesh and a clay body of the same color read alike, and a body keeps its brightness when it is baked. Meshes now take clay's look and read brighter than before, and clay reflects the scene's environment as meshes do.
  ![A clay sphere (left) and a mesh sphere (right) of the same color, lit alike](images/changelog/0.18.6/clay-left-mesh-right-light-studio-e1.png)
- Clay bodies with a smooth displacement map compile their shaders faster on Windows.
- The wireframe drawn over a body no longer breaks into gaps along its edges, most visibly in the dark theme and on Windows. A partly covered pixel now darkens as much as it does for any other line.
  ![The dark theme's wireframe on a 240k-triangle body on Windows, gapped before and continuous after](images/changelog/0.18.6/shader-wire-dark-before-after.png)
- **Refine** on hundreds of selected parts redraws only the part whose preview lands, and no longer drops frames or leaves the contact shadow and the preview's density lines stale while the previews arrive.
- On Windows, wireframe lines drawn as a separate pass (the face-group overlay, an Extrude's kept part, a posed mesh) no longer show as dashes where the body's own surface hid them.
  ![The line-pass wireframe on a 240k-triangle body on Windows, dashed before and continuous after](images/changelog/0.18.6/line-pass-light-before-after.png)
- Orbiting the view no longer redraws the interface for each Wire label and the grid's scale labels, so orbiting a scene with Wires costs less per frame.
- Pressing and releasing the Move gizmo no longer redraws every mesh in the scene, only the one being moved, so a Move drag in a scene of many parts starts and ends without a pause.
- Deleting a Wire, an image or an SVG now frees the graphics memory it used. Before, each deleted Wire kept its material on the GPU until the page was reloaded.

### Viewport

- With **Show face groups** on, a mesh in **X-Ray** keeps its face-group colors, see-through at X-Ray's opacity, so its groups can be told apart through the body. X-Ray with the wireframe still draws wires only.
  ![Two overlapping spheres in X-Ray, each quarter tinted by its face group and see-through](images/changelog/0.18.6/xray-face-groups-branch-light.png)
