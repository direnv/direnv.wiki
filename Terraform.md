**This snippets depends on [[Direnv bin dir]]**

Install terraform in your direnv directory **IF no terraform binary is found**.

Configuration environments variable:
* `TF_VERSION` (defaults to '1.0.8' in this doc)
* `TF_ARCH` (defaults to 'linux_amd64' in this doc)

In your `.envrc`:
```
#
# Auto-install Terraform
# ======================
#
[ -z "${TF_VERSION}" ] && export TF_VERSION="1.1.3"
[ -z "${TF_ARCH}" ] && export TF_ARCH="linux_amd64"
TF_PKG_NAME="terraform_${TF_VERSION}_${TF_ARCH}.zip"
TF_PKG_URL="https://releases.hashicorp.com/terraform/${TF_VERSION}/${TF_PKG_NAME}" 
TF_PKG_PATH="${DIRENV_TMP_DIR}/${TF_PKG_NAME}" 
if [ ! -e "${DIRENV_BIN_DIR}/terraform" ] || ! "${DIRENV_BIN_DIR}/terraform" --version | grep -q "Terraform v${TF_VERSION}"; then
    echo "===> Getting terraform:${TF_VERSION}:${TF_ARCH} (can take a while to execute)"
    curl -s -L "${TF_PKG_URL}" -o "${TF_PKG_PATH}"
    unzip ${TF_PKG_PATH} -d ${DIRENV_BIN_DIR}
    chmod 700 ${DIRENV_BIN_DIR}/terraform
    rm -f ${TF_PKG_PATH}
fi
```