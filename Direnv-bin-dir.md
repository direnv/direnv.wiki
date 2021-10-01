Creates a `.direnv/bin` directory and adds it at first position in `$PATH`

In your `.envrc`:
```
#
# Direnv bin dir
# ==============
#
DIRENV_TMP_DIR="${PWD}/.direnv"
DIRENV_BIN_DIR="${DIRENV_TMP_DIR}/bin"
[ ! -e "${DIRENV_BIN_DIR}" ] && mkdir -p "${DIRENV_BIN_DIR}"
export PATH="${DIRENV_BIN_DIR}:${PATH}"
```

**Snippet dependency of [[Drone]], [[Helm]] and [[Terraform]].**