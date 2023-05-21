See [Project Plan](https://github.com/MiThors/GA_Project/wiki/Project-Plan) for the aims of this project, my data management plan, naming conventions and vocabulary, and see [Daily Log](https://github.com/MiThors/GA_Project/wiki/Daily-Log) for my running commentary when doing the analyses for the first time. 

# Untrimmed RNA and Trimmed DNA Quality Check
The data I was given was split across two sampling locations, D1 and D3 (see [the original paper](https://doi.org/10.1128/mBio.01017-17)) with both DNA and RNA samples taken. The DNA had been previously trimmed before it was given to me, the RNA hadn't. So, the first step was checking the quality of contigs.


I used FastQC to obtain a quality report for both the previously-trimmed DNA and the untrimmed RNA. As expected, the previously-trimmed DNA had very good quality scores while the RNA had very bad quality at the ends of the sequences, so those would need to be trimmed:

<img src="https://github.com/MiThors/GA_Project/assets/128710667/8d32613d-cce4-4eeb-9f16-306395e114fd" width="550">

Location: D1, Forward strand

<img src="https://github.com/MiThors/GA_Project/assets/128710667/b6e8a543-9fc0-4828-b49d-a293fcfbc27e" width="550">

Location: D1, Reverse strand

<img src="https://github.com/MiThors/GA_Project/assets/128710667/43680c52-43c5-4b29-9717-a45c8968efa3" width="550">

Location: D3, Forward strand

<img src="https://github.com/MiThors/GA_Project/assets/128710667/721ca848-67ad-4798-8a43-6faedd471320" width="550">

Location: D3, Reverse strand

# RNA Trimming
I used Trimmomatic to trim the RNA sequences, one command for D1 and one for D3. I ran it paired-end, with both the forward and reverse files. The original paper sequenced them with HiSeq, so I specified to use the TruSeq3 adapter file. 

# Trimmed RNA Quality Check
After the trimming, the quality of the RNA was much improved:

<img src="https://github.com/MiThors/GA_Project/assets/128710667/e43414e7-f040-4f0e-abc8-142151541d4a" width="550">

Location: D1, Forward strand

<img src="https://github.com/MiThors/GA_Project/assets/128710667/e5b02d00-f5f5-4012-954e-febdc01196e0" width="550">

Location: D1, Reverse strand

<img src="https://github.com/MiThors/GA_Project/assets/128710667/512526bf-1121-45a6-a00c-cc7555b0b4d0" width="550">

Location: D3, Forward strand

<img src="https://github.com/MiThors/GA_Project/assets/128710667/a5934e7b-ddde-4c9d-8eab-27ce8dba17b3" width="550">

Location: D3, Reverse strand

And so, I moved on to the next steps.

# Metagenome Assembly
I decided to assemble the DNA from D1 and D3 together, otherwise known as co-assembly. Co-assembly provides greater coverage for the assembly as a whole, as opposed to having less covered assemblies specific to sample location. And while I only worked with two sampling locations here, the extra coverage would still be useful. Additionally, this was the method done in the original paper, so I decided that it would be a good idea to go ahead and do that with Megahit. I then ran my binning step and evaluated the quality of both the assembly and binning together, but I'm putting the quality summary here for clarity.

## Assembly Quality
I ran QUAST (specifically metaquast as this is a metagenome assembly) to assess the quality of my assembly, which if you do not supply it with a reference genome will automatically use BLASTN to download references for you. However, I set the maximum value for references to 0 (with `--max-ref-number 0`) because only a small number of the contigs were mapping to references. I think this is because this analysis sequenced many genomes from uncultivated "microbial dark matter", so they were not aligning well. And so I ran it without references, to still get the vital statistics I needed to assess its quality.

My final assembly statistics:
 * 355,398 contigs
 * N50 value: 1,514 
 * N75 value: 794
 * L50 value: 59,728
 * L75 value: 169,144
 * No mismatches

And the graph of the cumulative contig length:


![Assembly](https://github.com/MiThors/GA_Project/assets/128710667/0a7ff567-ea58-4108-86b7-9b55bbbbd10f)


The assembly seems to be well-covered by relatively sizeable contigs, so I determined that the quality was sufficient to continue with annotation after assessing the bins.

# Binning
I used my co-assembled metagenome to run the binning with MetaBAT2, so I got 51 bins comprised of genomes from both sampling locations. MetaBAT includes parameter optimisation, so there was little for me to do other than run it and check the quality afterwards to make sure it was working well.

## Binning Quality
This was the main report I received from CheckM:

![CheckM](https://github.com/MiThors/GA_Project/assets/128710667/2c6ba63d-1432-453a-8f4a-c67e139b1b7b)

For the most part, the completeness of the bins was pretty good. Some of the bins obviously had lower completeness, which if I were to do additional improvements to this method, I would consider removing them and seeing if it changed the further analyses. As it was, I deemed that it was of sufficiently high quality to keep going.

# Annotation
I annotated the DNA to get functions for genes found there using Prokka. I did it per bin, using the fasta files generated in the binning step. Prokka outputs a lot of files, the ones I cared about most being the .fna files with the genomes and the .gff containing the annotations to use in the read-counting step. An example of the outputs for the first bin is:

![Annotation](https://github.com/MiThors/GA_Project/assets/128710667/07ac0190-e001-403e-903c-3ee579caf3e6)

# Mapping
I used BWA and mapped the trimmed RNA reads, which were still split by sample location, to the 51 bins from the previous step. I didn't combine the RNA into one so that after the mapping I could count the reads by location, to see what the differences between the sampling sites were. So I ended up with 102 BAM files, that I generated and indexed in this step using samtools so that the formatting would be correct for the read counting step. I also had it generate statistics on the indexed files, showing the number of mapped and unmapped reads for each reference sequence.

An example of how the files looked for bin 1 with both locations:

![Mapping](https://github.com/MiThors/GA_Project/assets/128710667/89c3241c-cd25-4a1e-a2dd-1153a500f661)

# Read Counting
Using the mapped RNA and the annotated DNA, I ran HTSeq to count the expression levels of the RNA in each bin, again by location. HTSeq generated files with the read counts, and with that, I could plot in R to produce these plots for all of the bins, separated by sample location.

![read_counts_logged_D1](https://github.com/MiThors/GA_Project/assets/128710667/3f4ff22a-5023-49ef-8682-488e70201abb)


![read_counts_logged_D3](https://github.com/MiThors/GA_Project/assets/128710667/8b989588-e7a0-4008-a77b-92e7e20148ae)

Both sample locations have similar patterns to their bins here and vary greatly by the bins. Before plotting I log-transformed the counts by log(count + 1), because there were a lot of 0s and a lot of very low values, so originally the histograms had only one large bin that was visible. With the transformation, some of the bins had very low total frequencies and not many high counts. 

The reason for all the bins having most genes map with a very low count is likely due to this being a metagenomic study. Since we're mapping RNA from the entire sample onto only those contigs that form the different bins, some bins will be over-represented in the transcriptome and some will be underrepresented. This is still informative in suggesting which bins might have metabolically active microbes, like for example bins 42, 44, 45, 21 and 23. 

To draw further conclusions based on the read counts, it would be informative to phylogenetically place the bins, and therefore that is the next step in this analysis. 

# Phylogenetic Placement of Bins
I was able to create a phylogeny using PhyloPhlan, but was unfortunately unable to run the script to determine the phylogenetic classification of the bins. But, the bins are related to each other as:

![01_bestTree_mtgenome_refined](https://github.com/MiThors/GA_Project/assets/128710667/d7876692-a91f-484d-8293-e84580a60f95)

I used the phylogenetic placements from CheckM, just out of interest to see how they may agree with or differ from the tree created by PhyloPhlan.

The three archaea clades grouped apart from the bacteria, which makes sense. Then the bacteria grouped into two general clades, the classifications of which would probably have been more using PhyloPhlan and not CheckM. 

Bins 21 and 23 were both ones that had a lot of read counts, both at low levels and also at slightly higher values. They were both classified as roots in CheckM, but placed within the bacterial clades on the phylogeny, relatively close to each other. This would make me suspect that they represent microbial taxa that are abundant in these samples, and responsible for a lot of the transcription and therefore metabolism in these sample locations. 
