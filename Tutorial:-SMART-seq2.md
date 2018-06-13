Single-cell RNA-seq (scRNA-seq) tutorial: SMART-seq2 data
====================

The following is required before going any further:
*  A dataset (FASTQ files) ;
*  A reference genome (FASTA file) ;
*  A transcriptome annotation (GFF, GFF3, or GTF file) ;
*  An installed copy of [Eoulsan](http://outils.genomique.biologie.ens.fr/eoulsan/installing.html).

Processing SMART-seq2 data (from read filtering to gene expression counting) is similar to [bulk RNA-seq analysis](https://github.com/GenomicParisCentre/eoulsan/wiki/RNASeq). The normalization and cell quality control steps as well as the downstream "biological" analysis require methods specific to scRNA-seq. These methods are shared with the [10x Genomics Chromium data analysis](https://github.com/GenomicParisCentre/eoulsan/wiki/10XGenomics) (as of now [12th June, 2018], the 10x-derived expression files aren't compatible yet with the tools implemented in Eoulsan, downstream analysis should be done directly in R).

| Step | Module name | Input(s) | Output(s) |
| -------- | -------- | --------  | -------- |
| Samples' quality check with FastQC | [fastqc](http://outils.genomique.biologie.ens.fr/eoulsan2/module-fastqc.html) | FASTQ | HTML |
| Filter raw FASTQ files | [filterreads](http://outils.genomique.biologie.ens.fr/eoulsan2/module-filterreads.html) | FASTQ  | FASTQ |
| Map the reads using STAR | [mapreads](http://outils.genomique.biologie.ens.fr/eoulsan2/module-mapreads.html) | FASTQ  | SAM |
| Remove unmapped and multimapped reads | [filtersam](http://outils.genomique.biologie.ens.fr/eoulsan2/module-filteralignments.html) | SAM  | SAM |
| Count alignments with HTSeq-count | [expression](http://outils.genomique.biologie.ens.fr/eoulsan2/module-expression.html) | SAM | TSV |
| Aggregate quality checking with MultiQC | [multiqc](http://outils.genomique.biologie.ens.fr/eoulsan2/module-multiqc.html) | LOG | HTML |
| Merge expression matrices (1 per cell) into one "genes x cells" matrix | [matrixcreator](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-Matrix-Creator) | TSV | TSV |
| Extract cells' metadata | [reducer](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-Cell-Data-Extractor) | TXT | TSV |
| Extract features' metadata | [featuresmetadataextractor](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-Features-Metadata-Extractor) | GFF, GFF3, or GTF | TSV |
| Filter bad quality cells | [saturation-filtering](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-saturation-filtering) | TSV | TSV |
| Normalization (no spike-ins) | [scpoolednormalization](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-Spikeless-Pooled-Normalization) | TSV | TSV |

# Short version

```bash

# Step 1: download the data
$ mkdir data
$ cd data
$ wget http://outils.genomique.biologie.ens.fr/leburon/downloads/eoulsan-samples/scrnaseq-smartseq2/smartseq2.tar
$ tar -xvf smartseq2.tar
$ cd ..
$ wget http://outils.genomique.biologie.ens.fr/leburon/downloads/eoulsan-samples/genomes/mm10ens91.fasta.bz2 && \
  wget http://outils.genomique.biologie.ens.fr/leburon/downloads/eoulsan-samples/genomes/mm10ens91.gtf.bz2

# Step 2: create the design file
$ eoulsan.sh createdesign ./data/*.fq.bz2 mm10ens91.fasta.bz2 mm10ens91.gtf.bz2

# Step 3: create the workflow file or use/modify one
$ wget 

# Step 4: launch the analysis
$ eoulsan.sh exec workflow-local.xml design.txt
```

# Long version

Step 1: downloading the data
--------------------------
In this section, some sample files are provided to test an Eoulsan single-cell RNA-seq workflow on SMART-seq2 data. The data corresponds to mouse dendritic cells (including dendritic cells' precusors, macrophage and dendritic cells' precursors). To download it: 
```bash
$ mkdir data
$ cd data
$ wget http://outils.genomique.biologie.ens.fr/leburon/downloads/eoulsan-samples/scrnaseq-smartseq2/smartseq2.tar
$ tar -xvf smartseq2.tar
$ cd ..
$ wget http://outils.genomique.biologie.ens.fr/leburon/downloads/eoulsan-samples/genomes/mm10ens91.fasta.bz2 && \
  wget http://outils.genomique.biologie.ens.fr/leburon/downloads/eoulsan-samples/genomes/mm10ens91.gtf.bz2
```

For clarity and less clutter, the reads are stored in a separate folder (named "data" here).

Step 2: create the design file
------------------------------
You can create a design file with the following command:
```bash
$ eoulsan.sh createdesign -p data/*.fastq.gz genome.fasta.bz2 annotation.gff.bz2 annotation.gtf.bz2
```
You can modify the `design.txt` file to add additional information about known cell types or markers.
Note: Eoulsan automatically handles compressed files.

Step 3: create the workflow file
--------------------------------
To create a workflow file, the best solution is to reuse an existing one and adapt it to your needs. You can copy the workflow from the [10x Genomics Demo](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/blob/master/Demo/10xGenomics/workflow.xml). You can download it with the following command:
```bash
$ wget https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/blob/master/Demo/10xGenomics/workflow.xml
```
The workflow file contains the list of steps executed by Eoulsan. Each step has parameters and is related to a module to be executed. For each step you can change, add or remove parameters as well as inputs (although Eoulsan takes as input the previous step's output). Parameters are specific to a module, check the [documentation](http://outils.genomique.biologie.ens.fr/eoulsan2/modules.html) of the built-in modules for the list of available parameters.

### Step 3.1: FastQC
See [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/).
```XML
<!-- FastQC of unfiltered reads -->
    <step discardoutput="NO" id="step1unfilteredFastQC" skip="false">
      <name>fastqc</name>
      <inputs/>
      <parameters/>
    </step>
```

### Step 3.2: Filter reads
```XML
<!-- Remove low quality reads -->
    <step discardoutput="NO" id="step2filterReads" skip="false">
      <name>filterreads</name>
      <inputs/>
      <parameters>
        <parameter>
          <name>illuminaid</name>
          <value/>
        </parameter>
        <parameter>
          <name>trimpolynend</name>
          <value/>
        </parameter>
        <parameter>
          <name>length.minimal.length.threshold</name>
          <value>40</value>
        </parameter>
        <parameter>
          <name>quality.threshold</name>
          <value>30</value>
        </parameter>
      </parameters>
    </step>
```

### Step 3.3: Generate STAR index
```XML
<!-- STAR index generation -->
    <step discardoutput="ASAP" id="step3starIndexGenerator" skip="false">
      <name>starindexgenerator</name>
      <inputs/>
      <parameters>
        <parameter>
          <name>overhang</name>
          <value>100</value>
        </parameter>
        <parameter>
          <name>features.file.format</name>
          <value>gtf</value>
        </parameter>
        <parameter>
          <name>use.gtf.file</name>
          <value>true</value>
        </parameter>
        <parameter>
          <name>gtf.feature.exon</name>
          <value>exon</value>
        </parameter>
        <parameter>
          <name>gtf.tag.exon.parent.transcript</name>
          <value>transcript_id</value>
        </parameter>
      </parameters>
    </step>
```

### Step 3.4: Map the reads to the reference genome
```XML
<!-- Map reads -->
    <step discardoutput="ASAP" id="step4mapReads" skip="false">
      <name>mapreads</name>
      <inputs/>
      <parameters>
        <parameter>
          <name>mapper</name>
          <value>star</value>
        </parameter>
        <parameter>
          <name>mapper.version</name>
          <value>2.5.2b</value>
        </parameter>
        <parameter>
          <name>mapper.arguments</name>
          <value>--outSAMunmapped Within</value>
        </parameter>
      </parameters>
    </step>
```

### Step 3.5: Filter mapping 
```XML
<!-- Filter mapping -->
    <step discardoutput="ASAP" id="step5filterSAM" skip="false">
      <name>filtersam</name>
      <inputs/>
      <parameters>
        <parameter>
          <name>removeunmapped</name>
          <value>true</value>
        </parameter>
        <parameter>
          <name>removemultimatches</name>
          <value>true</value>
        </parameter>
      </parameters>
    </step>
```

### Step 3.6: Mapping quality control
A genome viewer software can also be used to check if the reads align mainly to exonic regions.
```XML
<!-- Mapping quality control -->
    <step discardoutput="NO" id="step6filteredSAMqc" skip="false">
      <name>fastqc</name>
      <inputs/>
      <parameters>
        <parameter>
          <name>input.format</name>
          <value>sam</value>
        </parameter>
      </parameters>
    </step>
```

### Step 3.7: SAM file conversion 
```XML
<!-- Convert SAM file to BAM -->
    <step discardoutput="NO" id="step7samToBAM" skip="false">
      <name>sam2bam</name>
      <inputs/>
      <parameters>
        <parameter>
          <name>compression.level</name>
          <value>5</value>
        </parameter>
      </parameters>
    </step>
```

### Step 3.8: Expression couting 
```XML
<!-- Expression counting with HTSeq-count -->
    <step discardoutput="NO" id="step8expression" skip="false">
      <name>expression</name>
      <inputs/>
      <parameters>
        <parameter>
          <name>counter</name>
          <value>htseq-count</value>
        </parameter>
        <parameter>
          <name>features.file.format</name>
          <value>gtf</value>
        </parameter>
        <parameter>
          <name>genomic.type</name>
          <value>exon</value>
        </parameter>
        <parameter>
          <name>attribute.id</name>
          <value>transcript_id</value>
        </parameter>
        <parameter>
          <name>stranded</name>
          <value>no</value>
        </parameter>
        <parameter>
          <name>overlap.mode</name>
          <value>intersection-nonempty</value>
        </parameter>
        <parameter>
          <name>remove.ambiguous.cases</name>
          <value>false</value>
        </parameter>
      </parameters>
    </step>
```

### Step 3.9: MultiQC 
```XML
<!-- Aggregate data quality checking -->
    <step discardoutput="NO" id="step9multiQC" skip="false">
      <name>multiqc</name>
      <inputs/>
      <parameters>
        <parameter>
          <name>reports</name>
          <value>fastqc,mapreads,expression</value>
        </parameter>
      </parameters>
    </step>
```

### Step 3.10: Prepare files for downstream analysis 
```XML
<!-- Merge expression matrices -->
    <step discardoutput="NO" id="step10aMergeMatrices" skip="false">
      <name>matrixcreator</name>
      <inputs/>
      <parameters/>
    </step>

<!-- Extract cellular metadata -->
    <step discardoutput="NO" id="step10bExtractCellMetadata" skip="false">
      <name>reducer</name>
      <inputs/>
      <parameters/>
    </step>
```

The parameters set here should correspond to the ones set for expression counting.
```XML
<!-- Extract feature metadata -->
    <step discardoutput="NO" id="step10cExtractFeatureMetadata" skip="false">
      <name>featuresmetadataextractor</name>
      <inputs/>
      <parameters>
        <parameter>
          <name>genomic.type</name>
          <value>exon</value>
        </parameter>
        <parameter>
          <name>attribute.id</name>
          <value>transcript_id</value>
        </parameter>
        <parameter>
          <name>mitochondrial.tag</name>
          <value>MT</value>
        </parameter>
        <parameter>
          <name>spike.tag</name>
          <value>ERCC</value>
        </parameter>
        <parameter>
          <name>features.file.format</name>
          <value>gtf</value>
        </parameter>
      </parameters>
    </step>
```

### Step 3.11: Filter bad quality cells (saturation curve)
[More parameters](https://github.com/ComputationalSystemsBiology/Single-cell-RNA-seq/wiki/Module-:-saturation-filtering) are available for the model fitting and threshold setting (minimum number of reads for a feature to be considered unique, saturation level, proportion of reads mapping to mitochondrial DNA or exogenous DNA).
```XML
<!-- Filter bad quality cells -->
    <step discardoutput="NO" id="step11filterCells" skip="false">
      <name>saturation-filtering</name>
      <inputs/>
      <parameters>
        <parameter>
          <name>n_cores</name>
          <value>8</value>
        </parameter>
      </parameters>
    </step>
```

The outputs of the two last steps (10abc and 11) will be used for the subsequent normalization and downstream analysis which require fine-tuning (eg, t-SNE clustering, the method used in Seurat, requires multiple runs to get a good low-dimensional visualization) depending on the analysis' objective and the experimental conditions, hence their absence from the present workflow. They should be included in the second workflow file if the analysis is completed with Eoulsan.

### Step 3.12: normalization on pooled counts for multiple cells
Step 12 should be completed in case no spike-ins are present in the dataset.
```XML
<!-- Filter bad quality cells -->
    <step discardoutput="NO" id="step12pooledNormalization" skip="false">
      <name>scpoolednormalization</name>
      <inputs/>
      <parameters>
        <parameter>
           <name>mode</name>
           <value>Endogenous</value>
         </parameter>
         <parameter>
           <name>precluster</name>
           <value>False</value>
         </parameter>
         <parameter>
           <name>cell_cycle</name>
           <value>False</value>
         </parameter>
      </parameters>
    </step>
```