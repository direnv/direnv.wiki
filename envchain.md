> Environment variables meet macOS Keychain and gnome-keyring <3

https://github.com/sorah/envchain

envchain stores environment variables in a keychain/keyring. This helper (stored in `~/.config/direnv/lib/envchain.sh`) loads them into your direnv environment.

```sh
# shellcheck shell=sh
use_envchain() {
    has envchain || return 0

    while [ $# -gt 0 ]; do
        namespace="$1"
        shift

        # log_status "loading 'envchain ${namespace}'"

        # shellcheck disable=SC2154
        direnv_load envchain "${namespace}" \
            bash -c "
                export __CF_USER_TEXT_ENCODING='${__CF_USER_TEXT_ENCODING}' \
                && '${direnv}' dump
            "
    done
}
```

Set a variable in a namespace:

    envchain --set --noecho namespace1 SOME_VAR
    envchain --set --noecho namespace2 ANOTHER_VAR

Then within your `.envrc`:

```sh
use envchain namespace1
use envchain namespace2
```

Your shell will now have access to `${SOME_VAR}` and `${ANOTHER_VAR}`.