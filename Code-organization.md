This page presents the Eoulsan code organization that can be useful for a Eoulsan plugin developer. This page don't show information about internal organisation of Eoulsan like the workflow engine.

Like any Java project, the Eoulsan code is divided in packages. The Eoulsan package can be gathered in several categories:


### Common packages

- <tt>fr.ens.biologie.genomique.eoulsan</tt>: the main Eoulsan package.
 - <tt>Main</tt>: The main class of Eoulsan, store the command line arguments
 - <tt>MainHadoop</tt>: Main class when launch hadoop -jar
 - <tt>MainCLI</tt>: Main class in other cases
 - <tt>EoulsanRuntime</tt>: Eoulsan Runtime class to handle temporary directories, create input and output streams
 - <tt>Globals</tt>: Main constants of Eoulsan
 - <tt>Settings</tt>: Global parameters/configuration of Eoulsan or workflow
 - <tt>EoulsanLogger</tt>: Logger class that allow to store log messages in the right log file
 - <tt>EoulsanError</tt>, <tt>EoulsanException</tt> and <tt>EoulsanRuntimeException</tt>: Eoulsan exception classes

- <tt>fr.ens.biologie.genomique.eoulsan.util</tt>: Util packages
 - <tt>FileUtils</tt>: This class contains file utility methods
 - <tt>ProcessUtils</tt>: This class contains utility methods to launch external process
 - <tt>StringsUtils</tt>: This class contains String utility methods
 - <tt>SystemUtils</tt>: This class contains utility methods to get information about the OS
 - <tt>FileUtils</tt>: This class contains file utility methods
 - <tt>Utils</tt>: This class contains file utility methods to manage Collection and check preconditions
 - <tt>Version</tt>: This class allow to parse a version string
- <tt>fr.ens.biologie.genomique.eoulsan.util.cloud</tt>: Utility package dedicated to cloud computing
- <tt>fr.ens.biologie.genomique.eoulsan.util.docker</tt>: Utility package dedicated to Docker
- <tt>fr.ens.biologie.genomique.eoulsan.util.hadoop</tt>: Utility package dedicated to Hadoop
- <tt>fr.ens.biologie.genomique.eoulsan.util.locker</tt>: Utility package that contains lockers to avoid that several read mapping tasks runs at the same time on a Hadoop mode
- <tt>fr.ens.biologie.genomique.eoulsan.util.r</tt>: Utility package dedicated to R
 


### Bio packages

- <tt>fr.ens.biologie.genomique.eoulsan.bio</tt>:
 - <tt>Alphabets</tt>: Define RNA and DNA alphabets
 - <tt>FastqFormat</tt>: Enum that handle all the FASTQ formats and conversion
 - <tt>GenomeDescription</tt>: Store Genome information (chromosomes names and sizes, checksum)
 - <tt>GenomicArray</tt>: Class used by Java HTSeq-count implementation
 - <tt>GenomicInterval</tt>: Genomic interval
 - <tt>GFFEntry</tt>: GFF3 entry
 - <tt>IlluminaReadId</tt>: Illumina FASTQ Id parser
 - <tt>ReadSequence</tt>: FASTQ entry
 - <tt>Sequence</tt>: FASTQ entry
- <tt>fr.ens.biologie.genomique.eoulsan.bio.readsmappers</tt>: Classes to map FASTQ files using mappers (e.g. Bowtie, STAR...)
- <tt>fr.ens.biologie.genomique.eoulsan.bio.io</tt>: Classes to read and write bio object
- <tt>fr.ens.biologie.genomique.eoulsan.bio.io.hadoop</tt>: Classes to read and write bio object for hadoop map/reduce tasks
- <tt>fr.ens.biologie.genomique.eoulsan.bio.alignmentsfilters</tt>: Classes to filter SAM entries
- <tt>fr.ens.biologie.genomique.eoulsan.bio.expressioncounters</tt>: Classes to count expression (e.g. HTSeq-count Java implementation)
- <tt>fr.ens.biologie.genomique.eoulsan.bio.readsfilters</tt>: Classes to filter FASTQ entries

