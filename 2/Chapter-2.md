*Let's make plates, ingots and beams!*

# Making Meshes
Making meshes can be complicated, but Blender offers many methods for making the process easier. It might be surprising just how easy it is to make the most commonly-used base resources in Factorio: plates and beams.

**In this chapter, I will explain:**
- Adding new **Objects** to a **Scene**
- Using dynamic **Modifiers** to easily create complex **Meshes**
- Manually modifying **Meshes** using simple tools
- Combining dynamic and manual strategies to easily create interesting **Meshes**

## Adding and Removing Objects
A common adage with Blender modeling is to always start with the shape that is closest to the thing you'd like to create. We're making a metal plate, so let's start by adding a flat plane.

![A cropped screenshot of the Add Mesh menu in Blender](2/AddPlane.png)

In a new `General` Blender file, go to the `Layout` **Workspace**, find the `Menu Bar` and then navigate to `Add` → `Mesh` → `Plane`. A faster way to navigate to the same menu in the `Layout` **Workspace** is the keyboard shortcut `[Shift]+[A]`.

> [!TIP]
> Quick and effective Blender work relies on the use of keybinds. When working with Blender, try to use the keyboard shortcuts as often as possible. You'll impress yourself with how quickly you can work once you commit the common keys to memory.

You might have noticed the other options in passing - this is is generally how new **Objects** are added to a **Scene** in Blender. Yes, the `Monkey` option really does add a monkey head mesh to the **Active Scene**. That's Suzanne, a sort of mascot and testing **Mesh** that is sometimes used to experiment with **Materials** without having to first make a new **Mesh**. More will be said on **Materials** in [an upcoming chapter](Chapter-3).

At this point your **Active Scene** should contain a new plane **Mesh**, but you've probably noticed a problem - the **Mesh** you just added is probably hidden inside the default cube. If we **Render** the scene now, the default cube will obscure all the hard work we just did in generating the flat plane.

To remove an **Object** from a **Scene**, one must first **Select** it by left-clicking on it in the `Main Viewport`, or by finding it in the `Scene Outliner`. An **Object** that has been **Selected** in Blender will glow orange. Then, right-click the **Selected Object** and click `Delete`. A faster way to delete a **Selected Object** is through the keyboard shortcut `[X]` - in this case, a small op-up menu will appear and double-check that you truly intended to delete the **Selected Object**. Deleting the default cube is a time-honored tradition, and it is customary to honor it with a moment of quiet contemplation as the cube is conveyed to digital vallhalla.

> [!TIP]
> Like any good software, Blender supports **Undo** and **Redo** for most actions. The keyboard shortcuts `[Command/Control]+[Z]` to **Undo** and `[Command/Control]+[Shift]+[Z]` to **Redo** work as expected, but these options can also be found at `Menu Bar` → `Edit`.

We should now have an **Active Scene** containing a **Camera**, a **Light**, and a plane **Mesh**, free from cubish mischief.

![A screenshot of the Blender workspace containing the default scene and a beautiful Plane mesh](2/PlaneScene.png)

Believe it or not, this is as much manual modeling as absolutely necessary; this **Mesh** is complete. If you are thinking that this cannot possibly be right because this plane has no thickness, you are absolutely correct - but we are going to make the computer do the rest of the work.

## Working with Modifiers
As Factorio enjoyers, we are well versed in the concept of doing a lot of work to do as little work as possible. We can apply this same line of thinking while working in Blender in order to create sophisticated **Meshes** with very little manual work. One important method of accomplishing this is through **Geometry Modifiers**. A **Geometry Modifier** (often shortened to **Modifier**) dynamically transforms the **Mesh** it is applied to. **Modifiers** are applied locally; that is, they are directly attached to a **Mesh Object** and, unless otherwise configured, will affect only that **Mesh Object**.

### Our First Modifier: Solidify
Let's add thickness to the plane mesh using a **Geometry Modifier**. In the `Layout` **Workspace**, ensure that the plane **Mesh** is **Selected**. Then, in the `Properties Panel`, find the `Modifiers` tab (1) - it looks like a wrench. In this tab, from the `Add Modifier` button (2), navigate to `Generate` (3), then `Solidify` (4).

![A tableau of cropped screenshots of the Blender workspace, showcasing how to navigate to the Solidify geometry modifier](2/AddSolidifyModifier.png)

