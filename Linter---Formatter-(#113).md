# Pylint

This project uses Pylint as a tool to check for errors in Python code. In particular:

* Version 2.4.4
* `pylint==2.4.4` is already included in the <requirements.txt> file.

## Introduction

> The default coding style used by Pylint is close to PEP 8.

> Specifying all the options suitable for your setup and coding standards can be tedious, so it is possible to use a configuration file to specify the default values. You can specify a configuration file on the command line using the --rcfile option

## Usage and commands

### Create a custom configuration file

```shell
# Using an *nix shell or cmd on Windows
pylint --generate-rcfile > .pylintrc
```

* It creates a `.pylintrc` file under your current working directory

### Remember the path at which it’s installed

```shell
which pylint
```
[Editor and IDE integration](https://docs.pylint.org/en/1.6.0/ide-integration.html)

### Invoking pylint

```shell
pylint AssetTracker/<file-name>.py
pylint AssetTracker/<folder-name>/<file-name>.py
```

### Example usage

```shell
pylint AssetTracker/apps/assets/serializers.py

************* Module simpleassettracker.AssetTracker.apps.assets.serializers
AssetTracker/apps/assets/serializers.py:7:0: C0301: Line too long (182/100) (line-too-long)
AssetTracker/apps/assets/serializers.py:5:1: R0903: Too few public methods (0/2) (too-few-public-methods)

-----------------------------------
Your code has been rated at 6.67/10
```

### Added current configurations

Ignores the following directories and files:

```
# line 10 - .pylintrc
ignore= migrations, admin.py
```

Does not show warnings:

```
disable=...
        ...
        missing-module-docstring,
	missing-class-docstring
```

Indentation unit is #tab:

```
# line 326
indent-string='\t'
```

Please note that when you write code, you might need to do further configuration in your editor/IDE to specify indentation by using tabs or spaces.
## Documentation
[Pylint User Manual](http://pylint.pycqa.org/en/2.4/index.html#)