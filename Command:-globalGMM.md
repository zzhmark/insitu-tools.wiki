This step is described with detail in the [paper](https://dl.acm.org/doi/10.1145/974614.974636), which combines expectation algorithm and Gaussian mixture model fitting. We use `sklearn.mixture.GaussianMixture` by feeding the foreground pixels reshaped to 1D. This step outputs the labeled mask and corresponding intensity Gaussian kernel means, separating the image pixels into several expression levels.

Note that This step considers only grayscale images. If a color image is provided, it will be read as grayscale anyway.

Also, this algorithm considers the signal intensity as darkness. When applied to fluorescent images for example, the algorithm should be adjusted, or the image should be inverted.

Since the model parameters are randomly initiated, it is likely that the result doesn't converge. Don't worry about the inconsistency across different trials, because the random seed is set to 123.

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