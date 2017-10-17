## + virtualenv

The default python layout uses virtualenv to sandbox a project's dependencies.

Add this to the `.envrc`:

```
layout python
```

For a newer Python:
```
layout python3
```

The first time the `.envrc` is loaded it will automatically create the virtualenv under `.direnv/python-$python_version`. The sandbox is also automatically activated whenever direnv loads the `.envrc` file (although the prompt won't change).

### Restoring the PS1

The PS1 is not modified during activation as it does when doing it by hand. To restore that functionality it's possible to add something like this in your .zshrc/.bashrc:

```sh
show_virtual_env() {
  if [ -n "$VIRTUAL_ENV" ]; then
    echo "($(basename $VIRTUAL_ENV))"
  fi
}

PS1='$(show_virtual_env)'$PS1
```

### Selecting python versions

The `layout python` directive will look for a `python` executable on the path. It's possible to specify another executable if the virtualenv needs to be created with a different one. For example: `layout python ~/.pyenv/versions/2.7.6/bin/python`

For python3 there is a shortcut `layout python3`

## + pyenv

It's possible to use pyenv to manage python versions and direnv to load them. For this add the following in the `~/.direnvrc` file:

```sh
use_python() {
  local python_root=$HOME/.pyenv/versions/$1
  load_prefix "$python_root"
  if [[ -x "$python_root/bin/python3" ]]; then
    layout python3 "$python_root/bin/python3"
  else
    layout python "$python_root/bin/python"
  fi
}
```

Using pyenv, install a couple of versions.

Then in any project's `.envrc`: `use python 2.6.7`

## + virtualenvwrapper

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