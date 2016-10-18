## + VirtualEnv

The default python layout uses virtualenv to sandbox a project's dependencies.

Add this to the `.envrc`:

```
layout python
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

## + Pyenv

It's possible to use pyenv to manage python versions and direnv to load them. For this add the following in the `~/.direnvrc` file:

```sh
use_python() {
  local python_root=$HOME/.pyenv/versions/$1
  load_prefix "$python_root"
  layout_python "$python_root/bin/python"
}
```

Using pyenv, install a couple of versions.

Then in any project's `.envrc`: `use python 2.6.7`