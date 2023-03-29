# Aims
What question(s) do you want to answer with your
research?

# Data
## Type
(RNA-seq, Whole Genome Sequencing, short-reads/long-reads, etc)
## Biological Source
(tissue, sample, etc)
## Generation
(type of libraries, special adapters, potential issues, etc)

# Analyses
## The first one
Software: 

Time: 

Comments

# Time frame
## Time bottlenecks
## Checkpoints
## Deadline for running software so I can analyse the data

# Data Management Plan
## Space Requirements

## Potential file structure:
- 00_data
    - 00_raw_data
    - 01_metadata
    - 0*_etc.
- 01_analyses
    - 00_step 1
        - etc.
    - 01_step 2
    - 0*_etc.
- 02_code
    - 00_step 1
    - 01_step 2
    - 0*_etc.

## Naming Conventions:
folders: 0X_name

data files (raw data is kept in separate folder with original names, but when making links to it the format is): 

code: 0X_[step name: no caps, '_' separated words]

output files: [software/method name: first word lowercase, any following words capitalised, so spaces or separators]_[description of step: no caps, '_' separated words]_0X
