# Introduction

This page introduces the most standard pipeline for our user to process a batch of image data and score and compare their patterns. Sample data are given in our [repo](https://github.com/zzhmark/insitu-tools/tree/main/data), which are all downloaded from [FlyExpress 7](www.flyexpress.net). Have fun!



# Image processing

You can either process the images step-by-step or use the all-in-one command. Outputs of this part are meant for scoring and comparison between different samples. There are many options in this part that you can customize for different missions to enhance performance or efficiency.



## Option1: Step-by-step

This pipeline consists of 4 steps. Normally, each of them should take the result of the previous step as their input. They also produce images to visualize their results, but you can choose to skip this by omitting their output paths. The output files are stored in:

```bash
$ OUTPUT_DIR=examples/output/step-by-step
```



### Foreground Extraction

The first step is to extract the the foreground of the embryo based on differences in local standard deviation and remove the background of the image. Details are described in _[Command: extract](https://github.com/zzhmark/insitu-tools/wiki/Command:-extract)_.

<p align="center">
<img src="https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/DNaseII/7-8/insitu67049.bmp" alt="The Input Image" style="zoom:200%;" />
</p>
<p align="center">
The Input Image: <b>insitu67049.bmp</b>
</p>

Use the subcommand `extract` by specifying the path to the input image shown above and the output path of the foreground mask shown below. In this case no output image is generated because the image provided has already had a blank background. To change the behavior of the algorithm that computes the local standard deviation, you can specify the flags `--filterSize` for the size of the local region, and `--threshold` for the lowest standard deviation of the foreground.



```bash
$ insituTools extract \
	--inputImage data/DNaseII/7-8/insitu67049.bmp \
	--outputMask $OUTPUT_DIR/insitu67049_mask.bmp
```

<p align="center">
<img src="https://raw.githubusercontent.com/zzhmark/insitu-tools/main/examples/output/step-by-step/insitu67049_mask.bmp" alt="The Foreground Mask" style="zoom:200%;" />
</p>

<p align="center">
The Foreground Mask: <b>insitu67049_mask.bmp</b>
</p>

The output is saved as a grayscale image that has values of either 0 or 255. The foreground value is 255. The image and the mask are both useful in the next step.



### Registration

Registration is an assembly of a series of treatments--**color transforming**, **intensity rescaling**, **rotation**, **resizing**, and **down sampling**--whose definitions and effects are described in this _[Command: register](https://github.com/zzhmark/insitu-tools/wiki/Command:-register)_. Each of these treatments is optional, and by default, they are all executed. Just specify the paths to the input pair of image and mask and their output pair. Note that the `--outputImage` option here is not optional.

``` bash
$ insituTools register \
	--inputImage data/DNaseII/7-9/insitu67049.bmp \
	--inputMask $OUTPUT_DIR/insitu67049_mask.bmp \
	--outputImage $OUTPUT_DIR/insitu67049_registered.bmp \
	--outputMask $OUTPUT_DIR/insitu67049_mask_registered.bmp \
	--noRotation
```

<p align="center">
<img src="https://raw.githubusercontent.com/zzhmark/insitu-tools/main/examples/output/step-by-step/insitu67049_registered.bmp" alt="The Registered Image" style="zoom:200%;" />
</p>

<p align="center">
The Registered Image: <b>insitu67049_registered.bmp</b>
</p>

As the provide images are already perfectly registered to the same orientation and assume identical images sizes, rotation and resizing are skipped, by specifying the `--noRotation` flag and omitting the `--targetSize` option.



### Global GMM Fitting

This step commits pixel segmentation based on grayscale, combining the gaussian mixture model with expectation maximization algorithm, as described in _[Command: globalGMM](https://github.com/zzhmark/insitu-tools/wiki/Command:-globalGMM)_. 

```bash
$ insituTools globalGMM \
	--inputImage $OUTPUT_DIR/insitu67049_registered.bmp \
	--inputMask $OUTPUT_DIR/insitu67049_mask_registered.bmp \
	--outputMask $OUTPUT_DIR/insitu67049_mask_reduced.bmp \
	--outputLabel $OUTPUT_DIR/insitu67049_label_global.bmp \
	--outputLevels $OUTPUT_DIR/insitu67049_levels_global.txt \
	--downSampleFactor 5 \
	--outputImage $OUTPUT_DIR/insitu67049_global.bmp
```

<p align="center">
<img src="https://raw.githubusercontent.com/zzhmark/insitu-tools/main/examples/output/step-by-step/insitu67049_global.bmp" alt="The Global Segmentation Result" style="zoom:200%;" />
</p>

<p align="center">
The Global Segmentation Result: <b>insitu67049_global.bmp</b>
</p>

The output image shows how the foreground pixels are clustered on the original image. The other outputs, the label and the levels, stores the labeling mask and the mean value of each cluster respectively. To reduce the computation complexity, the `--downSampleFactor` is specified as 5. Down sampling can also eliminate local noise and make the the shape of the extracted patterns simpler. As the results of down sampling is used also in the local fitting step, these effects is passed on hereafter.



### Local GMM Fitting

This step commits pixel segmentation based on grayscale differences and location, using an adaptive gaussian mixture model algorithm. You can find more explanation in _[Command: localGMM](https://github.com/zzhmark/insitu-tools/wiki/Command:-localGMM)_.

```bash
$ insituTools localGMM \
	--inputImage $OUTPUT_DIR/insitu67049_registered.bmp \
	--inputLabel $OUTPUT_DIR/insitu67049_label_global.bmp \
	--inputLevels $OUTPUT_DIR/insitu67049_levels_global.txt \
	--outputLabel $OUTPUT_DIR/insitu67049_label_local.bmp \
	--outputLevels $OUTPUT_DIR/insitu67049_levels_local.txt \
	--outputImage $OUTPUT_DIR/insitu67049_local.bmp
```

<p align="center">
<img src="https://raw.githubusercontent.com/zzhmark/insitu-tools/main/examples/output/step-by-step/insitu67049_local.bmp" alt="The Local Segmentation Result" style="zoom:200%;" />
</p>

<p align="center">
The Local Segmentation Result: <b>insitu67049_local.bmp</b>
</p>

The output image shows how the foreground pixels are clustered on the original image. The local result is a further segmentation of the global one. Its output is also comparable to that of its counterpart.



## Option2: All-in-one

To make it easy and quick for users to produce results that are useful for scoring, the above steps are concatenated into a single command `findPatterns`, whose details are listed in _[Command: findPatterns](https://github.com/zzhmark/insitu-tools/wiki/Command:-findPatterns)_. This command takes a load of options, many of which are inherited from the step-by-step commands, but it also saves arguments specifying inputs and outputs since no intermediate files are generated, thus in some sense, also saving some time and space. The output files are stored in:

```bash
$ OUTPUT_DIR=examples/output/all-in-one
```



Here, the above workflow is reapplied to the same image sample equivalently.

```bash
$ insituTools findPatterns \
	--inputImage data/DNaseII/7-8/insitu67049.bmp \
	--outputDirectory $OUTPUT_DIR \
	--downSampleFactor 5 \
	--noRotation --noRemoveBackground
```

By default, without specifying the `--saveImage` flag, **no visualization will be done for efficiency**, but other results are identical to those above.

In the all-in-one cases, output files are named in the same manner, combining a user-provided prefix and fixed unique suffixes for each. If omitted, the prefix will be inferred from the input image. The output files' suffixes are listed as follows:

| Suffix                | Meaning                                               | Counterparts in Step-by-step  |
| :-------------------- | ----------------------------------------------------- | ----------------------------- |
| _extract_image.bmp    | The optional image output in the extraction step.     | Does not exist.               |
| _register_image.bmp   | The compulsory image output in the registration step. | insitu67049_registered.bmp    |
| _globalGMM_image.bmp  | The optional image output in the global fitting step. | insitu67049_label_global.bmp  |
| _localGMM_image.bmp   | The optional image output in the local fitting step.  | insitu67049_label_local.bmp   |
| _mask.bmp             | The mask generated in global fitting, down sampled.   | insitu67049_mask_reduced.bmp  |
| _globalGMM_label.bmp  | The label mask output from global fitting.            | insitu67049_label_global.bmp  |
| _localGMM_label.bmp   | The label mask output from local fitting.             | insitu67049_label_local.bmp   |
| _globalGMM_levels.txt | The txt file storing levels for global fitting.       | insitu67049_levels_global.txt |
| _localGMM_levels.txt  | The txt file storing levels for local fitting,.       | insitu67049_levels_local.txt  |



# Scoring

Scoring means to give the similarity between samples, so when it comes to scoring, it means that we have already had a bunch of image samples processed as above illustrated. The scoring usages and algorithm is discussed in detail in [Command: score](https://github.com/zzhmark/insitu-tools/wiki/Command:-score).

Suppose we've had several embryo samples processed, whose IDs are ***insitu67049***, ***insitu30437***, ***insitu53132***, ***insitu18855***, ***insitu53110***, ***insitu67016***, ***insitu64380***, ***insitu71591***. Their metadata and processed images are displayed in the table below:

|     ID      |  Gene   | Stage |                          Raw Image                           |                      Global GMM Result                       |                       Local GMM Result                       |
| :---------: | :-----: | :---: | :----------------------------------------------------------: | :----------------------------------------------------------: | :----------------------------------------------------------: |
| insitu67049 | DNaseII |  7-8  | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/DNaseII/7-8/insitu67049.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/examples/output/step-by-step/insitu67049_global.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/examples/output/step-by-step/insitu67049_local.bmp) |
| insitu30437 |   Dif   |  7-8  | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/Dif/7-8/insitu30437.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/examples/output/step-by-step/insitu30437_global.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/examples/output/step-by-step/insitu30437_local.bmp) |
| insitu53132 |  Dip-C  |  7-8  | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/Dip-C/7-8/insitu53132.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/examples/output/step-by-step/insitu53132_global.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/examples/output/step-by-step/insitu53132_local.bmp) |
| insitu18855 |   Dl    |  7-8  | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/Dl/7-8/insitu18855.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/examples/output/step-by-step/insitu18855_global.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/examples/output/step-by-step/insitu18855_local.bmp) |
| insitu53110 |   Dmn   |  7-8  | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/Dmn/7-8/insitu53110.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/examples/output/step-by-step/insitu53110_global.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/examples/output/step-by-step/insitu53110_local.bmp) |
| insitu67016 |   Dms   |  7-8  | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/Dms/7-8/insitu67016.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/examples/output/step-by-step/insitu67016_global.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/examples/output/step-by-step/insitu67016_local.bmp) |
| insitu64380 |   dhd   |  7-8  | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/dhd/7-8/insitu64380.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/examples/output/step-by-step/insitu64380_global.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/examples/output/step-by-step/insitu64380_local.bmp) |
| insitu71591 |  disco  |  7-8  | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/data/disco/7-8/insitu71591.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/examples/output/step-by-step/insitu71591_global.bmp) | ![](https://raw.githubusercontent.com/zzhmark/insitu-tools/main/examples/output/step-by-step/insitu71591_local.bmp) |

While the above examples show successful results of segmentation, there are also false positive patterns induced by little staining. Be careful with these samples when you put the algorithm into practice.

The `score` subcommand runs by given a list of input path prefixes to infer the necessary inputs, as illustrated by the outputs of the all-in-one option. It can also accept arguments to customize the suffixes of the inputs. Here, we just use the default name suffixes provided by `findPatterns` command as the input suffixes in the following scripts.

Here are 2 scoring modes, **pairwise** or **reference-based**. In fact, the former is an instance of the latter one, but let's just take a look at how they are used anyway.



### Pairwise Mode

All you need to do is to specify the input samples' path prefixes, and the output path. Then the program will give a square matrix.

```bash
$ insituTools score \
	output/all-in-one/insitu67049 output/all-in-one/insitu30437 \
	output/all-in-one/insitu53132 output/all-in-one/insitu18855 \
	output/all-in-one/insitu53110 output/all-in-one/insitu67016 \
	output/all-in-one/insitu64380 output/all-in-one/insitu71591 \
	--outputTablePath output/scores/pairwise.csv
	--noFlipping
```

Since the images are already registered perfectly, we omit flipping. Flipping is useful as the normal registration algorithm cannot differentiate between different orientations. Here is the table:

|                 | insitu67049             | insitu30437              | insitu53132             | insitu18855             | insitu53110             | insitu67016             | insitu64380             | insitu71591             |
| --------------- | ----------------------- | ------------------------ | ----------------------- | ----------------------- | ----------------------- | ----------------------- | ----------------------- | ----------------------- |
| **insitu67049** | 1\.0                    | 0\.00015136691374910551  | 0\.00022879243566383854 | 5\.655016874286684e\-16 | 0\.00015839633860158432 | 0\.0002450681250928838  | 0\.00013914869387071877 | 6\.67993174033243e\-05  |
| **insitu30437** | 0\.00013118465858255813 | 1\.0                     | 0\.0006538704819358861  | 3\.19861619269241e\-17  | 0\.0011656251749200173  | 0\.0                    | 7\.149501246865438e\-05 | 0\.0                    |
| **insitu53132** | 0\.000270391060329991   | 0\.0008916415662762084   | 1\.0                    | 0\.0005094345606984259  | 0\.0002565031416736649  | 0\.00039735868861483746 | 0\.0009967820227767086  | 0\.0007332608449936499  |
| **insitu18855** | 5\.655016874286684e\-16 | 3\.6907109915681654e\-17 | 0\.00043106001289866806 | 1\.0                    | 0\.0015041314547694497  | 0\.0                    | 0\.00022544222657462068 | 0\.0002702033796800286  |
| **insitu53110** | 0\.00022879471131339959 | 0\.0019427086248666955   | 0\.00031350383982336826 | 0\.0021726343235558714  | 1\.0                    | 0\.00020760837534576765 | 0\.00102466148312512    | 0\.0017073193558078288  |
| **insitu67016** | 0\.00018740503683573463 | 0\.0                     | 0\.0002571144455743066  | 0\.0                    | 0\.00010991031635952405 | 1\.0                    | 0\.0001296796466934973  | 6\.555364575990605e\-05 |
| **insitu64380** | 0\.00012059553468795627 | 7\.149501246865438e\-05  | 0\.0007309734833695863  | 0\.00019538326303133793 | 0\.000614796889875072   | 0\.00014697026625263028 | 1\.0                    | 0\.00013459846868111284 |
| **insitu71591** | 7\.236592718693465e\-05 | 0\.0                     | 0\.0006721557745775125  | 0\.00029272032798669765 | 0\.0012804895168558716  | 9\.286766482653358e\-05 | 0\.00016824808585139107 | 1\.0                    |

### Reference-based Mode

More than the above options, this time you only have to give the reference index for reference-based scoring.

```bash
$ insituTools score \
	output/all-in-one/insitu67049 output/all-in-one/insitu30437 \
	output/all-in-one/insitu53132 output/all-in-one/insitu18855 \
	output/all-in-one/insitu53110 output/all-in-one/insitu67016 \
	output/all-in-one/insitu64380 output/all-in-one/insitu71591 \
	--outputTablePath output/scores/reference-based.csv
	--reference 0,2,4
	--noFlipping
```

Here is the table:

|                 | insitu67049             | insitu30437             | insitu53132             | insitu18855             | insitu53110             | insitu67016            | insitu64380             | insitu71591            |
| --------------- | ----------------------- | ----------------------- | ----------------------- | ----------------------- | ----------------------- | ---------------------- | ----------------------- | ---------------------- |
| **insitu67049** | 1\.0                    | 0\.00015136691374910551 | 0\.00022879243566383854 | 5\.655016874286684e\-16 | 0\.00015839633860158432 | 0\.0002450681250928838 | 0\.00013914869387071877 | 6\.67993174033243e\-05 |
| **insitu53132** | 0\.00038655955349977024 | 0\.001326342051337027   | 1\.0                    | 0\.000915977233351282   | 0\.0004632093705464602  | 0\.0004007906813943396 | 0\.0010149420003878777  | 0\.001206908752957048  |
| **insitu53110** | 0\.00045450613524456    | 0\.004760299333119075   | 0\.0012284143665373182  | 0\.00261187977467693    | 1\.0                    | 0\.0008556504748389107 | 0\.004226262920045669   | 0\.002992123298616158  |

Note, when the output path is omitted, the table will be printed directly to standard IO as a matrix. We also provide the option to operate and save the table as a sparse matrix using `scipy` functions to help save memory and time. 



## Appendix

All shell scripts, sample data and outputs for this example can be found in our [Github repo](https://github.com/zzhmark/insitu-tools/tree/main/), under the [data](https://github.com/zzhmark/insitu-tools/tree/main/data) and [example](https://github.com/zzhmark/insitu-tools/tree/main/examples) folder. Since the `fire` module is unable to process whitespaces correctly under some conditions, it is advised to ensure there's none in the project's path.