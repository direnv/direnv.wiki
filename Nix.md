Those who have installed and are using the [Nix package manager](http://nixos.org/nix/) often use its command-line tool `nix-shell` to enter into a _Nix shell_, which is just a Bash session with environment variables set up for a project.  We can configure Direnv to load environment variables from the Nix shell for a project.

Consider reading some of the [official Nix documentation](https://nixos.org/learn.html) if you're new to Nix and the benefits of using it.  That will help you understand the rest of this wiki page better.

# Summary of options

It would be nice if there was only one recommended option for integrating Direnv with Nix.  Instead we have a lot of options do a lot of the same things, but each slightly different.

## Some factors to consider

Direnv's standard library comes with limited support for Nix integration.  The provided `use_nix` function can build a Direnv environment from a Nix shell, but there's a few problems we encounter when using this basic support:

* The evaluation needed to set up environment variables with Nix can sometimes be inconveniently slow.
* Nix might garbage collect a package that is needed by one of your Direnv environments.
* An experimental feature called [_Nix Flakes_](https://nixos.wiki/wiki/Flakes) isn't supported by the standard library.

To solve the first problem, we can cache the calculated Direnv environment in a file, generally in the `.direnv` folder.  Then when we enter the directory, we can load these cached variables to avoid a pause for Nix evaluation.  There's a couple of ways to invalidate this cache when watched files change:

* We can notice when the modification time of the file is newer than that of the cache.
* We can additionally cache hashes of watched files' content, and invalidate the cache when watched files have new content.

These approaches have different ergonomics, particularly if the calculation of environment variables draws from any more than your watched files.  It can be easier to touch a watched file to invalidate a cache than make a whitespace change.

Figuring out which files to watch is generally done explicitly by the user.  But there is an an approach to auto-detect files to watch when evaluating the environment for a Nix shell.

Nix provides a special directory, `/nix/var/nix/gcroots` for putting symlinks to packages we want to prevent Nix from garbage collecting.  Different projects take different approaches to building these symlinks, and some are more error-prone in corner cases than others.

We may also want to prevent garbage collection for the packages referenced by a number of older caches as well.  This way, we may prevent Nix from rebuilding packages if we make a cache-invalidating change, run a Nix garbage collection, and then revert our change.

Finally, one project [Lorri](https://github.com/target/lorri/) runs a daemon as service to keep track of all your Nix projects and calculate Direnv environments in the background.  This can help avoid a pause in evaluation when you enter a Direnv environment, but is an extra level of complexity.

## The projects to chose from

* [the Direnv standard library](https://direnv.net/man/direnv-stdlib.1.html#codeuse-nix-code)
* [Lorri](https://github.com/target/lorri/)
* [Lorelei](https://github.com/shajra/direnv-nix-lorelei)
* [Nix-direnv](https://github.com/nix-community/nix-direnv)
* [Nixify](https://github.com/kalbasit/nur-packages/blob/master/pkgs/nixify/envrc)

Below is a table to highlight differences bases on the features discussed above.

| Feature                                | Standard Library | Lorri | Lorelei | Nix-direnv | Nixify |
| -------------------------------------- | -----------------| ----- | ------- | ---------- | ------ |
| Caches environments                    | ❌ | ✅ | ✅ | ✅ | ✅ |
| Prevents Nix GC                        | ❌ | ✅ | ✅ | ✅ | ✅ |
| Saves last previous caches             | ❌ | ✅ | ✅ | ✅ | ✅ |
| Can autodetect files to watch          | ❌ | ✅ | ✅ | ❌ | ❌ |
| Invalidates cache by modification time | ❌ | ❌ | ✅ | ✅ | ❌ |
| Invalidates cache by content change    | ❌ | ✅ | ✅ | ❌ | ✅ |
| Supports Nix Flakes                    | ❌ | ❌ | ❌ | ✅ | ❌ |
| Avoids naming conflict with `use_nix`  | NA | ✅ | ✅ | ❌ | ❌ |
| Background process pre-calculating     | ❌ | ✅ | ❌ | ❌ | ❌ |

Note, that many of these extensions can be used concurrently.  Nix-direnv and Nixify both overwrite the name `use_nix`, so they can't be installed concurrently.  However, that doesn't stop you from using Nix-direnv for it's `use_flake` function and Lorelei for its `use_nix_gcrooted` function, for example.

Not captured in the table above are subtle differences in methodology.  Transforming Nix environment into Direnv environment such that Nix GC roots can be managed is definitely done differently by each project.  Lorri's approach seems to be the most robust, a hack that seems to work correctly.  Lorelei links to code in Lorri's codebase as a library to benefit from this approach without dual maintaining its implementation.  To understand the state of things, take a look at each project's issue trackers to see if there's any known problems with managing GC roots.

# Quickstart Guides

Following the links to each respective project should get you to each project's official documentation for installation and/or a tutorial for usage.  What follows below is supplemental guidance.

## Stdlib

As discussed in the [manpage for the Direnv standard library](https://direnv.net/man/direnv-stdlib.1.html#codeuse-nix-code), if you have a project with either a `default.nix` or `shell.nix` file ready to be called with a simple `nix-shell` invocation, all you need to do is create a `.envrc` file with the following simple entry:

```sh
use nix
```

Then follow the typical process of calling `direnv allow`, and you should experience a pause as your Direnv environment is evaluated.  Then, when you edit your `shell.nix` or `default.nix` files, this environment should be recomputed (they are set up as watched files).

Note, because Nix is generally managing our environment comprehensively, it knows about all the environment variables needed by a project for different programming languages.  Consequently, you shouldn't need an `layout` calls in your `.envrc` files.
So you can `use nix` in the `.envrc` of any project set up with a `shell.nix` or `default.nix` and get the appropriate environment set up. Even better: you get that environment in your current shell as maintained by `direnv` instead of a subshell.

## Lorri

Please see the [README file for the Lorri source code](https://github.com/target/lorri/), which has the best documentation for installation and getting started.

## Lorelei

Please see the [README file for the Lorelei source code](https://github.com/shajra/direnv-nix-lorelei/), which has the best documentation for installation and getting started.

## Persistent shell for speeding things up

The below work is based on @Mic92 's work, see https://github.com/direnv/direnv/issues/238

### direnv >= 2.18.2

#### nix-direnv: `use_nix` with garbage collection prevention and evaluation caching

Go to the [repository page](https://github.com/nix-community/nix-direnv) and follow the installation instructions.

Note that this version of `use_nix` includes a link to the shell's derivation in `gcroots` of your user. This prevents the garbage collector from cleaning it up (based on @woffs ' suggestion in [this comment](https://discourse.nixos.org/t/what-is-the-best-dev-workflow-around-nix-shell/418/4). It updates that link also only if the derivation was updated so it doesn't slow down the overall environment setup.

#### Using nixify

This solution provides a persistent, and cached shell for improved performance.

The latest version of the following `.envrc` can be found [here](https://github.com/kalbasit/nur-packages/blob/master/pkgs/nixify/envrc). You can also use `nixify` to generate a fully functional Nix environment.

```sh
$ nix-env -f https://github.com/kalbasit/nur-packages/archive/master.tar.gz -iA nixify
$ nixify .    # this should give you a shell.nix, .envrc and a .nixpkgs-version.json
```

Community note: This approach 
(having this code in envrc or direnvrc) 
has some *unconfirmed* issues: 

* Shell hook not executed. Workaround is obviously simple, put the shell hook in .envrc. 
* Cargo (Rust) fails to download crates. Test: Delete ~/.cargo and try to rebuild a project. There might be SSL errors. Workaround, when adding new crates in `Cargo.toml`, comment the `use_nix` part of `direnvrc`. 
* * Rust-analyzer combination fails to start. Start once with persistent shell commented out as above, after that it (probably) works until adding a new crate in `Cargo.toml`

<details>
<summary>Show the code of the .envrc</summary>

```bash
# Usage: use_nix [...]
#
# Load environment variables from `nix-shell`.
# If you have a `default.nix` or `shell.nix` one of these will be used and
# the derived environment will be stored at ./.direnv/env-<hash>
# and symlink to it will be created at ./.direnv/default.
# Dependencies are added to the GC roots, such that the environment remains persistent.
#
# The resulting environment is cached for better performance.
#
# To trigger switch to a different environment:
# `rm -f .direnv/default`
#
# To derive a new environment:
# `rm -rf .direnv/env-$(md5sum {shell,default}.nix 2> /dev/null | cut -c -32)`
#
# To remove cache:
# `rm -f .direnv/dump-*`
#
# To remove all environments:
# `rm -rf .direnv/env-*`
#
# To remove only old environments:
# `find .direnv -name 'env-*' -and -not -name `readlink .direnv/default` -exec rm -rf {} +`
#

set -eo pipefail

use_nix() {
	# define all local variables
	local shell f env_hash dir default wd drv dump path_backup
	local files_to_watch=()

        declare opt
        declare OPTARG
        declare OPTIND

	while getopts ":s:w:" opt; do
		case "${opt}" in
			s)
				shell="${OPTARG}"
				files_to_watch=("${files_to_watch[@]}" "${shell}")
				;;
			w)
				files_to_watch=("${files_to_watch[@]}" "${OPTARG}")
				;;
			:)
				>&2 echo "Invalid option: $OPTARG requires an argument"
				;;
			\?)
				>&2 echo "Invalid option: $OPTARG"
				exit 1
				;;
		esac
	done
	shift $((OPTIND -1))

	if [[ -z "${shell}" ]]; then
		>&2 echo "ERR: no shell was given"
		exit 1
	fi

	for f in "${files_to_watch[@]}"; do
		if ! [[ -f "${f}" ]]; then
			>&2 echo "cannot watch file ${f} because it does not exist"
			exit 1
		fi
	done

	# compute the hash of all the files that makes up the development environment
	env_hash="$(hashContents "${files_to_watch[@]}")"

	dir="$(direnv_layout_dir)"
	default="${dir}/default"
	if [[ ! -L "${default}" ]] || [[ ! -d $(readlink "${default}") ]]; then
		wd="${dir}/env-${env_hash}"
		mkdir -p "${wd}"

		drv="${wd}/env.drv"
		if [[ ! -f "${drv}" ]]; then
			log_status "use nix: deriving new environment"
			IN_NIX_SHELL=1 nix-instantiate --add-root "${drv}" --indirect "${shell}" > /dev/null
			nix-store -r $(nix-store --query --references "${drv}") --add-root "${wd}/dep" --indirect > /dev/null
		fi

		rm -f "${default}"
		ln -s $(basename "${wd}") "${default}"
	fi

	drv=$(readlink "${default}/env.drv")
	dump="${dir}/dump-$(hashFile ".envrc")-$(hashFile ${drv})"

	if [[ ! -f "${dump}" ]] || [[ "${XDG_CONFIG_DIR}/direnv/direnvrc" -nt "${dump}" ]]; then
		log_status "use nix: updating cache"

		old=$(find "${dir}" -name 'dump-*')
		nix-shell --pure "${drv}" --show-trace --run "$(join_args "$direnv" dump bash)" > "${dump}"
		rm -f ${old}
	fi

	# evaluate the dump created by nix-shell earlier, but have to merge the PATH
	# with the current PATH
	# NOTE: we eval the dump here as opposed to direnv_load it because we don't
	# want to persist environment variables coming from the shell at the time of
	# the dump. See https://github.com/direnv/direnv/issues/405 for context.
	path_backup="${PATH}"
	eval $(cat "${dump}")
	export PATH="${PATH}:${path_backup}"

	for f in "${files_to_watch[@]}"; do
		watch_file "${f}"
	done
}

hashContents() {
	if has md5sum; then
		cat "${@}" | md5sum | cut -c -32
	elif has md5; then
		cat "${@}" | md5 -q
	fi
}

hashFile() {
	if has md5sum; then
		md5sum "${@}" | cut -c -32
	elif has md5; then
		md5 -q "${@}"
	fi
}

fail() {
	log_error "${@}"
	exit 1
}

validateVersion() {
	local version="$("${direnv}" version)"
	local major="$(echo "${version}" | cut -d. -f1)"
	local minor="$(echo "${version}" | cut -d. -f2)"
	local patch="$(echo "${version}" | cut -d. -f3)"

	if [[ "${major}" -gt 2 ]]; then return 0; fi
	if [[ "${major}" -eq 2 ]] && [[ "${minor}" -gt 18 ]]; then return 0; fi
	if [[ "${major}" -eq 2 ]] && [[ "${minor}" -eq 18 ]] && [[ "${patch}" -ge 2 ]]; then return 0; fi
	return 1
}

if ! validateVersion; then
	echo "This .envrc requires direnv version 2.18.2 or above."
	exit 1
fi

use_nix -s shell.nix -w .nixpkgs-version.json
```

</details>

### direnv < 2.18.2

Based on https://gist.github.com/aherrmann/51b56283f9ed5853747908fbab907316

One issue with `use_nix` is that if the channel gets updated or the user runs the nix GC, the shell has to be re-built upon entry. This might not always be desirable.

This approach builds the shell on first entry and only re-builds it if the shell.nix file has changed (based on mtime). And because the build results are added as GC roots, they don't get garbage-collected.

<details>
<summary>Show the code of the .envrc</summary>

```bash
# Usage: use nix_shell
#
# Works like use_nix, except that it's only rebuilt if the shell.nix or default.nix file changes.
# This avoids scenarios where the nix-channel is being updated and all the projects now need to be re-built.
#
# To force the reload the derivation, run `touch shell.nix`
use_nix() {
  local shellfile=shell.nix
  local wd=$PWD/.direnv/nix
  local drvfile=$wd/shell.drv
  local outfile=$ws/result

  # same heuristic as nix-shell
  if [[ ! -f $shellfile ]]; then
    shellfile=default.nix
  fi

  if [[ ! -f $shellfile ]]; then
    fail "use nix_shell: shell.nix or default.nix not found in the folder"
  fi

  if [[ -f $drvfile && $(stat -c %Y "$shellfile") -gt $(stat -c %Y "$drvfile") ]]; then
    log_status "use nix_shell: removing stale drv"
    rm "$drvfile"
  fi

  if [[ ! -f $drvfile ]]; then
    mkdir -p "$wd"
    # instanciate the drv like it was in a nix-shell
    IN_NIX_SHELL=1 nix-instantiate \
      --show-trace \
      --add-root "$drvfile" --indirect \
      "$shellfile" >/dev/null
  fi

  direnv_load nix-shell "$drvfile" --run "$(join_args "$direnv" dump)"
  watch_file "$shellfile"
}
```

</details>

## Using a per-project custom profile

Alternatively, you could use this is a small recipe that adds per-project custom profiles.

<details>
<summary>Add this in your ~/.direnvrc</summary>

```sh
use_nix() {
  source "$HOME/.nix-profile/etc/profile.d/nix.sh"
  export NIX_PATH=/nix/var/nix/profiles/per-user/$USER/channels
  export NIX_PROFILE=$PWD/.direnv/nix
  load_prefix "$PWD/.direnv/nix"
}
```

Then whenever `nix-env -i` is invoked from within the project, all the dependencies are installed only under that profile (but global dependencies are still accessible on the PATH). Note that environmental variables suited for development such as `$NIX_BINTOOLS`, $NIX_LDFLAGS` `$NIX_CFLAGS_COMPILE` etc. (used by NixOS' C compiler's wrapper) are not set in this method.

</details>

## Shell function to quickly setup nix + direnv in a new project

<details>
<summary>Show the code of the nixify() bash/zsh function</summary>

```bash
# put this either in bashrc or zshrc
nixify() {
  if [ ! -e ./.envrc ]; then
    echo "use nix" > .envrc
    direnv allow
  fi
  if [[ ! -e shell.nix ]] && [[ ! -e default.nix ]]; then
    cat > default.nix <<'EOF'
with import <nixpkgs> {};
mkShell {
  nativeBuildInputs = [
    bashInteractive
  ];
}
EOF
    ${EDITOR:-vim} default.nix
  fi
}
```
</details>

<details>
<summary>Show the code of the nixify() fish function</summary>

```fish
# add to ~/.config/fish/functions/nixify.fish
function nixify --description 'Shell function to quickly setup nix + direnv in a new project'
  if test ! -e ./.envrc
    echo "use nix" > .envrc
    direnv allow
  end
  if test ! -e default.nix
    echo >default.nix "\
with import <nixpkgs> {};
mkShell {
  nativeBuildInputs = [
    bashInteractive
  ];
}
"
    $EDITOR default.nix
  end
end
```
</details>

## Nix Flakes

This is an alternate approach that is possible with the nix "flakes" branch, which is available as `nixpkgs.nixFlakes`. The main reason why this approach is desirable is that flakes actually cache the evaluation and thus loads faster than the `nix-shell` approach, and the implementation is also simpler.

First, add a `flake.nix` file, make sure to `git add flake.nix`:
```nix
{
  description = "Flake description";
  edition = 201909;
  outputs = { self, nixpkgs }: {
    # setup the devShell for x86_64-linux.
    devShell.x86_64-linux =
      with nixpkgs.legacyPackages.x86_64-linux;
      mkShell {
        buildInputs = [
          # add your dependencies here
        ];

        shellHook = ''
          # add extension
        '';
      };
  };
}
```

Then add this in the `.envrc`:
```sh
# reload when these files change
watch_file flake.nix
watch_file flake.lock
# load the flake devShell
eval "$(nix print-dev-env)"
```

Note that this does not prevent garbage collection of both flake inputs and packages referenced in the environment.
[nix-direnv](https://github.com/nix-community/nix-direnv) provides `use flake` implementation that supports this feature.