![A screenshot of the Blender workspace demonstrating an instanced collection resembling a heavy-duty electrical device](Instancing/Transformer.png)

The act of making **Meshes** and the act of positioning them in a **Scene** have different considerations; convenience in one usually comes at the expense of convenience in the other. With **Collection Instances**, it's possible to have both.

# Using Collection Instances
When making **Meshes**, it's most convenient to have many small individual **Meshes**, and leave them at the 3D origin (coordinates [0, 0, 0]) - and to keep them as aligned to the axes as possible. When positioning **Objects** inside a **Scene**, it's convenient to keep all the little pieces together, **Moving** and **Scaling** them as coherent units. At first glance, these two concerns seem at odds.

It's tempting to try and manipulate **Meshes** into a single **Object** so that they are more convenient to scale and position in preparation for a render. Manipulating a single **Object** is more convenient than trying to wrangle several, and this is usually done by joining **Meshes** together or by trying to **Select** everything at once to **Move** or **Scale** it. However, both of these approaches impede the modeling convenience of keeping individual **Meshes** as separate and as axis-aligned as possible. The solution to the above problem is so easy that it scarcely bears explanation: **Collection Instances**. 

## Collection Instances
Using **Collection Instances** affords both modeling and positioning convenience without compromising the convenience of either. A **Collection Instance** is, essentially, a "read-only" clone of a **Collection** found elsewhere. The benefit of **Collection Instances** in our case is that they can be freely transformed (**Moved**, **Rotated**, or **Scaled**) *without* affecting the **Objects** in the original **Collection**.

### Creating Collections
Before using **Collection Instances**, one must first create an appropriate **Collection**. In the `Scene Outliner`, click the `New Collection` icon in the top left (1) - it resembles a lidded box. If desired, one can give the new **Collection** a name by double-clicking on it in the `Scene Outliner`, or a color tag by right-clicking on it. Then, drag and drop all desired **Objects** into the newly-created **Collection**.

Naturally, one might have multiple **Collections** in the same **Scene**, but it isn't always desirable to see all of them at once. **Collections** as a whole can be hidden from the `Viewport` or render by clicking on the appropriate icons to the left of the **Collection** name in the `Scene Outliner` (3).

![A cropped, annotated screenshot of the Blender workspace, demonstrating how to create a new Collection and add Objects to it.](Instancing/MakeCollection.png)

> [!TIP]
> Two of these three visibility toggles apply to all **Objects**:
> - The `Hide in Viewport` toggle (shaped like an eye) controls whether the **Object** (or **Collection**) is visible in the `Viewport`, but does not affect whether it appears in a render.
> - The `Disable in Renders` toggle (shaped like a camera) controls whether the **Object** (or **Collection**) appears in a render, but does not affect whether it appears in a `Viewport`.
>
> There is a third visibility toggle exclusive to **Collections**:
> - The `Exclude from View Layer` toggle (shaped like a checkbox) hides the entire **Collection** from the active **View Layer**. **View Layers** are a sophisticated system used for post-render compositing. In the absence of any further configuration, this checkbox can be used as a quick "hide everything" button.

### Creating Instances
With a suitable **Collection** created, one can create any number of **Collection Instances** from it. In the `Viewport`, simply navigate to the `Menu Bar` → `Add` → `Collection Instance` or use the keyboard shortcut `[Shift]+[A]` → `Add` → `Collection Instance`. A small, searchable menu will appear which prompts for the name of **Collection** to clone as a new **Instance**.

And that's it!

> [!IMPORTANT]
> As mentioned in the introduction, **Collection Instances** can be **Moved**, **Scaled**, and **Rotated** freely, without affecting any of the **Objects** in the original **Collection**. This makes them ideal for laying out **Objects** in a **Scene**, but there are a few caveats to their use:
> 
> - **Instances** are not "real" **Objects** and so things **Geometry Modifiers** cannot be applied to them - instead, **Geometry Modifiers** must instead be applied to the original **Objects** inside the **Collection**. **Constraints** *can* be applied to **Instances**, however.
> - **Collection Instances** ignore *all* visibility toggles of **Collections** and **Objects** nested inside the original **Collection** - If it's in the **Collection** *at all*, it will appear in the **Collection Instance**; it is the **Collection Instance** *as a whole* that has its own visibility toggles.
> - **Cameras** inside **Collection Instances** do not function - as far as I am aware - so this strategy cannot be used to easily duplicate a "render gear only" **Scene**. As an alternative **Linking** works just as expected.

---
If you'd like to download the Blender file used to make the demonstration scene above (including bonus Transformer **Mesh** and associated **Materials**), [click here](Molecules/Appendix-Instancing.blend).