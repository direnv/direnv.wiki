When using `direnv load -- direnv dump`, direnv is very greedy, overwriting many environment variables, which are unrelated to the intended function of the particular dump. The following snippets allow you to manage which parts of the dynamic environment to shadow from modifications.

The first snippet captures the _current_ environment at the time of entering the directory as opposed to the environment which was captured at the time of calling `direnv dump`.

    keep_except() {
        DIRENV_kept=$(for v in $@; do
            echo "-u $v"
        done | xargs env -0 | base64)
    }

`keep_except` takes arbitrary many arguments as variable names and removes them from its capture of the current environment. Thus, they won't be reverted afterwards.

    keep_vars() {
        local v
        for k in $@; do
            eval "v=\$$k"
            DIRENV_kept="$DIRENV_kept"$(printf "%s=%s\000" "$k" "$v" | base64)
        done
    }
This allows you to capture only particular variables instead of the whole environment, e.g., `keep_vars TMUX_PANE SSH_AUTH_SOCK` would only protect these two variables from modification.

The next snippet recalls the captured environment, reverting all unwanted modifications.

    reset_kept() {
        : ${DIRENV_kept?No environment stored. Missing keep_except()?}
        while IFS= read -r -d '' V; do
            eval "${V%%=*}='${V#*=}'"
        done < <(echo "$DIRENV_kept" | base64 -d)
        unset DIRENV_kept
    }

The following `.envrc` example would make sure the current environment is protected from direnv except for the `PATH` variable.

    keep_except PATH LD_LIBRARY_PATH
    # Do something that involves direnv dump and messes with a lot variables
    # like TMUX_PANE or SSH_AUTH_SOCK...
    reset_kept

Only `PATH`, `LD_LIBRARY_PATH` and new environment variables, which were previously unknown, are modified.