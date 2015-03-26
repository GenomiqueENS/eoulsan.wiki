# Eoulsan development requirements

**WARNING: This documentation is outdated and will soon be updated.**

To develop an Eoulsan plugin, you need:

  - A Linux 64 bit (x86-64) distribution (e.g. [Ubuntu](http://www.ubuntu.com/), [Debian](http://www.debian.org/), [Fedora](http://fedoraproject.org/)...). You can develop on other system but your plug-in will not run with Eoulsan.
  - A [Java 6](http://www.oracle.com/technetwork/java/index.html) SDK
  - [Maven](http://maven.apache.org/) 2.2.x
  - An IDE like [Eclipse](http://www.eclipse.org/) (Optional)
  - An Internet connection to connect to git and maven repositories

## Installation with Ubuntu packages

If you use Ubuntu 11.10 (Oneiric Ocelot), you can install all the requirements with the next command line:
```shell
$ sudo apt-get install openjdk-6-jdk maven2 eclipse-jdt
```

## Maven configuration

To compile Eoulsan, the default memory allocated by Maven is not enough. Your must set the environment variable `MAVEN_OPTS` to do this. To change this variable using bash use the built-in command `export` (512MiB or 1GiB is a good amount of memory of Maven):

```shell
$ export MAVEN_OPTS=-Xmx1024m
```
