This pipeline performs a differential analysis of TAD boundary insulation scores between two samples. It was designed to use output files produced by the HiC-Bench pipeline. It uses the domains (TADs) identified by the Crane method (domains.k=001.bed) and the 'ratio' insulation scores produced in the /boundary-scores-pca step (matrix.ratio.k=001.tsv).

This tool generates a table with the insulation metrics for each boundary, a volcano-plot, a boxplot and three bed files with the boundary coordinates of the boundaries classified as 'increased', 'stable' and 'decreased' insulation-wise.

-------------------------------------------------------------------------------------

RUN:

Rscript diff.boundaries.r <condition1.name> <condition2.name> <condition1.domains.file <condition2.domains.file> <ratio.scores.file>

Notes:
- the ratio scores file (matrix.ratio.k=001.tsv) is generated in the 'boundary-scores-pca' step of HiC-Bench.
- the domains bed files (domains.k=001.bed) are generated in the 'domains' step of HiC-Bench. Make sure you use the domains identified using the Crane method (must set the params.crane.ins_0500K.tcsh file in /domains/params/ directory.


-------------------------------------------------------------------------------------
RUN TEST SET:

`git clone https://github.com/javrodriguez/Diff-Boundaries.git`

`cd Diff-Boundaries/`

`Rscript diff.boundaries.r PDX.D PDX.t1416 ./test_data/domains/PDX-D/domains.k\=001.bed ./test_data/domains/PDX-t1416/domains.k\=001.bed ./test_data/boundary-scores-pca/matrix.ratio.k\=001.tsv `

-------------------------------------------------------------------------------------

Computation schematics:

<img width="1379" alt="diff_boundaries" src="https://user-images.githubusercontent.com/28984720/178280680-50361f7a-0a51-4936-9ff6-8b57a672869e.png">
