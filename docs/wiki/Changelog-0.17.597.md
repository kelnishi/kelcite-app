# Changelog Feature Release 0.17.597

Released 2026-11-26.

This release reworks how a Trace follows a mesh: **Edge** snap finds one path of mesh edges, **Smoothing** pulls a Trace taut across the surface, and a Trace that crosses itself says where. Clay gains **Shadow blur** and a ground shadow that follows the body, **Regularize** handles displaced and thin-walled clay, and baking, the viewport and **Surface below** run faster on large scenes.

## Clay

Wiki: [Sculpt with Clay](Workflow-Sculpt-with-Clay)

- A Mesh Clay body draws its surface again. Since 0.17.340 it drew as a solid box the size of its mesh's bounds, in every browser.
  ![A Mesh Clay torus with a Round, drawn as its torus](images/changelog/0.17.597/mesh-clay-torus-fixed.png)
- Picking and snapping on a clay body that holds a straight Sweep with a Draft among other tools land on the Sweep's surface; they could miss its sides by up to 3.8 mm. Displacement clearances and Bake without WebGPU read the same corrected field.
- A polygon or star whose Round takes its whole height keeps a defined field when it has a twist or a Draft, so it draws and bakes as a flat section.
- A clay body's ground shadow follows the body while it is dragged, turned or edited, instead of catching up a moment after it stops.
  ![A clay body mid-edit with its ground shadow under its new shape](images/changelog/0.17.597/clay-shadow-turning-after.png)
- A clay body's ground shadow lies under the body's own outline. It was mirrored front to back, which showed on any body longer one way than the other.
  ![A clay body longer along one diagonal with its ground shadow beneath it](images/changelog/0.17.597/clay-shadow-still-after.png)
- **Shadow blur**, in Preferences › Display, sets how soft a clay body's ground shadow is: 0 draws a hard edge, and each round up to 8 softens it further and adds GPU time on every frame the body changes. The default is 4.
  ![The Display section of Preferences with the Shadow blur slider at its default of 4](images/changelog/0.17.597/preferences-shadow-blur-light.png)

| | |
|---|---|
| <img src="images/changelog/0.17.597/clay-shadow-blur-0-light.png" alt="A clay body whose ground shadow has a hard edge at Shadow blur 0" width="340"> | <img src="images/changelog/0.17.597/clay-shadow-blur-8-light.png" alt="The same body at Shadow blur 8, its shadow edge soft" width="340"> |
- Clay bodies with Stars, tapered or leaning Polygons, Profiles, Sweeps, Lofts, dodecahedrons, icosahedrons or a Tension draw faster in the viewport: each pixel skips those tools where its view ray passes far from them, as it already did for balls, cubes and cylinders.
- A square Polygon no longer loses its corners in the viewport where a view ray passes through a corner alone, as seen from above a flat square.
- Clay bodies with an Intersect draw faster in the viewport: where a view ray passes outside the Intersect's tool, it skips the tools before it, since nothing there can show.

### Displacement

- The viewport marches displaced clay in fewer steps where its map is flat: each step near the surface is bounded by the slope of the map region it stays in, not the steepest slope anywhere on the map. **Step by local relief**, in the Displacement card, turns this off. Bake, export and picking are unchanged.

## Loft

Wiki: [Loft Between Shapes](Workflow-Loft-Between-Shapes)

- A deleted Loft frees the memory its drawn body held. Before, the memory stayed in use until 64 other Lofts had been built.
- A Loft between SVG sections follows their curves to a fixed tolerance, and puts no extra points along straight edges, so straight sides stay flat and editing it is faster.

## Bake

Wiki: [Bake an SDF to a Mesh](Workflow-Bake-an-SDF-to-a-Mesh)

- **Regularize** now handles displaced and thin-walled clay meshed with Dual Contouring instead of keeping the mesher's triangles with a non-manifold-edge warning. Saddle vertices where two sheets meet in one cell are separated before Regularize runs, so it settles each sheet onto the clay as a closed, manifold mesh, and the Regularize rows say how many vertices were separated.
- A decal whose SVG has a path the browser can't measure is not baked, and Bake says which path; its card's preview says the same. Before, the decal was traced with some of that path's corners rounded off.
- A decal whose preview leaves holes in the mesh that couldn't be filled says how many on its row in the Bake card. The decal still bakes, and export is unaffected.
- With a GPU method, Bake colors clay of several primitives on the GPU. At 1.6 million vertices and 8 primitives, coloring adds about 18 ms to a bake instead of about 400 ms, and at 32 primitives the saving is larger. Where the GPU cannot color, Bake's status line says **Vertex colors on the CPU** and why.
- The first **Regularize** settle no longer stalls the canvas while its smoothing solver compiles; the solver's eleven GPU kernels now compile in the background when Regularize is on.
- Baking clay with many tools is faster on a GPU method. Where a tool is too far from part of the body to change it, the GPU no longer evaluates that tool there, and the result is the same to the bit. A plate drilled with 144 holes evaluates about 2 of its 145 tools per sample inside the plate instead of all 145, and bakes about 1.4–1.9× faster at the finer resolutions. Spheres, platonic solids, cylinders and polygons are skipped this way.
- Baking clay with profiles, Sweeps, Lofts and mesh tools is faster on a GPU method. Where one of these tools is too far from part of the body to change it, the GPU no longer evaluates it there, and the result is the same to the bit. A slab with 98 tools, most of them profiles, Sweeps and mesh tools, evaluates about 4 of them per sample inside the slab instead of 79.
- Where an intersecting tool without a smooth blend trims a clay body, Bake skips the tools before it at the samples the trim removes, with the same result to the bit.

