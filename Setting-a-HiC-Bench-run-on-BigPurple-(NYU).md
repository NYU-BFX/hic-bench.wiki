## 1) Download and install HiC-Bench
module load git

`git clone --depth 1 https://github.com/NYU-BFX/hic-bench.git`

## 2) Make sample directories

### i) First make a 'fastq' directory in 'hic-bench/pipelines/hicseq-standard/inputs/'

`cd hic-bench/pipelines/hicseq-standard/inputs/`

`mkdir fastq`

### ii) Create directories for every sample/replicate
format recommended: **celltype-treatment-enzyme-replicate**

this directory format will help fill the sample sheet correctly without further modifications

`mkdir ES-untreated-Arima-rep1 ES-untreated-Arima-rep2`

### iii) Populate the sample directories with the fastq files
Here we create symlinks to avoid copying multiple heavy files

`ln -sn /gpfs/data/courses/bmscga2604/chromatin_organization/HiC/ES_rep1/ES-HiC-Arima_1_* ES-untreated-Arima-rep1/`

`ln -sn /gpfs/data/courses/bmscga2604/chromatin_organization/HiC/ES_rep2/ES-HiC-Arima_2_* ES-untreated-Arima-rep2/`

## 3) Create sample sheet

### Go back to 'hic-bench/pipelines/hicseq-standard/inputs/' and run the _create-sample-sheet.tcsh_ script

cd ..

`./create-sample-sheet.tcsh mm10`	# the only argument needed is the genome-build you want to use (e.g: mm10, h19, hg38..)

## 4) Check the sample sheet to make sure it was filled correctly (edit the file manually if it is not)


## 5) Run the pipeline

### Go to the pipeline main directory: 'hic-bench/pipelines/hicseq-standard'

`cd ..`

`./run`

## Some extra comments:

The ./run script will run the pipeline sequentially:

1a, generation (.hic, .h5)

2a. filtering

2b. compile filter statistics

3a. contact matrix generation in binary format (e.g. hic, h5, mcool)

4a. compartments identification

4b. compile compartments statistics

5a. create filtered contact-matrix in 2D format

6a. create IC normalized contact-matrix

... etc

If any error is found at any step the pipeline will stop. If that happens try to find the source of the error (or ask for help). After fixing the problem remove the <step>/results/ directory of the step that failed
and re run the step using the step's own ./run directory.