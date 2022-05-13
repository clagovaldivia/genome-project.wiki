# Project Plan
## Goals
This project is based on the paper "Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico 'Dead Zone'" by Thrash et al., 2017. The aim of this project is to identify differences between taxonomic and metabolic composition of prokaryotic communities from metagenomic and metatranscriptomic analysis of samples from oxic and hypoxic zones in the Northern Gulf of Mexico, due to annual algal blooms and water column stratification.

## Type of Sample


## Type of Data

### Schedule 

**Week 1**

* Trimming RNA - Trimmomatic (15')
* Quality control of DNA and RNA (before and after) - fasqc (20')
* DNA Assembly

**Week 2**

* DNA assembly evaluation - Quast (45')
* Binning - Metabat (30`)

**Week 3**

* Bin evaluation - CheckM (2h).
* Mapping RNA to bins with **BWA **(6 h) and samtools?.

**Week 4**

* Read coverage - samtools?
* RNA annotation - **Prokka **(1 hour) and **EggNOGmapper **(1 hour).

**Week 5**

* Phylogenetic placement - PhyloPhlan(6 hours).
* Extra analyses?

**Week 6**

* Final evaluation
* Answer questions
* Prepare presentation
Complete the report. Megahit

|Day|Hours|Process                |Software               |Data type|Status     |Estimated time|
|---|-----|-----------------------|-----------------------|---------|-----------|--------------|
|1  |2    |Project Planning       |-                      |-        |Completed  |NS            |
|2  |2    |DNA assembly           |FastQC                 |Illumina |Completed|NS            |
|3  |2    |                       |Trimmomatic            |Illumina |Completed|NS            |
|4  |2    |DNA assembly evaluation|Quast                  |Illumina |Completed|NS            |
|5  |2    |Binning                |Metabat                |Illumina |Completed|NS            |
|6  |2    |Bin evaluation         |CheckM                 |Illumina |Incompleted|NS            |
|7  |2    |Mapping RNA to bins    |BWA and Samtools       |Illumina |Incompleted|NS            |
|8  |2    |Read coverage          |Samtools               |Illumina |Incompleted|NS            |
|9  |2    |RNA annotation         |Prokka and EggNOGmapper|Illumina |Incompleted|NS            |
|10 |2    |Phylogenetic placement |PhyloPhlan             |Illumina |Incompleted|NS            |
|11 |2    |Extra analyses         |something              |Illumina |Incompleted|NS            |
|12 |2    |Revision results       |-                      |Illumina |Incompleted|NS            |
|13 |2    |Answer questions       |-                      |Illumina |Incompleted|NS            |
|14 |2    |Complete report        |-                      |Illumina |Incompleted|NS            |
|15 |2    |Prepare presentation   |-                      |Illumina |Incompleted|NS            |

