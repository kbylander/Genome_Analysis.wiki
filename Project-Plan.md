# Project plan
This project is aiming to create a de novo assembly, annotation of functional genes and differential expression will be performed. Transcriptomics of _Leptospirillum ferriphilum_ in two separate conditions will be performed if possible.

_L. ferriphilum_ is a common contender for bioleaching of low grade copper, often from Chalcopyrite. Which increases in importance since high grade ores are less prominent and more enviromental options are sought after (3). However methods to perform bioleaching are yet to be fully explored, due to, for example, lack of high quality genome assemblies of species of interest, such as _L. ferriphilum_ (1).

***

## Method of analysis
The data used in this report are sourced from "Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-
Oxidizing Model Species _Leptospirillum ferriphilumT_" (1), where the genome assembly data consists of long read DNA acquired and short read RNA is used for expression analysis. Most algorithms are run in UPPMAX and consists of following steps:

### Genome assembly:
1. Genome assembler & read quality controll: Canu (Estimated run time: 11,5 h)
> Assembler designed for long reads, has a process of three steps: correction, trimming and assembly. Outputs a fasta file. 
2. Assembly evalutation: Performed on Quast or MUMmerplot. (Estimated run time: < 30 min)
> MUMmerplot is mainly used for genome comparison and outputs pairwise alignment files. While Quast evaluates the assembled genome quality with or without a reference genome. Quast is applicable for comparisons between genomes as well and Outputs a evaluation report. (multiple formats possible such as .txt, .html, .pdf etc)
3. Functional annotation: Prokka or eggNOG-mapper (Estimated run time, Prokka: < 5 min, eggNOG-mapper: 1 h) 
> Prokka provides whole genome annotation and supports prokaryotic genomes. eggNOG-mapper is another fast annotation tool. Both tools outputs annotation file (multiple formats supported)
4. Synteny comparison: BLAST
> Outputs alignment scores and synteny information. 

### Differential expression and transcriptomics analysis:
1. Quality controll (pre-trimming): FASTQC
2. Preprocessing: Trimmomatic (Estimated run time: 15 min per file)
> A tool for trimming Illumina reads to enchance its quality. Outputs read files, depending on single/paired end reads.
2. 1. Quality controll (post-trimming): FASTQC
3. Aligner: BWA (Estimated run time: 5 h)
> For mapping divergent sequences against reference genome. Previously generated genome assembly will be used as reference. 
3. Counting reads per gene: HTSeq (Estimated run time: 8h)
4. Expression Analysis: DESeq2
> Tool for analysising high throughput sequencing data. Outputs differential expression data. This is done in R.
***

## Planning
In order to finnish the analysis in time, a major focal point will be analysis with lenghty run time, Canu, BWA and HTSeq. 
* Genome assembly and annotation to be done before the 20th of April
* Comparative genomics to be done before the 28th of April
* RNA mapping to be done before 12th of May. 

***

## Data management
I will use Github as file management and documentation, also utilising their project board to keep track of my progress. A folder system and important features in my Project organisation will be listed here:
* Metadata will be stored using some spreadsheets tool (google sheets, excel etc.)
* Raw data files will be stored in a separate folder and will not be manipulated. Data and code will be separated.
* Raw data or results will not be uploaded to github.
* Code files will be uploaded to Github.
* Informative names will be applied to files and folders. 
* README files describing codes used in the analysis on GitHub.
* Wiki pages, discussing results on GitHub.
* Project board for organisational purposes, on GitHub. 

***