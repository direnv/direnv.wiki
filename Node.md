### Installing a Node.js version to a directory

###### locate the desired Node.js version

```sh
curl -s http://nodejs.org/dist/index.tab | awk '/^v[0-9]/{ print $1 }' | less
```

###### create version directory

```sh
mkdir -p $NODE_VERSIONS/node-v8.9.4
```

###### download for Mac OS X or Linux

> Mac OS X
```sh
curl -fsSL http://nodejs.org/dist/v8.9.4/node-v8.9.4-darwin-x64.tar.gz | tar xvz --strip 1 -C $NODE_VERSIONS/node-v8.9.4
```

> Linux
```sh
curl -fsSL http://nodejs.org/dist/v8.9.4/node-v8.9.4-linux-x64.tar.gz | tar xvz --strip 1 -C $NODE_VERSIONS/node-v8.9.4
```

###### export path

```sh
export PATH="$NODE_VERSIONS/node-v8.9.4/bin:$PATH"
```

### Load Node.js version from a `.node-version` or `.nvmrc` file.

Loads a Node.js version from directory prefix specified by `$NODE_VERSIONS` environment variable. You can further customize the sub-directory lookup via `$NODE_VERSION_PREFIX`.

If you specify a partial Node.js version (i.e. "8.9" or "8"), a fuzzy match is performed and the highest matching version installed is selected.

> **`.envrc`**

```
set -e
use node
```

> **`.node-version` or `.nvmrc`**

```
8
```

### Load Node.js version specified in `.envrc`

> **`.envrc`**

```
use node 8.9.4
```

### Using the `layout node` directive

You can optionally add the `layout node` directive in your `.envrc` to have the `node_modules/bin` path added to the PATH (though, this is generally not recommended).


### Using nvm

It's possible to use [nvm](https://github.com/creationix/nvm) to manage Node versions and direnv to load them. For this add the following in the `~/.config/direnv/direnvrc` or `~/.direnvrc` file:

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

### source

[stdlib.sh](https://github.com/direnv/direnv/blob/ff51d5fb3d4ee32a0a52a7e98c2697c62b3bb10f/stdlib.sh#L434-L497)

### related projects

https://github.com/steve-ross/direnv-helpers is a set of direnvrc helper functions to handle various nodejs-related scenarios