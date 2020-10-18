Scoring strategies are described with detail in the [paper](https://dl.acm.org/doi/10.1145/974614.974636), outputting the hybrid score for each image pair. There are some facts worth knowing before use:

* This program presumes that all input files' suffixes follow the same pattern, which users are able to specify as they like. The default suffixes match the `findPatterns` step output files. The input files are considered, all, as the concatenation of the `INPUTPREFIXES` and the suffixes.

* Due to the use of Google's `fire`, it is advised that all flags are left to the back of the `INPUTPREFIXES`, especially the bools.

* There are 2 modes directed by whether specifying the `--reference` argument. Providing `--reference` will determine the columns for the output score table. Otherwise scoring will be performed pairwise and may generate a huge table.

* Global scoring uses `sklearn.metrics.normalized_mutual_info_score`. It should be fed with a sequence of samples, so the image pixels are reshaped to 1D, which keeps the spatial information as the registered pixels are bound to match each other across images. However, there is foreground/background problem, as the global step will never label all the foreground pixels. The paper fail to suggest how this problem should be approached, so we test these 3 conditions: 
  1. Take the union of the globally labeled regions of both samples.
  2. Take the union of the foreground regions of both samples.
  3. Take all pixels.

  We found that condition 2 makes the best score, and appears explainable, so it is implemented here.

* Local scoring can outputs a figure whose upper limit can be less or greater than one, so it needs normalization, which is based on the self matching score that is always the greatest local score. Yet, self matching scores for different images are also different, and they are also affected by input parameters. As such, the comparison across different normalizations are meaningless.

* It is likely, mentioned by the paper, that the registration step can invert an image, so there are actually 4 orientations for each pair of images. The paper approaches this issue by taking the largest score of the four, defining as the orientation invariant score. We let the user to make the decision whether to consider the orientations, which will certainly quadruple the computation. Note that the highest hybrid score is not the product of the highest global and highest local scores, but the highest product for two, so this approach also quadruple memory usage.

* This is definitely the most computationally intensive step. To reduce storage consumption, the specification of `--zeroCutoff` will tell the program to make the score table a sparse matrix by treating all figures lower than `--zeroCutoff` as zero.

```
> insituTools.py score --help
```
<pre>
<b>NAME</b>
    insituTools.py score - Give scores of processed image labels.

<b>SYNOPSIS</b>
    insituTools.py score &lt;flags&gt; [<u>INPUTPREFIXES</u>]...

<b>DESCRIPTION</b>
    | Comparison is done based on globalGMM and localGMM segmentation results.
    | For globalGMM, the normalized mutual information score is calculated between 2 images.
    | For localGMM, the score between 2 images sums up best match blob scores.
    | The blob score considers both intensity difference and overlap between 2 blobs from 2 images.
    | Finally, a hybrid score is calculated as the product of the global and local score.

<b>POSITIONAL ARGUMENTS</b>
    <u><b>INPUTPREFIXES</b></u>
        A series of file path prefixes, which includes the directory and the basename to the input labels and levels separated by whitespace. Files for each sample should include a global label file, a local label file and a local levels file.

<b>FLAGS</b>
    --maskSuffix=<u>MASKSUFFIX</u>
        The suffix for all input masks. The full path concatenates the inputPrefix and the maskSuffix.
    --globalLabelSuffix=<u>GLOBALSUFFIX</u>
        The suffix for all input global GMM label images. The full path concatenates the inputPrefix and the globalSuffix.
    --localLabelSuffix=<u>LOCALSUFFIX</u>
        The suffix for all input local GMM label images. The full path concatenates the inputPrefix and the localSuffix.
    --localLevelsSuffix=<u>LEVELSUFFIX</u>
        The suffix for all input local GMM levels files. The full path concatenates the inputPrefix and the levelSuffix.
    --outputCSV=<u>OUTPUTCSV</u>
        The path to the csv file to keep the score table. When omitted, no file will be generated.
    --reference=<u>REFERENCE</u>
        A list of integers that specify the indices of the input images to be treated as references, that is, the comparison will be performed between the reference group and non-reference group. The indices should range from 0 to n
-1. When omitted, pairwise comparison will be performed, and a matrix will be generated. The input should be like n0,n1,n2,...
    --zeroCutoff=<u>ZEROCUTOFF</u>
        A float that makes all figures smaller than it zero in the score table to make way for sparse matrix generation. When omitted, the output table will not be turned to a sparse one.
    --noFlipping=<u>NOFLIPPING</u>
        By default, the program computes the orientation invariant score for each pairwise comparison. When specified, no flipping will take place and comparisons are based on the original orientation.
    --silent=<u>SILENT</u>
        No standard IO output, otherwise the scores will be printed. But note that when outputCSV is omitted, scores will be printed anyway.
</pre>