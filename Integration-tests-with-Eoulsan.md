# Integration tests with Eoulsan

# Introduction

Publication of a new version of the application implies that the code must be checked and validated with unitary tests. 
Integration or functional tests are created to reinforce analysis with one or several data sets, but manual launching is slow and fastidious. 
We chose to automate this operation. The open source software [[Jenkins|http://www.jenkins-ci.org/]] is installed on an Apache2 server, it can launch tests, compile results and save the history. 

The integration test is implemented in the software Eoulsan 2.0 with test-ng library java. 
The principle is very simple: an application is running and the output files are compared to the expected files.
Several comparisons are available:
- comparison of the contents, with a specific file comparator for fastq, sam, bam, or text and binary;
- comparison of the size files (): xls, pdf, html files;
- check presence or absence of certain files;
- possibility to exclude some comparison files.

# Creating an integration test

To create an integration test, we should create a global configuration file and a directory per test.
Eoulsan launches a set of integration tests and indicates an application (the last committed version for example) as following :
- with a command line Eoulsan (example to run a set of tests):
```
$EOULSAN_PATH/eoulsan.sh it -testconf /path/to/configuration/file/it/it_global.conf -exec /path/to/executable/to/test/eoulsan-1.3-SNAPSHOT -f  /path/to/file/with/list/testname.txt
```

- with Maven, like in job defined in Jenkins (example to run only one test):
```
mvn clean install -Dit.conf.path=/path/to/configuration/file/it/it_global.conf -Dit.application.path=./targetdist/eoulsan-1.3-SNAPSHOT -Dit.test.name=testname
```


The integration test works with a very simple tree view:
```
$DIR/it_global.conf
$DIR/test/000001_<test_name>/
$DIR/output/<application_version_timestamp>
$DIR/log/
```
The `it_global.conf` is a global configuration file which defines main path directories and common options for tests.

The test folder includes: 
- a configuration file (`test.conf` - mandatory name), if the file name is different, the test is skipped.
- all input files needed to run the application, 
- a directory `expected_<version-number>` with all expected files to compare, they can be generated with a referenced version on the application or the script (if this directory is missing, the execution stops).

For each execution of the test produce `$DIR/output/<application_version_timestamp>`and one `log` file per execution.

It is possible to run additional shell scripts before and/or after the application. If they are set in the global configuration file, the scripts will relate to all executed tests.

For more details, you can see the example available here. The script `run.sh` executes several commands: in the first step expected data are generated for all tests, in the second step the integration tests are run several times.