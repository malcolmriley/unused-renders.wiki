![A side-by-side comparison of a Blender render of a ribbed rubber tube with the wireframe of the curve model it was made from](Pipes/RubberTube.png)

A common visual motif in the Factorio oeuvre is ribbed tubing - for instance, take a close look at the [Nuclear Reactor](https://wiki.factorio.com/images/Nuclear_reactor_entity.png), [Rocket Silo](https://wiki.factorio.com/images/Rocket_silo_entity.png), or even the [Steam Turbine](https://wiki.factorio.com/images/Steam_turbine_entity.png). Among the three, there are at least three separate types of ribbed tubing depicted, and several other kinds of metal pipe. Adding these kinds of detail elements to one's **Meshes** is actually fairly straightforward to generate procedurally.

# Easy Procedural Pipes, Tubes, and Wires
Believe it or not, the above render on the left was generated from the **Mesh** on the right. Using one or two **Modifiers** and a little bit of procedural **Material** trickery, it is possible to dynamically generate complex pipes, tubes, and wires from easy-to-manipulate **Curves**.

## The Basis of Procedural Tubes: Curves
Blender offers a special type of **Object** called a **Curve**. A **Curve** is essentially a sequence of 3D points connected by lines. Depending on the type and properties of the **Curve**, the lines between these points can be straight or smoothly interpolated into, as the name suggests, a continuous **Curve**.

Modeling with **Curves** is very straightforward. There are several types of **Curve**, but the **Bézier/Poly Curve** is completely sufficient for our needs. To add a new **Bézier Curve** to the **Active Scene**, navigate to the `Menu Bar` (or use the keyboard shortcut `[Shift]+[A]`), then `Add` → `Curve` → `Bézier`.

### The Parts of a Curve
There are three parts to a **Bézier Curve**:

![An annotated screenshot of the Blender workspace demonstrating the default Bézier curve](Pipes/DefaultCurve.png)

1. **Control Points**: These are special **Vertices**, points in 3d space.
2. **Segment**: A continuously-interpolated line between two **Control Points** of a **Curve**, and may be straight or curved.
3. **Handle**: A sort of "control" point, for manipulating the curvature of the adjacent **Segments**.

When **Selected**, the **Control Points** and **Handles** may be **Moved**, **Rotated** and **Scaled** in 3D space just as with any other **Vertex**. In addition, **Selected Control Points** can be converted to a particular mode by right-clicking on them and navigating to `Set Handle Type`, or by pressing the keyboard shortcut `[V]`:
- **Automatic**: The **Handles** of the **Control Point** are configured automatically in order to smooth the **Curve** as much as possible.
- **Vector**: The **Handles** of the **Control Point** will each point directly at the neighboring **Control Point**, producing a straighter **Segment** and sharp corner.
- **Aligned**: The **Handles** and **Control Point** will all be constrained to a straight line; moving one **Handle** will manipulate the other.
- **Free**: The **Handles** of the **Control Point** can be manipulated fully independently.

> [!IMPORTANT]
> Attempting to move a **Handle** after setting the `Spline Type` to `Automatic` or `Vector` will reset that **Control Point** to **Free** mode. **Control Points** in `Aligned` mode are unaffected by this behavior. To retain a previously-set mode, refrain from interacting with the **Handles** of the **Control Point** - though moving the **Control Point** itself is fine.

### Types of Spline
When **Selected**, the **Spline** mode of the **Curve** itself can be converted between multiple modes by right-clicking and then navigating to `Set Spline Type`:
- **Bézier Spline**: The **Curve** as is familiar so far, with **Handles** controlling how **Segments** interpolate between the **Control Points**.
- **Poly Spline**: A **Curve** without **Handles**, the **Segments** of these **Curves** will form perfectly straight lines between the **Control Points**.
- **NURBS**: Short for "Non-Uniform Rational B-Splines", which is a different paradigm for creating exact representations continuous lines and is not covered by this tutorial.

Whether to use **Bézier** mode or **Poly** mode depends on the desired outcome: For "flexible" tubes such as the rubber tube depicted above, **Bézier** mode is a good choice, whereas for "non-flexible" tubes such as metal pipes, **Poly** mode is likely the best choice. Hopefully the practical examples in [the next section](#generating-tubes-from-curves) will clarify some of the nuance in this choice.

> [!WARNING]
> Converting **Spline** type on an existing **Curve** is a potentially destructive operation - using `Set Spline Type` will convert the entire **Curve** to that type, and Blender will not attempt to keep the contours of converted **Curves** similar.
> 
> To create a **Curve** with some straight and some curved **Segments**, instead use one or more `Handle Type` modes on a **Bézier Curve**.

### Modeling Curves
To add extra **Control Points**, one can **Extrude** one or more existing **Control Points**, and removing **Control Points** works the same as **Deleting** a **Vertex**, except that Blender will always try to keep **Curve** continuous: **Deleting** a **Control Point** from the *middle* of a **Curve** will not, for instance, break the **Curve** into two separate **Curves**, but instead functions similarly to `Dissolve`.

In addition to all the properties of **Vertices**, the **Control Points** of **Curves** have two other:
- `Radius`, which, as the name suggests, is a parameter designed to represent added radius to **Meshes** generated from the **Curve**
- `Tilt`, which represents the rotation applied along the **Curve** at that **Control Point**
Both of these properties can be manipulated by right-clicking on a **Control Point**, or by the keyboard shortcuts `[Shift]+[S]` for altering `Radius` (like the **Scale** tool), or `[Command/Control]+[T]` for altering `Tilt`.

> [!NOTE]
> Changes to `Radius` or `Tilt` will not have any obvious affect when applied to a bare **Curve**. These changes become more noticable when the **Curve** is transformed into a **Mesh** using the methods in the upcoming sections.

Beyond these differences, however, editing **Curves** is not much different than editing any other kind of simple **Mesh**. Before proceeding, it may be a good idea to take a moment to play with the various **Curve** types and **Control Point** modes to get a hands-on sense for how they work.

## Generating Tubes from Curves
Once a **Curve** has been created, it can easily be transformed into a 3D tube mesh. Depending on the desired result, different techniques can be used.

### Simple Tubes using Curve Bevel
Turning a **Curve** into a simple tube can be accomplished without any additional **Modifiers**. After **Selecting** a **Curve**, in the `Properties Panel`, locate the `Data Object Properties` tab (1) - the icon resembles a bent line between two open boxes. Then, in this tab, locate the `Geometry` sub-menu (2), and the `Bevel` sub-menu within that (3).

![An annotated, cropped screenshot of the Blender workspace demonstrating how to access the curve bevel submenu of a curve's data object properties](Pipes/CurveBevel.png)

The default `Bevel` mode is `Round`. By simply changing the `Depth` parameter to a non-zero value, the **Curve** will be dynamically expanded into a tube shape with a circular cross-section (hence the name of the mode). The other modes - `Object` and `Profile` offer different functionality. In `Object` mode, one can supply a reference **Curve** that will form the cross-section of the resulting tube. Any **Curve Object** can be supplied to the `Object` field. In `Profile` mode, one can draw one-quarter of the cross-section of the resulting tube in a small editor.

![An annotated, cropped screenshot of the Blender workspace demonstrating each of the bevel modes for curves](Pipes/BevelModes.png)

### Array Modifier and Follow Curve Deformation
The most conventional way to create tubing with complex cross-sections is through a combination of **Modifiers**: a specially-configured `Array` **Modifier**, and a `Curve Deform` **Modifier**. In this technique, a single segment of the *complete* tube is modeled, and then duplicated and deformed with **Modifiers** to conform to a target **Curve**.

> [!TIP]
> If all that is needed is simple ribbing on a tube with circular cross-section, then it is not necessary to use this method - this result can be accomplished more easily [using **Displacement** in a **Material**](#easy-ribbing-with-materials).

First, create the **Mesh** that will form a single segment of the completed tube. In the following example, a simple **Mesh** has been duplicated and reshaped using `Mirror` and `Bevel` **Modifiers**.

![A cropped screenshot of the Blender workspace demonstrating an example mesh which will be used as one segment in a generated tube mesh](Pipes/ArrayTubeSegment.png)

Next, add an `Array` **Modifier** and `Curve` **Modifier** (found in `Add Modifier` → `Deform` → `Curve`). In the `Array` **Modifier**, set the `Fit Type` to `Follow Curve`, and set the `Curve` parameter to the desired **Curve Object**. Also, in the `Curve Deform` **Modifier**, set the `Curve Object` parameter to the desired **Curve Object**. The `Curve Deform` **Modifier** will not be applied in `Edit Mode`, so switch to `Object Mode` via the `Menu Bar` or the keyboard shortcut `[Tab]` to view the result.

Depending on how the segment **Mesh** is laid out and without further configuration, the result of this operation may look wrong:

![A cropped screenshot of the Blender workspace demonstrating an incorrectly-configured tube mesh generated via Array and Curve Deform modifiers](Pipes/WrongArrayTube.png)

This is because the `Array` **Modifier** `Offset`, the `Curve Deform`, and the construction of the segment **Mesh** itself all have to be in co-operation. Since the `Array` and `Curve Deform` **Modifiers** are performed along a particular axis, then the segment **Mesh** should be constructed to properly align. In the case of the example above, the tube aligns with the Z axis (consider how the "open" ends of the tube align). Therefore, in this case, the `Offset` and `Curve Deform` should also align with the Z axis.

This is straightforward enough to correct in the `Curve Deform` **Modifier** (by simply setting the `Deform Axis` parameter), but what about the `Array` **Modifier**? It may not be immediately apparent, but the solution is found in the `Offset` parameter. Each `Offset` parameter instructs the modifier to displace the arrayed clones of the original mesh by some number of "units" away from the previous. With a `Constant Offset`, the units are in "meters", but this isn't what we want. We want each new segment to be flush against the previous, and for this purpose Blender provides the `Relative Offset` - in this case, the "units" of the displacement are the measurements of the original **Mesh**.

Thus, to generate a column of the original **Mesh**, perfectly stacked along the Z axis with no space between (which is what we want), the `Relative Offset` (1) should be set to `[X: 0, Y: 0, Z: 1]` - in other words, "Please displace each new copy of this **Mesh** by one times how tall it is." Finally, ensuring that the `Curve Deform` type is set to `Z` (2) will complete the procedure.

![A cropped, annotated screenshot of the Blender workspace demonstrating a corrected tube mesh generated via Array and Curve Deform modifiers](Pipes/FixedArrayTube.png)

> [!IMPORTANT]
> The settings to use for the `Array` and `Curve Deform` **Modifiers** will depend on how the segment **Mesh** is constructed; the above example demonstrates the case of a segment mesh aligned to the Z axis. One must imagine which axial direction their specific segment **Mesh** should be continued along, and then set the parameters accordingly.

### Complex Pipes with Geometry Nodes
It is also possible to generate complex pipe-like **Meshes** from **Curves** using the **Geometry Node** system. This will not be an in-depth tutorial of **Geometry Nodes**, but rather a summary of those most useful to this purpose. Additionally, a working example is provided in the Blender file download at the bottom of the page.

- `Curve To Mesh`: Generates the actual **Mesh** geometry from two incoming **Curves**: The **Curve** to follow, and the `Profile` **Curve** which will form the cross-section of the generated **Mesh**. This **Geometry Node** is essentially necessary to the technique.
- `Fillet Curve`: Turns existing **Control Points** into a fixed quantity of **Control Points** from an incoming **Curve**, smoothing them out into a fixed radius. This **Geometry Node** is very useful for automatically softening corners of **Poly Spline Curves**.
- `Mesh to Curve`: Almost the reverse operation of `Curve to Mesh`, it is used to generate a **Curve** from an incoming **Mesh**. This is useful for generating a `Profile` **Curve** for use in a subsequent `Curve to Mesh` operation. As an alternative, any **Curve Primitive Operation** can be used for the profile, such as `Curve Circle`.
- `Set Material` or `Set Material Index`: Sets the **Material** of the incoming **Geometry** (e.g. a **Mesh**) to either a specific **Material**, or the index of a **Material** assigned to the **Object**. This is useful for setting the **Material** of **Meshes** generated by **Geometry Nodes**.
- `Curve to Points`: Generates a collection of **Points** by sampling fixed intervals along an incoming **Curve**, providing `Tangent`, `Normal` and `Rotation` outputs for each of those **Points**. This is useful for adding decorators that rotate to follow **Curve**, such as with `Instance On Points`.

A small number of examples follow: *(These examples are provided for download in the Blender file at the bottom of the page.)*

![An example of a Blender Geometry Node setup demonstrating creating a circle-cross-section pipe Mesh from a Poly Spline Curve](Pipes/GeometryNodes1.png)

![An example of a Blender Geometry Node setup demonstrating a complex cross-section pipe Mesh from a Poly Spline Curve](Pipes/GeometryNodes2.png)

![An example of a Blender Geometry Node setup demonstrating adding regularly-spaced decorations to a Pipe](Pipes/GeometryNodes3.png)

## Easy Ribbing with Materials

> [!NOTE]
> This technique will not always work correctly when using **Meshes** generated with **Geometry Nodes** - this has to do with the way that **Geometry Nodes** map textures onto the surface of the **Mesh** (a process known as **UV Mapping**). The mapping needs to progress continuously along the length of the generated tube for the **Wave Texture** to function correctly. Recreating this with **Geometry Nodes** is not straightforward.
>
> A tube **Mesh** generated with either the `Curve Bevel` or `Array`+`Curve Deform` methods should work automatically.

### Displacement
**Displacement** is a special functionality of **Materials** that can deform the surface of a **Mesh** *during the render process*; that is, the actual geometry of the **Mesh** will be modified. The effect of these transformations can be previewed by setting the `Viewport Shading Mode` to `Render Preview`, but as **Displacement** happens during the render step it generally cannot be controlled except by the **Material** itself.

> [!WARNING]
> **Displacement** is only available in the **Cycles Rendering Engine**, it is not available in **Workbench** or **EEVEE**.
>
> **EEVEE** supports pseudo-**Displacement** via **Bump-Mapping**, but will not physically deform the **Mesh** during the render - which is required for this technique to work.

Since **Displacement** works by modifying **Normals** and/or relocating parts of the **Mesh** (specifically, **Vertices**), it is important that the **Mesh** have sufficient geometry *before* rendering; otherwise the operation performed will be of very low quality. This can easily be done by adding a `Subdivision Surface` modifier.

Finally, as **Displacement** is somewhat resource-intensive, it must be enabled for *each* affected **Material** before it will function: With the relevant **Object** being **Selected**, go to the `Properties Panel`, then in the `Materials Tab` find `Settings` → `Surface` → `Displacement`, and enable it by choosing either `Displacement Only` or `Displacement And Bump`.

![An annotated, cropped screenshot of the Blender workspace demonstrating how to activate Displacement on a material](Pipes/ActivateDisplacement.png)

> [!NOTE]
> If the **Material** has surface-deforming features smaller than the **Faces** of a **Mesh** (such as provided by a **Normal Map** or **Bump** node), then it is a good idea to use `Displacement And Bump`. Otherwise, `Displacement Only` is sufficient.

### Using Wave Textures
A **Wave Texture Node** can be used in the **Material Shader Graph** to automatically generate a repeating texture. In this context, it can be used to generate a ribbing effect when combined with a **Color Ramp** and/or **Displacement Node**.

![A cropped screenshot of the Blender workspace demonstrating a shader node group with Wave Texture and Displacement](Pipes/WaveTextureNodes.png)

As can be seen, the **Wave Texture** can be used to drive both a **Color Ramp** and **Displacement**, but more sophisticated setups involving other **Shader** parameters are also possible. In addition, there are three types of **Wave Texture** available, each with different characteristics: `Triangle` (1), `Saw` (2), and `Sine` (3). The names of the types correspond to the character of the waveform that the **Wave Texture** generates; put another way, when used for **Displacement** it defines the profile of the ribbing. The effect of these three modes on the **Material Shader Graph** depicted previously is demonstrated in the render below:

![An annotated render, demonstrating the effect of each Wave Texture type on otherwise-identical meshes](Pipes/WaveTextureRender.png)

## Deciding Which Method to Use
There is no singular "best" approach to generating tube **Meshes**, each has benefits and drawbacks.

<table>
	<tr>
		<th>Type</th>
		<th>Benefits</th>
		<th>Drawbacks</th>
	</tr>
	<tr>
		<td><b>Curve Bevel</b></td>
		<td>
			<ul>
				<li>Very easy to use</li>
				<li>Does not require any additional "control" <b>Objects</b> (such as for designing the tube cross-section)</li>
				<li>Built-in to <b>Curve</b> functionality, does not require any additional setup</li>
				<li>Automatically generated UVs, can be easily combined with <b>Material Displacement</b></li>
			</ul>
		</td>
		<td>
			<ul>
				<li>Limited control over <b>Curve</b> corners, possibly requiring manual deformation</li>
				<li>Cannot create "segmented" tube <b>Meshes</b>, the cross-section will be always be of uniform shape</li>
				<li>Cannot be easily combined with <b>Geometry Nodes</b> due to the dynamic <b>Mesh</b> being generated before <b>Geometry Nodes</b> are processed </li>
			</ul>
		</td>
	</tr>
	<tr>
		<td><b>Array Curve</b></td>
		<td>
			<ul>
				<li>Allows very specific and sophisticated tube segment shapes</li>
				<li>Can use <b>Geometry Nodes</b> and <b>Modifiers</b> on both the <b>Curve</b> and segment <b>Mesh</b></li>
			</ul>
		</td>
		<td>
			<ul>
				<li>Potentially sensitive to kinks and sharp corners in the deformation <b>Curve</b>, complicating use of <b>Poly Curves</b></li>
				<li>Requires more specific setup and configuration than other approaches</li>
				<li>Generated UVs are based on the original segment <b>Mesh</b>, which may or may not be useable for ribbing via <b>Material Displacement</b></li>
			</ul>
		</td>
	</tr>
	<tr>
		<td><b>Geometry Nodes</b></td>
		<td>
			<ul>
				<li>Greatest level of control, very powerful</li>
				<li>Once configured, can be used repeatedly, and anywhere <b>Modifiers</b> can</li>
			</ul>
		</td>
		<td>
			<ul>
				<li>Control over UV generation is not straightforward, thus may be difficult to combine with <b>Material Displacement</b> for ribbing</li>
				<li>Truly all-in-one, genericized <b>Geometry Node</b> setups are difficult to achieve, may require bespoke solutions for specific cases</li>
			</ul>
		</td>
	</tr>
</table>

---
If you'd like to download the Blender file used to make the models above (including bonus ribbed rubber tube **Material** and **Geometry Node** setups), [click here](Pipes/Appendix-Pipes.blend).