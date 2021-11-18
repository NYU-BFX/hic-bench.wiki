HiC-Bench is designed to work on the NYULMC HPC BigPurple cluster using the SLURM job scheduler. This pipeline can work in other environments but that would require several modifications.

In this example we show how to set and start a HiC-Bench run on BigPurple using two human embryonic stem cell replicates (ES) from the Apostolou Lab. 

## 1) Download and install HiC-Bench
module load git

`git clone --depth 1 https://github.com/NYU-BFX/hic-bench.git`

## 2) Organize the fastq files

### i) First make a 'fastq' directory in 'hic-bench/pipelines/hicseq-standard/inputs/'

`cd hic-bench/pipelines/hicseq-standard/inputs/`

`mkdir fastq`

### ii) Create directories for every sample/replicate
Format recommended: **celltype-treatment-enzyme-replicate**

This directory format will help fill the sample sheet correctly without further modifications.

`mkdir ES-untreated-Arima-rep1 ES-untreated-Arima-rep2`

### iii) Populate the sample directories with the fastq files
Here we create symlinks to avoid copying multiple heavy files.

`ln -sn /gpfs/data/courses/bmscga2604/chromatin_organization/HiC/ES_rep1/ES-HiC-Arima_1_* ES-untreated-Arima-rep1/`

`ln -sn /gpfs/data/courses/bmscga2604/chromatin_organization/HiC/ES_rep2/ES-HiC-Arima_2_* ES-untreated-Arima-rep2/`

## 3) Create a sample sheet

### Go back to 'hic-bench/pipelines/hicseq-standard/inputs/' and run the _create-sample-sheet.tcsh_ script

cd ..

`./create-sample-sheet.tcsh mm10`	# the only argument required is the genome version (e.g. hg19)

## 4) Check the sample sheet and edit it manually if needed

## 5) Run the alignment step

Go to the alignment step directory: 'hic-bench/pipelines/hicseq-standard/__01-align'

Start the alignment run:

`sbatch submit_run.sh`

## 6) Wait until the alignment is finished. Then run the filtering step.

Go to the filter step directory:

'hic-bench/pipelines/hicseq-standard/__01-align'

Start the alignment run:

`sbatch submit_run.sh`

Once the filtering step has finished then you can run the next steps by following the same instructions: 1) go to next step directory 2) start the step run.


## RUN Running all the steps sequentially:

### Go to the pipeline main directory: 'hic-bench/pipelines/hicseq-standard'

`cd ..`

`sbatch submit_main_run.sh`

## Some extra comments:

The `submit_main_run.sh` script will submit a job to run the pipeline's main `./run` script. This will run the pipeline sequentially:

1a. alignment (e.g. bwa, bowtie2)

2a. filtering

2b. compile filter statistics

3a. contact matrix generation in binary format (e.g. hic, h5, mcool)

4a. compartments identification (e.g. homer, cscore)

4b. compile compartments statistics

5a. create filtered contact-matrix in 2D format

6a. create IC normalized contact-matrix

...

If any error is found at any step of the pipeline the run will stop. If that happens try to find the step that failed and the source of the error. After fixing the problem remove the `<step>/results/` directory of the step that failed and re run that step using the step's own `./run` script: `sbatch <step>/submit_step_run.sh`.