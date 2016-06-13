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

## Other approaches

This is a small recipe that adds per-project custom profiles. Add this in your `~/.direnvrc`:

```sh
use_nix() {
  source "$HOME/.nix-profile/etc/profile.d/nix.sh"
  export NIX_PATH=/nix/var/nix/profiles/per-user/$USER/channels
  export NIX_PROFILE=$PWD/.direnv/nix
  load_prefix "$PWD/.direnv/nix"
}
```

Then whenever `nix-env -i` is invoked from within the project, all the dependencies are installed only under that profile (but global dependencies are still accessible on the PATH).

There is more to write about how to maintain a `default.nix` and `shell.nix` inside of the project. It also competes with `nix-shell` which does something similar but in a new shell instead.

## Using Nix-shell

Add this to your `.direnvrc`:
```
nix_shell(){
  source <(nix-shell --run env | sed 's/=/="/' | sed 's/$/"/' | sed 's/^/export /')
  watch_file shell.nix
  watch_file default.nix
}
```

Now you can call `nix_shell` in the `.envrc` of any project set up with a `shell.nix` or `default.nix` and get the appropriate environment set up. Even better: you get that environment in you current shell as maintained by `direnv` instead of a subshell.

Also, if you edit `shell.nix` or `default.nix`, the environment will be re-evaluated automatically.

Given that Nix can set up your environment to the point of arranging binaries etc, you should be able to supplant all the `layout` calls with this, if you were so inclined.