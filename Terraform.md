Manage your project-specific Terraform version.

## Handling of a `.direnv/bin` directory added to the `${PATH}`

In your `.envrc`:
```
#
# Direnv bin directory
# ====================
#
DIRENV_TMP_DIR="${PWD}/.direnv"
DIRENV_BIN_DIR="${DIRENV_TMP_DIR}/bin"
[ ! -e "${DIRENV_BIN_DIR}" ] && mkdir -p "${DIRENV_BIN_DIR}"
export PATH="${DIRENV_BIN_DIR}:${PATH}"
```

## Project install: Terraform

Install terraform in your direnv directory **IF no terraform binary is found**.

Configuration environments variable:
* `TF_VERSION` (defaults to '1.0.8' in this doc)
* `TF_ARCH` (defaults to 'linux_amd64' in this doc)

In your `.envrc`:
```
#
# Terraform CLI installation
# ==========================
#
[ -z "${TF_VERSION}" ] && export TF_VERSION="1.0.8"
[ -z "${TF_ARCH}" ] && export TF_ARCH="linux_amd64"
TF_PKG_NAME="terraform_${TF_VERSION}_${TF_ARCH}.zip"
TF_PKG_URL="https://releases.hashicorp.com/terraform/${TF_VERSION}/${TF_PKG_NAME}" 
TF_PKG_PATH="${DIRENV_TMP_DIR}/${TF_PKG_NAME}" 
if [ ! -e "${DIRENV_BIN_DIR}/terraform" ]; then
    echo "===> Getting terraform:${TF_VERSION}:${TF_ARCH} (can take a while to execute)"
    curl -s -L "${TF_PKG_URL}" -o "${TF_PKG_PATH}"
    unzip ${TF_PKG_PATH} -d ${DIRENV_BIN_DIR}
    chmod 700 ${DIRENV_BIN_DIR}/terraform
    rm -f ${TF_PKG_PATH}
fi
```