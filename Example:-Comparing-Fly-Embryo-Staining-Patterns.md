# Introduction

This page introduces the most standard pipeline for our user to process a batch of image data and score and compare their patterns. Sample data are given in our [repo](https://github.com/zzhmark/insitu-tools/tree/main/data), which are all downloaded from [FlyExpress 7](www.flyexpress.net). Have fun!



# Image processing

You can either process the images step-by-step or use the all-in-one command. Outputs of this part are meant for scoring and comparison between different samples. There are many options in this part that you can customize for different missions to enhance performance or efficiency.



## Option1: Step-by-step

This pipeline consists of 4 steps. Normally, each of them should take the result of the previous step as their input. They also produce images to visualize their results, but you can choose to skip this by omitting their output paths.



### Foreground Extraction

The first step is to extract the the foreground of the embryo based on differences in local standard deviation and remove the background of the image. Details are described in _[Command: extract](https://github.com/zzhmark/insitu-tools/wiki/Command:-extract)_.

<img src="C:\Users\Zuohan Zhao\Desktop\output\images\extract\insitu20883_s.bmp" alt="The Input Image" style="zoom:800%;" />

<center>The Input Image: <b>insitu67049.bmp</b></center>

Use the subcommand `extract` by specifying the path to the input image shown above and the output path of the foreground mask shown below. In this case no output image is generated because the image provided has already had a blank background. To change the behavior of the algorithm that computes the local standard deviation, you can specify the flags `--filterSize` for the size of the local region, and `--threshold` for the lowest standard deviation of the foreground.



```bash
$ insituTools extract \
	--inputImage data/DNaseII/7-8/insitu67049.bmp \
	--outputMask output/insitu67049_mask.bmp
```

<img src="C:\Users\Zuohan Zhao\Desktop\output\masks\extract\insitu20883_s.bmp" alt="The Foreground Mask" style="zoom:800%;" />

<center>The Foreground Mask: <b>insitu67049_mask.bmp</b></center>

The output is saved as a grayscale image that has values of either 0 or 255. The foreground value is 255. The image and the mask are both useful in the next step.



### Registration

Registration is an assembly of a series of treatments--**color transforming**, **intensity rescaling**, **rotation**, **resizing**, and **down sampling**--whose definitions and effect are described in this _[Command: register](https://github.com/zzhmark/insitu-tools/wiki/Command:-register)_. Each of these treatments is optional, and by default, they are all executed. Just specify the paths to the input pair of image and mask and their output pair. Note that the `--outputImage` option here is not optional.

``` bash
$ insituTools register \
	--inputImage data/DNaseII/7-9/insitu67049.bmp \
	--inputMask output/insitu67049_mask.bmp \
	--outputImage output/insitu67049_registered.bmp \
	--outputMask output/insitu67049_mask_registered.bmp \
	--downSampleFactor 9 \
	--noRotation 
```

<img src="C:\Users\Zuohan Zhao\Desktop\output\images\register\insitu20883_s.bmp" alt="The Registered Image" style="zoom:200%;" />

<center>The Registered Image: <b>insitu67049_registered.bmp</b></center>

As the provide images are already perfectly registered to the same orientation and assume identical images sizes, rotation and resizing are skipped, by specifying the `--noRotation` flag and omitting the `--targetSize` option. To reduce the computation complexity, the `--downSampleFactor` is specified as 9.



### Global GMM Fitting

This step commits pixel segmentation based on grayscale, combining the gaussian mixture model with expectation maximization algorithm, as described in _[Command: globalGMM](https://github.com/zzhmark/insitu-tools/wiki/Command:-globalGMM)_. 

```bash
$ insituTools globalGMM \
	--inputImage output/insitu67049_registered.bmp \
	--inputMask output/insitu67049_mask_registered.bmp \
	--outputLabel output/insitu67049_label_global.bmp \
	--outputLevels output/insitu67049_levels_global.txt
	--outputImage output/insitu67049_global.bmp
```

<img src="C:\Users\Zuohan Zhao\Desktop\output\images\global_gmm\insitu20884_s.bmp" alt="The Global Segmentation Result" style="zoom:200%;" />

<center>The Global Segmentation Result: <b>insitu67049_global.bmp</b></center>

The output image shows how the foreground pixels are clustered on the original image. The other outputs, the label and the levels, stores the labeling mask and the mean value of each cluster respectively.



### Local GMM Fitting

This step commits pixel segmentation based on grayscale differences and location, using an adaptive gaussian mixture model algorithm. You can find more explanation in _[Command: localGMM](https://github.com/zzhmark/insitu-tools/wiki/Command:-localGMM)_.

```bash
$ insituTools localGMM \
	--inputImage output/insitu67049_registered.bmp \
	--inputLabel output/insitu67049_label_global.bmp \
	--inputLevels output/insitu67049_levels_global.bmp \
	--outputLabel output/insitu67049_label_local.bmp \
	--outputLevels output/insitu67049_levels_local.bmp \
	--outputImage output/insitu67049_local.bmp
```

<img src="C:\Users\Zuohan Zhao\Desktop\output\images\local_gmm\insitu20883_s.bmp" alt="The Local Segmentation Result" style="zoom:200%;" />

<center>The Local Segmentation Result: <b>insitu67049_local.bmp</b></center>

The output image shows how the foreground pixels are clustered on the original image. The local result is a further segmentation of the global one. Its output is also comparable to that of its counterpart.



## Option2: All-in-one

To make it easy and quick for users to produce results that are useful for scoring, the above steps are concatenated into a single command `findPatterns`, whose details are listed in _[Command: findPatterns](https://github.com/zzhmark/insitu-tools/wiki/Command:-findPatterns)_. This command takes a load of options, many of which are inherited from the step-by-step commands, but it also saves arguments specifying inputs and outputs since no intermediate files are generated, thus in some sense, also saving some time and space.

Here, the above workflow is reapplied to the same image sample equivalently.

```bash
$ insituTools findPatterns \
	--inputImage data/DNaseII/7-8/insitu67049.bmp \
	--outputDirectory output/
	--downSampleFactor 9 \
	--noRotation --noRemoveBackground
```

By default, without specifying the `--saveImage` flag, **no visualization will be done for efficiency**, but other results are identical to those above.

In the all-in-one cases, output files are named in the same manner, combining a user-provided prefix and fixed unique suffixes for each. If omitted, the prefix will be inferred from the input image. The output files' suffixes are listed as follows:

| Suffix                | Meaning                                                      | Counterparts in Step-by-step    |
| :-------------------- | ------------------------------------------------------------ | ------------------------------- |
| _extract_image.bmp    | The optional image output in the extraction step.            | Does not exist.                 |
| _register_iamge.bmp   | The compulsory image output in the registration step.        | insitu67049_registered.bmp      |
| _globalGMM_image.bmp  | The optional image output in the global fitting step.        | insitu67049_label_global.bmp    |
| _localGMM_image.bmp   | The optional image output in the local fitting step.         | insitu67049_label_local.bmp     |
| _mask.bmp             | The extracted and registered mask after the first 2 steps.<br />Note that there's no extraction mask stored in this workflow. | insitu67049_mask_registered.bmp |
| _globalGMM_label.bmp  | The label mask output from global fitting.                   | insitu67049_label_global.bmp    |
| _localGMM_label.bmp   | The label mask output from local fitting.                    | insitu67049_label_local.bmp     |
| _globalGMM_levels.txt | The txt file storing levels for global fitting.              | insitu67049_levels_global.txt   |
| _localGMM_levels.txt  | The txt file storing levels for local fitting,.              | insitu67049_levels_local.txt    |



# Scoring

Scoring means to give the similarity between samples, so when it comes to scoring, it means that we have already had a bunch of image samples processed as above illustrated. The scoring usages and algorithm is discussed in detail in [Command: score](https://github.com/zzhmark/insitu-tools/wiki/Command:-score).

Suppose we've had several embryo samples processed, whose IDs are ***insitu67049***, ***insitu30437***, ***insitu53132***, ***insitu18855***, ***insitu53110***, ***insitu67016***, ***insitu64380***, ***insitu71591***. Their metadata and processed images are displayed in the table below:

|     ID      |  Gene   | Stage |                          Raw Image                           |                       Local GMM Result                       |                      Global GMM Result                       |
| :---------: | :-----: | :---: | :----------------------------------------------------------: | :----------------------------------------------------------: | :----------------------------------------------------------: |
| insitu67049 | DNaseII |  7-8  | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/DNaseII/7-8/insitu67049.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/DNaseII/7-8/insitu67049.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/DNaseII/7-8/insitu67049.bmp) |
| insitu30437 |   Dif   |  7-8  | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/Dif/7-8/insitu30437.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/Dif/7-8/insitu30437.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/Dif/7-8/insitu30437.bmp) |
| insitu53132 |  Dip-C  |  7-8  | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/Dip-C/7-8/insitu53132.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/Dip-C/7-8/insitu53132.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/Dip-C/7-8/insitu53132.bmp) |
| insitu18855 |   Dl    |  7-8  | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/Dl/7-8/insitu18855.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/Dl/7-8/insitu18855.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/Dl/7-8/insitu18855.bmp) |
| insitu53110 |   Dmn   |  7-8  | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/Dmn/7-8/insitu53110.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/Dmn/7-8/insitu53110.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/Dmn/7-8/insitu53110.bmp) |
| insitu67016 |   Dms   |  7-8  | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/Dms/7-8/insitu67016.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/Dms/7-8/insitu67016.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/Dms/7-8/insitu67016.bmp) |
| insitu64380 |   dhd   |  7-8  | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/dhd/7-8/insitu64380.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/dhd/7-8/insitu64380.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/dhd/7-8/insitu64380.bmp) |
| insitu71591 |  disco  |  7-8  | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/disco/7-8/insitu71591.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/disco/7-8/insitu71591.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/disco/7-8/insitu71591.bmp) |

Here, we use the standard name suffixes provided by `findPatterns` command in the following script.



There are 2 scoring modes--pairwise or reference-based.



### Pairwise Mode

All you have to do is specify the input samples' path prefixes. Then the program will give a square matrix.

```bash
$ insituTools score \
	output/insitu67049 output/insitu30437 output/insitu53132 output/insitu18855 \
	output/insitu53110 output/insitu67016 output/insitu64380 output/insitu71591 \
	--outputTablePath output/pairwise.csv
	--noFlipping
```



### Reference-based



```bash
$ insituTools score \
	output/insitu67049 output/insitu30437 output/insitu53132 output/insitu18855 \
	output/insitu53110 output/insitu67016 output/insitu64380 output/insitu71591 \
	--outputTablePath output/reference-based.csv
	--reference 0,1,2
	--noFlipping
```

