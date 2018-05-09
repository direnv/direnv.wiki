Usually `sudo` will reset environments. 
However direnv provides an easy way to restore them.

First whitelist your file for the root user:

```console
$ sudo direnv allow
```

Then use the exec subcommand of `direnv`.
In this example with want to run a python projects with sudo variables:

```console
$ sudo direnv exec . python app.py
```