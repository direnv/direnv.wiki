Execution model
===============

Before each time your prompt is displayed, direnv will look for an .envrc in the current and parent paths.
If there is one, and it hasn't been already loaded, it will execute the file in bash and export the environment variables which in turn will be imported into your current environment.

Direnv is able to backup and restore your environment variables so that you always get clean when you `cd` outside of a project directory.

In short every path where your want different environment variables, add and .envrc file: `echo PATH_add bin > .envrc`

.envrc format
=============

The ".envrc" file is a standard bash script with some commodity functions added:

```
# Finds if the program is in the path
#
# $1: name of the program
# exit: 0 if found, 1 otherwise
# Usage: has ruby
has()

# Add this to the PATH. I was always doing PATH="/new/path" and getting error.
#
# $1: path to prepend on the variable. Path is made absolute before insertion.
#
# Usage: PATH_add bin
PATH_add()

# Sets a common layout. It's like a preset. For now, only ruby is supported.
#
# Usage: layout ruby
#   sets your gem home to .direnv/ruby-version
#   adds ./lib to your RUBYLIB
#   adds ./bin to your PATH
layout()

# Imports another .envrc, if you want hierarchies
#
# $1: path of the other .envrc
source_env()

# Wrapper for rvm who does funny stuff with bash
# 
# Use it before your `layout ruby`
#
# Usage: rvm 1.8.7
# Usage: any other rvm command
rvm()
```