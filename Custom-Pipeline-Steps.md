# Overview

An overview of creating a custom pipeline step can be found here:

https://github.com/NYU-BFX/hic-bench_documentation/blob/master/HiC-Bench_manual.pdf

The following basic steps should be taken to create a custom pipeline step:

- Copy an existing step as a template
- Set the input directories (’inpdirs’)
- Edit the `run` file and add needed parameter files
- Add a script in the code directory containing the commands needed to run the programs used in the
pipeline step
- Update the new pipeline step name and add it to the entries in the index.txt and as a symlink in the
parent level of the analysis directory

# Example

In this example, we will create a pipeline step within a currently existing analysis project. This new pipeline step will generate a plot displaying the number of peaks per sample. 

## Copying existing step

To start with, we will copy the `align-stats` step, which generates a plot from alignments, and is a similar task to what we intend to do.

```
SmithLab-ChIPSeq_2016-12-02/pipeline$ ll
total 486K
drwxr-xr-x 20 kellys04  608 Dec  5 20:48 .
drwxr-xr-x  7 kellys04  734 Dec  5 09:01 ..
drwxr-xr-x  5 kellys04  168 Dec  2 18:53 align
drwxr-xr-x  6 kellys04  193 Dec  2 18:53 align-stats
lrwxrwxrwx  1 kellys04    7 May 20  2016 code -> ../code
lrwxrwxrwx  1 kellys04   12 Mar 12  2016 code.main -> ../code.main
drwxr-xr-x  6 kellys04  193 Dec  2 20:41 diffbind
drwxr-xr-x  5 kellys04  168 Dec  2 19:13 fastqc

SmithLab-ChIPSeq_2016-12-02/pipeline$ cp -vr align-stats count_peaks

SmithLab-ChIPSeq_2016-12-02/pipeline$ ll
total 486K
drwxr-xr-x 20  608 Dec  5 20:48 .
drwxr-xr-x  7  734 Dec  5 09:01 ..
drwxr-xr-x  5  168 Dec  2 18:53 align
drwxr-xr-x  6  193 Dec  2 18:53 align-stats
lrwxrwxrwx  1    7 May 20  2016 code -> ../code
lrwxrwxrwx  1   12 Mar 12  2016 code.main -> ../code.main
drwxr-x---  6  193 Dec  5 21:19 count_peaks
drwxr-xr-x  6  193 Dec  2 20:41 diffbind
drwxr-xr-x  5  168 Dec  2 19:13 fastqc

```

## Set input directories

We need to make a symlink in the `inpdirs` directory to the directory from which to gather input files, and remove links to directories that will not be used. 

```
SmithLab-ChIPSeq_2016-12-02/pipeline$ cd count_peaks/

SmithLab-ChIPSeq_2016-12-02/pipeline/count_peaks$ ll
total 106K
drwxr-x---  6 kellys04   193 Dec  5 21:19 .
drwxr-xr-x 20 kellys04   608 Dec  5 20:48 ..
lrwxrwxrwx  1 kellys04    15 Dec  5 20:48 clean.tcsh -> code/clean.tcsh
lrwxrwxrwx  1 kellys04     7 Dec  5 20:48 code -> ../code
drwxr-x---  2 kellys04    27 Dec  5 20:48 errors
drwxr-x---  2 kellys04    23 Dec  5 20:49 inpdirs
lrwxrwxrwx  1 kellys04     9 Dec  5 20:48 inputs -> ../inputs
drwxr-x---  2 kellys04    38 Dec  5 20:48 params
drwxrwx---  4 kellys04    59 Dec  5 21:19 results
-rwxr-x---  1 kellys04  1.2K Dec  5 21:20 run

SmithLab-ChIPSeq_2016-12-02/pipeline/count_peaks$ ll inpdirs/
total 38K
drwxr-x--- 2 kellys04   23 Dec  5 20:49 .
drwxr-x--- 6 kellys04  193 Dec  5 21:19 ..
lrwxrwxrwx 1 kellys04   11 Dec  5 20:49 align -> ../../align

SmithLab-ChIPSeq_2016-12-02/pipeline/count_peaks$ cd inpdirs/

SmithLab-ChIPSeq_2016-12-02/pipeline/count_peaks/inpdirs$ ln -s ../../peaks

SmithLab-ChIPSeq_2016-12-02/pipeline/count_peaks/inpdirs$ rm -f align

SmithLab-ChIPSeq_2016-12-02/pipeline/count_peaks/inpdirs$ ll
total 38K
drwxr-x--- 2 kellys04   23 Dec  5 20:49 .
drwxr-x--- 6 kellys04  193 Dec  5 21:19 ..
lrwxrwxrwx 1 kellys04   11 Dec  5 20:49 peaks -> ../../peaks

 ```
## Edit ’run’ Script

The `run` script, located in the parent pipeline step directory, is used to run the individual pipeline step. Next we will show what the edited `run` script looks like for this step, with additional markup for explanation. 

The `run` script location:

```
SmithLab-ChIPSeq_2016-12-02/pipeline/count_peaks$ ll
total 106K
...
-rwxr-x---  1 kellys04  1.2K Dec  5 21:20 run
```



