This pipeline describes what program i've used and in what order. It's meant to be able to give good guidelines if someone would like to replicate my experiments. 

## File structure
The data was managed using a file structure in rackham along with github. I created folders for Analysis, Code and Raw data. The Code folder was linked straight to github so i could write batch scripts in github and then just pull them to my Code folder.  

# Genome
![](https://github.com/MartenKlaesson/Genome-Analysis/blob/master/results/Genome_assembly_pipeline.PNG)
## Canu
_Canu is a Genome Assembler and is designed for noisy long-read data from PacBio and Nanopore_


I used Canu to do the genome assembly. I ran the program on 4 cores for 20 hours with default parameters. The estimated genomesize was put to 40m basepairs since according to the paper for durian the longest scaffold was 38m basepairs. This way i knew it was enough. 

`canu -p Genome_Assembly \`
`-d /home/martene/Genome_Analysis/Raw_Data/Pacbio_data/Genome_Assembly \`
`genomeSize=40m \`
`-pacbio-raw /home/martene/Genome_Analysis/Raw_Data/Pacbio_data/Scaffold_10.fq.gz`

## BWA
_BWA is a software package for mapping low-divergent sequences against a large reference genome._

I used BWA to align illumina sequences to our genome scaffold. This had to be done as a pre step in order to be able to correct our assembly with illumina reads.

`bwa mem /home/martene/Genome_Analysis/Analysis/Genome_Assembly/Genome_Assembly.contigs.fasta /home/martene/Genome_Analysis/Raw_Data/Illumina_data/Illumina_Scaffold_1 /home/martene/Genome_Analysis/Raw_Data/Illumina_data/Illumina_Scaffold_3 > /home/martene/Genome_Analysis/Analysis/Scratch/BWA.sam  `

## Samtools
_Samtools is a set of utilities that manipulate alignments.  It does sorting, merging and indexing, and allows to retrieve reads in any regions swiftly._

Output from BWA was in .sam format. Pilon assembly correction requires .bam files as input. The files were also indexed and sorted. 

`Bam compress: samtools view -S -b BWA.sam > BWA.bam`
`Bam sort: samtools sort BWA.bam -o BWA.sorted.bam`
`Bam index: samtools index -b BWA.sorted.bam`


## Pilon
_Pilon is a software tool which can be used to automatically improve draft assemblies and find variation among strains, including large event detection_

To correct our assembly with the illumina reads we ran Pilon. It was done on 4 cores for 30 mins. The input was my newly created .bam file along with our genome assembly. 

`pilon --genome /home/martene/Genome_Analysis/Analysis/Genome_Assembly/Genome_Assembly.contigs.fasta --bam /home/martene/Genome_Analysis/Analysis/Scratch/BWA.sorted.bam --diploid --threads 4 --output /home/martene/Genome_Analysis/Analysis/Pilon_run/Pilon_output `

# Transcriptome
![](https://github.com/MartenKlaesson/Genome-Analysis/blob/master/results/Transcriptome_assembly_pipeline.PNG)

## Trimmomatic & FastQC
_Trimmomatic is a fast, multithreaded command line tool that can be used to trim and crop_
_Illumina (FASTQ) data as well as to remove adapters_

_FastQC aims to provide a simple way to do some quality control checks on raw sequence data coming from high throughput sequencing pipelines. It provides a modular set of analyses which you can use to give a quick impression of whether your data has any problems of which you should be aware before doing any further analysis._


One of our transcriptome pair reads were untrimmed. We had to trim it, and in order to assess the quality of the trimming fastQC was used. FastQC was used before and after trimming. 

trimmomatic code 
`java -jar /sw/apps/bioinfo/trimmomatic/0.36/rackham/trimmomatic-0.36.jar PE -threads 2 \ /home/martene/Genome_Analysis/Raw_Data/transcriptome/untrimmed/SRR6040095_scaffold_10.1.fastq.gz \ /home/martene/Genome_Analysis/Raw_Data/transcriptome/untrimmed/SRR6040095_scaffold_10.2.fastq.gz \ -baseout SRR6040095_scaffold_10.2.fastq.gz LEADING:3 TRAILING:3`

fastQC code
fastqc -o . SRR4050095_scaffold_10_trimmed_1P SRR06040095_scaffold_10_trimmed_2P



## Bowtie
_Bowtie 2 indexes the genome with an FM Index to keep its memory footprint small: for the human genome, its memory footprint is typically around 3.2 GB. Bowtie 2 supports gapped, local, and paired-end alignment modes._
_Before running Tophat, a program for mapping our reads to the genome assembly, we also needed an index file created with our genome assembly from pilon. This was done using bowtie._

Before running Tophat we also needed an index file created with our genome assembly from pilon. This was done using bowtie.

`bowtie2 -build Pilon_output.fasta genome_index_base`

## Tophat
_TopHat is used to align reads from an RNA-Seq experiment. It is a read-mapping algorithm and it aligns the reads to a reference genome. It is useful because it does not need to rely on known splice sites._

Ran Tophat to align our transcriptome reads to our genome assembly.
Sorted the output from tophat with samtools in the same way i did earlier in the pipeline.

`for file in /home/martene/Genome_Analysis/Raw_Data/transcriptome/trimmed/*_10.1.fastq.gz`
`do `
	`file2="$(sed 's/_10\.1/_10.2/' <<<$file)"`
	`output=$(basename $file)`
	`tophat -o /home/martene/Genome_Analysis/Analysis/Bowtie2_Tophat/outputfiles/tophat_out_${output%.fastq.gz} \`
	`-p 4 /home/martene/Genome_Analysis/Analysis/Bowtie2_Tophat/genome_index_base $file $file2`
`done`


## Trinity
_Trinity assembles transcript sequences from Illumina RNA-Seq data._

Ran Trinity transcript assembly on our transcriptome reads. We used a genome guided assembly.

`for file in /home/martene/Genome_Analysis/Analysis/Bowtie2_Tophat/transcriptome_alignment_sorted_2019-04-24/*.bam`
`do_`
	`_output=$(basename $file)`
  
 `Trinity --genome_guided_bam $file  --output /home/martene/Genome_Analysis/Analysis/Bowtie2_Tophat/transcriptome_alignment_sorted_2019-04-24/trinity_out_${output%.bam} \`
         `--genome_guided_max_intron 10000 \`
         `--max_memory 20G --CPU 4 `
`done`

# Annotation

## Maker
_MAKER is a portable and easily configurable genome annotation pipeline. Its purpose is to allow smaller eukaryotic and prokaryotic genome projects to independently annotate their genomes and to create genome databases._

In order to annotate our genome we ran maker the following way.
First of i created a folder called maker. In this folder i used the command 
`maker -CTL`. 
This creates control files for the Maker run.
One of the files, maker_opts.ctl contains different paths used by maker.
I opened the file and changed the path to where my genome is and my assembled RNA transcriptome. In the same file i had to change est2genome=1 from est2genome=0.

After these configurations the first run of maker was ready to go off by simply sbatching "maker" in the correct directory.

The result from maker had to be extracted by 
gff3_merge -d my_assembly_datastore_index.log  
$ maker2zff my_assembly.all.gff
fathom genome.ann genome.dna -validate > snap_validate_output.txt
By inspecting genome ann i noticed i've found about 900 genes.

In order to run snap, which is the next step we had to run the following code. 
fathom genome.ann genome.dna -categorize 1000 fathom uni.ann uni.dna -export 1000 -plus forge export.ann export.dna
Now we were ready for snap.

In this stage we trained a hmm for further improvement of our gene prediction model. 
This was done using 
hmm-assembler.pl my_genome . > my_genome.hmm
However, after running maker again with snaphmm no genes were found. After also trying the Augustus predictor without sucess we decided to continue working with a anotated genome from NCBI. This was also the proposed next step by Alejandro, our lab teacher. Worth to mention is that we ran our assembly to Quast where we noticed that we had 650 contigs, instead of the correct amount which is 1..


## Htseq-count
_HTSeq is a Python package that provides infrastructure to process data from high-throughput sequencing assays._

We realigned our transcriptome reads to the assembly downloaded from ncbi. 

For the next step we needed gtf format on our annotation.

`gffread sequence.gff3 -T -o sequence.gtf`

Then we ran Htseq, counting the amount of transcriptome reads that map to each feature. 

`for file in /home/martene/Genome_Analysis/Analysis/Bowtie2_Tophat/output_sorted/*`
`do`
	`output=$(basename $file)`
	`htseq-count -f bam -r pos -t CDS  $file /home/martene/Genome_Analysis/Analysis/GFF_seq/ref_genome_annotation_altered.gtf > htseq_count_text$output.txt -o /home/martene/Genome_Analysis/Analysis/htseq/htseq_2019-05-24_$output.bam`
`done`


# Differential expression

## DESeq2
_Differential gene expression analysis based on the negative binomial distribution._


FWe ran DESeq2 using the program R, in the environment Rstudio. From this a PCA-plot and a Heatmap was extracted. The information about this can be found in the file Dif_Exp.r
