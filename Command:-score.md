```
> insituTools.py score -- --help
```
<pre>
<b>NAME</b>
    insituTools.py score - Give scores of processed image labels.

<b>SYNOPSIS</b>
    insituTools.py score &lt;flags&gt; [<u>INPUTIMAGES</u>]...

<b>DESCRIPTION</b>
    | Comparison is done based on globalGMM and localGMM segmentation results.
    | For globalGMM, the normalized mutual information score is calculated between 2 images.
    | For localGMM, the score between 2 images sums up best match blob scores.
    | The blob score considers both intensity difference and overlap between 2 blobs from 2 images.
    | Finally, a hybrid score is calculated as the product of the global and local score.

<b>POSITIONAL ARGUMENTS</b>
    <u><b>INPUTIMAGES</b></u>
        A series of file path to the input images separated by whitespace.

<b>FLAGS</b>
    --outputCSV=<u>OUTPUTCSV</u>
        The path to the csv file to keep the score table. When omitted, no file will be generated.
    --reference=<u>REFERENCE</u>
        A list of integers that specify the indices of the input images to be treated as references, that is, the comparison will be performed between the reference group and non-reference group. The indices should range from 0 to n
-1. When omitted, pairwise comparison will be performed, and a matrix will be generated. The input should be like n0,n1,n2,...
    --silent=<u>SILENT</u>
        No standard IO output, otherwise the scores will be printed. But note that when outputCSV is omitted, scores will be printed anyway.
</pre>