Depending on the size of one's monitor, at this point it might not be obvious that anything happened. Let's spin around and take a better look at the modified plane.

- To **Rotate** the `Viewport` view, one can click-and-drag the cursor while the middle mouse button is held (the middle mouse button is often the scroll wheel). *(macOS: one can use the single-touch scroll gesture to rotate in any direction).*
- To **Zoom** the `Viewport` view, one can simply use the scroll wheel. *(macOS: one can hold `[Command/Control]` and use the single-touch scroll gesture to zoom in and out).*

Zooming in, it is more apparent what happened. The **Solidify** modifier only added a tiny bit of thickness to the plane **Mesh**, and added it below the horizon plane. Both of these parameters can be adjusted in the `Properties` panel for **Solidify**:

![A cropped screenshot of the Blender workspace showing both the modified plane mesh and the Solidify modifier properties panel](2/SolidifyParams.png)

The `Thickness` parameter affects, as the name suggests, how much thickness to add to the affected **Mesh**. The `Offset` parameter is a little more esoteric, but it essentially defines in which direction the thickness should be added (there's a more accurate and technical explanation, but this is good enough for now). By tweaking these values, one can easily create a plate of perfect thickness.

But why use **Modifiers** instead of manual modeling, say by taking a cube **Mesh** and squishing it somehow? Because by using **Modifiers** (particularly, multiple *stacked* **Modifiers**) it becomes much easier to go back and tweak the underlying **Mesh** or **Modifier** parameters. This is sometimes called a **Non-Destructive Workflow**, because later work does not "destroy" the abilitiy to revise earlier work, and revising earlier work does not "destroy" the later work that has already been done.

Put another way, **Modifiers** are dynamic since they can be tweaked in real-time without having to re-do old operations. In fact, let's explore an example of that right now by adding multiple modifiers to the same **Mesh**.

### Using Multiple Modifiers
In real life, most things do not have perfectly sharp edges. Our virtual plate looks a bit odd because it has unnatural edges - perfect, 90° sharp edges. Smoothing those edges out can add style and realism to the **Mesh** since even slightly rounded edges catch light in an eye-pleasing way. Let's automatically bevel the edges of this **Mesh** with another **Modifier**: **Bevel**.

With the plane **Mesh** currently **Selected**, add a **Bevel** modifier the same way that the **Solidify** modifier was added: `Properties Panel` → `Modifiers` → `Add Modifier` → `Generate` → `Bevel`.

![A screenshot of the Blender workspace showcasing a plane mesh modified by both the Solidify and Bevel modifiers](2/BevelPlane.png)

> [!IMPORTANT]
> Order and context are meaningful! **Modifiers** can be re-ordered, but they are applied in the order that they appear in their list, and to the **Mesh** as it exists at that point in the **Modifier** stack. If we were to drag-and-drop the **Bevel Modifier** to before the **Solidify Modifier**, then the **Bevel** would seemingly do nothing: It's trying to apply its operation to a bare plane, and since the bare plane has no appropriate edges to operate on, it will not function correctly.

The generated geometry isn't very subtle, and like all **Modifiers**, it has parameters that can be adjusted in the `Properties Panel`. After ensuring that the plane **Mesh** is **Selected**, find the parameters for the newly added **Bevel** modifier by navigating to `Properties Panel` → `Modifiers`. Depending on the size of one's monitor, it may be necessary to scroll inside this panel to see it, or to collapse one or more of the other **Modifiers** in the stack by clicking on the small chevron in their top-left corners.

Adjusting the `Amount` parameter of the **Bevel** modifier will increase or decrease the real size of the resulting bevel, and adjusting the `Segments` parameter will add more subdivisions to the added bevel (for a rounder appearance). For the appearance of rounded corners with minimal polygons added, one can expand the `Shading` submenu of the **Bevel** panel and tick the `Harden Normals` box. The name of this tickbox may sound a bit jargony (and the tooltip doesn't help much either), but at this point, all that is needed to know is that it adjusts the way that the **Mesh** appears to reflect light.

> [!NOTE]
> A **Normal** is a **Vector** that is perpendicular to a plane. It can be thought of an arrow that points in the direction a flat **Face** is ... facing. The **Normal** of a **Face** (or **Normals** plural, in some circumstances) can be used to calculate how a simulated light ray would bounce off of it.

![An annotated screenshot of the Blender workspace showcasing a modified plane mesh with two modifiers applied: Solidify, and Edge Bevel](2/ModifiedBevelPlane.png)

Notice that the **Modifiers** are entirely dynamic. Take a moment to go back to the **Solidify** modifier and tweak the `Thickness` parameter, and notice that the **Bevel** operation is still applied, and vice-versa. This is the central benefit of a **Non-Destructive** or **Dynamic Workflow**: it is easy to drastically change the results by what amounts to tweaking settings.

Now, our square plate is perfectly acceptable, but let's explore the dynamism of **Modifiers** by knocking the corners off of our plate ... using a second **Bevel Modifier**. The same way as before, add a second instance of the **Bevel** modifier via `Properties Panel` → `Modifiers` → `Add Modifier` → `Generate` → `Bevel`. The mesh will instantly look uglier, as it's doubling up an operation, but we're not finished yet. Drag and drop the *new* **Bevel Modifier** to the top of the **Modifier** list and then switch the mode to `Vertices` (instead of `Edges`). One can rename the individual modifier instances for clarity by left-clicking on their name field.

![An annotated screenshot of the Blender workspace showcasing a modified plane mesh with a sequence of three modifiers applied: Vertex Bevel, Solidify, and Edge Bevel](2/DoubleBevelPlane.png)

So what's going on here? Think of the **Modifier** stack as an assembly line whose input is the **Mesh** that it is applied to, with each individual **Modifier** instance being a step in the assembly process that modifies the **Mesh** in some way:

1. The topmost **Bevel Modifier** receives the original input **Mesh** (the flat plane), and performs its operation on the **Vertices** (points) on the **Mesh** - the four corners of the original plane.
2. The second, **Solidify Modifier** from receives the modified **Mesh** from the previous step, and applies its operation to thicken the **Mesh**, producing a plate with the corners knocked off.
3. The final **Bevel Modifier** receives the **Mesh** as modified from the *first, and then second* steps, and applies a lovely bevel to the **Edges** of the **Mesh**, producing the end result visible in the `Main Viewport`.

One can return to the parameters of each individual step, tweaking them until the desired result is acheived, or suspending their operation by clicking the toggles to the left of the **Modifier** instance name: To suspend the operation in the `Viewport` only, click the icon that looks like a computer monitor, and to suspend operation in the final render, click the icon that looks like a camera.

If you have no prior experience with 3D modeling, all of this may seem entirely unremarkable. Therefore, let's take a detour and experiment with a different, more manual approach.

## Working Without Modifiers
There are alternatives to working with **Modifiers** - it's entirely possible to replicate the previous result manually. We already have a fairly nice plate, however, so let's make an ingot instead. Before continuing, be sure to save any work you have from the previous section, then either create a new `General` Blender file, or hide your plane **Mesh** using the `Scene Outliner` by clicking on the eye and camera toggles as explained in [Chapter 1](1/Chapter-1#scenes).

### Starting from a Cube
We can make a plate **Mesh** by starting from a cube, and then squishing it. If the default cube has already been banished: in the `Layout` **Workspace**, add a new cube mesh via `Menu Bar` → `Add` → `Mesh` → `Cube`, or via the keyboard shortcut, `[Shift]+[A]` → `Mesh` → `Cube`.

Now, we can switch into **Edit Mode** to manually modify the parts of this cube **Mesh**. To do this, find the `Menu Bar` and click the `Mode` dropdown, or press the `[Tab]` key.

![An annotated cropped screenshot of the Blender workspace showing how to switch modes](2/EditMode.png)

Several parts of the Blender workspace will change: The `Toolbar` and `Menu Bar` will display different options, and in the `Main Viewport` the individual parts of any **Mesh** will be able to be selected and edited. You may have noticed three new buttons next to the `Mode` dropdown, and these correspond to the three fundamental parts of all **Meshes**: **Vertices**, **Edges** and **Faces**.

> [!NOTE]
> - A **Vertex** is a point in 3d space.
> - An **Edge** is a 1d line in 3d space between two **Vertices**.
> - A **Face** is a polygon formed between multiple **Vertices**.

The three buttons to the right of the `Mode` dropdown correspond to a **Selection Mode** for each kind of **Mesh** part: **Vertex Select Mode** to select one or more **Vertices**, **Edge Select Mode** to select one or more **Edges**, and **Face Select Mode** to select one or more **Faces**.

From this point, we are confronted with a choice with how to proceed, and neither are wrong: We can flatten the cube by squishing the entire thing vertically, or we can physically move one of the **Faces**. Let's do both - for no particular reason.

First, let's **Select** the entire **Mesh** by **Selecting** all parts of it. It doesn't matter which **Selection Mode** is used here, since we're selecting the whole thing. To do this, in `Edit` mode, navigate to `Menu Bar` → `Select` → `All`, or by pressing the keyboard shortcut `[A]`.

![Two juxtaposed annotated screenshots of the Blender workspace, demonstrating how to select parts of a mesh](2/SelectAll.png)

Like in `Object Mode`, anything that is **Selected** will be given an orange glow. In the above, since Blender is in **Vertex Select Mode**, the individual **Vertices** are revealed, as with the **Edges** and **Faces** that they comprise.

Selecting *specific* things is performed by left-clicking on them using the relevant mode, and selecting *multiple* specific things can be performed by holding `[Shift]` while left-clicking on them. To *deselect* specific things, hold `[Shift]` and left-click on them. In other words, holding `[Shift]` turns **Selecting** into a toggle: left-click a thing to toggle it between **Selected** and **Deselected**.

> [!TIP]
> **Selection**-related keyboard shortcuts are prime candidates for memorization, since changing what is selected is done very often:
> - **Select All**: `[A]` - To **Select** all parts of the active thing
> - **Select None**: `[Alt/Option]+[A]` - To **Deselect** all parts of the active thing
> - **Invert Selection**: `[Control/Command]+[I]` - To **Deselect** all currently-**Selected** parts, and **Select** all currently-**Deselected** parts.

Now, to **Scale** the **Selected** things, one can use the **Scale Tool** in the `Toolbar` (1). When using this tool, an apparatus appears at the center of the **Selected** thing - this is called a **Gizmo** (2). To scale the **Selected** thing along a single axis, click and drag an axis of the **Gizmo**, to scale along two axes simultaneously, click and drag on one of the small squares, and to scale along all three axes simultaneously, click and drag the ring.

Alternatively, use the keyboard shortcut `[S]`, moving the cursor without clicking. To scale along specific axes, press `[S]` and then, in a separate keypress, press the keys corresponding to the axis desired for scaling: `[X]`, `[Y]`, or `[Z]`. To scale along all but a specific axis, press `[S]` and then, in a separate keypress, press `[Shift]` *and* the key corresponding to the axis *not* to scale - `[X]`, `[Y]`, or `[Z]`. To scale along the X and Y axes, for instance, one would press and release `[S]`, and then press `[Shift]+[Z]` (to scale on all axes but Z). To confirm a scaling operation when using the keyboard shorcuts, one must left-click. Note that when using the keyboard shortcut, the **Scaling Gizmo** will not appear. This may seem convoluted, but if memorized, it is far quicker than using the toolbar.

![A cropped, annotated screenshot of the Blender workspace, demonstrating the use of the Scale tool](2/ScaleGizmo.png)

Since we are trying to flatten the cube, it would seem that scaling along the Z axis is the best course of action. Either use the toolbar as stated above, dragging on the blue axial element of the **Scale Gizmo** (corresponding to the Z axis), or through the keyboard shortcut sequence `[S], [Z]` (remembering to release `[S]` before selecting the axis of scaling Z with `[Z]`).

> [!TIP]
> If you ever find yourself disoriented or forgetting which color corresponds to which axis, in the top right of the `Main Viewport` is a gadget with all three axes labeled. I don't know if it has an "official" name, but I call it the "3d Compass". The lines and "solid" dots represent the positive direction, whereas the "hollow" dots represent the negative axes. One can manipulate the view of the `Viewport` by clicking and dragging this gadget directly, or use it to instantly swap to an axial view by clicking on one of the axes herein.
> 
> ![A cropped, annotated screenshot of the Blender workspace, drawing attention to a gadget that demonstrates the 3d axes](2/3dCompass.png)

At this point, we could declare this to be a plate **Mesh**, but it's not quite ingot-like yet. It needs to be made more rectangular by scaling it along the X or Y axis.

![A cropped screenshot of the Blender workspace, showing a plate scaled along the X and Z axis such that it looks more like a bar](2/ScaleXZ.png)

It's starting to look a bit like an ingot, but many ingots have a trapezoid-like cross-section so let's make another edit by manually **Scaling** a single **Face**. In `Edit` mode, first ensure that no **Faces** are **Selected** via `Menu Bar` → `Select` → `None` or the keyboard shortcut `[Alt/Option]+[A]`. Then, enter **Face Selection Mode** by clicking that button near the `Menu Bar`, or via the keyboard shortcut `[3]`. Finally, in **Face Selection Mode**, let's select the top **Face** of the **Mesh** so that we can **Scale** it, producing an ingot-like shape.

![A cropped screenshot of the Blender workspace, showing an ingot-like shape](2/Ingot.png)

One might have already guessed, but the above **Mesh** was produced directly from the previous result by selecting only one **Face**, and then **Scaling** along the X axis. To do this, activate the **Scaling Tool** from the `Toolbar` and drag the X axis of the **Scaling Gizmo**, or use the keyboard shortcut sequence `[S], [X]`, left-clicking to confirm. Individually-**Selected** parts of a **Mesh**, or groups of parts of a **Mesh**, can indeed be modified in the same way that the whole can.

> [!TIP]
> In `Edit` mode, the keyboard shortcuts `[1]`, `[2]`, and `[3]` correspond to `Vertex Selection`, `Edge Selection` and `Face Selection` toggles.

If you're thinking that at this point you could leverage the **Bevel Modifier** to add nice edges to this ingot without much more work, you are entirely correct - a similar strategy will be explored in [an upcoming section](#a-hybrid-approach-to-modeling).

![A cropped screenshot of the Blender workspace, showing a beveled ingot-like shape](2/BevelIngot.png)

### Starting from a Plane
We can also make a plate **Mesh** by starting from a flat plane, and then extruding it. In the `Layout` **Workspace**, add a new plane mesh via `Menu Bar` → `Add` → `Mesh` → `Plane`, or via the keyboard shortcut, `[Shift]+[A]` → `Mesh` → `Plane`.

Perhaps the easiest way to add dimensionality to a flat plane is with the `Extrude Region` tool. In `Edit Mode`, first ensure that the plane is **Selected**. Then, activate the `Extrude Region` tool from the `Toolbar` (1), dragging the yellow "plus sign" gadget that appears (2), or the white circle. Using the yellow gadget will **Extrude** perpendicular to the selected plane, and using the circle allows free movement of the new geometry. The keyboard shortcut for this sequence is `[E]`, optionally followed in a separate keypress by the key corresponding to the axis to **Extrude** along (in this case, `[Z]`). Note that using the keyboard shortcut, locking to an axis is optional here: the default operation is to **Extrude** perpendicular to the selected plane, and in this case that is the same as the Z axis.

![A cropped, annotated screenshot of the Blender workspace, demonstrating how to use the Extrude tool](2/ExtrudePlane.png)

It's not always necessary to **Extrude**. It may be possible to achieve the desired shape using the **Move** tool from the `Toolbar` on the **Selected** part of a **Mesh**, with the keyboard shortcut `[G]`. For instance, if we have already used the **Extrude** tool to turn our plane into a flat box, we could adjust any of the faces using the **Move** tool. In general, the **Move** tool is a good way to physically tweak the shape of the **Mesh** without adding new geometry.

As with **Extruding** and **Scaling**, it is possible to **Move** along exactly one, two, or three axes, and there is a parallel keyboard shortcut sequence for locking movement to a particular axis: `[G]` followed by `[X]`, `[Y]`, or `[Z]` will lock movement to a particular axis, and `[G]` followed by `[Shift]+[X]`, `[Shift]+[Y]`, and `[Shift]+[Z]` to lock movement to the Y+Z, X+Z, and X+Y axes respectively.

> [!TIP]
> The keyboard shortcuts for axial movement are another good candidate for memorization - as one might imagine, moving things around is a very frequent activity in Blender.

For fun, let's **Extrude** a few more times, to create a sort of "L" shape. Twice in turn, select a single **Face** and then **Extrude** a short distance, deselecting after. It might be necessary to rotate the `Viewport` view in order to see the **Faces** on the opposite side of a **Mesh**. Note that if multiple faces are selected simultaneously, with no axial lock, the **Extrude** seems to travel in a strange direction, almost as if it's trying to move perpendicular to both **Faces** at once!

![A triptych of cropped screenshots of the Blender workspace, demonstrating using the Extrude tool multiple times in sequence](2/ExtrudeSequence.png)

This is an interesting and perhaps familiar shape - it looks a bit like the board part of a Factorio circuit. We haven't used the manual **Bevel** tool yet, so let's try that to finish it off. In `Edit Mode`, let's first select all the parts of the **Mesh** to be operated on. For now, let's just select everything with `Menu Bar` → `Select` → `All`, or the keyboard shortcut `[A]`. Then, with the desired operating area selected, find `Bevel` in the `Toolbar`, and click-and-drag the yellow gadget, or use the keyboard shortcut `[Control/Command]+[B]`, moving the cursor without clicking, and clicking to confirm.

![Two cropped, annotated screenshots of the Blender workspace, demonstrating how to use the Bevel tool](2/BevelExtrudedPlane.png)

> [!TIP]
> When using the **Bevel** tool, it's easy to accidentally over-commit. By holding the `[Shift]` key while using the tool, cursor movements will translate into more gradual on-screen movement, allowing for much finer control. This works with all the other tools discussed so far: **Scaling**, **Moving**, **Extruding**, and many more.

By now, you might be imagining all of the interesting shapes that can be made with these tools alone - the best way to get faster at using Blender is to practice, so feel free to take a break at any time and play around with whatever has been learned. Making a few small, simple manual models can also help with the memorization of commonly-used keybinds.

> [!NOTE]
> Certain transformations, such as **Scaling**, **Rotation**, and **Translation** (moving a thing), can also be performed in `Object Mode`, but there is some subtle nuance to how this works: Applying transformations in `Object Mode` affects the thing as an **Object**, whereas `Edit Mode` can affect the internals of a **Mesh** directly - meaning it is possible for an **Object** that is a **Mesh** to be treated as both. It can help to think of the `Object Mode` transformations as a second layer that is applied to everything done in `Edit Mode`; operations performed in `Object Mode` are cumulative with any operations performed in `Edit Mode`.
> 
> While it is possible to revert operations performed in `Object Mode`, in absence of `Undo` (such as by reloading a file), transformations manually applied in `Edit Mode` are more difficult to reverse. Knowing when to use `Object Mode` and when to use `Edit Mode` will arrive with experience, but in general, one will use `Edit Mode` if they want the operation to be permanent.

### Why Not Model Manually?
There's a few situations where making a **Mesh** manually can get a bit tricky. For instance, if one closes Blender and later returns to their manually-created beveled plate **Mesh**, what would be involved in changing the thickness of the plate? `Undo` isn't an option, so it would probabably involve manually **Selecting** and moving all of the desired **Faces**. And what about changing the size of the bevel, or the overall shape of the plate? It's possible, but it's not quite as easy to make these changes manually than it is from within a **Modifier** stack.

This isn't to say that one should never make **Meshes** manually or that one should always make **Meshes** dynamically; each approach is simply a strategy for accomplishing a goal, and different strategies may be better or worse in certain circumstances. There isn't a *wrong* way to modeling in Blender so long as the end result suits the purpose. Since the end result for Factorio is going to be an image, it doesn't really matter how one gets there. Homo Sapiens pride themselves on tool use, and in general one should be free use the tool that they like best. If working with **Modifiers** just bakes your noodle, then don't - save some noodle for working on the rest of your mod.

For every two strategies there is, of course, a third - and that is to use both at once.

## A Hybrid Approach to Modeling
It's entirely acceptable - and perhaps even desirable - to combine multiple methods when creating **Meshes**. Our metal plate is nice, but a little boring - there are already two square metal plates in the base game. Is it possible to use dynamic **Modifiers** on top of a simple, manually-tweaked **Mesh** to add character to our humble plate? Of course!

### Corrugated Plate
Corrugated metal sheets have an interesting look, and might make for an interesting item. It's possible to accomplish something like this procedurally (with a decent amount of setup), but let's use a hybrid approach and learn a new tool.

First, let's add a new plane **Mesh** to the **Scene**. As before, use `Menu Bar` → `Add` → `Mesh` → `Plane` or the keyboard shorcut `[Shift]+[A]`, then `Mesh` → `Plane`.

> [!WARNING]
> It's possible to accidentally add new **Meshes** to the same **Object** by adding the **Mesh** while still in `Edit Mode` when editing an existing **Object**. This isn't always a problem (and may even be intentional), but it can be undesirable. To ensure a new **Mesh** is added as a separate **Object**, switch to **Object** mode via the `Menu Bar` (or the keyboard shortcut `[Tab]`) before adding the new **Mesh**.
>
> If you've accidentally added a **Mesh** to an existing **Object** and can't `Undo`, this can be fixed by **Selecting** all the geometry you wish to separate in `Edit Mode`, and then navigating to `Menu Bar` → `Mesh` → `Separate` → `By Selection` or via the keyboard shortcut `[P]`.

With a new plane **Mesh** added, let's use the **Loop Cut And Slide** tool to subdivide this single plane into multiple connected rectangular segments. In `Edit` mode:

![A cropped, annotated screenshot of the Blender workspace, showcasing how to use the Loop Cut and Slide tool](2/LoopCut.png)

1. Select the `Loop Cut` tool from the `Toolbar`.
2. Hover the cursor over one of the edges of the plane **Mesh**, the a yellow cut will appear *perpendicular* to the nearby edge. Click to begin cutting, and if desired, click and drag to "slide" the locations of the cut along the plane.
3. In the dialogue box that appears in the bottom left of the `Main Viewport`, select the number of parallel cuts to add.

Alternatively, use the `[Command/Control]+[R]` keyboard shortcut, hovering the mouse near an edge *perpendicular* to the direction of the desired cuts. One can then use the scroll wheel (or same dialogue box) to change the number of cuts, clicking and dragging to "slide" the cuts, and then clicking *again* to finalize the cut.

Next, let's select half of the new **Edges** we just created to offset them along the Z axis to add the corrugation. Remaining in `Edit` mode, switch to `Edge Select` (via the `Menu Bar` or keyboard shortcut `[2]`), and then select alternating **Edges** by left-clicking the desired **Edges** while holding `[Shift]`. Finally, let's shift the selected **Edges** along the Z axis with the **Move** tool (via the `Toolbar` or the keyboard shortcut sequence `[G], [Z]`: press `[G]` to start moving, and `[Z]` to lock movement to the Z axis).

![A cropped duo of screenshots from the Blender workspace, showing how to create a zig-zag corrugated plane](2/BeginCorrugation.png)

This is a good start, but let's make the computer do the rest. I suggest experimenting with sequences of at least one **Bevel** and exactly one **Solidify** (more than one **Solidify** probably won't have any effect here, since once a plane has been thickened, there's no more work to do). Try different orders for the **Modifiers**, and don't forget to experiment with the parameters as well! I tried **Bevel** → **Solidify** → **Bevel** and received the result below:

![A cropped screenshot of the Blender workspace, showcasing a corrugated metal sheet made from a modifier stack](2/ExampleCorrugated.png)

### A Stack of Corrugated Plates
What's better than corrugated plates? A stack of corrugated plates, of course! Using only one additional **Modifier**, we can dynamically transform our existing corrugated plate model into a fancy stack of corrugated plates. This is a great way to create regularly-spaced duplicates of a **Mesh**.

The **Array Modifier** turns a single **Mesh** into an "array" of **Meshes**: find this **Modifier** in the same place as the others: `Add Modifier` → `Generate` → `Array`.

![A cropped and annotated screenshot of the Blender workspace, showcasing a corrugated metal sheet made from a modifier stack, showcasing the array modifier](2/CorrugatedArray.png)

The **Array Modifier** has some interesting parameters that bear further explanation. The `Count` parameter, of course, does as its name suggests - the count of resulting **Meshes** (including the original) will total this number, but what do the various `Offset` parameters do?

- The `Relative Offset` parameter group offsets each new clone of the **Mesh** relative to the outermost dimensions of the original, along the relevant axis. If the original **Mesh** is a 3m cube, then a `Relative Offset` of `(X:1, Y:0, Z:0)` will offset each new clone of the **Mesh** by 3m along the X axis (since the X dimension of the original mesh, a cube, is 3m).
- The `Constant Offset` parameter group simply offsets each clone by a fixed distance.
- The `Object Offset` parameter will offset each new clone according to the **Transforms** (position, rotation, scale) of a reference **Object**.

All three offset types can be mixed and matched to great effect, so let's do an experiment and add an `Object Offset` to our current corrugated plate stack.

First, we need a reference **Object**. It doesn't need to be a **Mesh** as one doesn't necessarily want it to show up in a render. In Blender, there is a special **Object** called an **Empty** which is perfectly suited to this task. An **Empty** is, as the name suggests, an **Object** that is devoid of **Mesh** data - it's essentially just a bare reference point in 3d space.

A new **Empty** can be added to the scene in `Object Mode` the same way as any other **Object**: either via `Menu Bar` → `Add` → `Empty`, or the keyboard shortcut `[Shift]+[A]` → `Empty`. The subtype of **Empty** does not matter, as this only affects how it appears in the `Viewport` - the choice is for aesthetics, not function.

> [!TIP]
> It can be helpful to give added **Objects** meaningful names in the `Scene Outliner` after they are added. Named **Objects** can be searched for in the `Scene Outliner`, and it helps prevent forgetting what each **Object** is for!

Once the new **Empty** is added to the **Active Scene** with our corrugated plate **Mesh**, let's add it as a reference to the **Array** modifier. With the corrugated plate **Object** selected, return to the properties of the **Array Modifier**. First, ensure that the `Object Offset` tickbox is selected (1), and then, click the `Object` field to open a searchable dropdown of all **Objects** available as a reference, selecting the aforementioned **Empty**. Since this dropdown is populated by **Object** name, the **Empty** will be easier to find if it is given a meaningful name in the `Scene Outliner`. There is also an `Eyedropper Tool` in this field to select a visible **Object** directly from the `Main Viewport` or in the `Scene Outliner`.

![An annotated cropped screenshot of the Blender workspace, focused on showcasing the Object Offset parameters of the Array modifier](2/ArrayModifier.png)

Now, let's return to `Object Mode` and select the added **Empty**. Watch what happens when the **Empty** is rotated using the **Rotate Tool** in `Object Mode`: Choose the `Rotate Tool` from the `Toolbar`, or press the keyboard shortcut `[R]`, optionally followed by an axis key (`[X]`, `[Y]`, `[Z]`) to lock the rotation. What's happening? Each clone produced by the **Array** modifier is being offset by the rotation applied to the **Empty**, as well as any other offsets provided previously.

![A cropped screenshot of the Blender workspace, showcasing how the Array modifier works using the Object Offset parameters](2/RotatedCorrugatedArray.png)

Very fancy! Consider returning to the previous modifiers and playing with the parameters to observe the result, or even manually modifiying the original mesh in some way.

### Minimal-Effort Beams
Is it possible to create an I-beam model using *only* the tools explained so far? One way might be to create multiple planes, arrange them into the appropriate shape, and then **Solidify** them. There is another way I'd like to demonstrate, but it requires a bit of outside-the-box thinking: What if we were to instead model the *cross-section* of the I-beam, and then lengthen it with **Solidify**?

![A cropped screenshot of the Blender workspace, showcasing a model that looks like an I-beam](2/IBeam.png)

<details>
<summary>Can you guess how it was made? <i>(Click for explanation)</i></summary>
<b>Here's how:</b>
<ol>
<li>Add a new plane <b>Mesh</b>.</li>
<li>Subdivide the <b>Mesh</b> into five sections with <b>Loop Cut</b>.</li>
<li>Scale the middle section only on the axis parallel to the cuts made in step 2, and other parts to taste (to create the cross-sectional "I" shape).</li>
<li>Add a <b>Solidify</b> modifier to turn the planar cross-section into a 3d beam.</li>
<li>Add a <b>Bevel</b> modifier to soften the edges of the beam.</li>
</ol>
And that's it!
</details>

---
In this chapter, we hopefully created some interesting plates, ingots, and beams. Unfortunately, if we render them, they're plain gray - it would probably be better if they had a metallic sheen. The next two chapters will introduce the explore **Materials**, which are used to make **Meshes** render as though they're made out of different substances.

> [!NOTE]
> If you'd like to download the Blender file I made for this chapter, [click here](2/C2-PlatesAndBeams.blend). Each of the relevant models is in a different **Scene** for tidiness, refer to [Chapter 1](Chapter-1#scenes) for instructions on how to switch scenes.