Nix is a functional package manager. Everything is explained at: http://nixos.org/nix/

## Stdlib

Direnv now supports nix as part of it's [stdlib](http://direnv.net/#man/direnv-stdlib.1).

```sh
# Usage: use_nix [...]
#
# Load environment variables from `nix-shell`.
# If you have a `default.nix` or `shell.nix` these will be
# used by default, but you can also specify packages directly
# (e.g `use nix -p ocaml`).
```

So you can `use nix` in the `.envrc` of any project set up with a `shell.nix` or `default.nix` and get the appropriate environment set up. Even better: you get that environment in you current shell as maintained by `direnv` instead of a subshell.

Also, if you edit `shell.nix` or `default.nix`, the environment will be re-evaluated automatically.

Given that Nix can set up your environment to the point of arranging binaries etc, you should be able to supplant all the `layout` calls with this, if you were so inclined.
## Other approaches

Alternatively, you could use this is a small recipe that adds per-project custom profiles. Add this in your :

```sh
use_nix() {`~/.direnvrc`
  source "$HOME/.nix-profile/etc/profile.d/nix.sh"
  export NIX_PATH=/nix/var/nix/profiles/per-user/$USER/channels
  export NIX_PROFILE=$PWD/.direnv/nix
  load_prefix "$PWD/.direnv/nix"
}
```

Then whenever `nix-env -i` is invoked from within the project, all the dependencies are installed only under that profile (but global dependencies are still accessible on the PATH).

## Speeding things up

As suggested from @Mic92 https://github.com/direnv/direnv/issues/238

If the nix-shell holds enough packages, it can take some seconds to construct
the environment. The following approach will use the global nixos version as
a cache key to create it only once.

```sh
# ~/.direnvrc'
use_nix() {
  local cache=".direnv.$(nixos-version --hash)"
  if [[ ! -e "$cache" ]] || \
     [[ "$HOME/.direnvrc" -nt "$cache" ]] || \
     [[ ".envrc" -nt "$cache" ]] || \
     [[ "default.nix" -nt "$cache" ]] || \
     [[ "shell.nix" -nt "$cache" ]];
  then
    local tmp="$(mktemp "${cache}.tmp-XXXXXXXX")"
    trap "rm -rf '$tmp'" EXIT
    nix-shell --show-trace "$@" --run 'direnv dump' > "$tmp" && \
      mv "$tmp" "$cache"
  fi
  direnv_load cat "$cache"
  if [[ $# = 0 ]]; then
    watch_file default.nix
    watch_file shell.nix
  fi
}
```