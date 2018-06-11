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






