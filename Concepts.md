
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

A Data is a object that is transmitted between 2 steps (between an input port and an output port).

A Data contains a file, have a format an metadata.

For some Data formats (e.g. FASTQ format), data are divided in several files (e.g. there 2 FASTQ files in paired-end). 

### DataMetadata

### DataFile
### Protocol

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



