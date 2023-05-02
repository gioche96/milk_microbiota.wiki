# Repository for microbiota analysis 🦠
The following repository contains all pipelines and scripts I used to analyse *milk microbiota composition* in sheep and goat breeds. DNA was first extracted from individual milk samples; regions **V3-V4 of 16S** were amplified using a specific PCR-based technique and the amplicons were sequenced through Illumina NovaSeq. The **aim** is to obtain OTU (Operational Taxonomic Unit) tables from raw data, and thus to characterize the milk microbiota at a species-level. 

<br>

**NovaSeq** is the NGS technique used for sequencing these samples. It generates a larger number of reads than MiSeq (~1.000.000 vs ~100.000), due to its greater *depth*. The main practical difference between the two methods is the *flow-cell*: the high-density *flow-cell* of NovaSeq increases the data output and the speed of analysis. In addition, the presence of predefined binding points for the target DNA allows a better accuracy in identifying different spots; in fact, when a DNA fragment binds to the flow-cell, it is recognized on the basis of the first 25 bps, which usually correspond to the primers, and a non-specific binding could lead to two different spots being considered the same. The derived reads are paired-ends type; it means that the reading starts at one read, finishes this direction at the specified read length, and then starts another round of reading from the opposite end of the fragment, obtaining a fragment of both ends and generating high-quality, alignable sequence data.

> <sub>Reference: Singer G. A. C., Fahner N. A., Barnes J. G., McCarthy A. and Hajibabaei M. (2019). Comprehensive biodiversity analysis via ultra-deep patterned flow cell technology: a case study of eDNA metabarcoding seawater. Scientific Reports 9(5991). doi: https://doi.org/10.1038/s41598-019-42455-9 

<br>

The **FastQ** data are usually sent as *.fastq.gz* files, with a forward (R1) and a reverse (R2) reads. The following [Figure 1](#figure-1) describes the structure of a file: the first line contains the read name and some other additional information, the second is the sequence (for this type of analysis we expected around 250 base pairs of length), the fourth line is the base quality.

<p align="center">
<sub>Figure 1. FastQ file structure<sub>
<p align="center">
<a name="figure-1"></a> <img src="https://user-images.githubusercontent.com/129050252/234551104-78273acc-7e80-4ef6-92f9-e1dd7f6f8178.png">
</p>

<br>

## Required software
**FastQC**: it is software primarily used to provide quality control on raw sequence data coming from high-throughput sequencing pipelines. It works on _.fastq.gz_ files, generating a _.zip_ and a _.html_ (online report) files for each sample. [![FastQC](https://img.shields.io/badge/fastqc-v0.11.9-green)](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
> - [Official website](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
> - [Documentation](https://raw.githubusercontent.com/s-andrews/FastQC/master/INSTALL.txt)
> - [Container](https://hub.docker.com/r/biocontainers/fastqc)
> - Singularity: _singularity build fastqc-0.11.9_cv7.sif docker://biocontainers/fastqc:v0.11.9_cv7_

**MultiQC**: it allows generating an overall quality report of all raw sequences, by computing the _.zip_ files generated during the FastQC check. [![MultiQC](https://img.shields.io/badge/multiqc-v1.14-red)](https://multiqc.info/)
> - [Official website](https://multiqc.info/)
> - [Documentation](https://multiqc.info/docs/)
> - Container: _docker run -t -v pwd:pwd -w pwd \ ewels/multiqc ._

**Cutadapt**: it finds and removes adapter sequences, primers, poly-A tails and other types of unwanted sequence from high-throughput sequencing reads. [![Cutadapt](https://img.shields.io/badge/cutadapt-v2.3-yellow)](https://cutadapt.readthedocs.io/en/stable/index.html)
> - [Official website and Documentation](https://cutadapt.readthedocs.io/en/stable/index.html)
> - [GitHub](https://github.com/marcelm/cutadapt/)

**MICCA**: it is one of the pipelines used in microbiota and microbiome analysis. 
> [...]
> MICCA: MICrobial Community Analysis. [![Micca](https://img.shields.io/badge/micca-v.-blue)](https://micca.readthedocs.io/en/latest/)
> documentation: https://micca.readthedocs.io/en/latest/ container from: https://hub.docker.com/r/compmetagen/micca/
> singularity pull docker://compmetagen/micca ##################################### L’importanza di avere dei Containers è quella di poter installare temporaneamente dei software e di poterli utilizzare senza doverli installare nel proprio device (ex: CONDA, SINGULARITY). #####################################

<br>

## Workflow
[_1.quality_check.sh_](https://github.com/gioche96/milk_microbiota/blob/main/1.quality_check.sh)  =  Quality check of the raw sequences (see [_0.fastqc.sh_](https://github.com/gioche96/milk_microbiota/blob/main/0.fastqc.sh) and [_0.multiqc.py_](https://github.com/gioche96/milk_microbiota/blob/main/0.multiqc.py) for independent use).

[_2.rename_and_count.sh_](https://github.com/gioche96/milk_microbiota/blob/main/2.rename_and_count.sh)  =  Changing raw sample names to new names with a predefined format. Reads for each sample are also counted. 

[_3.remove_primers.sh_](https://github.com/gioche96/milk_microbiota/blob/main/3.remove_primers.sh)  =  Removing primers and adapters from raw sequences. 



