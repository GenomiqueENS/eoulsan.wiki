Single-cell RNA-seq (scRNA-seq) analysis using SMART-seq2 data`
====================
  
This tutorial outlines an analysis for single-cell analysis using SMART-seq2 data. The following is required before going further:
*  An installed copy of [Eoulsan](http://outils.genomique.biologie.ens.fr/eoulsan/installing.html) ;
*  A dataset (fastq files) ;
*  A reference genome ;
*  A transcriptome annotation ;
*  A workflow file ;
*  A design file ;
*  (optional) A configuration file.

Processing SMART-seq2 data (from read filtering to gene expression counting) is similar to [bulk RNA-seq analysis](https://github.com/GenomicParisCentre/eoulsan/wiki/RNASeq). Only the normalization steps and the downstream "biological" analysis require methods specific to scRNA-seq. These methods are shared with [10x Genomics Chromium data analysis](https://github.com/GenomicParisCentre/eoulsan/wiki/10XGenomics] (as of now, the 10x expression files aren't compatible yet with the tools implemented in Eoulsan).
