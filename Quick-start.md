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

How to upload package
---------------------

After package archive was created, you can upload it to pypi repo. This repo can be public pypi.org or private local repo. Install `twine` package and configure `~/.pypirc`:

```ini
# twine
[distutils]
index-servers = localrepo pypi testpypi

# local private repo, e.g. nexus repository manager
[localrepo]
repository = http://$LOCALREPO_ADDR/
username = myusername

# test pypi repo, use this for testing purposes
[testpypi]
repository = https://test.pypi.org/legacy/
username = myusername

# main pypi repo, use this one to upload package to pypi.org
[pypi]
username = myusername
```

Upload your package archive:

```bash
# where REPO_NAME is localrepo, testpypi or pypi
twine upload -r $REPO_NAME dist/*
```


[1]: https://setuptools.readthedocs.io/en/latest/ 