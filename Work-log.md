# Work flow
<hr>

## 2019-04-04
First day in the lab working with the project. 
The first thing i decided to do was to do a genome assembly on my scaffold.
Since the scaffold was big i decided to do it on a sample of the scaffold first to make sure it worked as intended. 
I used the 40 first rows of the file for the sample. I tried it on 2 cores and unfortunately it didn't work. The error message was "Meryl failed, try again". It also told me that the error wasn't fatal and that i should relax. 
After consultation with the lab teacher carl, we decided to try and run the whole scaffold anyways. It's supposed to take 17 hours so the result will hopefully come in tommorow. The program used for this was Canu, and i ran it with default parameters. 
The sh file i sbatched was called Genome_Assembly_Script.sh

## tldr:
* Create a 40 row sample of the genome scaffold
* Run the test sample on 2 cores 15 mins. No good results
* Create a script to run the whole genome assembly
* Run the whole genome assembly in canu on 4 cores. Estimated runtime is 17 hours. 

<hr>

## 2019-04-05
The first thing i did was to have a look at the genome assembly that has been been running over the night. The run seem to have been successful and all the data is there. The job completed after 14 hours and 21 minutes. No trimming had to be done since the illumina files were trimmed already. No quality assesment either since according to lab teacher it wasnt needed on dna sequences.
 The following step was using Pilon to correct our assembly with the illumna reads. However, before doing that we had to align the illumina sequences to our genome scaffold. This was done using a program called BWA. The last thing we did was to allocate 5 hours for a BWA run.

## tldr:
* Check genome assembly. seemed fine.
* Realize no trimming was needed
* No quality check
* Aligned the illumina sequences to the genome scaffold using BWA



<hr>

## 2019-04-11
Started the day looking at the BWA output. The output was in .SAM format, and Pilon uses .BAM files so i started by compressing our BWA sam file. It also needed to indexed to sorted. This was done using the following code:

Bam compress: samtools view -S -b BWA.sam > BWA.bam

Bam sort: samtools sort BWA.bam -o BWA.sorted.bam

Bam index: samtools index -b BWA.sorted.bam

Next thing we did was to run pilon. It didn't work on 2 cores so we sent a sbatch request with 4 cores and 30 min run time.
The sbatch script is called Pilon_sbatch.sh
Run was succesful and saved in Pilon_run as Pilon_output.fasta 



## tldr:
* Compress .sam files to .bam
* Sort and index the .bam file
* run Pilon
* Prepare for tophat

<hr>

## 2019-04-12
At this point i decided to start working on my transcriptome.
We assesed the quality of the transcriptome sequences by the program fastQC. It seemed that the quality was good and there were no adapter sequences. We removed some trailing and low quality bases. To prepare the sequences for tophat we had to run trimmomatic.
Before running Tophat we also needed an index file created with our genome assembly from pilon. This was done using bowtie and the following code:
bowtie2 -build Pilon_output.fasta genome_index_base

Finally with the output from bowtie2 we could proceed with Tophat. 
After struggling with getting the batch script correct i finally submitted the following script:
Tophat.sh

<hr>

## 2019-04-24 
Back after easter. Starting with looking at outfiles from tophat. In order to get on with the next step on the transcriptome files they had to be sorted. So i did the sorting with samtools. saved them in /home/martene/Genome_Analysis/Analysis/Bowtie2_Tophat/transcriptome_alignment_sorted_2019-04-24.
<hr>

## 2019-04-25
Started the day by running trinity, a program used for transcriptome assembly. It seemed quite straight forward. i sbatched the file "Genome_guided_trinity.sh". This will hopefully work.
The following code was sbatched: Genome_guided_trinity.sh
<hr>

## 2019-05-02

The genome guided assembly doesnt seem to work due to "quota exceeded". This means that my storage space is out. Trying again by merging all the reads and running  again. Will also move some files to the "proj" folder to clear up more space.
<hr>

## 2019-05-07 

Still problems with quota exceeded. There has been two weeks now with trinity not working. Starting the day by reading up on the next step to prepare for how to proceed once this step is sorted. 
<hr>

## 2019-05-15

By only using 4 scaffolds instead of all of them we managed to reduce the size a lot. It was enough to use one scaffold from aril, leaf, stem and root each. So by doing so i managed to get trinity to work. With the trinity done i started to run maker for the genome annotation. The first part of maker was succeded and am now running the second one. 
The script that i used when i managed to get trinity to work: Genome_guided_trinity_v2.sh
<hr>

## 2019-05-16 

First part of maker was succesful, but the following steps didnt work. This is where we trained with hmm. The model said that it found 0 genes so i decided to delete maker and run it again. 
<hr>

## 2019-05-19

The new maker was succesful at the first step again. I found about 1000 gene. However, when proceeding with the maker step 2 (train hmm) i found 0 genes again after that. This seem to be a problem for most ppl with our paper.
<hr>

## 2019-05-20
After rerunning maker several times we decided to have a look at my genome assembly with quast. It showed that we had 650 contigs, where i was supposed to have just one. We made the conclussion that our assembly might in to bad shape to continue with. With the labteacher alejandro approval i decided to proceed with the same scaffold downloaded from NCBI. 
The first maker run showed 900 genes, but once again the second run with maker failed. 
I'll try one last time to run maker again, and if it doesn't work i'll proceed with Augustus anyway.
<hr>
## 2019-05-24
Giving up on Augustus/maker since it doesn't seem to work. With alejandros blessing i decided to use the annotation from NCBI instead. I ran a eggnogmapper on 
the protein sequence for our scaffold to se what kind of proteins we have.
Ran tophat to align our transcriptome reads to align it to the downloaded assembly using the script:
Tophat.sh
Then sorted them with:
tophat_align_sort.sh
Once this was done i ran htseq count to see how many transcriptome reads map to each feature. 
That was done with the following script: htseq_count.sh

## 2019-05-25
Starting the differential expression analysis in r using the DESeq. I used 4 different transcriptome samples, from leaf,stem,root and root. 
Managed to do a PCA plot showing the variation between the aril and non-aril. 
Also used a heat mat to visualize my results. 



