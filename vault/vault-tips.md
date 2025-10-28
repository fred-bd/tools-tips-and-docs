## Using docker image with compose

Create a data folder for files

```sh
mkdir -p $HOME/containersData/vault/logs
mkdir -p $HOME/containersData/vault/files
touch  $HOME/containersData/vault/config.hcl
```

Use a config.hcl file:
```sh
cat <<EOF > $HOME/containersData/vault/config.hcl
storage "file" {
  path = "/vault/files"
}

listener "tcp" {
  address     = "0.0.0.0:8200",
  tls_disable = true
}

default_lease_ttl =  "168h"
max_lease_ttl = "720h"
ui = true
EOF
```

docker-compose file

```yaml
version: "3.9"

services:
  vault:
    image: hashicorp/vault
    container_name: my-vault
    volumes:
      - $HOME/containersData/vault/logs:/vault/logs
      - $HOME/containersData/vault/files:/vault/files
      - $HOME/containersData/vault/config.hcl:/vault/config/vault-config.hcl:ro
    cap_add:
      - IPC_LOCK
    entrypoint: vault server -config=/vault/config/vault-config.hcl
    network_mode: "host"
    restart: always
```

