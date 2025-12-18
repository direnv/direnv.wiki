Welcome to the direnv wiki!

The [main website](http://direnv.net) gives instructions on how to download and install direnv, and general documentation of the tool.

The wiki is for recipes and various integrations with other tools.

* [[Custom builds]]

# Recipes

* [[OpenEmbedded]] - direnv usage example
* [[PS1]] - setting the PS1 with direnv
* [[Postgresql]] - per project postgresql data
* [[Restrict direnv load|Restrict-the-effects-of-direnv-load]] - make `direnv load` less greedy. Resolves problems with `TMUX_PANE` and others
* [[Customizing cache location]] - Changing where direnv puts its cache
* [[Daemonize]] - Running processes in the background
* [[Quiet or Silence direnv]] - Making the output more subtle visually, or hiding it completely

# Project layouts

* [[Erlang]] -
* [[Go|golang]] -
* [[Haskell]] -
* [[Node]] -
* [[Perl]] -
* [[Php]] - PHPBrew
* [[Python]] - VirtualEnv and friends
* [[Ruby]] - RVM, Bundler and friends
* [[Zig|zig]]

# Editor integration

* [[Atom]]
* [[Emacs]]
* [[JetBrains IDEs]]
* [[Sublime Text]]
* [[Vim]] - per-project vimrc config
* [[VSCode]] - Visual Studio Code

# Tools integration

* [[1Password]]
* [[Ansible Vault]]
* [[Claude Code]]
* [Doppler](https://docs.doppler.com/docs/direnv) - Universal Secrets Platform
* [[Docker Machine]]
* [[Drone]] - auto-install
* [[envchain]]
* [[Git]] - direnv and git tips
* [[GitHubActions]]
* [[GNU Guix]]
* [[Helm]] - auto-install
* [[Homebrew]]
* [[Middleman]] - the ruby static site generator
* [[Nix]]
* [[Sops]]
* [[Terraform]] - auto-install
* [[Tmux]] - integration
* [[Tmux and Fish]] - automatic Tmux sessions
* [[ZeroInstall]]

# Projects using direnv

* [gkubenv](https://github.com/cloudpilots/gkubenv) - 
Configure G Cloud & Kubernetes Environment Variables with direnv
* [xonsh-direnv](https://github.com/74th/xonsh-direnv) - direnv support for xonsh
* [direnv-helpers](https://github.com/steve-ross/direnv-helpers) - Detect & Install various developer tools based on your project layout. NVM (and install version from .nvmrc), Yarn, Meteor, Shopify Themekit, EnvKey, BigCommerce stencil-cli, npm install (if missing ~/node_modules)

