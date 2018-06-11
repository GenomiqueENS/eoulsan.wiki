Single-cell RNA-seq (scRNA-seq) analysis using SMART-seq2 data`
====================
  
This tutorial outlines an analysis for single-cell analysis using SMART-seq2 data. The following is required before going further:
*  A dataset (fastq files) ;
*  A reference genome (fasta file) ;
*  A transcriptome annotation (gff, gff3, or gtf file) ;
*  An installed copy of [Eoulsan](http://outils.genomique.biologie.ens.fr/eoulsan/installing.html) ;
*  A workflow file (xml file) ;
*  A design file (txt file) ;
*  (optional) A configuration file (txt file).

Processing SMART-seq2 data (from read filtering to gene expression counting) is similar to [bulk RNA-seq analysis](https://github.com/GenomicParisCentre/eoulsan/wiki/RNASeq). Only the normalization steps and the downstream "biological" analysis require methods specific to scRNA-seq. These methods are shared with [10x Genomics Chromium data analysis](https://github.com/GenomicParisCentre/eoulsan/wiki/10XGenomics) (as of now, the 10x expression files aren't compatible yet with the tools implemented in Eoulsan).

| Step | Module used | Inputs | Output |
| -------- | -------- | --------  | -------- |
| Samples' quality check with FastQC | fastqc | FASTQ | HTML |
| Filter raw FASTQ files | filterreads | FASTQ  | FASTQ |
| Map the reads using STAR | mapreads | FASTQ  | SAM |
| Remove unmap and multimatches SAM entries | filtersam | SAM  | SAM |
| Count aligments with HTSeq-count | expression | SAM | TSV |
| Merge expression matrices into one matrix | matrixcreator | TSV | TSV |
| Aggregate quality checking with MultiQC | multiqc | LOG | HTML |
| Extract cells' metadata | reducer | design file | TSV |
| Extract features' metadata | featuresmetadataextractor | GFF, GFF3, or GTF | TSV |
| Filter bad quality cells | saturation-filtering | TSV | TSV |
| Normalization (no spike-ins) | scpoolednormalization | TSV | TSV |