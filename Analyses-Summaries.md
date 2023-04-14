See [Project Plan](https://github.com/MiThors/GA_Project/wiki/Project-Plan) for my data management, naming conventions and vocabulary, and see [Daily Log](https://github.com/MiThors/GA_Project/wiki/Daily-Log) for my running commentary when doing the analyses for the first time. 

# RNA and DNA Quality Check
First I used FastQC to obtain a FastQC report for the quality of both the pre-trimmed DNA and the untrimmed RNA.

## Questions
### What is the structure of a FASTAQ file?
The first line that starts with an `@` symbol is the name of the sequence, and contains some additional information based on the run. The next line is the DNA or RNA sequence, with bases A, T, C, G and N for when Illumina cannot identify the base. The next line is the name again, this time with a `+` symbol to separate the sequence from the quality. The last line is the Phred quality score.

### How is the quality of the data stored in the FASTAQ files? How are paired reads identified?
Using the value of the ascii characters, they correspond to the Phred score. Paired reads are identified by having two FASTAQ files, one being called R1 or 1 which is the forward strand and one being called R2 which is the reverse.

### How is the quality of your data?
The quality of the DNA is high, since it has been trimmed already. The quality of the RNA is much poorer, dropping down significantly towards the end of reads and that's why we need to do the trimming step for the RNA.

### What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?
The quality dropping to the end is due to how Illumina sequencing works, if a base is not incorporated in one cluster in cycle, that cluster will then fall behind the rest of the clusters and start calling the wrong nucleotides. Over time, more and more clusters become out of sync, so the real signal from the DNA starts to become harder to detect with time. This will naturally have consequences on subsequent analysis, for example assembly if all the last positions of a sequence are entirely wrong so finding overlaps is harder. And so, those ends of the reads are trimmed. 

# RNA Trimming
Then I used Trimmomatic to trim the RNA sequences to improve their quality. 

## Questions
### How many reads have been discarded after trimming?

### How can this affect your future analyses and results?

### How is the quality of your data after trimming?

### What do the LEADING, TRAILING and SLIDINGWINDOW options do?