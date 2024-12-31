By default, `direnv` will output messages every time it enters and leaves a directory with a `.envrc` file in it. To make `direnv` quiet down and not output these messages, you can set the `DIRENV_LOG_FORMAT` environment variable to an empty string, like this:

```sh
# make `direnv` silent
export DIRENV_LOG_FORMAT=
```

Alternatively, you can tell direnv to display these messages in a “faint” color:

```sh
export DIRENV_LOG_FORMAT=$'\033[2mdirenv: %s\033[0m'
```

See [this blog post](https://esham.io/2023/10/direnv) for more details on this approach.

Additionally, as of release v2.34.0, `direnv` now supports the `global.hide_env_diff` config option which can be set to `true` to disable printing the environment variable diff list. To use it, add the following to your `direnv.toml`:

```toml
[global]
hide_env_diff = true
```

This can significantly reduce visual clutter when using tools such as Nix, which set a large number of environment variables upon `direnv` activation.