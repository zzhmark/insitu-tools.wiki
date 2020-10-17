```
> insituTools.py globalGMM --help
```

<pre>
<b>NAME</b>
    insituTools.py globalGMM - Global Gaussian mixture model fitting.

<b>SYNOPSIS</b>
    insituTools.py globalGMM <u>INPUTIMAGE</u> <u>INPUTMASK</u> <u>OUTPUTLABEL</u> <u>OUTPUTLEVELS</u> &lt;flags&gt;

<b>DESCRIPTION</b>
    | Apply the GMM decomposition globally to segment
    | the foreground. It uses EM method to adaptively
    | cluster the pixels based on their intensity.

<b>POSITIONAL ARGUMENTS</b>
    <u><b>INPUTIMAGE</b></u>
        The path to the input image， read as grayscale.
    <u><b>INPUTMASK</b></u>
        The path to the input mask.
    <u><b>OUTPUTLABEL</b></u>
        The path to the output label file.
    <u><b>OUTPUTLEVELS</b></u>
        The path to the file to keep the globally generated levels.

<b>FLAGS</b>
    --outputImage=<u>OUTPUTIMAGE</u>
        The path to the output image. No image will be generated if omitted.
    --numberOfGlobalKernels=<u>NUMBEROFGLOBALKERNELS</u>
        The number of Gaussian mixture kernels for each iteration during expectation maximization. Note that if the number of kernels exceeds that of the sample pixels, the latter will take the place.

<b>NOTES</b>
    You can also use flags syntax for POSITIONAL ARGUMENTS
</pre>