# How to write and Implement a Galaxytool

# Introduction

Galaxy is an open, web-based platform for data intensive biomedical research. Whether on the free public server or your own instance, you can perform, reproduce, and share complete analyses. 

For more information about galaxy tools: http://link/

Eoulsan can interpret a galaxytools xml file to create step in a pipeline.

# Galaxy tools tags

The following code define a example `xml` for galaxy in eoulsan:
```
<tool id="bam2bedgraph" name="bam2bedgraph">
  <description>Convert bam files to bigwig file</description>
  <command>bamCoverage -b $input_bam -bai $input_bai -o $output_bedgraph -of bedgraph</command>
  <inputs>
    <param format="bam" name="input_bam" type="data" label="Source file"/>
    <param format="bai" name="input_bai" type="data" label="Source file"/>
  </inputs>
  <outputs>
    <data format="bedgraph" name="output_bedgraph" />
  </outputs>

</tool>
```
Were is a list of the supported galaxy .xml tags by eoulsan:
- `<tool>` tag, has two mandatory elements `id` and `name`, which are necessary for eoulsan. 
- `<command>` tag, which contains the command line of the tool you want to use. 
- `<inputs>` tag, contains `param` tags, defining the input files for the galaxy step.
- for each`<param>` tag in `inputs` tag, you can define an input file 
- `<outputs>` tag, contains `data` tags, defining the output files of the galaxy step.
- `<data>` tag

*Note: variable in `command` need to refer to `inputs` and `outputs` and undefined `dataformat` also need to be defined. See the [[Eoulsan dataformat wiki section|dataformat section]] for more information*

# Galaxy tools limitations

# Galaxy tools using a Docker image

You can execute a command through a docker image, using `interpreter="docker"` and `dockerimage` elements in `command``tag.
Here is an example:
```
<command interpreter="docker" dockerimage="genomicpariscentre/deeptools:1.5.12">bamCoverage -b $input_bam -bai $input_bai -o $output_bedgraph -of bedgraph</command>
```
*Note: Actually `DataType` and `DataFormat` are implemented using hand written java classes but in a future version of Eoulsan, this objects will be defined using XML files.*

A `DataType` object contains the following information:
  - A name
  - A description
  - A file prefix
  - A flag to indicate if the data is related to the whole analysis (e.g. genome sequence file) or if there is a file of the `DataType` for each sample (e.g. a file that contains reads of a sample)
  - A flag to indicate if the `DataType` can be provided by the design file
  - The name of the column in the design file that provide the `DataType`



## Registering a !DataType

As the use of the `DataFormatService` service class is mandatory with `DataFormat`, all the `DataFormat` classes must be registered by adding the full name of the class in the **`fr.ens.transcriptome.eoulsan.data.DataFormat`* text file in the **META-INF/services** directory. See the [[Writing Step Plugin|Writing a step plugin section]] for more information:
```
fr.ens.transcriptome.eoulsan.data.ReadsFastqDataFormat
```

As a example for a **reads_fastq** `DataFormat` and the sample number 3 of the design file, Eoulsan will look for : **reads_3.fq** or its compressed versions (**reads_3.fq.gz**, **reads_3.fq.bz2**).