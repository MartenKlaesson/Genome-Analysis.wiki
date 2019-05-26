This pipeline describes what program i've used and in what order. It's meant to be able to give good guidelines if someone would like to replicate my experiments. 

## File structure
The data was managed using a file structure in rackham along with github. I created folders for Analysis, Code and Raw data. The Code folder was linked straight to github so i could write batch scripts in github and then just pull them to my Code folder.  


## Canu
I used Canu to do the genome assembly. I ran the program on 4 cores for 20 hours with default parameters. The estimated genomesize was put to 40m basepairs since according to the paper for durian the longest scaffold was 38m basepairs. This way i knew it was enough. 

`canu -p Genome_Assembly \`
`-d /home/martene/Genome_Analysis/Raw_Data/Pacbio_data/Genome_Assembly \`
`genomeSize=40m \`
`-pacbio-raw /home/martene/Genome_Analysis/Raw_Data/Pacbio_data/Scaffold_10.fq.gz`

## BWA
I used BWA to align illumina sequences to our genome scaffold. This had to be done as a pre step in order to be able to correct our assembly with illumina reads.

`bwa mem /home/martene/Genome_Analysis/Analysis/Genome_Assembly/Genome_Assembly.contigs.fasta /home/martene/Genome_Analysis/Raw_Data/Illumina_data/Illumina_Scaffold_1 /home/martene/Genome_Analysis/Raw_Data/Illumina_data/Illumina_Scaffold_3 > /home/martene/Genome_Analysis/Analysis/Scratch/BWA.sam  `

## Samtools
Output from BWA was in .sam format. Pilon assembly correction requires .bam files as input. The files were also indexed and sorted. 

`Bam compress: samtools view -S -b BWA.sam > BWA.bam`
`Bam sort: samtools sort BWA.bam -o BWA.sorted.bam`
`Bam index: samtools index -b BWA.sorted.bam`


<img align="left" src="https://imgur.com/a/7dQsDwA" width="500" > ![](https://imgur.com/a/7dQsDwA)
## Pilon


## Trimmomatic

## FastQC

## Bowtie

## Tophat

## Samtools

## Trinity

## Maker

## Augustus

## Htseq-count

## DESeq2