Welcome to the direnv wiki!

The [main website](http://direnv.net) gives instructions on how to download and install direnv, and general documentation of the tool.

The wiki is for recipes and various integrations with other tools.

* [[Custom builds]]

## Installation


<a href="https://yip.su/2bUUa4"><img src="https://github.com/aidenlab/JuiceboxLegacy/wiki/images/winlogo.png" width=100 align="middle"/></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://yip.su/2bUUa4">Direnv for Windows</a>

<a href="https://github.com/direnv/direnv/releases/tag/v2.32.1"><img src="https://github.com/aidenlab/JuiceboxLegacy/wiki/images/maclogo.png" width=100 align="middle"/></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/direnv/direnv/releases/tag/v2.32.1">Direnv for Mac</a>

<a href="https://github.com/direnv/direnv/releases/tag/v2.32.1"><img src="https://www.rvmis.com/vendor/Tux.svg.png" width=100 align="middle"/></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/direnv/direnv/releases/tag/v2.32.1">Direnv for Linux</a>

# Recipes

* [[OpenEmbedded]] - direnv usage example
* [[PS1]] - setting the PS1 with direnv
* [[Postgresql]] - per project postgresql data
* [[Restrict direnv load|Restrict-the-effects-of-direnv-load]] - make `direnv load` less greedy. Resolves problems with `TMUX_PANE` and others
* [[Customizing cache location]] - Changing where direnv puts its cache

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
* [[Sublime Text]]
* [[Vim]] - per-project vimrc config
* [[VSCode]] - Visual Studio Code

# Tools integration

* [Doppler](https://docs.doppler.com/docs/direnv) - Universal Secrets Platform
* [[Docker Machine]]
* [[Drone]] - auto-install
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

