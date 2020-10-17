```
> insituTools.py globalGMM --help
```

```
NAME
    insituTools.py globalGMM - Global Gaussian mixture model fitting.

SYNOPSIS
    insituTools.py globalGMM INPUTIMAGE INPUTMASK OUTPUTLABEL OUTPUTLEVELS <flags>

DESCRIPTION
    | Apply the GMM decomposition globally to segment
    | the foreground. It uses EM method to adaptively
    | cluster the pixels based on their intensity.

POSITIONAL ARGUMENTS
    INPUTIMAGE
        The path to the input image， read as grayscale.
    INPUTMASK
        The path to the input mask.
    OUTPUTLABEL
        The path to the output label file.
    OUTPUTLEVELS
        The path to the file to keep the globally generated levels.

FLAGS
    --outputImage=OUTPUTIMAGE
        The path to the output image. No image will be generated if omitted.
    --numberOfGlobalKernels=NUMBEROFGLOBALKERNELS
        The number of Gaussian mixture kernels for each iteration during expectation maximization. Note that if the number of kernels exceeds that of the sample pixels, the latter will take the place.

NOTES
    You can also use flags syntax for POSITIONAL ARGUMENTS
```