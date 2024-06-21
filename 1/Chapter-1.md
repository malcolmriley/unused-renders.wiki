*Let's render the default cube!*

# Blender Basics
Blender is a remarkably sophisticated piece of software, to the point that it can be intimidating on first glance. In this chapter, I will explain some basics about navigating through Blender, as well as some basic setup that helps when making Factorio mods.

> [!IMPORTANT]
> This series was written based on the most current version of Blender, version 4.1. Blender is entirely free, and you can download it from their website [here](https://www.blender.org).

**In this chapter, I will explain:**
- Basic navigation inside Blender
- **Objects**, **Collections**, **Instances**, and **Scenes**
- Setting render parameters

> [!NOTE]
> The following few sections assume no prior experience with Blender. If you have prior experience, or are simply eager to get started, it is probably safe to [skip these sections](#rendering-for-factorio), returning later if something doesn't make sense.

## Navigating Blender
When you first launch Blender, you'll be greeted by a splash screen superimposed over the main window. It will look something like this:

![A manipulated cropped screenshot of the Blender welcome splash, depicting the Factorio automobile and launch options](1/Splash.png)

> [!WARNING]
> Blender is absolutely rife with keybinds, to the extent that nearly every key on the keyboard activates some-feature-or-other. If this is your first time using Blender, I recommend refraining from too much keyboard activity outside of the keybinds presented.
>
> Blender is a little *too* easy to use in some cases: press the wrong sequence of keys and suddenly there's a model of a monkey head on the screen.

To proceed, click `General`. The other options will lead to **Workspaces** specialized to their namesake purpose. The general-purpose 3D **Workspace** is called the `Layout` **Workspace**, and it should look something like this:

![A screenshot of the Blender main workspace](1/MainWindow.png)

### The Layout Workspace
There's only 6 general areas of the screen that require attention at this point:

![An annotated screenshot of the Blender main workspace](1/Legend.png)

1. **Main Viewport**: This is the general modeling workspace. A simple-shaded preview of your model will be displayed here. By default, Blender helpfully provides a default Cube mesh.
2. **Menu Bar**: This area has drop-down menus for application control, **Workspaces**, and modes. Pay special attention to the tabs at the top, and notice how the `Layout` tab is selected by default. Over the course of this series, we will visit three of them: the `Layout` **Workspace**, the `Shading` **Workspace**, and the `Geometry Nodes` **Workspace**. Future chapters will request that the reader switch to a particular **Workspace**, and one can do so by clicking on the appropriate tab.
3. **Tool Bar**: This area hosts a palette of tools for manipulating 3D objects. This palette will host more, less, or different tools available depending on what mode the user is in.
4. **Scene Outliner**: This area displays a list of **Objects** and **Collections** in the current scene. These concepts will be further explained in [an upcoming section](#scenes-and-all-the-stuff-inside-them).
5. **Properties Panel**: This region hosts a number of sub-menus for manipulating the properties of **Objects**. Future chapters will refer to various menus within the **Properties Panel** (abbreviated as `Properties`), these sub-menus are identified by the colored icons on the left, or by holding the cursor over them until a named tooltip appears.
6. **Animation Timeline**: This is the animation timeline; it is used for navigating through time (instead of space!).

The `Layout` **Workspace** is a good starting point for 3D modeling. Just about everything can be done from this **Workspace**, but if you don't need to use the `Animation Timeline`, then there is a similar default **Workspace** called `Modeling` (next to `Layout` in the `Menu Bar`) which functions exactly the same, minus the `Animation Timeline`. This guide will refer to the `Layout` **Workspace** for simplicity, but you can also use the `Modeling` **Workspace** to save on screen space.

> [!TIP]
> Blender is incredibly customizable, so it's entirely possible to completely change the appearance of these **Workspaces**; ordering, positioning, everything. This series assumes that the reader is using the default **Workspace** scheme, and that if the user chooses to reorganize these **Workspaces** that they will be able to adapt the instructions of this guide to their custom scheme.

## Your First Render
That's enough for now, let's perform the "Hello World" of Blender - rendering the default cube. To do this, either navigate to `Menu Bar` → `Render` → `Render Image` or press the `[F12]` key. A pop-up window will display, tracking the progress of the render and displaying the result when completed.

![A majestic and inspiring screenshot of a render of Blender's unsung and eternally sacrificed hero: the default cube](1/DefaultCube.png)

Majestic! Inspiring! Blender has just used the **Camera** and **Light** in the **Active Scene** to capture a render of the only **Object** present, the oft-discarded default cube **Mesh**. It's possible you'd like to keep this render as a souveneir, to admire in spare time, or perhaps to return to at the conclusion of this tutorial in order to revel in your accomplished progress. To do so, click the `Image` menu at the top of the render window, then click `Save` or `Save As`.

> [!WARNING]
> When rendering in the editor, Blender does not by default save the results of new renders. The user must manually save the renders they wish to keep.

In the unlikely case that an image of a grey cube on a gray backdrop is the result you were seeking, you may rejoice and conclude the tutorial here. Otherwise, I invite you to continue - but first, there is some vocabulary and technical info that must be shared because it will be used throughout the rest of the series.

## Scenes and All the Stuff Inside Them

A **Scene** is, effectively, a little diorama that the user builds. **Scenes** do not need to be used for rendering directly, they can also be used to organize work. A Blender file can contain one or more **Scenes**, and the **Scene** that the user is currently working on is referred to as the **Active Scene**.

**Scenes** may contain **Objects** or **Collections**.

### Scenes
The `Scene Outliner` contains four areas of interest:

![An annotated cropped screenshot of the Blender Scene Outliner](1/SceneOutline.png)

1. **Scene Browser**: This small dropdown displays a list of scenes in the current Blender file.
2. **Active Scene**: This is the name of the current **Active Scene**. Click this field to rename it.
3. **New Scene Button**: This button will create a new **Scene**, optionally copying the current **Active Scene**, its settings, or **Linking** the content in it.
4. **New Collection Button**: This button will create a new **Collection** within the **Active Scene**.

### Objects
An **Object** is simply a thing that can be put into a **Scene**. A **Light** is an **Object**, as is a **Mesh** and **Camera**. In general you will need all three of these things in order to perform a render: A **Camera** to capture the **Scene**, some kind of **Light** (or source of light) to illuminate the **Scene**, and the thing you want to render (which may or may not be a **Mesh**). This may seem more intuitive if you consider Blender to be like a virtual studio, where one may construct things, light and arrange them, and then take a picture (or video) of them.

To the left of each **Object** name and icon in the `Scene Outliner` there is a chevron arrow that can be used to expand or collapse the **Collection** or **Object**, allowing the user to inspect what is inside of it or simply to make more room in this menu. To the right of each **Object** is an array of toggleable icons. Toggling the "eye" icon will hide or show the relevant **Object** from view in the `Viewport`, and toggling the "camera" icon will hide or show the relevant **Object** in renders.

### Collections
A **Collection** is a special type of **Object** that is a group of zero or more **Objects**. **Collections** are used for organization and tidiness. **Scenes** can be very large and complicated, so it can help to sort things into virtual boxes. **Collections** can be renamed by double-clicking on their current name, and they can be given a color tag by right-clicking on them. There is another reason to use **Collections**, and that has to do with **Instancing** - this will be explained in [the Appendix of Usueful Techniques](Appendix#rendering-with-instances).

**Objects**, and even other **Collections** can be added to a **Collection** by dragging and dropping them within the `Scene Outliner`.

### Linking and Instancing
If you clicked on the `New Scene` icon, you may have noticed the possibility of **Linking**, and perhaps wondered what the difference between a **Linked Copy** and a **Full Copy** is.

Both operations create a copy of the copied thing, but a **Linked Copy** (or a **Linked Instance**) of a thing is a special type of clone: Any modifications made to the original thing will be instantly and automatically reflected in the clone. With a **Full Copy**, each clone becomes its own independent thing; modifications to each of the clones will be applied independently and will *not* be reflected in the other. This concept is paralleled anywhere **Linking** is possible.

Blender extensively uses the concept of **Linking** to save resources, but it can also be used as a productivity tool. An example of this is demonstrated in [the Appendix of Useful Techniques](Appendix#rendering-with-instances). Knowing when to **Link** and when to **Copy** can be a judgement call, but unless you *need* the clone to become different in some way, **Linking** is generally better.

## Rendering for Factorio
There's only a few properties to set before we're ready to create something useful.

### Camera Properties
In Factorio, things do not diminish in apparent size with distance. If one looks closely, they will find that this is true for item, entity, and tech icon renders. In the context of games, this type of view is sometimes colloquially called "Isometric Perspective". By default, the Blender **Camera** renders **Meshes** in **Perspective** mode. To change this, first select the **Camera** in the **Active Scene** either by left-clicking it in the `Viewport`, or by selecting it in the `Scene Outliner`. With the **Camera** selected, in the `Properties Panel`, click the camera icon (1), (technically called the "Object Data Properties"), and then, in the `Type` dropdown, select `Orthographic` (2).

![An annotated cropped screenshot of the Blender Camera Data Properties panel](1/CameraProperties.png)

### Choosing a Render Engine
Blender has several **Render Engines** available for use. By default, **Workbench**, **EEVEE**, and **Cycles** are enabled.

- **Workbench** is the fastest renderer, and is the renderer that is used to display your workspace in the `Viewport` in the `Layout` **Workspace**.
- **EEVEE** is a fast renderer, based on the real-time rendering technology of games. It sacrifices lighting accuracy and a few more esoteric features to produce faster renders.
- **Cycles** is the most advanced renderer, but also the slowest. It provides the most accurate possible lighting and materials. For photorealism in glassy, translucent, or reflective materials, **Cycles** is the pick.

To select a **Render Engine**, go to the `Properties Panel` and click the `Render Properties` button (1) - it looks like the back of a digital camera. Then, in the `Render Engine` dropdown menu, select your choice. This guide recommends the usage of **Cycles**, but be sure to give **EEVEE** a try as well. If you're satisfied with the way your **EEVEE** renders look and you don't need the more advanced features of **Cycles**, there's no real reason to put more work on your computer than necessary.

![An annotated cropped screenshot of the Blender Render Properties panel](1/SelectRenderEngine.png)

> [!TIP]
> If you're using Cycles, it can be a little slow. It's possible to sacrifice some lighting accuracy and quality for a much faster render. Since the end result of our efforts is going to be a smallish sprite in game, this is a generally favorable trade.
> To do this, go to the `Properties Panel`, then `Render Properties`, and then in the `Sampling` dropdown(s), set the `Max Samples` lower. I find a value of 256 to be completely acceptable, even for the final render, but it's okay to go even lower if the result looks fine.

### Transparent Background
Blender will, by default, draw a backdrop based on the **Environment** - which is itself defaulted to a solid neutral gray. When rendering sprites for Factorio, it would be preferable to instead draw transparent pixels.

To do this, go to the `Properties Panel`, and open the `Render Properties` tab (1). Then, find the `Film` submenu and click to expand it, and then ensure that the `Transparent` tickbox is checked (2). The process is the same whether you are working with **Cycles** or **EEVEE**.

![An annotated cropped screenshot of the Blender Render Properties panel for each of the Cycles and EEVEE render engines](1/SelectTransparent.png)

### Output Properties
To avoid unnecessary cropping and editing after the render is complete, it is convenient to change the output resolution for the render.

To do this, go to the `Properties Panel` and open the `Output Properties` tab (1) - it looks like an inkjet or photo printer. Then, in the `Format` submenu, set the `X` and `Y` values of the `Resolution` fields.

![An annotated cropped screenshot of the Blender Output Properties panel for setting the output render image resolution](1/SelectResolution.png)

> [!TIP]
> You might have noticed that the sprites in this repository are all 1024x1024. This is usually far larger than necessary, especially for items - which are at most 64x64, even for the "HD" sets. Rendering them at a higher resolution than necessary is sometimes beneficial as certain kinds of image manipulation tend to look better when they are performed before resizing than after. If you know you're not going to be doing any image editing, reducing this number even further is perfectly fine.

---
This concludes Chapter 1 of this series. I apologize for such a dull chapter, but with all of this need-to-know information out of the way, we can do something more fun (and practical) next chapter. As nice as the default cube is, it isn't very interesting for the simple fact that it isn't yours.