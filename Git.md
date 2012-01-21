Because direnv is essentially a personal tool for now, I recommend that you hide the direnv-generated files and folders so that you don't have to set them in all your project's .gitignore:

```bash
git config --global core.excludesfile "~/.gitignore_global"
cat <<EXCL >> ~/.gitignore_global
# Direnv stuff
.direnv
.envrc
EXCL
```

The global ignore file is also handy to put OS-specific generated things like

```bash
cat <<EXCL >> ~/.gitignore_global
# OS generated files #
######################
.DS_Store
ehthumbs.db
Icon?
Thumbs.db
EXCL
```

or editor specific files like

```bash
cat <<EXCL >> ~/.gitignore_global
# Editor files #
################
*~
*.swp
*.swo
EXCL
```