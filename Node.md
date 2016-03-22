##### Load NodeJS version from a .node-version or .nvmrc file.

Loads a NodeJS version from directory prefix specified by `$NODE_VERSIONS` environment variable. You can further customize the sub-directory lookup via `$NODE_VERSION_PREFIX`.

If you specify a partial NodeJS version (i.e. 4.2), a fuzzy match is performed and the highest matching version installed is selected.

**`.envrc`**

```
set -e
use node
```

**`.node-version` or `.nvmrc`**

```
4.2
```

##### Loads specified NodeJS version directly from `.envrc`

**`.envrc`**

```
use node 4.2.2
```

##### `layout node`

Add the `layout node` directive in your `.envrc` to have the `node_modules/bin` path added to the PATH.