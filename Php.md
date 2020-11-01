# Phpbrew
An easy way to install and configure multiple versions of PHP is leveraging [phpbrew](https://phpbrew.github.io/phpbrew/).
Once phpbrew is installed and configured, add this snippet to your `~/.config/direnv/direnvrc`:
```
use_phpbrew() {
  local php_version=$1

  phpbrew_sh=~/.phpbrew/bashrc
  if [[ -e $phpbrew_sh ]]; then
    source $phpbrew_sh
    phpbrew use $php_version
  fi
}
```
Now you can use it like this in your `.envrc` to autoload a specific PHP version (i.e. php 7.4.12):
```
use phpbrew 7.4.12
```
(only tested with bash).