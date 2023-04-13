My "raw" notes from working sessions which are more detailed but also messier as I figure things out. See [Analyses Summaries](https://github.com/MiThors/GA_Project/wiki/Analyses-Summaries) for more structured overall information on each of the analyses I ran. 

# General
## Git
* `git pull origin main` -> at the start of sessions
* `git status` -> see what's happening
* `git add [name]`
* `git commit -m "[message]"`
* `git push origin main` -> at the end of sessions

## Batch
* `sbatch sbatch_script.sh`
* `squeue -M snowy -u thors`

# 2023/04/13
I've checked the qualities now, the DNA is very good because it has already been trimmed, and the RNA is poor, and we need to trim them. 

So, I have moved on to the trimming step.

For Trimmomatic:
* It's paired-end
* Name output files
* Add `.gz` to the end of the output files, so the program zips them.

I've actually decided to quickly see if I can do metagenome assembly first instead. Because that's only run on the DNA, and that's already pre-processed. So I can try and get that to work first, then while that's running for the 6 hours I can trim the RNA so it'll be ready for the future. 

`megahit [options] {-1 <pe1> -2 <pe2> | --12 <pe12> | -r <se>} [-o <out_dir>]`

  `Input options that can be specified for multiple times (supporting plain text and gz/bz2 extensions)`
    `-1                       <pe1>          comma-separated list of fasta/q paired-end #1 files, paired with files in <pe2>`
    `-2                       <pe2>          comma-separated list of fasta/q paired-end #2 files, paired with files in <pe1>`
    `--12                     <pe12>         comma-separated list of interleaved fasta/q paired-end files`
    `-r/--read                <se>           comma-separated list of fasta/q single-end files`

`Optional Arguments:`
  `Basic assembly options:`
    `--min-count              <int>          minimum multiplicity for filtering (k_min+1)-mers [2]`
    `--k-list                 <int,int,..>   comma-separated list of kmer size`
                                            `all must be odd, in the range 15-255, increment <= 28)`
                                            `[21,29,39,59,79,99,119,141]`

  `Another way to set --k-list (overrides --k-list if one of them set):`
    `--k-min                  <int>          minimum kmer size (<= 255), must be odd number [21]`
    `--k-max                  <int>          maximum kmer size (<= 255), must be odd number [141]`
    `--k-step                 <int>          increment of kmer size of each iteration (<= 28), must be even number [12]`

  `Advanced assembly options:`
    `--no-mercy                              do not add mercy kmers`
    `--bubble-level           <int>          intensity of bubble merging (0-2), 0 to disable [2]`
    `--merge-level            <l,s>          merge complex bubbles of length <= l*kmer_size and similarity >= s [20,0.95]`
    `--prune-level            <int>          strength of low depth pruning (0-3) [2]`
    `--prune-depth            <int>          remove unitigs with avg kmer depth less than this value [2]`
    `--disconnect-ratio       <float>        disconnect unitigs if its depth is less than this ratio times `
                                            `the total depth of itself and its siblings [0.1]  `
    `--low-local-ratio        <float>        remove unitigs if its depth is less than this ratio times`
                                            `the average depth of the neighborhoods [0.2]`
    `--max-tip-len            <int>          remove tips less than this value [2*k]`
    `--cleaning-rounds        <int>          number of rounds for graph cleanning [5]`
    `--no-local                              disable local assembly`
    `--kmin-1pass                            use 1pass mode to build SdBG of k_min`

  `Presets parameters:`
    `--presets                <str>          override a group of parameters; possible values:`
                                            `meta-sensitive: '--min-count 1 --k-list 21,29,39,49,...,129,141'`
                                            `meta-large: '--k-min 27 --k-max 127 --k-step 10'`
                                            `(large & complex metagenomes, like soil)`

  `Hardware options:`
    `-m/--memory              <float>        max memory in byte to be used in SdBG construction`
                                            `(if set between 0-1, fraction of the machine's total memory) [0.9]`
    `--mem-flag               <int>          SdBG builder memory mode. 0: minimum; 1: moderate;`
                                            `others: use all memory specified by '-m/--memory' [1]`
    `-t/--num-cpu-threads     <int>          number of CPU threads [# of logical processors]`
    `--no-hw-accel                           run MEGAHIT without BMI2 and POPCNT hardware instructions`

  `Output options:`
    `-o/--out-dir             <string>       output directory [./megahit_out]`
    `--out-prefix             <string>       output prefix (the contig file will be OUT_DIR/OUT_PREFIX.contigs.fa)`
    `--min-contig-len         <int>          minimum length of contigs to output [200]`
    `--keep-tmp-files                        keep all temporary files`
    `--tmp-dir                <string>       set temp directory`

`Other Arguments:`
    `--continue                              continue a MEGAHIT run from its last available check point.`
                                            `please set the output directory correctly when using this option.`
    `--test                                  run MEGAHIT on a toy test dataset`
    `-h/--help                               print the usage message`
    `-v/--version                            print version`

I should now be ready to do the analysis, so fingers crossed that it runs, and I can work on the trimming.

So apparently megahit makes a new folder for its outputs. So I'm going to change it to tmp_00, and then keep changing them as as I run them. 

It is now running, so let's hope that it works! Back to trimmomatic work. 

So I'm going to just try using the parameters from the manual. I know it was sequenced in HiSeq so the TruSeq3 should be alright. 

















# 2023/04/12
I've added the metadata file from NCBI. 

Now I'm moving on to quality control. 

I forgot how module loading worked, and tried doing this on Solander instead, which obviously didn't work since it didn't have access to the original data files. Thankfully I thought to look up which softwares are installed on uppmax before I started doing something crazy like moving the large data files. So, I'm going to try it on the command line first, since I have no idea what it produces, and then if it can be done in a batch file I will do so.

It can be done in a batch file, so time to do that.

So currently I am only running one file, and the way it uses multiple cores is to send multiple files to certain places, so first of all use wild cards and second of all CHANGE THE NUMBER OF CORES NOW TO 1 AND THEN CHANGE IT BACK FOR MULTIPLE FILES. You also need to change the `-t` command in the actual batch file. 

Hm, copying the files from the temporary Snowy storage back to my analyses folder isn't working.

Ah, I need to specify the output with `-o` or else it puts them in the folder with the data, which I was not noticing. Having done that, it seems to be working, so I should be able to run it now. 

Success! 

# 2023/04/08
Starting on file formats, getting used to git. I'm probably commiting too much, every time I make a new readme in the file structure but 1) "there's no such thing as too many commits" and 2) I'm getting used to using git. 

I've added the raw data files, soft linked.
