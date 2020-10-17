```
> insituTools.py register --help
```

```
NAME
    insituTools.py register - Image and mask registration.

SYNOPSIS
    insituTools.py register INPUTIMAGE INPUTMASK OUTPUTIMAGE OUTPUTMASK <flags>

DESCRIPTION
    | Register the image so that its longest axis is horizontal.
    | Also, the image can be convert to grayscale and its
    | intensity can be linearly transformed.

POSITIONAL ARGUMENTS
    INPUTIMAGE
        The path to the input image.
    INPUTMASK
        The path to the input mask.
    OUTPUTIMAGE
        The path to the output image. No image will be generated if omitted.
    OUTPUTMASK
        The path to the output mask.

FLAGS
    --targetSize=TARGETSIZE
        An integer tuple that specifies the width and height of the registered image and mask before down sampling if has. When omitted, no resizing will be performed. The tuple should be like (WIDTH, HEIGHT)
    --downSampleFactor=DOWNSAMPLEFACTOR
        An integer that specifies the side length of the local patch that is used to pool the image and mask. When omitted, no down sampling will be performed.
    --noRotation=NOROTATION
        Skip rotation, which can save some computational resource when rotation is already performed.
    --noIntensityRescale=NOINTENSITYRESCALE
        Leave the intensity distribution as original.
    --noRectification=NORECTIFICATION
        Color image will be converted to grayscale using the default algorithm in OpenCV.
    --grayscale=GRAYSCALE
        Read the input image as grayscale, which can save some computational resource.

NOTES
    You can also use flags syntax for POSITIONAL ARGUMENTS
```