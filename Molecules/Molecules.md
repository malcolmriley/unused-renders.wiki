![A render of Citric Acid](Molecules/ExampleRender.png)

Did you know that you can download 3d models of molecules from the internet? It's not *quite* as straightforward as that sounds, but it is easier than modeling them manually!

# Making Molecules - the Easy Way
In Factorio, molecule icons are used to represent pure fluid substances. There are two examples in the base game - Sulfuric Acid and Petroleum Gas (represented by an [Ethylene](https://en.wikipedia.org/wiki/Ethylene) molecule). Pure fluid chemicals are a common fixture of mods, but manually creating molecule meshes is labor-intensive at best. The following section illustrates how to create 3D renders of chemical substances in an easier way.

### Installing the AtomicBlender Addon
The AtomicBlender **Add-On** is a community **Add-On** that enables Blender to load `.pdb` and `.xyz` files. As I understand it, these file formats are used in scientific contexts for representing molecular structures; this Blender **Add-On** was created to facilitate the process of creating accurate scientific visualizations. This **Add-On** comes pre-installed with Blender, but is not enabled by default. To enable it, navigate to `Edit` → `Preferences` → `Add-Ons`, and then search for or find `Atomic Blender: PDB/XYZ`. Tick the box (1) to enable it, and one may additionally install a special toolkit for manipulating the models after import (2).

![A cropped screenshot of the Blender Add-Ons preferences panel, demonstrating how to install the Atomic Blender addon](Molecules/AtomicBlender.png)

### Downloading Molecule Models
The `.pdb` format was originally introduced by the [Protein Data Bank](https://www.rcsb.org). One can use their search function to find many interesting 3d models of proteins and other macromolecules. It is more likely, however, that for the purposes of Factorio mods, one is interested in more rudimentary chemical substances, such as Citric Acid (depicted atop).

There are several other online chemical databases that furnish molecular structural data:
- [PubChem (National Library of Medicine)](https://pubchem.ncbi.nlm.nih.gov)
- [Chemistry WebBook (National Institute of Standards and Technology)](https://webbook.nist.gov/chemistry/name-ser/)
- [ChemSpider (Royal Society of Chemistry)](https://www.chemspider.com)
- [Chemical Entities of Biological Interest (European Bioinformatics Institute)](https://www.ebi.ac.uk/chebi/init.do)

> [!IMPORTANT]
> There are both "2D" and "3D" structural representations available - the difference is that 2D structural file formats will have all the atoms arranged into a flat plane rather than in 3D space. Not every site has both available, and some will only have one, the other, or neither - if the desired molecule can't be found in one of the databases, check the others or the broader internet.
> 
> Both layout types can be used to make 3D models, only the physical arrangement of the atoms is diffferent. Thus, one should ensure that they download the layout that suits their preference.

These websites, collectively, hold structural data for just about every industrially-useful chemical one can think of. Unfortunately, the structural data is in file formats that Blender can't read - typically `.sdf` or `.mol`. Fortunately, there is a free command-line utility for converting between all these formats: `obabel`.

### Using OpenBabel
OpenBabel can be downloaded for free [from their website](https://openbabel.org/docs/Installation/install.html). (It is also available [as a HomeBrew formula](https://formulae.brew.sh/formula/open-babel) - `brew install open-babel`). There is also a GUI version of the software available from their website, but as we are only using it for a single function, the command-line utility is likely to be easier to use.

With the aforementioned **Add-On** installed, Blender can read `.pdb` files. The command syntax to convert any format recognized by `obabel` into an `.pdb` file is `obabel ${file} -opdb`, replacing `${file}` with the path to the downloaded file. OpenBabel returns the converted file directly to the command line, so redirection can be used to route the result of the command to a text file. In *most* shells this can be done with a simple `>` redirect term, such as:
```zsh
obabel ${file} -opdb > ${output}
```
Once again, replace `${file}` with the path to the input file, and `${output}` with the output file to be created. Be sure to add the appropriate suffix (`.pdb`) to the output file path!

### Importing
With AtomicBlender, importing `.pdb` files works the same way as importing any other third-party file type: From the `Menu Bar`, navigate to `File` → `Import` (1) and then choose the option as relevant to the file type (2).

![A cropped, annotated screenshot of the Blender workspace, demonstrating how to import .pdb files](Molecules/ImportPDB.png)

If the `Atomic Blender Utilities Panel` was not enabled during [the activation step](#installing-the-atomicblender-addon), then the `Import Dialog` is the easiest place to manipulate various properties for the imported molecule:

![A cropped, annotated screenshot of the Blender workspace, demonstrating the import dialog box for importing .pdb files](Molecules/ImportDialog.png)

1. The type of **Mesh** used for the atom **Objects**
2. General-case scaling factors, relative to the spacing provided by the imported file
3. The type of **Mesh** used for the atomic bond **Objects**
4. General properties utilized for the atomic bond **Objects**

> [!TIP]
> For a simple, Factorio-esque look, try disabling `Use Sticks` and setting a `Scaling Factor` for the `Balls` parameter to 1.5. Of course, it isn't my place to tell anyone what setting they should use for their `Balls` parameter, so each should select a `Scaling Factor` that is right for them.

### Modifying Molecules After Import
The molecule will be imported into the **Active Scene** as a **Collection**. This is convenient for using [**Collection Instances** to render](Appendix-A). Depending on the sophistication of the imported molecule, this collection can be rather unwieldy; thererefore it is highly recommended to use this method rather than attempting to manipulate the originally imported collection directly.

The individual parts of the imported molecule **Collection** are **Instances** applied to **Vertices**, meaning that they may not behave exactly the same way as other **Objects** - for instance, attempting to **Select** one hydrogen atom will have the appearance of selecting all hydrogen atoms. What is happening? The atoms and bonds are generated as a very simple **Mesh** that is itself an organized cloud of individual **Vertices**; then, these **Vertices** are used to **Instance** the actual **Mesh** (which is hidden from view deeper in the **Collection** hierarchy).

As such, modifying the **Material** used by the imported model may be counter-intuitive: one may have to expand the **Collection** hierarchy in the `Scene Outliner` to identify which **Objects** hold the **Material**: it isn't the **Mesh** used for **Instancing** (the **Object** that is selected when clicking directly in the `Viewport`), but a different, hidden **Object** within the hierarchy.

![A cropped, annotated screenshot of the Blender workspace, demonstrating the nature of the scene tree for AtomicBlender imported collections](Molecules/ExpandTree.png)

### The Utilities Panel
If the `Atomic Blender Utilities Panel` was enabled during [the activation step](#installing-the-atomicblender-addon), then it can be accessed in the `Viewport` to modify the molecule collection. This panel is, by default, hidden in a collapsed sidebar.

To access the `Atomic Blender Utilities Panel`, click and drag the small pull icon near the top-left of the `Main Viewport` (1), or press the keyboard shortcut `[N]`. Then, in the horizontal side-bar that appears, click the `Create` button (2). The `Atomic Blender Utilities Panel` will appear, but it may be collapsed - click it to expand.

![A cropped, annotated pair of screenshots of the Blender workspace, demonstrating how to access the Atomic Blender Utilities Panel](Molecules/HiddenPanel.png)

Full documentation for this panel [is available](https://docs.blender.org/manual/en/4.1/addons/import_export/mesh_atomic.html#atomic-blender-utilities-panel), but in general one must select the **Objects** in the *originally imported molecule collection* in order to modify it. Once again, since the **Objects** are **Instances** themelves, typically selecting one atom in the collection will select all others of the same type.

---
If you'd like to download the Blender file used to make the demonstration render above (including bonus citric acid **Mesh** and an easy-to-use **Material Shader Group**), [click here](Molecules/Appendix-Molecules.blend).