## Split and Combine

Wiki: [Split and Cut a Model](Workflow-Split-and-Cut-a-Model)

- Split along a Trace that is floating near the mesh's edges (amber in Objects) cuts along the edge path the Trace draws in green, instead of refusing it as not closing along the surface.

## Trace

Wiki: [Construction and Rigging](Tool-Construction-and-Rigging#trace)

- Making traces from an SVG says when the browser can't measure one of its paths, instead of tracing it with some corners rounded off.
- **Edge** snap on a Trace through pins follows the mesh's edges as one path, with no spur at a vertex and no step between vertices that share no edge. A closed pin loop commits as one closed Trace.
- A **Trace** on a scaled or turned mesh stays on the mesh when Split, Part, Refine, Repair or Bake opens and bakes the mesh's scale and rotation. Before, the Trace kept its old size, so Split drew its cut far off the mesh and refused it. A Trace already left behind in a saved file stays where it is; draw it again.
- A Trace through pins follows the shortest path on the surface between them, straight across flat areas, where it used to zigzag from face to face. Moving a pin slightly moves the Trace slightly, and a mesh stored in another vertex order gives the same Trace.
- A closed pin loop no longer repeats its first pin at the end.
- When pins sit on separate pieces of a mesh, or the path between two pins is longer than the search limit, the Trace card says which pins, and Accept stays off until a pin moves. Before, the Trace cut straight through the body between them.
- A Trace whose points cross faces shows as near the mesh edges (amber) in the Objects panel, never as split along them (cyan), however close its edge path runs.
- **Smoothing** pulls a Trace toward a straight line across the surface and onto creases, and never turns it back on itself. Pins, corners and an open Trace's ends stay exactly where they are. At the top of the slider each stretch between pins lies on the straight line's shadow, the same line **Projection** draws.
  ![A closed four-pin Trace on a ball at smoothing 64, one smooth loop through every pin](images/changelog/0.17.597/tw2b-ball-64-surface-150-after.png)
- A loop with fewer than three pins, or two Traces that share both ends, pulls toward the flat slice through its pins, so it keeps its size instead of shrinking onto a line. Where that slice runs far from the loop, the loop keeps its drawn shape and the Trace card says so.
- With smoothing above 0, the Trace card shows **Method**, **Crease** and, for the edge method, **Turns**. **Surface** smooths across faces; **Edges** routes the Trace along mesh edges, preferring creases. **Turns** picks between **Under 90°**, which takes no right-angle turn, and **Under 150°**, which takes right-angle stair steps across a grid. **Crease** sets how sharp a fold must be to draw the Trace. Each Trace keeps its own settings, and a new Trace starts from the last ones chosen.
  ![The Trace card at smoothing 64 with Method set to Edges, Turns set to Under 90° and Crease at 30°](images/changelog/0.17.597/tw2b-card-edges-90-after.png)
- Where smoothing holds points back to keep a Trace from crossing itself, or the edge method finds no route under its turn limit, the Trace card says how many, and those stretches keep their drawn shape.
- **Edge** snap finds one path of mesh edges that hugs the Trace, with no spur and no vertex visited twice, for every kind of Trace. The same path is what the Objects panel judges the Trace by and what Split cuts along. A locked pin inside a face stays where it is, between two corners of its face.
  ![A closed pin loop on a ball with Edge snap, one path of mesh edges with no spur](images/changelog/0.17.597/tw3-ball-edge-after.png)
- The Objects panel shows a Trace as split along the mesh's edges (cyan) only when its own points run along them. A Trace that no edge path follows shows **No edge path** (gray), and one whose edge path is not found yet for the current mesh shows **Pending**.
- **Vertex** snap puts a Trace's corners, ends and locked pins on mesh vertices and keeps the rest on the surface, where it used to move every point to a vertex and leave steps across faces.
- **Projection** draws the straight line's shadow at the mesh's own spacing, across a box's edges and on the near wall of a thin part. When the line passes over a gap, or its shadow reaches an edge where the surface splits, the Trace card says which pins.
- A pin loop with many pins no longer stops with "could not be pulled taut" once its earlier stretches have been straightened, and straightening one stretch never pulls it across another.
- When **Edge** or **Vertex** snap finds no path, the Trace card says why and the Trace keeps its points. After Accept it shows as gray or amber in Objects, by whether any edge path follows it.
- A pin Trace that crosses itself or passes a pin twice can't be created until it is untangled. The Trace card says where it crosses, the canvas marks each crossing with an X and each doubled pin with a ring, and Accept says why it is off. **Untangle** reorders the pins until no crossing is left, without moving any pin.

## Move

Wiki: [Construction and Rigging](Tool-Construction-and-Rigging#move)

- **Surface below** and Stack's **Surface** contact land a body on a large mesh without pausing the page. The panel says **Measuring…** if the answer takes longer than a moment.
- **Surface below** and Stack's **Surface** contact land on a scaled or stretched mesh at its surface. They used to stop short of it, by the mesh's scale.
- Surface snap no longer pauses at the start of a drag over a large mesh that the dragged body cuts or joins. Until the mesh's first answer arrives, the body follows the handle without snapping.

## Objects and the interface

- The version in **About** on a fix build opens the changelog of the release it fixes.
- A font from an online source that fails to download for its preview says so, instead of showing a blank sample.
- **Enable System Fonts** says when the browser refuses access to the device's fonts, and where to allow it.
- An image, SVG, clay body or other node placed under a scaled or turned mesh stays where it was when one of those tools bakes the mesh's scale and rotation.

## Files and the tour

Wiki: [Getting Started](Workflow-Getting-Started#the-demo-tour)

- The tour's **Files** stop says what the scene's name does on the tour: a click saves a copy of the tour to your files. It also names the **Load Scene** grid button beside the name and the **Demo** entry at the end of the File menu.
- The tour's **Clay sweep** stop shows the clay rising from its plinth. It used to draw two exhibits over, on the Array exhibit's dice.
  ![The tour's Clay sweep stop with the clay word rising from its plinth along the Wire](images/changelog/0.17.597/clay-sweep-stop-recompiled.png)
- A **Poly Haven** model whose files don't all download is no longer added without them: the download fails and says so.
- A 3MF export whose compression fails partway now fails with a notice, instead of writing a file with part of the model missing.
- A preview dragged from the Asset Library's online sources onto the **Objects** panel says why when it can't be read, and a model dragged there keeps its own file type, as it does on the canvas.
- When opening a file clears the scene but the browser's storage keeps the undo history, a notice says that Undo can still step back to the earlier scene.
- A mesh file that can't be read is no longer added to the Asset Library: a notice names the file and the reason, instead of the file failing later when it is dragged into a scene.
- A scene saved by an earlier version that holds a field in a form this version cannot read opens without it and says so, naming the field.

## Rendering and performance

- **Full-resolution clay while moving**, in Preferences › Display, draws displaced, lofted and skeletal clay at full resolution during a drag or orbit. With it off, as before, that clay draws at half resolution until it stops. It is a debug setting for measuring the full-size frame rate.
- **Show face groups** on a modified mesh follows a change of the crease angle at once. The overlay kept the groups of the old angle until something else redrew the mesh.
- A body whose steps need more texture rows than the GPU's largest texture holds is not drawn, and an alert says how many rows it needs and how many the GPU holds.
- A clay Sweep whose Wire bends tightly for the size of its section draws faster: the tour's Clay sweep takes about a third less GPU time a frame while the view moves, and pixels at its edges that showed through now draw.
- Picking a face group on a large mesh, and dropping an image onto a large mesh's row, no longer waits for the page to build a search structure after each edit. The mesh worker answers from the one it already holds, so nothing large is copied for each edit.
- A large model's face groups appear sooner after it opens: about 0.3 s sooner at 1.2 million triangles, with less memory copied between the app's workers.
- Crack opens sooner on a large model and holds much less memory: at 5 million triangles its groups appear about 1.7 s sooner and the app keeps about 330 MB less, with no long pause while it opens.
- Displaced, lofted, skeletal and see-through clay takes GPU memory for the part of the view each body covers, instead of the whole view for every such body. Fifteen displaced bodies in one view held about 500 MB on a 2000 × 1440 canvas and now hold about 100 MB. They draw as before.
- The **Performance** overlay lists the clay image targets, their memory, and how often they were reallocated.
- The canvas no longer stalls while GPU kernels compile for the first time in three places: clay made from a mesh, the traces a Combine or Move drag draws, and displacement-map blurs. The kernels compile in the background, and a scene with mesh clay or a mesh boolean compiles them from scene load.
- Baking clay on the GPU, **Regularize**'s smoothing solver and wide displacement-map blurs do less GPU work per pass. The meshes and maps they make are unchanged.
- Baking clay with **Marching Cubes** or **Surface Nets** on the GPU takes less GPU time to place the mesh's vertices. The meshes are unchanged.
