Image assets tend to be the heaviest aspect of a mod in terms of download size. With a few simple techinques, it is possible to help mod users save time while downloading, and help Wube save money in hosting costs!

# Reducing PNG File Size
These optimizations come in two general categories: **Lossless** optimizations, which do not degrade visual fidelity, and **Lossy** optimizations which definitionally do (even if the result is not easily noticable).

## Lossless PNG Optimization
The easiest method to apply lossless PNG optimization is through a command-line utility called OptiPNG. Like Blender, OptiPNG is both free and open source, and can be downloaded from its website [here](https://optipng.sourceforge.net). OptiPNG is intended as a successor to [PNGCrush](https://pmt.sourceforge.io/pngcrush/), which can also be used for this purpose.

PNGs are actually fairly sophisticated, and support multiple internal configurations for color mode, filtering, and compressing the contained data. Since there are potentially multiple combinations of color mode, filter, and compression that can yield an identical image, it is possible that among these combinations, *one* of them leads to the smallest file size overall. Because the specific configurations that yield the smallest file size vary per image (that is to say, for a given image, the configurations to yield the smallest file size are only guaranteed to be the smallest *for that particular image*), solving this problem is nontrivial. OptiPNG (and PNGCrush) work by performing a brute force iteration over various combinations of these internal configurations, trying to find choices for color mode, bit depth, filtering, and compression that lead to the smallest file size possible without destroying any image data.

> [!NOTE]
> If you'd like to know more about how it works, the [OptiPNG website has an explanation of the high-level concepts](https://optipng.sourceforge.net/pngtech/optipng.html).

Despite how complex that all sounds, the utility is very easy to use. The basic command syntax is simply:

```zsh
optipng ${file}
```

In the preceding example, `${file}` should be replaced by a path to the input file. The optimization is performed in-memory, and then if a reduction strategy was found, the file is re-written.

Full documentation is provided [via the accompanying manual](https://optipng.sourceforge.net/optipng-0.7.8.man.pdf), but a few arguments are worthy of note.

### Preserving the Input File
The `-out` argument can be used to redirect the optimized file to the specified output (rather than the default operation of replacing the original file).

For example:

```zsh
optipng input.png -out optimized.png
```

The above will preserve the input file `input.png`, creating an optimized clone `optimized.png`

### Removing Metadata
Blender encodes a good amount of unnecessary metadata into the `.png` when rendering, such as property fields for the **Camera**, **Scene** name, and even the filepath to the `.blend` original file. This data can be safely removed without consequence. This metadata is sometimes (but not always) removed by image-editing software, or by internet image hosting services.

To do so, use the `-strip all` argument, as so:

```zsh
optipng input.png -strip all optimized.png
```

> [!TIP]
> For users of [ImageMagick](ImageMagick), PNG metadata can be examined via the included `identify -verbose` command, as in `identify -verbose image.png`.

## Lossy PNG Optimization
The greatest savings in PNG file size arrive with reductions in visual fidelity. Whether or not these techniques have an apparent effect on the image depends on the characteristics of image itself, and so should be considered on a case-by-case basis.

> [!NOTE]
> The following sections demonstrate use of [ImageMagick](ImageMagick), but the same concepts can be applied using other software.

### Bit Depth Reduction
Bit depth is a measure of how many bits it takes to represent a particular color channel in an image. By reducing the bit-depth of an image, the amount of data used to represent each pixel is also reduced; this is known as **Bit Depth Reduction**. The [PNG Standard](https://www.w3.org/TR/png-3/) supports multiple bit depths. Factorio sprites, even the "high-resolution" variants of entities - have 8 bit depth for all channels (Red, Green, Blue, Alpha).

It is possible that one's image editing software will increase the bit depth without the user noticing; indeed, Blender can be configured to output higher bit depths if desired. In the context of Factorio modding, it is my opinion that what's good enough for Wube is good enough for mods, so PNGs of color channel depth greater than 8 represent an opportunity for file size reduction.

Can you spot the difference between the following images?

![A render of a gear](PNGOptimization/Gear16.png)
![A nearly identical render of a gear](PNGOptimization/Gear8.png)

<details>
	<summary>Try and guess which image has the higher bit depth! <i>(Click to reveal)</i></summary>
	<ul>
		<li>The first image has a bit depth of 16, and is 1.4MB.</li>
		<li>The second image has a bit depth of 8 and is approximately <b>477KB</b>.</li>
	</ul>
	The first image was rendered directly to 16 bit depth, and the second image was produced by reducing the bit depth of the first.
</details>

While this is technically a form of lossy reduction (since fine color data may be lost in the reduction), the effect is subtle to the point of being beneath notice, especially in lower-resolution images.

> [!TIP]
> PNG bit depth can be set to 8 using ImageMagick, via the `-depth 8` argument or `PNG32` encoder, as in `magick input.png -depth 8 output.png` or `magick input.png PNG32:output.png`, in both cases creating an 8-bit-depth version from `input.png` and outputting it as `output.png`

### Palette Reduction
A more destructive optimization is to reduce the number of colors in an image, known as **Palette Reduction**. This may or may not be noticable depending on the input image and size of the final palette, and so should be considered on a case-by-case basis.

The table below demonstrates the visual effect of pallette reduction on a few example images, from slight to severe.

|Original|512 colors|256 colors|128 colors|32 colors|
|---|---|---|---|---|
|![](PNGOptimization/BrainJar-Original.png) (~376KB)|![](PNGOptimization/BrainJar-512.png) (~165KB)|![](PNGOptimization/BrainJar-256.png) (~105KB)|![](PNGOptimization/BrainJar-128.png) (~84KB)|![](PNGOptimization/BrainJar-32.png) (~51KB)|
|![](PNGOptimization/Chitin-Original.png) (~400KB)|![](PNGOptimization/Chitin-512.png) (~201KB)|![](PNGOptimization/Chitin-256.png) (~122KB)|![](PNGOptimization/Chitin-128.png) (~98KB)|![](PNGOptimization/Chitin-32.png) (~63KB)|
|![](PNGOptimization/Droplet-Original.png) (~135KB)|![](PNGOptimization/Droplet-512.png) (~52KB)|![](PNGOptimization/Droplet-256.png) (~34KB)|![](PNGOptimization/Droplet-128.png) (~27KB)|![](PNGOptimization/Droplet-32.png) (~18KB)|

Note that the perceptual degradation caused by these reductions can be counterintuitive: One might have expected that the droplet, being mostly green anyways, would fare the best when reducing the palette. Depending on the viewer, however, the droplet may be considered to have fared the worst in terms of loss of visual fidelity in proportion to file size reduction.

> [!TIP]
> These image transformations can be applied using ImageMagick, via the `-colors` quantization argument, as in `magick input.png -colors 55 output.png`, which will reduce the number of colors in the input image `input.png` to 55, writing the result to the output image `output.png`.
>
> Image quantization is a rather sophisticated topic; thus I refer the reader to the [ImageMagick Example Page on the subject](https://www.imagemagick.org/Usage/quantize/).

### Color Type Reduction
Certain image files, such as those intended to be used for glow textures, can safely be reduced to grayscale PNGs. Since a color PNG has (at least) three channels per color (Red, Green, and Blue), reducing those three channels to a single channel (Gray) can lead to a significant reduction in file size. This works well for "glow" textures or textures that are designed to be recolored - as those images are typically in grayscale anyways. An example of a grayscale PNG from the base game is the overlay texture that is used to recolor the sloshing contents of a Chemical Plant based on the recipe.

While this is technically a lossy operation (as color channel data is technically destroyed), there is no loss in visual fidelity as the original RGB "color" gray values - for instance `rgb(128,128,128)` can be reduced to a single value `gray(128)`, which is displayed identically.

Naturally, only images which are already grayscale in appearance can safely be reduced to a grayscale PNG without perceptual losses - obviously, turning a color image to grayscale changes how it appears, but a grayscale image saved with sRGB color type won't be perceptually affected.

> [!TIP]
> Once again we can turn to ImageMagick to turn input images grayscale, via the `-colorspace gray` argument, as in `magick input.png -colorspace gray output.png`, which will turn the input image `input.png` into a grayscale image `output.png`.

## Which Techniques are Best?
There is no single answer to this question, but there is no reason not to at least run the renders through `optipng` for a modest reduction in file size. As discussed above, all the greatest reductions come with compromises in visual quality: it is up to the user to decide whether the results look "good enough" to appear in game - tiny sprites such as item icons are likely better candidates for more aggressive optimizations.