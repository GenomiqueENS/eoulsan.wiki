# Eoulsan Developer Wiki

**WARNING: This documentation is outdated and will soon be updated.**

Eoulsan is a command line workflow engine for Next Generation Sequencing data analysis. It could be run either in standalone mode or in distributed mode using the Hadoop framework.

This wiki contains all necessary information for developing plug-ins for Eoulsan.

User documentation is available on [Eoulsan website](http://outils.genomique.biologie.ens.fr/eoulsan).

*As of Feb 5, 2012, this wiki is in beta.*

## Basics for developing with Eoulsan

  - [[Developping Requirements|Developping-Requirements]] for Eoulsan developing **[Updated for 2.0-beta1]**
  - Using [[Maven]] for creating and compiling an Eoulsan plug-in **[Updated for 2.0-beta1]**
  - [[Contribute Core Eoulsan|Contribute-Core-Eoulsan]] to Eoulsan core with Git **[Updated for 2.0-beta1]**
  - Eoulsan core [[Coding Policy|coding policy]] **[Updated for 2.0-beta1]**
  - The [Eoulsan javadoc](http://outils.genomique.biologie.ens.fr/eoulsan2/apidocs/index.html) for API reference
  - The [source code](http://outils.genomique.biologie.ens.fr/eoulsan2/xref/index.html) in XRef format
  - [Downloading sources](http://outils.genomique.biologie.ens.fr/eoulsan2/download-src.html)
  - The [Eoulsan website](http://outils.genomique.biologie.ens.fr/eoulsan2)

## Eoulsan 1.x links

  - The [Eoulsan javadoc](http://outils.genomique.biologie.ens.fr/eoulsan/apidocs/index.html) for API reference
  - The [source code](http://outils.genomique.biologie.ens.fr/eoulsan/xref/index.html) in XRef format
  - [Downloading sources](http://outils.genomique.biologie.ens.fr/eoulsan/download-src.html)
  - The [Eoulsan website](http://outils.genomique.biologie.ens.fr/eoulsan)

## Eoulsan code organization

- [[Code organization|Code-organization]] **[Updated for 2.0-beta1]**
- [[Concepts|Concepts]] **[Updated for 2.0-beta1]**


## Eoulsan Object model for handling NGS data

Eoulsan is not only a Workflow engine, it also provide an object model in the `fr.ens.transcriptome.eoulsan.bio` package for handling NGS data. Eoulsan object model can be used in a standalone mode in your project without launching the Eoulsan workflow. You just had to put the **eoulsan.jar** file in your classpath. This [sample](EoulsanOMStandalone) show how to use the Eoulsan Object model without Eoulsan workflow engine.

  - Handling [[sequences|Sequence]] and alphabets
  - [Sequence IO](SequenceIO)
  - Handling [[reads|Read-Sequence]] and FASTQ formats
  - [Reads IO](ReadSequenceIO)
  - [[Filtering Reads|Filtering reads]]
  - Handling [GFF3 data](GFFEntry)
  - [GFF3 IO](GFFIO)
  - [[Filtering Alignments|Filtering alignments]]

## Support classes

  - Accessing Eoulsan [[Settings|Settings-Class]]
  - The [[Runtime|Eoulsan-Runtime-Class]] object
  - The [[DataFile|Data-File-Class|]]
  - The [[Context|Context Class]] object
  - The [[exceptions|Exceptions-Class]]

## Service Provider Interface modules

The Eoulsan code is very modular. There is two level of modularity in Eoulsan:
  - Core SPI interfaces for managing core services like steps and data formats.
  - Step dedicated SPI interface for customizing common steps like filterreads or mapreads.

### Core SPI interfaces

The core SPI interface are essential to Eoulsan working, it allow to extend Eoulsan capacities for the user needs. To write an Eoulsan plug-in, the only way is to write one or more classes that implements the following interfaces. For a typical plug-in user usually only implements the `Step` and `DataFormat` interface.

  - Writing a [[step|Writing-Step-Plugin]]. A `Step` is a class that is called to process data. There is a step of each element of the worflow to execute.
  - Writing a [[data format|Writing-Data-Format]]. A `DataFormat` class define a data type that allow to the Eoulsan engine to check if all the necessary data is available before the starting of the workflow. It allow also easy access to the data inside a Step.
  - Writing a [[protocol|Writing-Protocol]]. A `Protocol` class allow define data access with custom URL like `genome://mouse` or `s3://mybucket/mydir/foobar`.
  - Writing a [[a command (Action)|Writing-Action]] for Eoulsan command line. The `Action` class allow user to define its own Eoulsan command like the built-in exec, awsexec or createdesign.

### Step dedicated SPI interfaces

To avoid code duplication and forbid the creation of too many step, some steps are modular. It allow quick development of steps that fulfil the custom needs of the user.  

  - Writing a [[reads filter|Filtering-Reads]] for the [readsfilter step](http://www.outils.genomique.biologie.ens.fr/eoulsan/step-filterreads.html)
  - Writing a [[mapper wrapper|Writing-Mapper|]] for the [mapreads step](http://www.outils.genomique.biologie.ens.fr/eoulsan/step-mapreads.html)
  - Writing a [SAM filter](WritingSAMFilter) for the [filtersam step](http://www.outils.genomique.biologie.ens.fr/eoulsan/step-filterandmap.html)
