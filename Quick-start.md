Quick start
===========

This project can be used as a template for new projects and packages, or as an example. Feel free to read sources of popular python projects to adopt it in your way.

Directories and files
---------------------

* bin/ - place executable scripts here
* config/ - place examples of configuration files, that can be used by executable scripts, here
* examples/ - place short example snippets here, how to use your package in different ways
* pkgname/ - change this directory name to your project name and place sources here (this name will be used in future as `import pkgname`)
* .pylintrc, .flake8, setup.cfg - linters configuration
* requirements-dev.txt - development dependencies
* requirements.txt - dependencies to run this package
* setup.py - [setuptools][1] configuration, this file describes package metadata
* Makefile - commands for preparing dev environment, creating package archive, uploading to pypi, etc. If you don't like Makefile syntax, you can replace it with bash scripts.

[1]: https://setuptools.readthedocs.io/en/latest/ 