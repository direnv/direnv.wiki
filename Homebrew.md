It's possible to combine direnv and [Homebrew](https://brew.sh) to bring project-specific dependencies into the environment.

It's not as precise as using Nix or Guix and old versions might get removed. Need more experience to know how viable the solution is.

## Basic idea

Each project root would get a `Brewfile` which describes the project dependencies, and an `.envrc` that loads those dependencies into context.

It's possible to run `brew bundle exec -- <command> <..args>` but that adds a lot to each command.

## Bootstrap

Install all of the project dependencies using Homebrew.

Generate a `Brewfile` at the top of the repo using `brew bundle dump`. Remove all of the unnecessary stuff.

Create an `.envrc` file with the following content:

FIXME: this doesn't work right now. I think that Homebrew "cleans" some of the environment.
```sh
direnv_load brew bundle exec -- direnv dump
```

## TODO

`brew bundle exec` doesn't seem to install anything if the dependencies have changed.

How to `brew bundle install` without linking the casks? 


