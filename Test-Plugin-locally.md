The plugin can be launched locally outside the Nuke application. This is useful for testing code and implementing new features.
Also the local plugin offers a simple emulation of the Nuke's internal Script Editor layout.

The project default interpreter is Python 3 but it can also be build with Python 2.
Python 3 version is required to be `<=3.7.7` as in newer versions there is a Qt related bug that was solved only in versions newer that the one inside Nuke.

After each new feature, the project is required to pass both Python 2 and Python 3 tests.


### Python 3

Poetry package manager is used to build the project for Python 3. A different virtualenv wrapper could be used instead as is just a matter of personal preference.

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

- [pipenv](#1722-pipenv): The most straightforward.
- [virtualenv](#1722-virtualenv): Python 2 does not include `virtualenv` by default and on some system not even `pip`.
- [poetry](#1723-poetry): Poetry could create a second env but will have package compatibility issues.
- and probably more...
  
> If the virtualenv created is inside root, poetry must change its configuration value to not use the in root venv: `poetry config virtualenvs.in-project false`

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

Discouraged.

Because `poetry` allows multiple environment, one could change the _pyproject.toml_ python requirements to satisfy both python 2 and 3: `>=2.7.18, <=3.7.7`. This has the drawback that will only install the latest package version compatible for python2.

### Testing

The repo includes a `git` hook script that is launched pre-push. The script will execute the tests for Python 2 and 3. If one fails, will exit and abort the push.

```sh
# to activate the .githooks folder as the default hooks folder for the repo
git config core.hooksPath .githooks
```

The script will assume that `poetry` is used for python 3 and that python 2 executable is inside `root/.venv/bin/`. If this is not the case, change `python2path` and `python3path`.