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