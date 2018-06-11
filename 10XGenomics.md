This tutorial will guide you through a full analysis of single-cell RNA seq data obtained from 10x Genomics protocol. 

Before starting, you may want to check: 
- How to [install Eoulsan](http://www.outils.genomique.biologie.ens.fr/eoulsan/installing.html)
- How does it work (_link to home_)

This tutorial uses an example dataset, supplied by 10x Genomics. You can find other public datasets on their [webpage](https://support.10xgenomics.com/single-cell-gene-expression/datasets). 

This tool is inspired from [UMI-tools](https://github.com/CGATOxford/UMI-tools/blob/master/doc/Single_cell_tutorial.md) single cell workflow.

| Step name | Inputs | Output | Optional | Details |
| -------- | -------- | -------- | -------- | -------- | 
| fastqc   | fastq (reads 1 and reads 2)   | _none_ | yes | |
| filterreads | fastq (reads 1 and reads 2)| Filtered fastq files | yes | |
| umiwhitelist   | fastq (reads 1)  | whitelist.txt | no |Find cells barcodes whitelist |
| umiextract |fastq (reads 1 and reads 2) + whitelist.txt | extracted fastq (reads 2 extracted)| no | Extract CB/UMI|
| starindexgenerator | fastq (reads 2 extracted) | Star index | yes (if index available) | Create STAR index |
| mapreads | fastq (reads 2 extracted) | BAM | no | Mapping |
| filtersam | SAM | SAM | yes | Filter SAM files |
| featurecounts | BAM + GTF | BAM | no | Assign reads to genes |
| multiqc | Log files | Html report | yes | [Multiqc](http://multiqc.info/) |
| sam2bam | SAM | BAM | no | Convert SAM to BAM files |
| umicount | BAM | counts.tsv | no | Count unique reads per genes per cell |








