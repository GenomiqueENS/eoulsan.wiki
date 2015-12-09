# Writing and implementing a Galaxy tool

# Introduction

Galaxy is an open, web-based platform for data intensive biomedical research. Whether on the free public server or your own instance, you can perform, reproduce, and share complete analyses. 

Eoulsan can interpret a galaxytools xml file to create step in a pipeline. For more information about galaxy tools: [[The Galaxy Project website|https://galaxyproject.org/]]

# Galaxy tools tags

The following code define a xml example for galaxy in eoulsan:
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
- `<description>` tag obviously contains the tool's description.
- `<command>` tag contains the command line of the tool you want to use. 
- `<inputs>` tag contains `param` tags, defining the input files for the galaxy step.
- for each`<param>` tag in `inputs` tag, you can define an input file 
- `<outputs>` tag contains `data` tags, defining the output files of the galaxy step.
- for each `<data>` tag in `outputs` tag, you can define an output file 
- `<conditional>` tag is a container for conditional parameters in the tool ( must contain <when> tag sets ) - the command line is wrapped in an if-else statement. 

  /** The Constant VERSION_TAG. */
  private static final String VERSION_TAG = "version";

  /** The Constant CONDITIONAL. */
  private static final String CONDITIONAL = "conditional";

*Note: variable in `command` need to refer to `inputs` and `outputs` and undefined `dataformat` also need to be defined. See the [[Eoulsan dataformat wiki section|dataformat section]] for more information*


# Limitations
Eoulsan only supports the previously defined tags from galaxy tools xml files at the moment.
# Galaxy tools using a Docker image

You can execute a command through an available docker image, using `interpreter="docker"` and `dockerimage` elements in `command` tag.

Here is an example:
```
<command interpreter="docker" dockerimage="genomicpariscentre/deeptools:1.5.12">
   bamCoverage -b $input_bam -bai $input_bai -o $output_bedgraph -of bedgraph
</command>
```
# Localisation of Galaxy tools and formats.
To allow Eoulsan to recognize and use the galaxy tool. The location of galaxy tools and [[formats|dataformat section]] xml files need to be specified to Eoulsan.

Either add to `.eoulsan` file in your home folder:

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

*Note: Those parameter can even be a link to a repository.*

Here is an example:

```
main.format.path=https://raw.githubusercontent.com/GenomicParisCentre/eoulsan-tools/master/formats
main.galaxy.tool.path=https://raw.githubusercontent.com/GenomicParisCentre/eoulsan-tools/master/galaxytools
```

## Registering a !DataType
 the **META-INF/services** directory. 