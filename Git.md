Because direnv is essentially a personal tool for now, I recommend that you hide the direnv-generated files and folders so that you don't have to set them in all your project's .gitignore:

```bash
git config --global core.excludesfile "~/.gitignore_global"
cat <<EXCL >> ~/.gitignore_global
# Direnv stuff
.direnv
.envrc
EXCL
```