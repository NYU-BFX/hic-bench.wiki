The ChIP-Seq pipeline component of HiC-Bench includes the ability to create an automated report ([example shown here](https://github.com/NYU-BFX/hic-bench_documentation/blob/master/chipseq-report-CTCF.pdf)) of analysis results by creating a beamer style PDF slideshow presentation using R, knitr, and LaTeX (using pdflatex). This feature uses special labels included in the 'run' files for each pipeline step to specify items to include in the report. The source code for the report is stored in the file 'report.Rnw' in the 'report' directory of the pipeline. Upon document compilation, the 'index.txt' file is parsed to find pipeline steps which are eligible for inclusion in the report (i.e. they are not commented out with a preceding '#' character in the document). For each included pipeline step, the corresponding 'run' file is parsed to find items listed for inclusion. Typical items include parameters used in the pipeline step execution, and relevant figures produced from the results. 
 
An example of these labels can be seen below, in the header from the 'run' file for the default PCA step,`run-pca.tcsh`:

```
#!/bin/tcsh
source ./code/code.main/custom-tcshrc      # customize shell environment

##
## USAGE: run-pca.tcsh [--dry-run]
##

# ~~~ Entries for auto-report ~~~ #
#DESCRIPTION: This step of the pipeline performs PCA.
#TITLE: PCA
#FIGURE: report_qnorm_page3.pdf
#PARAMS: params.standard.tcsh
# ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ #

```

The following items are included:
- `#TITLE: ` ; A character string representing the title to be printed at the top of the slide and in the navigation sidebar. This should be very brief and typically represents the name of the pipeline step.
- `#DESCRIPTION: ` A character string representing a description of the pipeline step, to be printed on the first slide for the corresponding section of the report.
- `#FIGURE: ` ; a list of figures to be included in the report, separated by spaces. Compatible image types include .pdf, .png, and .jpg, as dictated by LaTeX. To avoid programming errors, the report checks for the existence of the given figures before attempting to place them in the document, therefore the absence of an expected figure in the report can suggest a 'silent error' during pipeline execution whereby figures were not generated but the pipeline continued to completion.
- `#PARAMS: ` ; a list of parameters files to be printed within the report, separated by spaces. 

In addition to these labels, information is also utilized from the 'project_info.txt' file located in the parent directory of the analysis. This information will change for each analysis project and so must be set manually for the report generation to succeed. The default contents of this file are as such:

```
PROJECT-DIR: /project/dir

PROJECT-ID: Project_ID_ChIP-Seq

PROJECT-ID-SHORT: ChIP-Seq_ID

REPORT-AUTHOR: John Doe

REPORT-AUTHOR-EMAIL: jdoe20@nyumc.org

PI-NAME: Dr. X

```

The following items are included:
- `PROJECT-DIR: ` ; The path to the parent directory of the analysis, which also corresponds to the directory holding the 'project_info.txt' file. 
- `PROJECT-ID: ` ; The unique identifier used for the project, to be printed on the title slide.
- `PROJECT-ID-SHORT: ` ; A very short ID to be printed in the sidebar of the presentation.
- `REPORT-AUTHOR: ` ; The name of the author to be printed on the title slide.
- `REPORT-AUTHOR-EMAIL: ` ; The email address to be printed on the title slide.
- `PI-NAME: ` ; The name of the PI to be printed on the title slide.

Due to the programmatic nature of report generation, it is important to note the syntax of these labels, which must be preserved when updating and customizing the report contents. In particular, note the trailing space after every `:` character, and the lack of a space between the `#` character and the label name in the run file (e.g. `#FIGURE: `). The `#FIGURE: ` and `#PARAMS: ` entries can take a list of files, which should be specified like this:

```
#FIGURE: figure1.pdf figure2.png figure3.jpg

```

Compilation of the report will require the `knit()` command in R's knitr package, and the `pdflatex` command on the command line. For example:

```
$ # load R on the terminal
$ R 
> # load the knitr package
> library("knitr")
> # 'knit' the .Rnw file, this will create a .tex file as output
> knit("report.Rnw")
> # quit R and return to the shell
> quit()
$ # compile the TeX file with pdflatex
$ pdflatex report.tex
$ # compile again to fill in the Table of Contents, page numbers, etc., in the document
$ pdflatex report.tex

```

Remember that when compiling a LaTeX document from the command line, the final TeX compilation step must be repeated 2-3 times in order to complete the process; this is not an error, but an inherent part of the program. 

Alternatively, a version of Rstudio with the appropriate dependencies and directory access can be used for document compilation as well.

---

We used the ChIP-seq capabilities of HiC-bench to analyze publicly available CTCF data. 