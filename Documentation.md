== Execution model

Before each time your prompt is displayed, direnv will look for an .envrc in the current and parent paths.
If there is one, and it hasn't been already loaded, it will execute the file in bash and export the environment variables which in turn will be imported into your current environment.

Direnv is able to backup and restore your environment variables so that you always get clean when you `cd` outside of a project directory.

== .envrc format

The ".envrc" file is a standard bash script