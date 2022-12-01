# Using direnv in CI

typically this is done using `direnv exec`:

```
direnv exec <DIR> <command> <arguments>
```
The first `.envrc` or `.env` is loaded from `<DIR>`

For example:
```
direnv exec . ./ci.sh
```

Alternatively, the behaviour of `.envrc` based on an environment variable, for example:
```
if [[ -n "${CI:-}" ]]; then
  # do the CI setup here
else
  # do the user setup here
end
```
The environment variable `CI` is normally set by most CI systems.
