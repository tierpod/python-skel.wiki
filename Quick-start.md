Quick start
===========

This project can be used as a template for new projects and packages, or as an example. Feel free to read sources of popular python projects to adopt they in your way.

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

How to create package archive
-----------------------------

Bump package version in setup.py if needed, and run:

```bash
python setup.py sdist bdist_wheel
```

What the difference between sdist and bdist? [Both][3] have [cons and pros][2]. Use both if you can - pip will always choose a wheel file over sdist file, but it will be able to fall back to sdist.

* sdist - source distribution, contains all sources, setup.py is executing on the host
* bdist - built distribution, can contain precompiled sources (*.pyc, C modules). Use bdist_wheel instead of bdist_egg!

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

# public test pypi repo, use this for testing purposes
[testpypi]
repository = https://test.pypi.org/legacy/
username = myusername

# public pypi repo, use this one to upload package to pypi.org
[pypi]
username = myusername
```

Upload your package archive:

```bash
# where REPO_NAME is localrepo, testpypi or pypi
twine upload -r $REPO_NAME dist/*
```

How to install package from private repo
----------------------------------------

You can configure pip (`/etc/pip.conf` or `~/.config/pip/pip.conf`):

```ini
[global]
index = https://$LOCALREPO_ADDR
index-url = https://$LOCALREPO_ADDR/simple
extra-index-url = https://pypi.org/simple
# trusted-host = set it if your repo doesn't have valid HTTPS certificate
```

or you can use

```bash
pip install -U --extra-index-url https://$LOCALREPO_ADDR/simple pkgname
```

Example workflow
----------------

```bash
git clone ... python-myproject
cd python-myproject
# edit project:
# - rename pkgname to your project name, e.g. myproject
# - edit requirements files
source ./venv/bin/activate
(venv) make init-dev init
(venv) # edit sources, test, bump setup.py version
(venv) make archive
(venv) make pypi-test-upload
```

[1]: https://setuptools.readthedocs.io/en/latest/
[2]: https://medium.com/ochrona/understanding-python-package-distribution-types-25d53308a9a
[3]: https://stackoverflow.com/questions/6292652/what-is-the-difference-between-an-sdist-tar-gz-distribution-and-an-python-egg