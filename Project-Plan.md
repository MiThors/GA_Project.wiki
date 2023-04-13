# Aims
Essentially, I want to see if the results are comparable to the paper's, using a subset of their data. Are the bins I find similar in their phylogenetic placements? Are the functional annotations of the genes similar? The activity levels? What's the conclusion I can come to based on what I see in my own analysis. Is it similar to that of the paper? Why might mine be different/the same?

# Data
## DNA Metagenomics
Type: Shotgun short reads (100bp), paired-end.

Biological Source: eDNA from ocean water sample.

Generation: Illumina HiSeq 2000, WGS strategy.

## RNA Metatranscriptomics
Type: mRNA short reads (100bp), paired-end.

Biological Source: Also from ocean water samples, with tRNA removed from the sample.

Generation: Illumina HiSeq 2000, WGS strategy.

# Analyses
## Preprocessing
### Quality checks (before and after trimming)
Software: FastQC

Time: 2x ~15 min

### RNA Trimming
Software: Trimmomatic

Time: >1h

## Metagenome assembly
Software: Megahit

Time: ~ 6h (2 cores)

It's a software specifically for meta genomics. NB: use "--kmin-1pass" to reduce memory usage or it will crash in UPPMAX.

## Binning
Software: Metabat

Time: <30 min (2 cores)

## Quality check of assembly
Software: Quast

Time: ~45 min (2 cores)

## Quality check of bins
Software: CheckM

Time: Unspecified

It requires you to create a copy of the database that CheckM uses. Metabat output files will have a '.', which CheckM does not accept so make sure to rename them. 

## Functional annotation
Software: Prokka

Time: ~1h (2 cores)

## Mapping RNA reads to the genomes as reference
Software: BWA

Time: ~4-6h (2 cores)

## Read counting for analysis of activity levels
Software: HTSeq

Time: Unspecified

Is a python package, needs sorted BAM alignment files (by position). The features file must not contain nucleotide sequences.

## Phylogenetic placement of bins
Software: PhyloPhlan

Time: ~6h (2 cores)

You also have to install it and create a project folder in the "input" folder containing the protein sequences to analyse. 

# Time frame
## Time bottlenecks
Megahit in metagenome assembly (6h), PhyloPhlan in phylogenetic placement of bins (6h), BWA in mapping (4-6h).

## Checkpoints
31/3 - Preprocessing

13/4 - Assembly

18/4 - Binning

19/4 - Bin quality assessment + annotation

25/4 - RNA mapping

26/4 - Read counting and analysis of expression levels

10/5 - Phylogeny

16/5 - To have done all extra analyses I want to make sure I have time to analyse it all. I would be most interested in doing the abundance of bins, ortholog gene clustering of bins and refining taxonomic ID.

# Data Management Plan
## Space Requirements
Not entirely known from the start, but I'm going to:
- Not download all the raw data, just soft link to where it is being kept in the project folder.
- Keep large data files compressed (.gz preferably) as much as possible. If not, pipe the uncompressed files to the commands directly, and not save them
- Create temporary folders for the output from attempts of analyses, deleting them when moving on if no longer needed (keeping a track in the Wiki of what I have already done/changed).
- Store the files for the project in my home folder. If space runs out on that, I will create a personal folder in the project directory to store output from analyses I have already run, then continue with trying new ones in my home folder. 

## Potential file structure
- 00_data
    - 00_raw_data
    - 01_metadata
    - 0X_etc
- 01_analyses
    - 00_step 1
        - etc_0X
    - 01_step 2
    - 0X_etc
- 02_code
    - 00_step 1
    - 01_step 2
    - 0X_etc

## Naming Conventions
Where I say "no caps" I mean the words are not capitalised, abbreviations such as DNA are allowed. 

folders: XX_[name: no caps, '_' separated words]

raw DNA data: DNA_trimmed_D[1 or 3: which site in the original paper they were taken from]_[1 or 2: for forward and reverse strands]

data linking to raw data elsewhere: data_[description: no caps, '_' separated words]

code: XX_[step name: no caps, '_' separated words].sh

output files: [software/method name: first word lowercase, any following words capitalised, so spaces or separators]_[description of step: no caps, '_' separated words]_XX

slurm files: slurm_XX_[abbreviation of step name from code: first letters from step name capitalised, if more letters are needed for clarity they should be lower case, no gaps. Example: quality_control becomes QC].out

## Controlled vocabulary
If there's any vocabulary around the project that needs specific definitions, I'll put them here for clarity in the future.