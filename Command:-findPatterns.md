This command composites all image processing steps into one, along with their input parameters.

While other steps can turn off image generation by omitting image output path, this one requires a `--saveImage` flag explicitly to generate images.

There is a unique flag, `--noRemoveBackground`, for the extraction step. Removing background means setting the background to white. When disenabled, the following step, that is, registration, will take the input image directly.

```
> insituTools.py recognizePatterns --help
```

<pre>
<b>NAME</b>
    insituTools.py findPatterns - Recognize patterns from the raw image.

<b>SYNOPSIS</b>
    insituTools.py findPatterns <u>INPUTIMAGE</u> &lt;flags&gt;

<b>DESCRIPTION</b>
    | This command merges all image processing steps.

<b>POSITIONAL ARGUMENTS</b>
    <b><u>INPUTIMAGE</u></b>
        The path to the input image.

<b>FLAGS</b>
    --outputDirectory=<u>OUTPUTDIRECTORY</u>
        The path to the directory to store all the output files. Duplicated files will be overwritten.
    --name=<u>NAME</u>
        The mutual basename prefix for each output file. if omitted, the prefix will be the basename of the input image.
    --filterSize=<u>FILTERSIZE</u>
        An integer specifying the size of the filter that calculates local standard deviation. Defaults to 3.
    --threshold=<u>THRESHOLD</u>
        A float determine the minimum foreground standard deviation. Defaults to 3.0.
    --targetSize=<u>TARGETSIZE</u>
        A pair of integers that specifies the width and height of the registered image and mask before down sampling if has. When omitted, no resizing will be performed. The input style should be like WIDTH,HEIGHT
    --downSampleFactor=<u>DOWNSAMPLEFACTOR</u>
        An integer that specifies the side length of the local patch that is used to pool the image and mask. When omitted, no down sampling will be performed.
    --numberOfGlobalKernels=<u>NUMBEROFGLOBALKERNELS</u>
        The number of Gaussian mixture kernels for each iteration during expectation maximization. Note that if the number of kernels exceeds that of the sample pixels, the latter will take the place.
    --limitOfLocalKernels=<u>LIMITOFLOCALKERNELS</u>
        The upper limit of the number of Gaussian mixture kernels for the adaptive Bayesian algorithm. Note that if the limit exceeds that of the sample pixels, the latter will take the place.
    --noRotation=<u>NOROTATION</u>
        Skip rotation, which can save some computational resource when rotation is already performed.
    --noIntensityRescale=<u>NOINTENSITYRESCALE</u>
        Leave the intensity distribution as original.
    --noRectification=<u>NORECTIFICATION</u>
        Color image will be converted to grayscale using the default algorithm in OpenCV.
    --grayscale=<u>GRAYSCALE</u>
        Read the input image as grayscale, which can save some computational resource.
    --saveImage=<u>SAVEIMAGE</u>
        Generate and save the image for each step. By default, no images are generated to save computational resources.
    --noRemoveBackGround=<u>NOREMOVEBACKGROUND</u>
        In the extraction step, the background of the image will not be turned to white.
    --noExtractionImage=<u>NOEXTRACTIONIMAGE</u>
        When specified, the image from the extraction step will not be saved. It only works when saveImage is specified.
    --noRegistrationImage=<u>NOREGISTRATIONIMAGE</u>
        When specified, the image from the registration step will not be saved. It only works when saveImage is specified.
    --noGlobalGMMImage=<u>NOGLOBALGMMIMAGE</u>
        When specified, the image from the global GMM step will not be saved. It only works when saveImage is specified.
    --noLocalGMMImage=<u>NOLOCALGMMIMAGE</u>
        When specified, the image from the local GMM step will not be saved. It only works when saveImage is specified.

<b>NOTES</b>
    You can also use flags syntax for POSITIONAL ARGUMENTS
</pre>