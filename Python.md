## VirtualEnv

Here is how I use python's virtualenv in combination with direnv:

    if ! [ -d .direnv/virtualenv ]; then
      virtualenv --no-site-packages --distribute .direnv/virtualenv
      virtualenv --relocatable .direnv/virtualenv
    fi
    source .direnv/virtualenv/bin/activate

Where:

* --no-site-package avoids making system packages available
* --distribute uses a saner filesystem layout
* --relocatable allows you to move your project folder around

If you want to restore the PS1 virtualenv indicator you can add something like this in your .zshrc/.bashrc

```sh
show_virtual_env() {
  if [ -n "$VIRTUAL_ENV" ]; then
    echo "(virtualenv)"
  fi
}

PS1='$(show_virtual_env)'$PS1
```