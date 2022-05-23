# Project Plan
## Goals
This project is based on the paper "Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico 'Dead Zone'" by Thrash et al., 2017. The aim of this project is to identify differences between taxonomic and metabolic composition of prokaryotic communities from metagenomic and metatranscriptomic analysis of samples from oxic and hypoxic zones in the Northern Gulf of Mexico, due to annual algal blooms and water column stratification.

## Type of Sample
Samples used for sequencing were collected in the Northern Gulf of Mexico, USA. Whole Metadata information can be found in [Table 1](https://github.com/clagovaldivia/genome-project/blob/main/raw_data/Table_1.metadata.txt). Here is summoned important information from metadata table, from which subset was chosen.

| Run        | BioSample    | Bases      | DATASTORE filetype | lib_const_meth | LibrarySource      | source_mat_id |
|------------|--------------|------------|--------------------|----------------|--------------------|---------------|
| SRR4342129 | SAMN05791315 | 5065548142 | fastq,sra          | paired-end     | METAGENOMIC        | D1:DNA        |
| SRR4342130 | SAMN05791316 | 5864791442 | fastq,sra          | paired-end     | METAGENOMIC        | D2:DNA        |
| SRR4342131 | SAMN05791325 | 4,3978E+10 | fastq,sra          | paired-end     | METATRANSCRIPTOMIC | E2A:RNA       |
| SRR4342132 | SAMN05791326 | 2511282180 | fastq,sra          | paired-end     | METATRANSCRIPTOMIC | E4:RNA        |
| SRR4342133 | SAMN05791317 | 6306590086 | fastq,sra          | paired-end     | METAGENOMIC        | D3:DNA        |
| SRR4342134 | SAMN05791318 | 6501094472 | fastq,sra          | paired-end     | METAGENOMIC        | E2:DNA        |
| SRR4342135 | SAMN05791319 | 1,2801E+10 | fastq,sra          | paired-end     | METAGENOMIC        | E2A:DNA       |
| SRR4342136 | SAMN05791320 | 5489779856 | fastq,sra          | paired-end     | METAGENOMIC        | E4:DNA        |
| SRR4342137 | SAMN05791321 | 263546572  | contigs,fastq,sra  | paired-end     | METATRANSCRIPTOMIC | D1:RNA        |
| SRR4342138 | SAMN05791322 | 929167680  | fastq,sra          | paired-end     | METATRANSCRIPTOMIC | D2:RNA        |
| SRR4342139 | SAMN05791323 | 245034080  | contigs,fastq,sra  | paired-end     | METATRANSCRIPTOMIC | D3:RNA        |
| SRR4342140 | SAMN05791324 | 109638126  | contigs,fastq,sra  | paired-end     | METATRANSCRIPTOMIC | E2:RNA        |


## Type of Data

Short-read Illumina reads in a total of six samples were used in the authors research. 
Four represented **hypoxic **profiles **(D2, D3, E2, E4)** and 2 represented **oxic **profiles **(D1, E2A)**. For our study, a subsample was selected in order to perform the analyses:

**DNA samples:**
* SAMN05791315 / SRR4342129 (_1 forward / _2 reverse : paired, trimmed) --> D1 (oxic sample)
* SAMN05791317 --> SRR4342133 (_1 forward / _2 reverse : paired, trimmed) --> D3 (hypoxic sample)

**RNA samples:**
* SAMN05791321 / SRR4342137 (_1 forward / _2 reverse: untrimmed) --> D1
* SAMN05791323 / SRR4342139 (1 forward / 2 reverse: untrimmed) --> D3

### Schedule 

![image](https://user-images.githubusercontent.com/52571513/169411967-18171968-f2b9-45be-8d85-a06184924f50.png)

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
|6  |2    |Bin evaluation         |CheckM                 |Illumina |Completed|NS            |
|7  |2    |Mapping RNA to bins    |BWA and Samtools       |Illumina |Completed|NS            |
|8  |2    |Read coverage          |Samtools               |Illumina |Completed|NS            |
|9  |2    |RNA annotation         |Prokka and EggNOGmapper|Illumina |Completed|NS            |
|10 |2    |Phylogenetic placement |PhyloPhlan             |Illumina |Completed|NS            |
|11 |2    |Extra analyses         |something              |Illumina |Completed|NS            |
|12 |2    |Revision results       |-                      |Illumina |Completed|NS            |
|13 |2    |Answer questions       |-                      |Illumina |Completed|NS            |
|14 |2    |Complete report        |-                      |Illumina |Completed|NS            |
|15 |2    |Prepare presentation   |-                      |Illumina |Completed|NS            |

