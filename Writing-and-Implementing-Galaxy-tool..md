# How to write and Implement a Galaxytool

# Introduction

Galaxy is an open, web-based platform for data intensive biomedical research. Whether on the free public server or your own instance, you can perform, reproduce, and share complete analyses. 

For more information about galaxy tools: [[The Galaxy Project website|https://galaxyproject.org/]]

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

Here is a list of the supported galaxy .xml tags by eoulsan:
- `<tool>` tag, has two mandatory elements `id` and `name`, which are necessary for eoulsan. 
- `<command>` tag contains the command line of the tool you want to use. 
- `<inputs>` tag contains `param` tags, defining the input files for the galaxy step.
- for each`<param>` tag in `inputs` tag, you can define an input file 
- `<outputs>` tag contains `data` tags, defining the output files of the galaxy step.
- for each `<data>` tag in `outputs` tag, you can define an output file 


*Note: variable in `command` need to refer to `inputs` and `outputs` and undefined `dataformat` also need to be defined. See the [[Eoulsan dataformat wiki section|dataformat section]] for more information*


# Galaxy tools limitations

# Galaxy tools using a Docker image

You can execute a command through an available docker image, using `interpreter="docker"` and `dockerimage` elements in `command``tag.
Here is an example:
```
<command interpreter="docker" dockerimage="genomicpariscentre/deeptools:1.5.12">
   bamCoverage -b $input_bam -bai $input_bai -o $output_bedgraph -of bedgraph
</command>
```
# Localisation of Galaxy tools and formats.
To allow Eoulsan to recognize and use the galaxy tool. The location of galaxy tools and [[formats|dataformat section]] `xml`files need to be specified to Eoulsan.

Either add in your `.eoulsan` in your home folder:

```
main.format.path=/home/firmo/tests/galaxy/eoulsan-tools/formats
main.galaxy.tool.path=/home/firmo/tests/galaxy/eoulsan-tools/galaxytools
```
An alternative, in the `workflow.xml` file

```
        <parameter>
	        <name>main.galaxy.tool.path</name>
	        <value>/home/firmo/tests/galaxy/eoulsan-tools/galaxytools</value>
        </parameter>
        <parameter>
	        <name>main.format.path</name>
	        <value>/home/firmo/tests/galaxy/eoulsan-tools/formats</value>
        </parameter>
```
Those parameter can even be a link to a repository. Example in .eoulsan:

```
main.format.path=https://raw.githubusercontent.com/GenomicParisCentre/eoulsan-tools/master/formats
main.galaxy.tool.path=https://raw.githubusercontent.com/GenomicParisCentre/eoulsan-tools/master/galaxytools
```

or also:
```
        <parameter>
	        <name>main.galaxy.tool.path</name>
	        <value>https://raw.githubusercontent.com/GenomicParisCentre/eoulsan-tools/master/galaxytools</value>
        </parameter>
        <parameter>
	        <name>main.format.path</name>
	        <value>https://raw.githubusercontent.com/GenomicParisCentre/eoulsan-tools/master/formats</value>
        </parameter>
```
## Registering a !DataType

As the use of the `DataFormatService` service class is mandatory with `DataFormat`, all the `DataFormat` classes must be registered by adding the full name of the class in the **`fr.ens.transcriptome.eoulsan.data.DataFormat`* text file in the **META-INF/services** directory. See the [[Writing Step Plugin|Writing a step plugin section]] for more information:
```
fr.ens.transcriptome.eoulsan.data.ReadsFastqDataFormat
```

As a example for a **reads_fastq** `DataFormat` and the sample number 3 of the design file, Eoulsan will look for : **reads_3.fq** or its compressed versions (**reads_3.fq.gz**, **reads_3.fq.bz2**).