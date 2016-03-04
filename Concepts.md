
This page presents the Eoulsan concepts.

## Step core concepts

### Module

A module a class that contains the code to execute in a step. Several Step can use the same module.

### Step

A step contains an instance of a module, have a name, some parameters and is linked to other steps.

### Step parameters

The steps parameter are the parameter that are used to configure a Step. The step parameters are transmitted to an instance of a module using <tt>Module.configure()</tt> method.

### Step ports

Data are transmitted between steps using ports. There is two port types : input and output port.
Steps are usually linked using input ans output ports.

Input and output ports are not mandatory for a step (e.g. shell module has no port)

### Workflow

A workflow contains all the steps to execute.

### Task

A task is the execution unit of Eoulsan. Usually a task is the process of sample. As an example, if your filterread step has 4 FASTQ file to process, 4 tasks will be created.

A task is executed in an instance of a module using the <tt>Module.execute()</tt> method.

## Data concept

### Data

A Data is an object that is transmitted between 2 steps (between an input port and an output port).

A Data contains : a file, a format and metadata.

For some Data formats (e.g. FASTQ format), data are divided in several files (e.g. there 2 FASTQ files in paired-end). 

### DataMetadata

The metadata of a Data object contains information about the Data (e.g. FASTQ format for a FASTQ file, design information about the sample related to the data)

### DataFile

There are many classes that handle file in the Java ecosystem : File (from Java 1.0), Path (from Hadoop) and Path (from Java 7).

As the File class can only deals with files on local file system and as the Java Path class is not used in Hadoop, an abstraction layer upon this classes was necessary to easily handles all the file systems.

In addition to support many protocols (file://, ftp://, http://, https://, hdfs://) and Eoulsan dedicated protocols (gff://, gtf://, genome://, additionalannotation://), the <tt>DataFile</tt> come with many useful features:
- The <tt>open()</tt> method allow to create an uncompressed <tt>InputStream</tt> if the filename is related contains a compression extension. To get the compressed stream use the <tt>rawOpen()</tt> method
- The <tt>create()</tt> method allow to create an compressed <tt>OutputStream</tt> if the filename is related contains a compression extension. To get the compressed stream use the <tt>rawCreate()</tt> method

### Protocol

A <tt>Protocol</tt> in Eoulsan is a class that define how to read and write file on file system. The current supported protocols are:

- file://
- http://
- https://
- hdfs://
- s3://
- ftp:// (in read only)

In addition Eoulsan contains some storage protocols that allow to avoid data duplication using a central repository for:
- genomes: genome://
- gff annotations: gff://
- gtf annotations: gtf://
- additional annotations: additionalannotations://

<tt>Protocols</tt> can handle or not the following features:
- read data
- write data
- create symbolic link
- list directory
- create directory
- delete file or directory
- rename file or directory

## Other concepts

### Requirement
### Parallelization mode

## Step execution process

### StepConfigurationContext
### TaskContext
### TaskStatus
### TaskResult

## Special modules

### Generator
### Checker
### Splitter and mergers
### Galaxy tool



