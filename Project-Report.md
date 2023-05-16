See [Project Plan](https://github.com/MiThors/GA_Project/wiki/Project-Plan) for the aims of this project, my data management plan, naming conventions and vocabulary, and see [Daily Log](https://github.com/MiThors/GA_Project/wiki/Daily-Log) for my running commentary when doing the analyses for the first time. 

# Untrimmed RNA and Trimmed DNA Quality Check
The data I was given was split across two sampling locations, D1 and D3 (see [the original paper](https://doi.org/10.1128/mBio.01017-17)) with both DNA and RNA samples taken. The DNA came pre-trimmed, the RNA didn't. So, the first step was checking the quality of contigs.


I used FastQC to obtain a quality report for both the pre-trimmed DNA and the untrimmed RNA. As expected, the pre-trimmed DNA had very good quality scores while the RNA had very bad quality at the ends of the sequences, so those would need to be trimmed. 


# RNA Trimming
I used Trimmomatic to trim the RNA sequences