From http://joedevivo.com/2016/10/06/e-too-many-erlangs.html

## Erlang version switching

Use [kerl](https://github.com/kerl/kerl) to install multiple erlang versions.

In your direnvrc:
```bash
use_kerl () {
    . $KERL_DEFAULT_INSTALL_DIR/$1/activate
}
```

Then in the `.envrc`:

```bash
use kerl 19.1.2
```

## Automated Fuzzy Erlang Version Switching

Combined with [`find_up` and `read_version_file`](https://github.com/direnv/direnv/wiki/Find-Up-with-Alternates), it is possible to have a version of `use_kerl` that will look for a `.erlang-version` file. This version is _conservative_; it does not fail if `kerl` is not installed or if the Erlang version found is not _actually_ installed (it is unusual but not impossible for the installed directories to be different than the installation index file), but it does nothing. This could be changed to fail if there is an error.

```bash
use_kerl()
{
  has kerl || return

  local version
  version="${1}"

  [[ "${version}" == --auto ]] && version="$(read_version_file .erlang-version)"
  [[ -z "${version}" ]] && return

  local activate
  activate="$(
    kerl list installations |
      ruby -e "puts ARGF.read.scan(/${version}.*/).last.split.last"
  )"/activate

  [[ -f "${activate}" ]] && source "${activate}"
}
```

Use this just like the above (`use kerl 19.1.2`) or with `use kerl --auto`. The version matching is _fuzzy_ and prefers later versions over earlier versions (so `use kerl 19.1` will use Erlang `19.1.2` if that is the latest installed version).