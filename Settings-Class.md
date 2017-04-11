# The Eoulsan Settings class

**WARNING: This documentation is outdated and will soon be updated.**

# Introduction

The `Settings` object contains the global configuration of Eoulsan. Values of the `Settings` object can be set with:
  - Hardcoded values in the [Globals class](http://outils.genomique.biologie.ens.fr/eoulsan/xref/fr/ens/transcriptome/eoulsan/Globals.html)
  - An [Eoulsan configuration file](http://www.outils.genomique.biologie.ens.fr/eoulsan/conffile.html)
  - The values in the [*global* section of the parameter file](http://www.outils.genomique.biologie.ens.fr/eoulsan/paramfile.html#Global_parameter_section)
  - The `setSetting(String key, String value)` method

The Javadoc of the `Settings` class is available [here](http://outils.genomique.biologie.ens.fr/eoulsan/apidocs/index.html?fr/ens/transcriptome/eoulsan/Settings.html).

# Getters and Setters

For all the common settings (listed in the [configuration file documentation](http://www.outils.genomique.biologie.ens.fr/eoulsan/conffile.html)) the `Settings` define a getter and a setter. Here an example for the temporary directory or the number of local threads to use. For boolean or integer values there is no need to convert the values in string.

```

settings.setTempDirectory("/tmp");
settings.setTempDirectory(); // "/tmp"

settings.getLocalThreadsNumber(4);
settings.getLocalThreadsNumber(); //4

```

If the developer wants to use custom settings it can use the `setSetting()` and `getSetting()` method:

```
settings.setSetting("myplugin.setting1","hello");
settings.getSetting("myplugin.setting1"); // "hello"
```

We advise you to use the same convention for settings names that the default Eoulsan settings. 

# How access to the `Settings` object

  - In a `execute` method of a `Step` object: Using the `Context` object:
```
Settings settings = context.getSettings();
```

  - From the `EoulsanRuntime`. For more information about the `EoulsanRuntime` see the [[Eoulsan Runtime Class|EoulsanRuntime documentation]].
```
Settings settings = EoulsanRuntime.getSettings();
```