### Module packages

Modules bundled in Eouslsan are gathered in the <tt>fr.ens.biologie.genomique.eoulsan.module.*</tt> packages:

- <tt>fr.ens.biologie.genomique.eoulsan.module</tt>: This package contains core module that are not related to a bioinformatic task (e.g. import, design, merger, splitter...)
- <tt>fr.ens.biologie.genomique.eoulsan.module.diffana</tt>: Normalization and differential analysis module package
- <tt>fr.ens.biologie.genomique.eoulsan.module.expression</tt>: Expression computation module package (e.g. HTSeq-count)
- <tt>fr.ens.biologie.genomique.eoulsan.module.expression.local</tt>: Expression computation module package, local mode implementation
- <tt>fr.ens.biologie.genomique.eoulsan.module.expression.hadoop</tt>: Expression computation module package, Hadoop mode implementation
- <tt>fr.ens.biologie.genomique.eoulsan.module.fastqc</tt>: FastQC module package
- <tt>fr.ens.biologie.genomique.eoulsan.module.generators</tt>: Generator packages
- <tt>fr.ens.biologie.genomique.eoulsan.module.mapping</tt>: FASTQ mapping package
- <tt>fr.ens.biologie.genomique.eoulsan.module.mapping.local</tt>: FASTQ mapping package, local mode implementation
- <tt>fr.ens.biologie.genomique.eoulsan.module.mapping.hadoop</tt>: FASTQ mapping package, Hadoop mode implementation

The module classes communicate with the workflow engine using the classes of the <tt>fr.ens.biologie.genomique.eoulsan.core</tt> package:
- <tt>FileNaming</tt>: Class that define the name of the output files of the workflow
- <tt>InputPort</tt>: Class that define an input port of a module
- <tt>InputPorts</tt>: Class that define all the input ports of a module
- <tt>InputPortsBuilder</tt>: Helper class that simplify the creation of input ports
- <tt>OutputPort</tt>: Class that define an output port of a module
- <tt>OutputPorts</tt>: Class that define all the output ports of a module
- <tt>OutputPortsBuilder</tt>: Helper class that simplify the creation of output ports
- <tt>Module</tt>: Interface that define a module
- <tt>Modules</tt>: Class that contains utility methods to print/throw warning/exception if a module parameter is deprecated/renamed...
- <tt>Parameter</tt>: This class define a module parameter
- <tt>Step</tt>: This interface define a Step (= module + parameters + connected ports)
- <tt>StepConfigurationContext</tt>: Step configuration interface used when configuring a module
- <tt>TaskContext</tt>: Context created when executing a task
- <tt>TaskStatus</tt>: Interface used by a module to communicate with the workflow when executing a task
- <tt>TaskResult</tt>: Interface used to define the result of a task
- <tt>Workflow</tt>: This interface contains information about the workflow like all the steps of the workflow

The module classes **must not** use the related classes to the internal implementation of the workflow engine located in the following packages because the API may change:
- <tt>fr.ens.biologie.genomique.eoulsan.core.workflow</tt>: Internal classes of the workflow engine
- <tt>fr.ens.biologie.genomique.eoulsan.core.schedulers</tt>: Eoulsan scheduler classes
- <tt>fr.ens.biologie.genomique.eoulsan.core.schedulers.cluster</tt>: Job scheduler classes (e.g. SLURM, TORQUE)

### Other useful packages

- <tt>fr.ens.biologie.genomique.eoulsan.translators</tt>: This package contains classes managing additional annotation (e.g. biomart) and generation XLSX or ODS files with links to websites.
- <tt>fr.ens.biologie.genomique.eoulsan.splitermergers</tt>: This packages contains classes that allow or split and merge some file formats. It is very useful when using Eoulsan in clusterexec mode.
- <tt>fr.ens.biologie.genomique.eoulsan.requirements</tt>: This package define a module requirement (e.g. Docker image, executable or Rserve server)
- <tt>fr.ens.biologie.genomique.eoulsan.actions</tt>: This package contains all the Eoulsan action classes (e.g. exec, clusterexec, createdesign...)


