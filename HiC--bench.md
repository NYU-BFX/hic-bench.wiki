### HiC-bench: a Hi-C analysis pipeline that allows combinatorial parameter exploration and benchmarking

HiC-bench is a configurable computational pipeline that allows comprehensive and reproducible analysis of Hi-C sequencing data. It has the following characteristics:

- It performs complete Hi-C analysis starting with the alignment of reads (fastq files) and ending with
the annotation of specific interactions, their visualization and enrichment analysis.

- It is the first Hi-C pipeline that integrates TAD calling using published methods and our own
algorithm.

- It performs calculation of boundary scores

- Every pipeline step is followed by summary statistics (when applicable) and visualization of the results.
This allows quality control and facilitates troubleshooting.

- It is fully expandable and customizable. Users can follow the included wrapper script template in order to 
add new tools.

HiC-bench performs alignment, filtering, contact matrix generation and normalization, calling of topological domains (TADs), as well as scoring and annotation of specific interactions using both published tools and our own. We have also embedded various tasks that perform quality assessment and visualization. HiC-bench is implemented as a data flow platform with an emphasis on reproducibility of analyses. Additionally, the user can readily perform parameter exploration and comparison of different methods (e.g. for TAD calling) in a combinatorial fashion that takes into account all desired parameter settings in each pipeline task. This unique feature facilitates the design and execution of complex benchmark studies that may involve combinations of multiple parameter/tool choices in each step. Users can add more tools and operations to our pipeline by creating appropriate wrapper scripts following our script template. Finally, HiC-bench can automatically create a comprehensive analysis report which allows the user to quickly inspect the quality of the datasets and easily browse the results of the analysis. HiC-bench is available as free open-source software on GitHub (https://github.com/NYU-BFX/pipeline-master) and Zenodo (Zenodo URL goes here). 

#### How to run

	This is a code block

#### Help

In the case you encounter problems, please contact Aristotelis Tsirigos (aristotelis.tsirigos at nyumc dot org) or Charalampos Lazaris (Charalampos.Lazaris at med dot nyu dot edu).

#### License

The MIT License (MIT)

Copyright (c) 2016, Charalampos Lazaris, Stephen Kelly, Panagiotis Ntziachristos, Iannis Aifantis and Aristotelis Tsirigos

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

#### Acknowledgements

We are grateful to researchers who have performed the Hi-C experiments analyzed in our study and have made their data publicly available. Aristotelis Tsirigos was supported by a Research Scholar Grant, RSG-15-189-01 - RMC from the American Cancer Society. We would like to thank Dennis Shasha and Juliana Freire for inspiring discussions. We would also like to thank Kadir Caner Akderim for useful discussions on the usage of HiCPlotter. We thank the NYUMC Genome Technology Center (GTC) for expert library preparation and sequencing. This shared resource is partially supported by the Cancer Center Support Grant, P30CA016087, at the Laura and Isaac Perlmutter Cancer Center. We are grateful to the NYUMC Applied Bioinformatics Center (ABC) for providing bioinformatics support and helping with the analysis and interpretation of the data. This work has used computing resources at the High Performance Computing Facility (HPCF) of the Center for Health Informatics and Bioinformatics at the NYU Langone Medical Center. 