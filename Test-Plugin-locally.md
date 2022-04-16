After each new feature, the project needs to pass both Python 2 and Python 3 tests.

### Python 3

Python 3 version is required to be `<=3.7.7`.

Poetry package manager is used to build the project for Python 3. The package can use a different virtualenv wrapper instead, as it is only a matter of personal preference.

```sh
# clone the repo

# install packages
poetry install

# run app locally
poetry run python -m src.run_local

# run tests
poetry run python -m pytest
```

### Python 2

There are a few ways to create a second virtual environment for Python2:

- [pipenv](#1722-pipenv): The most straightforward solution.
- [virtualenv](#1722-virtualenv): Python 2 does not include `virtualenv` by default, and on some systems, not even `pip`.
- [poetry](#1723-poetry): Poetry can create a second environment, but this would lead to some module compatibility issues between Python 2 and 3.
  
> If the virtualenv is inside the root workspace, poetry must change its configuration value to not use the in root venv: `poetry config virtualenvs.in-project false`

#### `pipenv`

```sh
# install packages for python 2
pipenv install --two 

# run app locally
pipenv run python -m src.run_local

# run tests for python 2
pipenv run python -m pytest
```

#### `virtualenv`

```sh
# Download and setup pip for python 2.
curl https://bootstrap.pypa.io/pip/2.7/get-pip.py --output get-pip.py && python2 $_

# install virtualenv
python2 -m pip install virtualenv

# setup a virtualenv for python2
python2 -m virtualenv .venv/

# activate the env with .venv/bin/activate or call it directly
# install package dependencies
.venv/bin/pip install -r requirements.txt

# run locally
.venv/bin/python -m src.run_local

# run tests
.venv/bin/python -m pytest
```

#### `poetry`

This method is discouraged.

Because `poetry` allows multiple environments, one could change the _pyproject.toml_ python requirements to satisfy both python 2 and 3: `>=2.7.18, <=3.7.7`. This method has the drawback that it will only install the latest package version compatible with Python 2.

### Git Pre-Pull Hook Testing

By doing a git push, you can also launch a git-hook script to execute tests for Python 2 and 3. If one fails, it will exit and abort the push.

```sh
# to activate the .githooks folder as the default hooks folder for the repo
git config core.hooksPath .githooks
```

The hook script uses `poetry` for Python 3, and `NukeServerSocket/.venv/bin/` for Python 2. You can change the binary paths inside the script `.git/hooks/pre-push` for `python2path` and `python3path`.