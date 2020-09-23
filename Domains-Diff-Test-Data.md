# INSTRUCTIONS

## Run the pipeline using a test data set from _Mayilaadumveettil et al., 2020_.

a) Download the test data manually from https://bit.ly/domainsDiffTest or:

`wget https://bit.ly/domainsDiffTest`

b) Decompress the test data:

`tar xvzf domains-diff-test.tar.gz`

c) run the analysis:

`cd domains-diff-test`

`./run.sh PARAMS/params-test.sh`

## Run the pipeline using custom data. 

1) Follow steps a) and b)

2) Create a custom params file in the PARAMS/ directory. You can create a copy of the test params file provided in PARAMS/ (params-test.sh) and edit the parameters variables.

3) Run the analysis:

`./run.sh <CUSTOM-PARAMS-FILE>`


Note: 

This pipeline requires hic contact matrices in the same format that HiC-Bench produces. You can check this format in the test data provided in TEST/matrix-ic/. The matrix files must be named like in 'matrix.chr1.tsv', one file per chromosome.

In the first step this pipeline identifies common tads that are present in both samples according to the criteria specified in the params file. For this, it requires bed files with the TAD coordinates for each sample. This is if you want to perform the analysis on the common tads. If you want to focus the analysis in a custom set of tads you must set the <domains1> and <domains2> parameters for the same bed file. For example, you might want to perform the analysis on all the tads identified in the control/reference sample or on each sample's tads separately. 

## Output

The pipeline produces results_*.tsv files with the differential tad activity metrics. It includes gene annotation for every TAD and boxplots, volcano plots and scatter plots.

Following you can see the plots produced in the test data. In this dataset we compare the tad activity changes in a mESC cell line after depletion of the CTCF gene (B.I) against a wild type mESC with normal expression of the CTCF protein (B.UI):

Boxplot:

![final_results_mean-TAD_activity](https://user-images.githubusercontent.com/28984720/93962583-24bbdf00-fd29-11ea-9415-6c363121f260.png)

Volcano plot:
![final_results_volcano_TADs](https://user-images.githubusercontent.com/28984720/93962762-8714df80-fd29-11ea-88b0-bb27e8819d1e.png)

Scatter plot:

![final_results_scatter_meanTadActivity](https://user-images.githubusercontent.com/28984720/93962930-ee329400-fd29-11ea-92ce-31f86bcb3c17.png)
