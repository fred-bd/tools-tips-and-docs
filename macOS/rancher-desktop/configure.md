## Customize K3s configurations on MacOS (Rancher Desktop)

We will disable traefik and servicelb

Go to **$HOME/Library/Application\ Support/rancher-desktop/lima/_config** folder, create the **override.yaml** with the contents: 

```yaml
env:
  K3S_EXEC: "--disable=traefik --disable=servicelb"

provision:
  - mode: system
    script: |
      #!/bin/sh
      CERTS_DIR="/etc/docker/certs.d"

      cat <<EOF >> /etc/hosts
      192.168.0.7     bede-apps.note.com
      EOF

      [ -f /etc/docker/daemon.json ] && rm -rf /etc/docker/daemon.json     

      cat <<EOF > /etc/docker/daemon.json
      {
        "registry-mirrors": ["http://bede-apps.note.com:5000"],
        "insecure-registries": [
          "192.168.0.3:5000",
          "192.168.0.7:5000",
          "bede-apps.note.com:5000"
        ],
        "hosts":[
          "tcp://0.0.0.0:2376",
          "unix:///var/run/docker.sock"
        ],
        "tls": true,
        "tlscacert": "$CERTS_DIR/ca.pem",
        "tlscert": "$CERTS_DIR/server-cert.pem",
        "tlskey": "$CERTS_DIR/server-key.pem",
        "tlsverify": true
      }
      EOF
```

Disable traefik plugin on desktop view and restart rancher-desktop 

### Create a secure context
```sh
docker context create rn-secure-ctx \
--description "context for secure docker internal rancher" \
--docker "host=tcp://rancher-desk.bede-apps.com:2376,ca=$HOME/.docker/certs.d/ca.pem,cert=$HOME/.docker/certs.d/cert.pem,key=$HOME/.docker/certs.d/key.pem"


docker context update rn-secure-ctx \
--description "context for secure docker internal rancher" \
--docker "host=tcp://rancher-desk.bede-apps.com:2376,ca=$HOME/.docker/certs.d/ca.pem,cert=$HOME/.docker/certs.d/cert.pem,key=$HOME/.docker/certs.d/key.pem"
```

### Set the new context as the current
```sh
docker context use rn-secure-ctx
```


docker context create note-secure-ctx \
--description "context for secure docker in personal note" \
--docker "host=tcp://192.168.0.7:2379,ca=/Users/fredericot/MyProjects/personal/bitbucket/k3s-install/ca.pem,cert=/Users/fredericot/MyProjects/personal/bitbucket/k3s-install/cert.pem,key=/Users/fredericot/MyProjects/personal/bitbucket/k3s-install/client-key.pem"

docker -H tcp://bede-apps.com:2379 \
--tlscacert /home/fred-bd/certificates/ca.pem \
--tlscert /home/fred-bd/certificates/client.pem \
--tlskey /home/fred-bd/certificates/client-key.pem \
--tls \
ps 