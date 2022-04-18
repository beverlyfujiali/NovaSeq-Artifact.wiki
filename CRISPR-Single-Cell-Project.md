# Using a Somatic Variant Caller
1. Obtain .fastq files = read-level data from sequencing
2. Turn into .bam files = aligned to reference (usually hg19)
3. Use tumor .bam file and a matched normal .bam file to call somatic variants; if no matched normal, use panel-of-normals
4. Post-process somatic variants through pipeline

# Gaudelli Dataset
Completed (14 April 2022):
* (15) Name=SRR11307672.vcf.sh
...
* (30) Name=SRR11307687.vcf.sh
...
* (63) Name=SRR11307720.vcf.sh
...

Failed (14 April 2022):
* Name=SRR11307677.vcf.sh
* Name=SRR11307709.vcf.sh
* Name=SRR11307711.vcf.sh 

Completed (14 April 2022):
* (15) Name=SRR11307672.vcf.sh
...
* (30) Name=SRR11307687.vcf.sh
...
* (63) Name=SRR11307720.vcf.sh
...

Running (18 April 2022):
* Short Partition: 64 ~ 80
* Park Partition: 80 ~ 150

Holes (18 April 2022):
* Name=7647, 7651-56, 7658-63, 7672-74, 7677, 7709, 7711-15, 7721-7750, 7755-7761, 7764



