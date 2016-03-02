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