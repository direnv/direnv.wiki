## + gover

The following will show how I was able to use [direnv](http://direnv.net/) and [gover](https://github.com/aussielunix/gover) to get per project golang versioning.  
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
This howto was written with Ubuntu Linux in mind. If you are on OSX I am sorry for you as  [gover](https://github.com/aussielunix/gover) only works with Linux at this stage.

* Follow the [install gover](https://github.com/aussielunix/gover#install) docs
* remove all other/previous golang related entries from your `.bashrc` / `.bash_profile`
* create a ~/.direnvrc with the following:
```sh
# Usage: use go <version>
# Loads the specified go version into the environment
#
use_go() {
  GOROOT=$HOME/.gover/gos/$1
  GOPATH=$PWD

  if [ ! -e "$GOROOT" ]; then
    echo ""
    echo "Version not found."
    echo "Try 'gover install $1'"
    echo ""
    exit 1
  fi

  PATH_add $GOPATH/bin
  export GOROOT GOPATH

  load_prefix $GOROOT
}
```
Install a few versions of golang with gover.
```
lunix@madeira]  -> gover listall
...
...
lunix@madeira]  -> gover install go1.2.2
...
...
lunix@madeira]  -> gover install go1.3rc1
...
...
```

Now all you need to do is create a `.envrc` in each project that instructs what golang version to use.

```bash
lunix@madeira]  -> gover local go1.3rc1
./.envrc created
You should check it's contents before approving it with `direnv allow`.
direnv: error .envrc is blocked. Run `direnv allow` to approve its content.
```
```
# ~/src/project1/.envrc
use go go1.3rc1
```

Now when you cd into `~/src/project1/` direnv will evaluate the `.envrc` and you should have all the correct golang things setup for you.

```
lunix@madeira]  -> env | grep -i go
MANPATH=/home/foo/.gover/gos/go1.3rc1/share/man:/home/foo/.gover/gos/go1.3rc1/man
LIBRARY_PATH=/home/foo/.gover/gos/go1.3rc1/lib
DIRENV_DIR=-/home/foo/src/go-proj1
LD_LIBRARY_PATH=/home/foo/.gover/gos/go1.3rc1/lib
CPATH=/home/foo/.gover/gos/go1.3rc1/include
PATH=/home/foo/.gover/gos/go1.3rc1/bin:/home/foo/.rbenv/shims:/home/foo/.rbenv/bin..................
PWD=/home/foo/src/go-proj1
GOROOT=/home/foo/.gover/gos/go1.3rc1
GOPATH=/home/foo/src/go-proj1
PKG_CONFIG_PATH=/home/foo/.gover/gos/go1.3rc1/lib/pkgconfig
```

## Using the gb Build Tool

If you're using [the gb build tool](http://getgb.io/) for Go projects, you may find this layout useful for helping many `GOPATH`-dependent ecosystem tools work seamlessly in your projects:

```sh
# Usage: layout gb
#
# Sets up environment for a Go project using the alternative gb build tool. In
# addition to project executables on PATH, this includes an exclusive, project-
# local GOPATH which enables many tools like gocode and oracle to "just work".
#
# http://getgb.io/
#
layout_gb() {
  export GOPATH="$PWD/vendor:$PWD"
  PATH_add "$PWD/vendor/bin"
  PATH_add bin
}
```

Add this to your `~/.direnvrc` and then use `layout gb` in your project `.envrc`s. With this loaded, the support for many tools like `gocode`, `oracle`, `godoc`, etc. in editor plugins like vim-go and GoSublime will usually "just work". This layout may also be completely applicable if you are using the Go 1.5 "vendor experiment" with the official `go` tool on your project.

See [this pull request](https://github.com/direnv/direnv/pull/188) for some background discussion.