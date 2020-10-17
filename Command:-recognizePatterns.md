```
> insituTools.py recognizePatterns --help
```

```
NAME
    insituTools.py recognizePatterns - Recognize patterns from the raw image.

SYNOPSIS
    insituTools.py recognizePatterns INPUTIMAGE <flags>

DESCRIPTION
    | This command merges all image processing steps.

POSITIONAL ARGUMENTS
    INPUTIMAGE
        The path to the input image.

FLAGS
    --outputDirectory=OUTPUTDIRECTORY
        The path to the directory to store all the output files. Duplicated files will be overwritten.
    --name=NAME
        The mutual basename prefix for each output file. if omitted, the prefix will be the basename of the input image.
    --filterSize=FILTERSIZE
        An integer specifying the size of the filter that calculates local standard deviation. Defaults to 3.
    --threshold=THRESHOLD
        A float determine the minimum foreground standard deviation. Defaults to 3.0.
    --targetSize=TARGETSIZE
        A pair of integers that specifies the width and height of the registered image and mask before down sampling if has. When omitted, no resizing will be performed. The input style should be like WIDTH,HEIGHT
    --downSampleFactor=DOWNSAMPLEFACTOR
        An integer that specifies the side length of the local patch that is used to pool the image and mask. When omitted, no down sampling will be performed.
    --numberOfGlobalKernels=NUMBEROFGLOBALKERNELS
        The number of Gaussian mixture kernels for each iteration during expectation maximization. Note that if the number of kernels exceeds that of the sample pixels, the latter will take the place.
    --limitOfLocalKernels=LIMITOFLOCALKERNELS
        The upper limit of the number of Gaussian mixture kernels for the adaptive Bayesian algorithm. Note that if the limit exceeds that of the sample pixels, the latter will take the place.
    --noRotation=NOROTATION
        Skip rotation, which can save some computational resource when rotation is already performed.
    --noIntensityRescale=NOINTENSITYRESCALE
        Leave the intensity distribution as original.
    --noRectification=NORECTIFICATION
        Color image will be converted to grayscale using the default algorithm in OpenCV.
    --grayscale=GRAYSCALE
        Read the input image as grayscale, which can save some computational resource.
    --saveImage=SAVEIMAGE
        Generate and save the image for each step. By default, no images are generated to save computational resources.
    --noRemoveBackGround=NOREMOVEBACKGROUND
        In the extraction step, the background of the image will not be turned to white.

NOTES
    You can also use flags syntax for POSITIONAL ARGUMENTS
```