### Installing a Node.js version to a directory

###### locate the desired Node.js version

```sh
curl -s https://nodejs.org/dist/index.tab | awk '/^v[0-9]/{ print $1 }' | less
```

###### create version directory

```sh
mkdir -p $NODE_VERSIONS/node-v24.21.0
```

###### download for Mac OS X or Linux

> macOS (Apple Silicon; use `darwin-x64` on Intel)
```sh
curl -fsSL https://nodejs.org/dist/v24.21.0/node-v24.21.0-darwin-arm64.tar.gz | tar xvz --strip 1 -C $NODE_VERSIONS/node-v24.21.0
```

> Linux
```sh
curl -fsSL https://nodejs.org/dist/v24.21.0/node-v24.21.0-linux-x64.tar.gz | tar xvz --strip 1 -C $NODE_VERSIONS/node-v24.21.0
```

###### export path

```sh
export PATH="$NODE_VERSIONS/node-v24.21.0/bin:$PATH"
```

### Load Node.js version from a `.node-version` or `.nvmrc` file.

Loads a Node.js version from directory prefix specified by `$NODE_VERSIONS` environment variable. You can further customize the sub-directory lookup via `$NODE_VERSION_PREFIX`.

If you specify a partial Node.js version (i.e. "24.21" or "24"), a fuzzy match is performed and the highest matching version installed is selected.

> **`.envrc`**

```
set -e
use node
```

> **`.node-version` or `.nvmrc`**

```
24
```

### Load Node.js version specified in `.envrc`

> **`.envrc`**

```
use node 24.21.0
```

### Using the `layout node` directive

You can optionally add the `layout node` directive in your `.envrc` to have the `node_modules/bin` path added to the PATH (though, this is generally not recommended).


### Using nvm

It's possible to use [nvm](https://github.com/creationix/nvm) to manage Node versions and direnv to load them. For this add the following in the `~/.config/direnv/direnvrc` file:

```sh
use_nvm() {
  local node_version=$1

  nvm_sh=~/.nvm/nvm.sh
  if [[ -e $nvm_sh ]]; then
    source $nvm_sh
    nvm use $node_version
  fi
}
```

Using nvm, install a couple of versions, e.g. `nvm install 10.15.3`.

Then in any project's `.envrc` include:

```sh
use nvm 10.15.3
```

### Using nvm with Automatic Discovery

