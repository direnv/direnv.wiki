Things that are handy to have in the `~/.config/direnv/direnvrc` file

## `check_env`

A small utility to make sure that some environment variables are there.

```sh
check_env() { local ret=0; for var in "$@"; do [[ -v $var ]] || { echo "$var is missing"; ret=1; }; done; return $ret; }
```

Example usage:
```
$ check_env HOME FOO BAR
FOO is missing
BAR is missing
$ echo $?
1
```