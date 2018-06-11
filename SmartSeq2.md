Single-cell RNA-seq (scRNA-seq) analysis using SMART-seq2 data
====================
  
This tutorial outlines an analysis for single-cell analysis using SMART-seq2 data. The following is required before going further:
*  A dataset (FASTQ files) ;
*  A reference genome (FASTA file) ;
*  A transcriptome annotation (GFF, GFF3, or GTF file) ;
*  An installed copy of [Eoulsan](http://outils.genomique.biologie.ens.fr/eoulsan/installing.html) ;
*  A workflow file (XML file) ;
*  A design file (TXT file) ;
*  (optional) A configuration file (TXT file).

Processing SMART-seq2 data (from read filtering to gene expression counting) is similar to [bulk RNA-seq analysis](https://github.com/GenomicParisCentre/eoulsan/wiki/RNASeq). Only the normalization steps and the downstream "biological" analysis require methods specific to scRNA-seq. These methods are shared with [10x Genomics Chromium data analysis](https://github.com/GenomicParisCentre/eoulsan/wiki/10XGenomics) (as of now, the 10x expression files aren't compatible yet with the tools implemented in Eoulsan).

| Step | Module used | Inputs | Output |
| -------- | -------- | --------  | -------- |
| Samples' quality check with FastQC | [fastqc](http://outils.genomique.biologie.ens.fr/eoulsan2/module-fastqc.html) | FASTQ | HTML |
| Filter raw FASTQ files | [filterreads](http://outils.genomique.biologie.ens.fr/eoulsan2/module-filterreads.html) | FASTQ  | FASTQ |
| Map the reads using STAR | [mapreads](http://outils.genomique.biologie.ens.fr/eoulsan2/module-mapreads.html) | FASTQ  | SAM |
| Remove unmapped and multimatched SAM entries | [filtersam](http://outils.genomique.biologie.ens.fr/eoulsan2/module-filteralignments.html) | SAM  | SAM |
| Count aligments with HTSeq-count | [expression](http://outils.genomique.biologie.ens.fr/eoulsan2/module-expression.html) | SAM | TSV |
| Merge expression matrices (1 per cell) into one "genes x cells" matrix | [matrixcreator](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-Matrix-Creator) | TSV | TSV |
| Aggregate quality checking with MultiQC | [multiqc](http://outils.genomique.biologie.ens.fr/eoulsan2/module-multiqc.html) | LOG | HTML |
| Extract cells' metadata | [reducer](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-Cell-Data-Extractor) | TXT | TSV |
| Extract features' metadata | [featuresmetadataextractor](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-Features-Metadata-Extractor) | GFF, GFF3, or GTF | TSV |
| Filter bad quality cells | [saturation-filtering](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-saturation-filtering) | TSV | TSV |
| Normalization (no spike-ins) | [scpoolednormalization](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-Spikeless-Pooled-Normalization) | TSV | TSV |

TL;DR
-----
```bash

# Step 1: get the data
$ wget 
  wget http://outils.genomique.biologie.ens.fr/leburon/downloads/eoulsan-samples/genome.fasta.bz2 && \
  wget http://outils.genomique.biologie.ens.fr/leburon/downloads/eoulsan-samples/annotation.gff.bz2
  
# Step 2: create the design file
$ eoulsan.sh createdesign *.fq.bz2 genome.fasta.bz2 annotation.gff.bz2

# Step 3: create the workflow file or use an existing one
$ wget 

# Step 4: launch the analysis
$ eoulsan.sh exec workflow-local.xml design.txt
```

