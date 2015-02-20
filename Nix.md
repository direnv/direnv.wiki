Nix is a functional package manager. Everything is explained at: http://nixos.org/nix/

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