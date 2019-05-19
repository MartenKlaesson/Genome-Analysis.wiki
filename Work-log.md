# Work flow
<hr>

## 2019-04-04
First day in the lab working with the project. 
The first thing i decided to do was to do a genome assembly on my scaffold.
Since the scaffold was big i decided to do it on a sample of the scaffold first to make sure it worked as intended. 
I used the 40 first rows of the file for the sample. I tried it on 2 cores and unfortunately it didn't work. The error message was "Meryl failed, try again". It also told me that the error wasn't fatal and that i should relax. 
After consultation with the lab teacher carl, we decided to try and run the whole scaffold anyways. It's supposed to take 17 hours so the result will hopefully come in tommorow. 

## tldr:
* Create a 40 row sample of the genome scaffold
* Run the test sample on 2 cores 15 mins. No good results
* Create a script to run the whole genome assembly
* Run the whole genome assembly on 4 cores. Estimated runtime is 17 hours. 

<hr>

## 2019-04-05
The first thing i did was to have a look at the genome assembly that has been been running over the night. The run seem to have been successful and all the data is there. No trimming had to be done since the illumina files were trimmed already. No quality assesment either since according to lab teacher it wasnt needed on dna sequences. We had to align the illumina sequences to our genome scaffold. This was done using a program called BWA. The last thing we did was to allocate 5 hours for a BWA run which hopefully will succeed. 

## tldr:
* Check genome assembly. seemed fine
* Realize no trimming was needed
* No quality check
* Aligned the illumina sequences to the genome scaffold using BWA



<hr>

## 2019-04-11
Started the day by converting our BWA sam file to .bam
Next thing we did was to run pilon. It didn't work on 2 cores so we sent  a sbatch request with 4 cores and 30 min runtime. Run was succesful and saved in Pilon_run as Pilon_output.fasta 
Tommorow we'll start 5 hour alignment. Create a for loop etc


## tldr:
* Convert files to .bam
* run Pilon
* Prepare for tophat

<hr>

## 2019-04-12
Ran Tophat after lots of struggle to get the code right. 

## 2019-04-24 
Back after easter. Starting with looking at outfiles from tophat. In order to get on with the next step on the transcriptome files they had to be sorted. So i did the sorting with samtools. saved them in /home/martene/Genome_Analysis/Analysis/Bowtie2_Tophat/transcriptome_alignment_sorted_2019-04-24.

## 2019-04-25
Started the day by running trinity which seemed quite straight forward. i sbatched the file "Genome_guided_trinity.sh". This will hopefully work.

## 2019-05-02

The genome guided assembly doesnt seem to work due to "quota exceeded". Trying again by merging all the reads and running  again. Will also move some files to clear up more space.


## 2019-05-07 

There has been two weeks now with trinity not working. Starting the day by reading up on the next step. Hopefully we'll get some help to be abwel to proceed.

## 2019-05-15

By only using 4 scaffolds instead of all of them we managed to reduce the size a lot. So by doing so i managed to get trinity to work. With the trinity done i started to run maker for the genome annotation. The first part of maker was succeded and am now running the second one. 

## 2019-05-16 

First part of maker was succesful, but the following steps didnt work. (train with hmm), run maker again... So i decided to remove the data from the first maker run and start over again.. 


## 2019-05-19

The new maker was succesful. I found about 1000 genes instead of 43. Not sure if this is better tho. However, when proceeding with the maker step 2 (train hmm) i found 0 genes after that. This seem to be a problem for most ppl with our paper and we'll proceed anyways..



