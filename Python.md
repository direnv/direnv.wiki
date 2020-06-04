## virtualenv

The default python layout uses virtualenv to sandbox a project's dependencies.

Add this to the `.envrc`:

```
layout python
```

The first time the `.envrc` is loaded it will automatically create the virtualenv under `.direnv/python-$python_version`. The sandbox is also automatically activated whenever direnv loads the `.envrc` file (although the prompt won't change).

### Restoring the PS1

The PS1 is not modified during activation as it does when doing it by hand. To restore that functionality it's possible to add something like this in your .zshrc/.bashrc:

#### Bash

`.bashrc`
```sh
show_virtual_env() {
  if [[ -n "$VIRTUAL_ENV" && -n "$DIRENV_DIR" ]]; then
    echo "($(basename $VIRTUAL_ENV))"
  fi
}
export -f show_virtual_env
PS1='$(show_virtual_env)'$PS1
```

If you do not add this `export show_virtual_env` line, when you entering a sub-bash process, the function will not be seen and some error will occur.

#### Zsh

`.zshrc`
```sh
setopt PROMPT_SUBST

show_virtual_env() {
  if [[ -n "$VIRTUAL_ENV" && -n "$DIRENV_DIR" ]]; then
    echo "($(basename $VIRTUAL_ENV))"
  fi
}
PS1='$(show_virtual_env)'$PS1
```

the `setopt PROMPT_SUBST` turns on substitution of the prompt string. See `man zshell`.

#### Conda

If using Conda instead of virtualenv, replace `$VIRTUAL_ENV` with `$CONDA_DEFAULT_ENV`.

If using pyenv to switch between python/conda you can rewrite `show_virtual_env()` to
check if pyenv local is a `*conda*`-version.
```sh
show_virtual_env() {
  if [[ $(pyenv local 2>/dev/null) == *"conda"* ]]; then
     VENV=$CONDA_DEFAULT_ENV
  else
     VENV=$VIRTUAL_ENV
  fi
  if [[ -n "$VENV" && -n "$DIRENV_DIR" ]]; then
     echo "($(basename $VENV))"
  fi
}
```

### Selecting python versions

The `layout python` directive will look for a `python` executable on the path. It's possible to specify another executable if the virtualenv needs to be created with a different one. For example: `layout python ~/.pyenv/versions/2.7.6/bin/python`

For python3 there is a shortcut `layout python3`

## venv (stdlib module)

Python 3.3 and later provide built-in support for virtual environments via the [venv](https://docs.python.org/3/library/venv.html) module in the standard library. This means the `virtualenv` tool is no longer needed. To use `venv` to automatically create and activate virtual environments, add this snippet to your `~/.config/direnv/direnvrc`:

```sh
realpath() {
    [[ $1 = /* ]] && echo "$1" || echo "$PWD/${1#./}"
}
layout_python-venv() {
    local python=${1:-python3}
    [[ $# -gt 0 ]] && shift
    unset PYTHONHOME
    if [[ -n $VIRTUAL_ENV ]]; then
        VIRTUAL_ENV=$(realpath "${VIRTUAL_ENV}")
    else
        local python_version
        python_version=$("$python" -c "import platform; print(platform.python_version())")
        if [[ -z $python_version ]]; then
            log_error "Could not detect Python version"
            return 1
        fi
        VIRTUAL_ENV=$PWD/.direnv/python-venv-$python_version
    fi
    export VIRTUAL_ENV
    if [[ ! -d $VIRTUAL_ENV ]]; then
        log_status "no venv found; creating $VIRTUAL_ENV"
        "$python" -m venv "$VIRTUAL_ENV"
    fi

    PATH="${VIRTUAL_ENV}/bin:${PATH}"
    export PATH
}
```

Now you can use it like this in your `.envrc`:

```shell
layout python-venv
```

To specify the Python executable to use, use:

```shell
layout python-venv python3.6
```

(This works similar to the `layout python ...` that ships with `direnv` itself.)

To use a different directory for the virtualenv, set the `$VIRTUAL_ENV` variable to the desired path, which may be relative:

```shell
export VIRTUAL_ENV=.venv
layout python-venv python3.6
```

## pyenv

To use [pyenv](/pyenv/pyenv) and [venv](https://docs.python.org/3/library/venv.html) (falling back to [virtualenv](https://virtualenv.pypa.io/en/latest/) for Python < 3.3) to create and load a virtual environment under `$PWD/.direnv/python-$python_version`, add the following to `.envrc`:

```bash
layout pyenv 3.6.7
```

`layout_pyenv` was first added to direnv v2.21.0. If you are using an older version of direnv, you'll need to add the following to `~/.config/direnv/direnvrc` or `~/.direnvrc`:

```bash
layout_pyenv() {
  unset PYENV_VERSION
  # Because each python version is prepended to the PATH, add them in reverse order
  for ((j = $#; j >= 1; j--)); do
    local python_version=${!j}
    local pyenv_python=$(pyenv root)/versions/${python_version}/bin/python
    if [[ ! -x "$pyenv_python" ]]; then
      log_error "Error: $pyenv_python can't be executed."
      return 1
    fi

    unset PYTHONHOME
    local ve=$($pyenv_python -c "import pkgutil; print('venv' if pkgutil.find_loader('venv') else ('virtualenv' if pkgutil.find_loader('virtualenv') else ''))")

    case $ve in
      "venv")
        VIRTUAL_ENV=$(direnv_layout_dir)/python-$python_version
        export VIRTUAL_ENV
        if [[ ! -d $VIRTUAL_ENV ]]; then
          $pyenv_python -m venv "$VIRTUAL_ENV"
        fi
        PATH_add "$VIRTUAL_ENV"/bin
        ;;
      "virtualenv")
        layout_python "$pyenv_python"
        ;;
      *)
        log_error "Error: neither venv nor virtualenv are available to ${pyenv_python}."
        return 1
        ;;
    esac

    # e.g. Given "use pyenv 3.6.9 2.7.16", PYENV_VERSION becomes "3.6.9:2.7.16"
    [[ -z "${PYENV_VERSION-}" ]] && PYENV_VERSION=$python_version || PYENV_VERSION="${python_version}:$PYENV_VERSION"
  done

  export PYENV_VERSION
}
```

Notably, this method does *not* depend on [pyenv-virtualenv](/pyenv/pyenv-virtualenv) and therefore follows `layout_python`'s convention of creating the virtual environment under `$PWD/.direnv/python-$python_version` rather than under `$(pyenv root)/versions/$python_version/envs/`.

## pyenv-virtualenv

It's possible to use [pyenv-virtualenv](https://github.com/pyenv/pyenv-virtualenv) to manage python versions **and** virtualenvs, and rely on [direnv](https://direnv.net/) to load them. 
For this add the following in the `~/.direnvrc` (or `~/.config/direnv/direnvrc`) file:

```sh
# use a certain pyenv version
use_python() {
    if [ -n "$(which pyenv)" ]; then
        local pyversion=$1
        pyenv local ${pyversion}
    fi
}

layout_virtualenv() {
    local pyversion=$1
    local pvenv=$2
    if [ -n "$(which pyenv virtualenv)" ]; then
        pyenv virtualenv --force --quiet ${pyversion} ${pvenv}-${pyversion}
    fi
    pyenv local --unset
}

layout_activate() {
    if [ -n "$(which pyenv)" ]; then
        source $(pyenv root)/versions/$1/bin/activate
    fi
}
```
Using [pyenv](https://github.com/pyenv/pyenv), install a couple of versions.

Then in any project's `.envrc`:

```sh
# -*- mode: sh; -*-
# (rootdir)/.envrc : direnv configuration file
# see https://direnv.net/
# pyversion=$(head .python-version)
# pvenv=$(head     .python-virtualenv)
pyversion=2.7.14
pvenv=myproject

use python ${pyversion}
# Create the virtualenv if not yet done
layout virtualenv ${pyversion} ${pvenv}
# activate it
layout activate ${pvenv}-${pyversion}
```

You can replace your *myproject* above with: `pvenv=$(basename $PWD)` to default to the base name of the current path.  I use a BASH function to drop the contents of this into the .envrc in $CWD so I have less setup/editing files.

## virtualenvwrapper

You can define a new layouts in your `~/.direnvrc` file to activate a virtual environment automatically.

Add this to your `~/.direnvrc` file:
```sh
layout_virtualenv() {
  local venv_path="$1"
  source ${venv_path}/bin/activate
}

layout_virtualenvwrapper() {
  local venv_path="${WORKON_HOME}/$1"
  layout_virtualenv $venv_path
}
```

and use it like this in `.envrc` of project folder:
```sh
layout virtualenv /path/to/my-awesome-project
```
or
```sh
layout virtualenvwrapper my-awesome-project
```

## pipenv

```bash
$ echo layout pipenv >> .envrc
```

Or more generally, in the `.envrc`:
```sh
layout pipenv
```

## anaconda

It's possible to use [anaconda](https://www.anaconda.com/) for virtual environments.
For this add the following in the `~/.direnvrc` (or `~/.config/direnv/direnvrc`) file:

```sh
layout_anaconda() {
  local ACTIVATE="${HOME}/miniconda3/bin/activate"

  if [ -n "$1" ]; then
    # Explicit environment name from layout command.
    local env_name="$1"
    source $ACTIVATE ${env_name}
  elif (grep -q name: environment.yml); then
    # Detect environment name from `environment.yml` file in `.envrc` directory
    source $ACTIVATE `grep name: environment.yml | sed -e 's/name: //' | cut -d "'" -f 2 | cut -d '"' -f 2`
  else
    (>&2 echo No environment specified);
    exit 1;
  fi;
}
```

Then specify anaconda in your `.envrc` with:

```sh
layout anaconda root
```
or 

```sh
layout anaconda
```

to activate an environment specified in `environment.yml`.

**Note**: if you have installed Anaconda via `brew`, you might need to amend the `local ANACONDA_HOME` definition to this:

```sh
local ANACONDA_HOME=/usr/local/miniconda3
```

## pycharm editor support

Using direnv with [Pycharm](https://www.jetbrains.com/pycharm/) explained...

You can use direnv to create your local virtualenv following normal means:
`echo "layout python3" > .envrc`

But certain editors that look for local `.env`, `env` or `venv` will not find .direnv/python-x.x.x/.  You can however create a soft link.  Pycharm will automatically find and use the local environment.

```
echo "ln -s .direnv/\$(basename \$VIRTUAL_ENV)/ .env" >> .envrc
```

Shared my entire setup for this in a [gist](https://gist.github.com/markph0204/dd97d9d301483fcc2cf458f5e44ff25d).

# poetry

Similar to layout_python, but uses poetry to build a
virtualenv from the pyproject.toml located in the same directory.

Note that `poetry env list --full-path` will not list an in-project virtualenv, but `poetry env info -p` will if it is activated.

```bash
layout_poetry() {
  if [[ ! -f pyproject.toml ]]; then
    log_error 'No pyproject.toml found.  Use `poetry new` or `poetry init` to create one first.'
    exit 2
  fi

  local VENV=$(poetry env list --full-path | cut -d' ' -f1)
  if [[ -z $VENV || ! -d $VENV/bin ]]; then
    log_error 'No created poetry virtual environment found.  Use `poetry install` to create one first.'
    exit 2
  fi
  VENV=$VENV/bin
  export VIRTUAL_ENV=$(echo "$VENV" | rev | cut -d'/' -f2- | rev)
  export POETRY_ACTIVE=1
  PATH_add "$VENV"
}
```

**Note:** If you use multiple poetry virtual environments - as in multiple Python versions-  this will fail. Make this change:
```diff
-local VENV=$(poetry env list --full-path | cut -d' ' -f1)
+local VENV=$(poetry env list --full-path | grep Activated | cut -d' ' -f1)
```