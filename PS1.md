_Source: <https://github.com/direnv/direnv/issues/408>_

**Q**: I've tried to read around how direnv works and I fail to understand why it doesn't override PS1


**A**:

It's a natural question.

1. PS1 is usually a local variable and not environment variable.
2. There was a bug in macOS' bash 3.x implementation that would crash the shell if PS1 was unset.

Those two combined led me to blacklist PS1 as an environment variable that can be changed.

As a workaround, an option is to build a PS1 that understands environment variables.

E.g.:
```shell
PS1="${CUSTOM_PS1:-default PS1}: "
```

And then in the `.envrc`: `export CUSTOM_PS1=mycustomPS1`