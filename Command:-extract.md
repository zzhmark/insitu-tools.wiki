```
> insituTools.py extract --help
```

```
NAME
    insituTools.py extract - Foreground extraction.

SYNOPSIS
    insituTools.py extract INPUTIMAGE OUTPUTMASK <flags>

DESCRIPTION
    | Extract the foreground area based the
    | local standard deviation of the image.

POSITIONAL ARGUMENTS
    INPUTIMAGE
        The path to the input image.
    OUTPUTMASK
        The path to the output mask.

FLAGS
    --outputImage=OUTPUTIMAGE
        The path to the output image. No image will be generated if omitted.
    --filterSize=FILTERSIZE
        An integer specifying the size of the filter that calculates local standard deviation. Defaults to 3.
    --threshold=THRESHOLD
        A float determine the minimum foreground standard deviation. Defaults to 3.0.
    --grayscale=GRAYSCALE
        Read the input image as grayscale, which can save some computational resource.

NOTES
    You can also use flags syntax for POSITIONAL ARGUMENTS
```