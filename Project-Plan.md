# Project plan
This project is aiming to create a de novo assembly and annotation of functional genes. Further exploration of the differential expression and transcriptomics of _Leptospirillum ferriphilum_ in two separate conditions will be performed if possible.

_L. ferriphilum_ is a common contender for bioleaching of low grade copper, often from Chalcopyrite. Which increases in importance since high grade ores are less prominent and more enviromental options are sought after (Wang et al. 2018). However methods to perform bioleaching are yet to be fully explored, due to, for example, lack of high quality genome assemblies of species of interest, such as _L. ferriphilum_.

## Method of analysis
The data used in this report are sourced from "Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-
Oxidizing Model Species _Leptospirillum ferriphilumT_" (Christel et al. 2017), where the genome assembly data consists of long read DNA acquired and short read RNA is used for expression analysis. Most algorithms are run in UPPMAX and consists of following steps:

### Genome assembly:
1. Genome assembler & read quality controll: Canu
> Assembler designed for long reads, has a process of three steps: correction, trimming and assembly.
3. Assembly evalutation: Performed on Quast or MUMmerplot. 
> MUMmerplot is mainly used for genome comparison. While Quast evaluates the assembled genome quality with or without a reference genome. Quast is applicable for comparisons between genomes as well.  
4. Functional annotation: Prokka or eggNOGmapper
> Prokka provides whole genome annotation and supports prokaryotic genomes.
5. Aligner: BWA
6. Synteny comparison: BLAST

### Differential expression and transcriptomics analysis:
1. Trimmomatic
> A tool for trimming Illumina reads to enchance its quality. 


