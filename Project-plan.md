# Paper 5 - project plan
***

## What is the aim of your project? What question(s) do you want to answer with your research?

My personal aim with this project is to learn how to handle genetic data. How to handle the data from its raw format to be able to make conclusion from the data is a knowledge i’m very eager to learn. Can we find clues in the transcriptomic analysis about the fruits odor? Is there any specific upregulation explaining this phenomena?
***
## What type of analyses will you perform in order to answer these questions? And in which order? Which softwares will you use? Are there any time bottlenecks? If so, can you identify any analyses that will require longer times?

### 1 Genome assembly of PacBio reads.
Software used for Pacbio data will be:
Canu. This will take 17 hours on 4 cores. This might potentially be a bottleneck, but the plan is to start with the assembly quality assessment and transcriptomic data while this is running. 

### 2 Assembly quality assessment. 
FastQC won't be used as we're dealing with DNA data. This is used mainly for RNA data (According to lab teacher)
Our illumina reads are already trimmed as well so we wont need to do that atm.
We will align our illumina reads to the genome using program BWA. Hopefully this'll give an output of .BAM files which is needed in the next step when we correct the assembly using Pilon.

### 3 Correct the assembly with Illumina reads. 
Pilon will be used for assembly improvement. - 30 min  on 2 cores

### 4 Structural and functional annotation.
Maker2 - says 12h  on 4 cores and  6h  on 4 cores, but i guess it’s a typo. 
Will use the version 3.01.1-beta

### 5 Transcriptome Reads preprocessing: trimming + quality check (before and after) 
Trimmomatic will be used for the trimming before transcriptome assembly.
FastQC will be used before and after the trimming. 

### 6 Transcriptome assembly.
The transcriptome assembly will be done with trinity. 5.5 hours on 4 cores.


### 7 Differential expression analyses.
will be done using Deseq2.

***

##  Biological interpretation of the results. 

Will be done when all the analysis has been done. 
***

## The following analyses will be done if theres enough time and when everything else is done. 

Extra analyses: ● Assembly wi thdifferent parameters. ● Assembly evaluation with more than one method. ● Deeper analyses of differential expression analyses: e.g. different comparisons

***

## What is the time frame for your project? Can you define some time checkpoints for
when you should have finished certain analyses? When do you need to have finished
running all the softwares so you can start to analyze the data?

I will stick to the time checkpoints provided in the labmanual:

4/4 Project planning
12/4 Genome Assembly
24/4 Transcriptome assembly
2/5 Genome annotation
7/5 RNA mapping / Differential expression analysis
So by the seventh of may all the data shouldve been run and ill focus on analyzing the outcome. 

## What types of data will you be handling? How much space do you need in order to
## store those data? (You might not know that in advance, but pay attention to this as
## you work and manage your available space!)

As of now i know that i'll work with DNA and RNA data. The raw data will be quite large. Ill use github for code, and ill save bigger data on my computer or on the virtual machine.

***

## How will you organize your data? (see “Project Organization”)

As mentioned ill separate data and code. Data will be saved on my computer and the Code on github. Ill make sure to compress the files that are being stored in uppmax. There is an example in the lab manual on a structure how to save your data that i'll follow. Its based on separating data (metadata, raw data and trimmed data), code, and analyses (trimming software, genome assembly and structural annotation).

***

