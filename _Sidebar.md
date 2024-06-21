# Table of Contents

**Introductory Series**
1. [Blender Basics](Chapter-1)<br>How to use Blender
2. [Plates and Beams](Chapter-2)<br>Dynamic and manual **Mesh**-making
3. [Gears](Chapter-3)<br>Blender **Add-Ons**, simple **Materials**, and environments
4. [Corroded Metal Things](Chapter-4)<br>Using **Shader Nodes** for procedural materials
5. [Gravel Pile](WIP)<br>How to use **Geometry Nodes** to procedurally generate **Meshes**, including automatic item variants

**Miscellaneous Techniques**
- [Saving a Startup File to Save Time](StartupFile)<br>Using pre-configured **Startup Files** to save time
- [Collection Instances for Convenience](Instancing)<br>Using **Collection Instances** for easy positioning in renders
- [Constraints for Precise Camera Aiming](Constraints)<br>Applying **Constraints** to make **Camera** aiming easier
- [Making Molecules - The Easy Way](Molecules)<br>Create 3d molecular **Meshes** of nearly any substance imaginable, almost without effort
- [Easy Pipes and Tubes](Pipes)<br>Use **Curves** to automatically generate stylish pipes, wires, and tube items or entity decorations
- [Rendering from the Command Line](CommandLineRendering)<br>Useful command-line arguments for background or automatic rendering

**Blender-External Techniques**
- [Automatically Processing Renders with ImageMagick](ImageMagick)<br>Using command-line tools to automatically process renders
- [PNG Optimization](PNGOptimization)<br>Automatically optimizing PNGs for reduced file sizes

**WIP Articles**
- [Automatic Decoration: Rivets, Bolts and Fasteners](WIP)<br>
A common visual motif is the ever-presence of rivets, bolts, and fasteners on the surface of metal objects. From the humble [Assembling Machine](https://wiki.factorio.com/images/Assembling_machine_1_entity.png) to the exotic [Spidertron](https://wiki.factorio.com/images/Spidertron_entity.png), Factorio machines are a beautiful mess of crudely-fastened metal plates. Manually placing such **Objects** on the surface of **Meshes** is too much work, but Blender offers several semi-automated solutions.
- [Creating Compelling Crystals](CompellingCrystals)<br>
There isn't much precedent for effects like this in the base game, but even a relatively simple **Material** can create compelling images. Even seemingly complex features such as realistic refraction and chromatic aberration are relatively simple to accomplish.
- [Adding Details to Transparent Objects](InteriorDetails)<br>
No material in real-life is perfectly uniform. Therefore, adding imperfections to the interior of a transparent **Object** can add realism and visual interest to a render. Whether adding bubbles to a gel or fluid, or adding mineral inclusions to a crystal, this simple method can help.
- [Using Shader Nodes to Rotate an Environment Texture](WIP)<br>
**HDRIs** add realism and character to the lighting of a **Scene**, but rarely do the light features of these images arrive from the needed direction. Fortunately, there is an easy way to "rotate" the appearance of an **HDRI** without having to reorganize each and every **Object** in the **Scene**.
- [Looping Animations of Procedural Textures - Without Trigonometry](WIP)<br>
Creating *looping* animations of animated procedural textures is fraught with peril - and trigonometry. There is an easier, more flexible, and more comprehensible method; what's more, it doesn't involve using a single trigonometric function. It can be used with 2D or 3D textures - you too can create *looping* animations of roiling volumetric clouds.
- [Easy Procedural Ores - Including Ground Transitions](Ores)<br>
Many Factorio mods seek to add ores to the game - It may be easier than you think to create your own without having to resort to recoloring base-game assets.
- [Holdouts, Shadow Catchers, and Glow Textures](AlternativeRendering)<br>
When making a Factorio mod, sometimes it's necessary to capture only the shadow cast by an **Object**, only the light or "bloom" that it emits, or only everything except the **Object** itself. Blender makes alternative rendering techniques very straightforward.