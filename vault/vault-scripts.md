## Some usefull scripts with vault-cli

```sh
# Login
export VAULT_ADDR='http://localhost:8200'
ROOT_TOKEN=<your-token>

vault login $ROOT_TOKEN

# Enable a secret engine version 2 (some new features)
vault secrets enable -path=local-apps -version=2 kv

# delete some set of secrets
vault kv destroy -versions=1 local-apps/postgres

# delete all kv
vault secrets disable local-apps/

# define approle access and access policy
cat $SECRETS_DIR/local-apps-read.hcl | vault policy write -policy-override=true flux-system-read -
vault auth enable -path="approle/flux-system" approle
vault write auth/approle/flux-system/role/flx-reader \
    token_policies=flux-system-read \
    secret_id_ttl=0 \
    token_num_uses=0 \
    token_ttl=4h \
    token_max_ttl=8h \
    secret_id_num_uses=0

# reading approle informations
echo 
echo "Role ID:"
vault read auth/approle/flux-system/role/flx-reader/role-id -format=json | jq -r .data.role_id

echo "Secret ID:"
vault write -force auth/approle/flux-system/role/flx-reader/secret-id -format=json | jq -r .data.secret_id
```

