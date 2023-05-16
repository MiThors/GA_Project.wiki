See [Project Plan](https://github.com/MiThors/GA_Project/wiki/Project-Plan) for the aims of this project, my data management plan, naming conventions and vocabulary, and see [Daily Log](https://github.com/MiThors/GA_Project/wiki/Daily-Log) for my running commentary when doing the analyses for the first time. 

# Untrimmed RNA and Trimmed DNA Quality Check
The data I was given was split across two sampling locations, D1 and D3 (see [the original paper](https://doi.org/10.1128/mBio.01017-17)) with both DNA and RNA samples taken. The DNA came pre-trimmed, the RNA didn't. So, the first step was checking the quality of contigs.


I used FastQC to obtain a quality report for both the pre-trimmed DNA and the untrimmed RNA. As expected, the pre-trimmed DNA had very good quality scores (see my `00_quality_check` folder in analyses) while the RNA had very bad quality at the ends of the sequences, so those would need to be trimmed:

`![Location: D1, Forward strand](https://github.com/MiThors/GA_Project/assets/128710667/8d32613d-cce4-4eeb-9f16-306395e114fd | width=100)`

Location: D1, Forward strand

![Location: D1, Reverse strand](https://github.com/MiThors/GA_Project/assets/128710667/b6e8a543-9fc0-4828-b49d-a293fcfbc27e)

Location: D1, Reverse strand

![Location: D3, Forward strand](https://github.com/MiThors/GA_Project/assets/128710667/43680c52-43c5-4b29-9717-a45c8968efa3)

Location: D3, Forward strand

![Location: D3, Reverse strand](https://github.com/MiThors/GA_Project/assets/128710667/721ca848-67ad-4798-8a43-6faedd471320)

Location: D3, Reverse strand

# RNA Trimming
I used Trimmomatic to trim the RNA sequences, one command for D1 and one for D3. I ran it paired-end, with both the forward and reverse files. The original paper sequenced them with HiSeq, so I specified to use the TruSeq3 adapter file. 

# Trimmed RNA Quality Check
After the trimming, the quality of the RNA was much improved:

![QC_After_11](https://github.com/MiThors/GA_Project/assets/128710667/e43414e7-f040-4f0e-abc8-142151541d4a)

Location: D1, Forward strand

![QC_After_12](https://github.com/MiThors/GA_Project/assets/128710667/e5b02d00-f5f5-4012-954e-febdc01196e0)

Location: D1, Reverse strand

![QC_After_31](https://github.com/MiThors/GA_Project/assets/128710667/512526bf-1121-45a6-a00c-cc7555b0b4d0)

Location: D3, Forward strand

![QC_After_32](https://github.com/MiThors/GA_Project/assets/128710667/a5934e7b-ddde-4c9d-8eab-27ce8dba17b3)

Location: D3, Reverse strand