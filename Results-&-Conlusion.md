# Results & Conclusion


## QUAST
The first kind of control of our data was to do a Quast quality control on our genome assembly.
 We can see that the quality differs a lot and the following values holds for our own assembly:

contigs
652

contigs (>= 0 bp)
652

contigs (>= 1000 bp)
652

contigs (>= 5000 bp)
617

contigs (>= 10000 bp)
498

contigs (>= 25000 bp)
128

contigs (>= 50000 bp)
49

Largest contig
2780875

Total length
29432306

Total length (>= 0 bp)
29432306

Total length (>= 1000 bp)
29432306

Total length (>= 5000 bp)
29312954

Total length (>= 10000 bp)
28339357

Total length (>= 25000 bp)
22654673

Total length (>= 50000 bp)
20027314

N50
441157

N75
28434

L50
15

L75
107

GC (%)
32

comparing this to the assembly from ncbi:

contigs
1

contigs (>= 0 bp)
1

contigs (>= 1000 bp)
1

contigs (>= 5000 bp)
1

contigs (>= 10000 bp)
1

contigs (>= 25000 bp)
1

contigs (>= 50000 bp)
1

Largest contig
24162007

Total length
24162007

Total length (>= 0 bp)
24162007

Total length (>= 1000 bp)
24162007

Total length (>= 5000 bp)
24162007

Total length (>= 10000 bp)
24162007

Total length (>= 25000 bp)
24162007

Total length (>= 50000 bp)
24162007

N50
24162007

N75
24162007

L50
1

L75
1

GC (%)
33.51

We can see that we gain 652 contigs instead of 1. With my limited knowledge and some guidance from lab teachers i decided to go forward with the NCBI assembly instead. In retrospect maybe our own assembly wasn't that bad and it could've worked enough for analysis. 
The first graph shows the length on of the contigs on our assembly and the corresponding assembly downloaded from ncbi. We can see that most contigs are between 20 and 30 mbps.


![](https://github.com/MartenKlaesson/Genome-Analysis/blob/master/results/Quast_assembly_quality_Own_assembly.PNG)
Figure 1. Quast graph showing contig lengths of genome assembly. With amount of basepairs on y-axis and the contig nr on x-axis

## fastQC
One of the the illumina transcriptome samples needed was untrimmed so it went through trimming using the tools trimmomatic.  The use for the illumina transcriptome sample was to correct our genome assembly.
We can see from Figure 2 that the quality was rather good before trimming. However, at one of the last reads we can see that there's room for a little improvement. After running fastQC we can see that all bases holds a good quality score. 

![](https://github.com/MartenKlaesson/Genome-Analysis/blob/master/results/FASTQCPRE.PNG)

Figure 2. The illumina sample before trimming.

![](https://github.com/MartenKlaesson/Genome-Analysis/blob/master/results/FASTQCPOST.PNG)

Figure 3. The illumina sample after trimming.



## Maker
An annotation of our genome had to be done in order to figure out what out the function of our genes. It was done using maker which creates models with the help of our transcriptome as "evidence". The pipeline uses different programs to train our data to make good predictions. However, we had a lot of issues getting this to work. After running maker for the first time we found 848 genes, but when we trained a hmm to improve our model in the next step it didn't find any genes at all. In order to be able to continue we made a decision to download a annotated genome from NCBI and continue with it. It would probably have worked using our annotation after the first run, but since we've had a lot of issues with it, and the time for the course started to run out we decided not to.

![](https://github.com/MartenKlaesson/Genome-Analysis/blob/master/results/maker_firstrun.PNG)

Figure 4. Showing the succesful first run.

![](https://github.com/MartenKlaesson/Genome-Analysis/blob/master/results/maker_secondrun.PNG)

Figure 5. Showing the failed second run where we tried to train a hmm model. 

In order to get a grip of how the program eggnog works we downloaded the proteins associated with out annotation in order to analyse what kind of proteins we had. There were 2012 detected protein orthologs detected  of the input with 2050 inputs. I decided to not put to much attention to analyzing those results as the differential expression was more of interest to my biological questions. 


## Differential expression analysis
The differential expression analysis was done in r using the library DESeq2. I wanted to see how expression varied between aril,stem,root and leaf. In particular i wanted to find out what was highly expressed in the aril compared to the other parts of plant. 

First, i created a PCA plot showing the variance within the different parts. I noticed the first principal component covered 76% of the variance in the sample with a strong indication that aril differed from the rest of the plant parts. 

![](https://github.com/MartenKlaesson/Genome-Analysis/blob/master/results/PCA_plot.jpeg)

Figure 6. PCA plot showing the variance between aril and rest of the plant parts.


I created a heatmap to get a good visualization of difference between expression. I chose to present the top 20 genes for good visualization. The red color indicates high expression, where a color indicates low expression. It's clear that there are some genes that are highly expressed in aril, and not in the other plant parts, also the other way around. 

![](https://github.com/MartenKlaesson/Genome-Analysis/blob/master/results/Rplot05.jpeg)


## Biological interpretation

I looked up the most expressed genes in order to find clues regarding the characteristic odor coming from the durian fruit.
Starting with gene-LOC111308047. According to genebank its a gene coding for Methionine gamma-lyase. It degrades sulfur-containing amino acids to α-keto acids, ammonia, and thiols. Since the odor from durian is caused mainly by sulphur it could be a good clue that this process happens with high expression in the aril.

LOC111310301 is another interesting gene coding for dehydration-responsive element-binding protein. This one is highly expressed in the aril, but not in other parts. It's interesting because it's something i would expect to find in all parts, but one interpretation is that the fruit of the plant could handle dehydration in another way than the rest of the plant. 
I went throuhg some genes but for my biological question about what genes are involved in causing the odor i would say the first one i looked at was most interesting (gene-LOC111308047). 


##Some final thoughts

This course has been a good introduction to working with genomes. All the steps in my pipeline has been first encounters. So a lot of time has been put into reading up and understanding the various programs used. In retrospect i feel like it has been good, since ive learnt a lot having to struggle with the steps. Also i didn't have much experience in using github or keeping a good file structure, but after the course i feel like i do both much better.
