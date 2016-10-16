From http://joedevivo.com/2016/10/06/e-too-many-erlangs.html

## Erlang version switching

Use [kerl](https://github.com/kerl/kerl) to install multiple erlang versions.

In your direnvrc:
```bash
use_kerl () {
    . $KERL_DEFAULT_INSTALL_DIR/$1/activate
}
```

Then in the `.envrc`:

```bash
use kerl 19.1.2
```