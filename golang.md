The following will show how I was able to use [direnv](http://direnv.net/) to get per project go-lang versioning.  
It will leverage a small part of [gvm](https://github.com/moovweb/gvm) (go version manager) for installing various go-lang versions but that it is all.  
Each project should have a minimal directory layout:
```
[~/src/go-proj1]
lunix@madeira]  -> tree -a -F
.
├── bin/
├── .envrc
├── pkg/
└── src/

3 directories, 1 file
```  
This howto was written with Ubuntu Linux in mind. If you are on OSX I am sorry for you.

* install gvm
 * ```bash < <(curl -s -S -L https://raw.githubusercontent.com/moovweb/gvm/master/binscripts/gvm-installer)```
* remove the following from your `.bashrc` (this is not needed in a direnv world)
 * ``` [[ -s "/home/foo/.gvm/scripts/gvm" ]] && source "/home/foo/.gvm/scripts/gvm" ```
* remove all other go-lang related entries from your `.bashrc` or `.bash_profile`
* add the following GVM entries to your `.bashrc`
 * ``` export GVM_ROOT=$HOME/.gvm ```
 * ``` export GVM_VERSION=$(cat "$GVM_ROOT/VERSION") ```
 * ``` export PATH="$GVM_ROOT/bin:$PATH" ```
* create a ~/.direnvrc with the following:
```
# Usage: use go <version>
# Loads the specified go version into the environment
#
use_go() {
  GOROOT=$HOME/.gvm/gos/$1
  GOPATH=$PWD

  if [ ! -e "$GOROOT" ]; then
    echo ""
    echo "Version not found locally."
    echo "Try 'gvm install $1'"
    echo ""
    exit 1
  fi

  export GOROOT GOPATH

  load_prefix $GOROOT
}
```
Install a few versions of go-lang with gvm.
```
lunix@madeira]  -> gvm listall
...
...
lunix@madeira]  -> gvm install go1.2.2
...
...
lunix@madeira]  -> gvm install go1.3rc1
...
...
```

Now all you need to do is create a `.envrc` in each project that instructs what go-lang version to use.

```
# ~/src/project1/.envrc
use go go1.2.2
```

Now when you cd into `~/src/project1/` direnv will evaluate the `.envrc` and you should have all the correct go-lang things setup for you.

```
lunix@madeira]  -> env | grep -i go
MANPATH=/home/foo/.gvm/gos/go1.2.2/share/man:/home/foo/.gvm/gos/go1.2.2/man
LIBRARY_PATH=/home/foo/.gvm/gos/go1.2.2/lib
DIRENV_DIR=-/home/foo/src/go-proj1
LD_LIBRARY_PATH=/home/foo/.gvm/gos/go1.2.2/lib
CPATH=/home/foo/.gvm/gos/go1.2.2/include
PATH=/home/foo/.gvm/gos/go1.2.2/bin:/home/foo/.rbenv/shims:/home/foo/.rbenv/bin..................
PWD=/home/foo/src/go-proj1
GOROOT=/home/foo/.gvm/gos/go1.2.2
GOPATH=/home/foo/src/go-proj1
PKG_CONFIG_PATH=/home/foo/.gvm/gos/go1.2.2/lib/pkgconfig
``` 