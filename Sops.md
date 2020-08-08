With the following helper function you can export all keys in a sops file as environment variables:

```bash
use_sops() {
    local path=${1:-$PWD/secrets.yaml}
    eval "$(sops -d --output-type dotenv "$path" | direnv dotenv bash /dev/stdin)"
    watch_file "$path"
}

# will load secrets.yaml
use sops
# you can also specify a different path
use sops ./aws-keys.yaml
```