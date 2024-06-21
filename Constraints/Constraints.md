![A screenshot of the Blender workspace depicting a camera with tracking constraints applied.](Constraints/Constraints.png)

Attempting to manually position the **Camera** using the **Move** and **Rotate** tools is fiddly at best, and tedious at worst. Using **Constraints** to aim the **Camera** at a target **Object** alleviates most of the effort.

# Using Constraints for Precise Camera Aiming
In order to actually capture a **Mesh** in a render, a **Camera** must be aimed at it. Manually manipulating a **Camera** to aim at a specific point can be a bit fiddly. In trying to capture the correct viewing angle of the subject matter (so as to not look strange in-game), one must resort to alternating between moving the **Camera**, target **Object**, and then rotating either or both to try and re-center the subject matter within the **Camera** view.

It would be nice if we could keep the target **Object** centered within the **Camera** view (as this is more convenient for post-render image editing). This can be accomplished by using **Constraints** on the **Active Scene Camera**.

## Constraints
A **Constraint** is like a **Modifier** that applies to the rotation and position of an **Object** rather than its **Mesh** data. They are a convenient way to dynamically control the basic transformations of an **Object** (position, rotation, scale) so that it is no longer necessary to manually do so.

One or more **Constraints** may be added to an individual **Object**, and each **Constraint** added will be applied atop the last in a sequence, much like **Modifiers**.

### Adding Constraints
As a **Constraint** is added to a specific, individual **Object**, the target **Object** must first be **Selected** via the `Viewport` or `Scene Outliner`. With the desired **Object** being **Selected**, navigate to the `Properties Panel` in the lower left, then click on the `Constraints` tab (1) - the icon looks like a belt drive apparatus. Next, click `Add Object Constraint` (2).

![A cropped, annotated screenshot of the Blender workspace, demonstrating how to add a new constraint to a selected Object](Constraints/AddConstraint.png)

The functions of the **Constraints** are mostly self-explanatory: `Copy Rotation`, for instance, copies the rotation **Transform** from a source **Object** to another so that rotating the source **Object** will automatically rotate the **Object** holding that `Copy Rotation` **Constraint**.

### Using Damped Track for Camera Aiming
There is a family of **Constraints** generally useful for **Camera** aiming, and that is the `Tracking` family. We will be using one in particular - `Damped Track`. This **Constraint** will coerce an **Object** into "tracking" (or "aiming at") a target **Object**. The target **Object** can be anything, but for ease of use, let's use an **Empty**.

First, add a new **Empty** to the **Active Scene** via either the `Menu Bar` → `Add` → `Empty` or the keyboard shortcut `[Shift]+[A]` → `Add` → `Empty`. It does not matter what kind of **Empty** is used here, the difference is `Viewport` aesthetics since **Empties** do not by default appear in renders.

> [!TIP]
> It is optional - but helpful - to give added **Objects** a meaningful name in the `Scene Outliner`.

Next, it is time to add the **Constraint** to the intended **Camera**. After **Selecting** the intended **Camera**, add a `Damped Track` **Constraint** (1). Then, in the parameters of the added **Constraint**, ensure that the `Target` is set to the added **Empty** (2) and the `Track Axis` is set to `-Z` (3).

![A cropped, annotated duo of screenshots from Blender, demonstrating how to add and configure a Damped Track constraint to a Camera](Constraints/DampedTrack.png)

Now, when the target **Empty** or the **Camera** itself is repositioned, the **Camera** will automatically rotate to look towards the target **Empty** - no more manually **Rotating** the **Camera**! This is very helpful when trying to get just the right angle when rendering item sprites, as one can now simply **Move** the **Camera** to get different angles and automatically keep the subject matter (or, at least, the position of the **Empty** target) perfectly in the center of the frame.

### Using Camera View
It can also be helpful during **Scene** composition to tweak **Camera** parameters while viewing a preview of what the **Camera** will see. Either click the `Toggle Camera View` icon in the top-right of the 
`Viewport` (1), or press the keyboard shortcut `[Numpad 0]`. It is recommended to use this view while modifying settings such as `Orthographic Scale` (2) or the position of the **Camera** as it is easier to see and judge the effect of such adjustments on the appearance of the final render in real-time.

![A screenshot of the Blender workspace, demonstrating how to use Camera View mode to adjust settings such as Orthographic Scale](Constraints/CameraView.png)

In this view, it's easy to see that the above **Mesh** - or the **Camera** target - should be moved slightly to the right in order to keep the render visually centered.

> [!TIP]
> `Orthographic Scale` is analagous to **Camera** "zoom" for perspective **Cameras**, with lower values looking like "zooming in" and larger values looking like "zooming out".

---
If you'd like to experiment with a Blender file that has the above constraints pre-configured (as well as a bonus Coal Coke **Mesh** and **Material**), [click here](Constraints/Appendix-Constraints.blend).