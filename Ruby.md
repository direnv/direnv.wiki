## Ruby + RVM

Here is the most complicated .envrc that I use on ruby projects:

    rvm use 1.8.7
    layout ruby
    PATH_add .direnv/bundler-bin

rvm is used to select the right ruby version for you

layout commands automatically set some of the usual environment variables. For now only the ruby layout exists. What it does is set the GEM_HOME environment variable and it's bin directory to your path. Because it depends on the ruby version, make sure to call it after "rvm". Since each ruby layout directories have their own GEM_HOME, you don't need to use rvm's gemsets.

PATH_add prepends and expands the given relative path. In that case, I use this to segregate the bundler binstubs from my own bin scripts with `bundle install --binstubs .direnv/bundler-bin`

If you want to find out what those commands exactly do, for now: cat `direnv stdlib` | less