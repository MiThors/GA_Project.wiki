My "raw" notes from working sessions which may be more specific but will certainly be messier as I figure things out. See [Project Report](https://github.com/MiThors/GA_Project/wiki/Analyses-Summaries) for more structured overall information on each of the analyses I ran. 


# 05/16
It seems I entirely forgot to update this as I worked, so what I've done since then is:
* Ran HTSeq, seperately on the two sample locations (as the RNA was still split on that, and it'll be interesting to see how the expression differs over those areas. It is also done for each bin individually.)
* Ran PhyloPhlan, for which I needed to edit the symlinks myself, because it was breaking and creating a file called *.faa, which obviously didn't exist. There were also some temporary files that were not deleted, so I deleted those symlinks and it worked. 

## Phylophlan
I've looked at the tree file, it worked and it seems fine, now I'm going to do the final step that was added on the slack.

That has been breaking for the entire lab, and so I'm going to move on from that now and focus on some data management (I hit the limit on data in the login node, so I need to delete some intermediates and zip some large bam files) and then work on the presentation part of the project.

# 05/10
I am continuing to work on prokka.

So I was originally going to run it on the entire assembled genome, but the TA explained that it would be better to run it on the individual bins, to see the functions of them separately. So instead of my original plan, I'm using a for loop. Now, while that runs I'll make a start on mapping.

## BWA
So the core of the code I need is something like this:

```
for i in bin*;
do

n=$((n+1))
bwa index $i

# D1
bwa mem -t 2 $i \
$SRCDIR$RNA/RNA_trimmed_D1_1.fastq.gz \
$SRCDIR$RNA/RNA_trimmed_D1_2.fastq.gz \
| samtools view -b - | samtools sort -o map_D1_bin$i.bam -
samtools index map_D1_bin$i.bam
samtools idxstats map_D1_bin$i.bam > map_D1_bin$i.stats

# D2
bwa mem -t 2 $i \
$SRCDIR$RNA/RNA_trimmed_D3_1.fastq.gz \
$SRCDIR$RNA/RNA_trimmed_D3_2.fastq.gz \
| samtools view -b - | samtools sort -o map_D3_bin$i.bam -
samtools index map_D3_bin$i.bam
samtools idxstats map_D3_bin$i.bam > map_D3_bin$i.stats

done
```


Where I'm making an index for each bin, and then mapping the D1 and D2 RNA paired reads to each bin individually. Which has miraculously seemed to work on the first try. It is! Though I messed up on the naming conventions and shall certainly have to change that, which is irritating. Oh well. You live and you learn. 

I have time, so I'm going to look up how HTSeq works.











# 05/02
The quality all looks good, so I can move on to the annotation. From the quality the important stuff is the N50 value and the contig lengths, there isn't anything else really that we care about. 

## prokka
For the annotation. The website says that UPPMAX doesn't have it, but it actually does just under `module load prokka`, and the version from `module avail` says it is `1.45-5b58020`. But it does look simple to run.



# 04/25
The results from the binning didn't show up in the output directory I specified. Which was: `GA_Project/01_analyses/02_binning/tmp/`. Slurm says it got 51 bins, though. 

I messed up, the output tag is what the default names of the bins are, and since I gave it nothing, it starts with a . as defalt for MetaBat so I can't see the output is all.

So, note for the future **when using MetaBat, you need to specify the directory AND the name for the bins, or they will be hidden**

I have quickly added a .gitignore file, so I can ignore the large outputs from analyses and such. Which I can always change at a later date if I really want.

Now, with that sorted, I can move on to the quality checks of assembly and binning.

## Quast
For the quality of the assembly.

Data:
00_data/03_assembled_DNA/DNA_assembled.fa.gz

Out:
01_analyses/03_quality_checks/00_assembly_quality/tmp

Quast isn't installed on Snowy, so I suppose I just need to run it in the command line? But it's supposed to take about 45 minutes, surely I can't be allowed to do that on Rackham? It's a login node. No, that can't be right.

The TA helped me, I needed to send quast to the file within snowy specifically. So that's running now, and I can move on to checking the quality of the bin. 

## CheckM
I need to make the soft links removing the `.` from the names of the bin files first. 

Info on the local database from the help:
```
Create a directory to hold your data, typically this would be found in your storage project.  Also, load the module.

    cd <your storage project>
    mkdir CheckM_data
    cd CheckM_data
    module load bioinfo-tools CheckM/1.1.3

Download the data.  The most recent data version as of this writing is 2015_01_16 from 2015/01/16. This version can be copied from a local
UPPMAX copy:

    cp -av $CHECKM_DATA/checkm_data_2015_01_16.tar.gz .

An identical remotely hosted version can be downloaded with

    wget https://data.ace.uq.edu.au/public/CheckM_databases/checkm_data_2015_01_16.tar.gz

Once you have the data copied or downloaded, unpack it into its own subdirectory:

    mkdir 2015_01_16
    cd 2015_01_16
    tar xzf ../checkm_data_2015_01_16.tar.gz

Then tell CheckM about the data location.

    checkm data setRoot $PWD
```










# 04/19
I've got MetaBat working, up and running which was quite easy. So I should be able to run the binning now.

# 04/18
So, apparently we do want to copy the paper as much as we can, so I should have assembled them together. So that's what I'll do now then.

In the meantime, I'm looking into MetaBat. The version on Uppmax is `2.12.1`. 

# 04/16 
Trying to assemble D1 and D3 in one is failing due to memory and time out, so I am going to do them separately instead. In one batch file, but that should still hopefully help?

# 04/15
So the assembly failed, maybe due to a memory error. I have deleted the previous attempts, and will try again.








# 04/14
Now I think I'll run the metagenome assembly on the D3 data.

So I had the review and my trimmed data looks good, and I can run the metagenome assembly on all of the data together. So I am going to do and submit that, and then add the RNA soft links but NOT letting GitHub see them either. I'm not doing to have any more of the data shown, and will have to explain that in a README somewhere.

Running the metagenome assembly now.

# 04/13
I've checked the qualities now, the DNA is very good because it has already been trimmed, and the RNA is poor, and we need to trim them. 

So, I have moved on to the trimming step.

For Trimmomatic:
* It's paired-end
* Name output files
* Add `.gz` to the end of the output files, so the program zips them.

I've actually decided to quickly see if I can do metagenome assembly first instead. Because that's only run on the DNA, and that's already pre-processed. So I can try and get that to work first, then while that's running for the 6 hours I can trim the RNA so it'll be ready for the future. 

I should now be ready to do the analysis, so fingers crossed that it runs, and I can work on the trimming.

So apparently megahit makes a new folder for its outputs. So I'm going to change it to tmp_00, and then keep changing them as as I run them. 

It is now running, so let's hope that it works! Back to trimmomatic work. 

So I'm going to just try using the parameters from the manual. I know it was sequenced in HiSeq so the TruSeq3 should be alright. 

Success! Now we just run it for the second half, and then do quality checks on them both.

So when trying to push the trimmed files to git, it failed because they were over the maximum file size. Whoops. So I'll be creating soft links for those instead. In their own folder in data, methinks.

The lesson here is that github is not the place for data, and I should not have added those files. So I won't do that again, but I don't want to remove the data files either, so I shall just not update with newer versions and only keep it for the names of the raw data and such. And ONLY add analysis outputs if they're under the max size. 

















# 04/12
I've added the metadata file from NCBI. 

Now I'm moving on to quality control. 

I forgot how module loading worked, and tried doing this on Solander instead, which obviously didn't work since it didn't have access to the original data files. Thankfully I thought to look up which softwares are installed on uppmax before I started doing something crazy like moving the large data files. So, I'm going to try it on the command line first, since I have no idea what it produces, and then if it can be done in a batch file I will do so.

It can be done in a batch file, so time to do that.

So currently I am only running one file, and the way it uses multiple cores is to send multiple files to certain places, so first of all use wild cards and second of all CHANGE THE NUMBER OF CORES NOW TO 1 AND THEN CHANGE IT BACK FOR MULTIPLE FILES. You also need to change the `-t` command in the actual batch file. 

Hm, copying the files from the temporary Snowy storage back to my analyses folder isn't working.

Ah, I need to specify the output with `-o` or else it puts them in the folder with the data, which I was not noticing. Having done that, it seems to be working, so I should be able to run it now. 

Success! 

# 04/08
Starting on file formats, getting used to git. I'm probably commiting too much, every time I make a new readme in the file structure but 1) "there's no such thing as too many commits" and 2) I'm getting used to using git. 

I've added the raw data files, soft linked.
