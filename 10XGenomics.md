Single-cell RNA Seq tutorial: 10x Genonmics 
================

This tutorial will guide you through a full analysis of single-cell RNA seq data obtained from 10x Genomics protocol. 

Before starting, you may want to check: 
- How to [install Eoulsan](http://www.outils.genomique.biologie.ens.fr/eoulsan/installing.html)
- How does it work (_link to home_)

This tutorial uses an example dataset, supplied by 10x Genomics. You can find other public datasets on their [webpage](https://support.10xgenomics.com/single-cell-gene-expression/datasets). 

This tool is inspired from [UMI-tools](https://github.com/CGATOxford/UMI-tools/blob/master/doc/Single_cell_tutorial.md) single cell workflow.

| Step | Module | Inputs | Output |
| -------- | -------- | -------- | -------- |  
| [Fastqc](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)* | fastqc | FASTQ (R1, R2)  | _none_ |
| Filter reads* | filterreads | FASTQ (R1, R2)| FASTQ (R1, R2) | 
| Find cell barcodes whitelist | umiwhitelist | FASTQ (R1)  | TXT | 
| Extract CB/UMI from R1 to R2 | umiextract |  FASTQ (R1, R2) + TXT | FASTQ (R2)|
| Create STAR index* | starindexgenerator| FASTQ (R2) | Star index | 
| Reads mapping | mapreads | FASTQ (R2) | BAM |
| Filter SAM files* | filtersam | SAM | SAM | 
| Assign reads to genes | featurecounts | BAM + GTF | BAM | 
| [Multiqc](http://multiqc.info/)* | multiqc | Log files | HTML | 
| Convert SAM to BAM files |sam2bam | SAM | BAM | 
| Count unique reads per genes per cell | umicount | BAM | TSV | 

\* Optional steps


TL;DR
-----
```bash

# Step 1: get data 
wget http://cf.10xgenomics.com/samples/cell-exp/1.3.0/hgmm_100/hgmm_100_fastqs.tar;
tar -xf hgmm_100_fastqs.tar;
mkdir data
cat fastqs/hgmm_100_S1_L00?_R1_001.fastq.gz > data/hgmm_100_R1.fastq.gz;
cat fastqs/hgmm_100_S1_L00?_R2_001.fastq.gz > data/hgmm_100_R2.fastq.gz;
  
# Step 2: create the design file
eoulsan.sh createdesign -p data/*.fq.gz genome.fasta.bz2 annotation.gff.bz2

# Step 3: create the workflow file or use an existing one
wget ???

# Step 4: launch the analysis
eoulsan.sh exec workflow-local.xml design.txt
```

Step 1: obtaining the data
--------------------------
We provide in this section some samples files to test Eoulsan. The dataset is from a 10x Genomics experiment of a mixture of 100 cells from human and mouse. To download it: 
```bash
wget http://cf.10xgenomics.com/samples/cell-exp/1.3.0/hgmm_100/hgmm_100_fastqs.tar;
tar -xf hgmm_100_fastqs.tar;
```
You will get a directory called "fastqs". It contains data from 8 sequencing lanes, with three files for each lane: a read 1 file (R1), a read 2 file (R2) and a file containing the Sample Barcodes (Index). We don't need the sample barcodes files. To process the analysis, you nee to merge all reads 1 files into one single file (same for reads 2). 

Step 2: create the design file
------------------------------
Step 3: create the workflow file
--------------------------------
Step 4: launch the analysis
---------------------------






