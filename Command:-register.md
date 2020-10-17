Registration is always the most essential part of image matching and comparison. This step is meant to rotate, move, and resize the image to let the embryo, or rather, the foreground to overlap as much as possible. The rotation uses PCA to find the longest axis of the foreground pixels, and makes this axis horizontal. The image is then centered and cropped to let the embryo fit the size. Resize is useful when input images are of different sizes.

Some other operations are also performed in this step. Linear transformation of intensity and down sampling are literature based, of which the former is equivalent to normalization while the latter reduces computation greatly. Rectification is designed by the developer [zzhmark](https://github.com/zzhmark) to better distinguish between embryo textures and staining patterns, which with a color image input applies a local sigmoid function adjusted by its saturation component on its intensity component.

To make it easier for users to tailor their own registration, all of these steps are designed as optional. This is due to the fact that some images may have already been preprocessed.

```
> insituTools.py register --help
```

<pre>
<b>NAME</b>
    insituTools.py register - Image and mask registration.

<b>SYNOPSIS</b>
    insituTools.py register <u>INPUTIMAGE</u> <u>INPUTMASK</u> <u>OUTPUTIMAGE</u> <u>OUTPUTMASK</u> &lt;flags&gt;

<b>DESCRIPTION</b>
    | Register the image so that its longest axis is horizontal.
    | Also, the image can be convert to grayscale and its
    | intensity can be linearly transformed.

<b>POSITIONAL ARGUMENTS</b>
    <b><u>INPUTIMAGE</u></b>
        The path to the input image.
    <b><u>INPUTMASK</u></b>
        The path to the input mask.
    <b><u>OUTPUTIMAGE</u></b>
        The path to the output image. No image will be generated if omitted.
    <b><u>OUTPUTMASK</u></b>
        The path to the output mask.

<b>FLAGS</b>
    --targetSize=<u>TARGETSIZE</u>
        An integer tuple that specifies the width and height of the registered image and mask before down sampling if has. When omitted, no resizing will be performed. The tuple should be like (WIDTH, HEIGHT)
    --downSampleFactor=<u>DOWNSAMPLEFACTOR</u>
        An integer that specifies the side length of the local patch that is used to pool the image and mask. When omitted, no down sampling will be performed.
    --noRotation=<u>NOROTATION</u>
        Skip rotation, which can save some computational resource when rotation is already performed.
    --noIntensityRescale=<u>NOINTENSITYRESCALE</u>
        Leave the intensity distribution as original.
    --noRectification=<u>NORECTIFICATION</u>
        Color image will be converted to grayscale using the default algorithm in OpenCV.
    --grayscale=<u>GRAYSCALE</u>
        Read the input image as grayscale, which can save some computational resource.

<b>NOTES</b>
    You can also use flags syntax for POSITIONAL ARGUMENTS
</pre>