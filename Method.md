## De novo genome assembly and synteny comparison
The data in this project consists of long reads from a PacBio sequencer of Leptospirillum ferriphilum DSM 14647T as well as short reads, illumina, from two separate conditions: continuous culture with ferrous as substrate and bioleaching cultures with chalcopyrite. In the data set, there is also a reference genome from the article "Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral- Oxidizing Model Species Leptospirillum ferriphilumT" (Christel et al. 2017) and already trimmed reads from the same source. 

### Canu
Canu is a genome assembler designed for long reads. It works in a 4 main steps: detection of overlapping regions applying hashing (MHAP), obtaining corrected sequence consencus, trim corrected sequences and lastly, generate a genome assembly from the trimmed sequences.(

Here, canu is used on the long reads to obtain an assembled genome. Notable parameters are genomeSize=2.4m (given genome size in article, which is required by the assembler) -pacbio-raw (specifying input data). 

(references, how much to write)

### Quast
Is a genome assembly evaluator. We apply Quast to the fasta file generated in the Canu step. 

### Prokka
Whole genome annotation tool. 
--addgenes --cpus 2 --kingdom Bacteria --species Leptospirillum_ferriphilum --strain DSM_14647T