This version of `use_nvm` also supports [jorgebucaran/fish-nvm](https://github.com/jorgebucaran/fish-nvm), a fish-specific alternative to nvm wrappers, and will read from `.node-version` or `.nvmrc` files if called with `--auto`. This uses functions described in [Find Up with Alternates](https://github.com/direnv/direnv/wiki/Find-Up-with-Alternates).

When using `fish-nvm`, the Node version must _already be installed_ (`fish-nvm` normally auto-installs; because this is using infrastructure provided by `fish-nvm`, this does not happen).

```bash
use_nvm() {
  local version
  version="$1"

  [[ "${version}" == --auto ]] && version="$(read_version_file .node-version .nvmrc)"
  [[ -z "${version}" ]] && return

  if [[ -e ~/.nvm/nvm.sh ]]; then
    unsafe source ~/.nvm/nvm.sh
    nvm use "${version}"
  elif [[ -f ~/.local/share/nvm/.index ]]; then
    # This works with jorgebucaran/fish.nvm v2, a fish-specific alternative to
    # nvm. The version of Node requested must be installed before use.
    local -a installed
    # shellcheck disable=SC2207
    installed=($(echo ~/.local/share/nvm/* | sed -e "s!$HOME/.local/share/nvm/!!g" -e s/v//g))

    local installed_re
    installed_re="$(re_join '|' "${installed[@]}")"

    version="$(
      ruby -e \
        "puts ARGF.readlines.grep(/${installed_re}/).grep(%r{${version}}).last.split.first" \
        ~/.local/share/nvm/.index
    )"

    [[ -z "${version}" ]] && return

    if [[ -d ~/.local/share/nvm/"${version}"/bin ]]; then
      PATH_add "$(
        cd ~/.local/share/nvm || exit
        pwd -P
      )/${version}"/bin
      export NVM_BIN
      NVM_BIN=~/.local/share/nvm/"${version}"/bin
    fi
  elif [[ -f ~/.config/nvm/index ]]; then
    # This works with jorgebucaran/fish-nvm, a fish-specific alternative to
    # nvm. The version of Node requested must be installed before use.
    version="$(
      ruby -e $'
        version=ARGV.shift
        version=version.strip.gsub(/^v/, "").gsub(%r{lts/}, "lts|")
        match=ARGF.readlines.find { |l| l =~ /#{Regexp.escape(version)}/ }
        puts match.split(/\\t/).first if match
      ' "${version}" ~/.config/nvm/index
    )"

    [[ -z "${version}" ]] && return

    if [[ -d ~/.config/nvm/"${version}"/bin ]]; then
      PATH_add "$(
        cd ~/.config/nvm || exit
        pwd -P
      )/${version}"/bin
      export NVM_BIN
      NVM_BIN=~/.config/nvm/"${version}"/bin
    fi
  fi
}
```

This is used the same way as above (`use nvm 10.15.3`) or with auto-discovery (`use nvm --auto`).

Here is a version that replaces `ruby` and `re_join` with UNIX tools, and properly sets `nvm_current_version` as needed by `fish.nvm` (only works with `fish.nvm` v2)
```bash
read_version_file()
{
  local file
  file="$(find_up_ "${@}")"

  [[ -z "${file}" ]] && return

  watch_file "${file}"
  head -n1 $file
}

use_nvm() {
  local version
  version="$1"

  [[ "${version}" == --auto ]] && version="$(read_version_file .node-version .nvmrc)"
  [[ -z "${version}" ]] && return

  if [[ -e ~/.nvm/nvm.sh ]]; then
    source ~/.nvm/nvm.sh
    nvm use "${version}"
  elif [[ -f ~/.local/share/nvm/.index ]]; then
    # This works with jorgebucaran/fish.nvm v2, a fish-specific alternative to
    # nvm. The version of Node requested must be installed before use.
    local -a installed
    installed=($(find ~/.local/share/nvm -maxdepth 1 -mindepth 1 -type d -exec basename {} \;))

    local installed_re
    installed_re=$(IFS="|" ; echo "${installed[*]}")

    version=$(
      echo $(grep -E "$installed_re" ~/.local/share/nvm/.index | grep "$version" | head -n1) | cut -d" " -f1
    )

    [[ -z "${version}" ]] && return

    if [[ -d ~/.local/share/nvm/"${version}"/bin ]]; then
      PATH_add "$(realpath ~/.local/share/nvm/"${version}"/bin)"
      export nvm_current_version=$version
    fi
  fi
}
```

### Using auto-installing nvm

Here's yet another approach to using nvm (inspired by https://github.com/steve-ross/direnv-helpers).

Add this to `~/.config/direnv/direnvrc`:

```bash
use_nvm() {
  watch_file .nvmrc
  local NVM_PATH="$HOME/.nvm/nvm.sh"
  if ! [ -f "$NVM_PATH" ]; then
    echo "Installing NVM" >&2
    curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
  fi
  . "${NVM_PATH}"
  nvm install
  layout node
}
```

Now in any directory, put a Node version number like `v14.15.4` in `.nvmrc` and put `use nvm` in `.envrc`. This will automatically install nvm in your home directory if it isn't already installed, and will automatically install whatever Node version is mentioned in `.nvmrc` as well. In addition, it will reload whenever you edit `.nvmrc`.

### Use volta with Node

[Volta](https://volta.sh/) is a Node version manager that's easy and fast to install (one small Rust binary) and lets you pin versions of npm/yarn as well as Node. Pins are stored in the `volta` key in your `package.json` and can be written with the `volta pin` command.

The following `.envrc` will automatically install volta hermetically inside your project directory.

```bash
export VOLTA_HOME="$PWD/.volta"
PATH_add "$VOLTA_HOME/bin"

if ! [ -f "$VOLTA_HOME/bin/volta" ]; then
  curl https://get.volta.sh/ | bash
fi

# Allow you to run jest and other things in node_modules/.bin without npx.
layout node
```

Note that if you want to support old versions of macOS you'll need to download a recent version of cacerts.pem from https://curl.se/docs/caextract.html and replace the curl line with `CURL_CA_BUNDLE=.cacert.pem bash -c 'curl https://get.volta.sh/ | bash'`.


### source

[stdlib.sh](https://github.com/direnv/direnv/blob/ff51d5fb3d4ee32a0a52a7e98c2697c62b3bb10f/stdlib.sh#L434-L497)

### related projects

https://github.com/steve-ross/direnv-helpers is a set of direnvrc helper functions to handle various nodejs-related scenarios