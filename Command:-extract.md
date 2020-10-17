```
> insituTools.py extract --help
```

<pre>
<b>NAME</b>
    insituTools.py extract - Foreground extraction.

<b>SYNOPSIS</b>
    insituTools.py extract <u>INPUTIMAGE</u> <u>OUTPUTMASK</u> &lt;flags&gt;

<b>DESCRIPTION</b>
    | Extract the foreground area based the
    | local standard deviation of the image.

<b>POSITIONAL ARGUMENTS</b>
    <b><u>INPUTIMAGE</u></b>
        The path to the input image.
    <b><u>OUTPUTMASK</u></b>
        The path to the output mask.

<b>FLAGS</b>
    --outputImage=<u>OUTPUTIMAGE</u>
        The path to the output image. No image will be generated if omitted.
    --filterSize=<u>FILTERSIZE</u>
        An integer specifying the size of the filter that calculates local standard deviation. Defaults to 3.
    --threshold=<u>THRESHOLD</u>
        A float determine the minimum foreground standard deviation. Defaults to 3.0.
    --grayscale=<u>GRAYSCALE</u>
        Read the input image as grayscale, which can save some computational resource.

<b>NOTES</b>
    You can also use flags syntax for POSITIONAL ARGUMENTS
</pre>