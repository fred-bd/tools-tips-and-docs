## Generating certificates for secure docker

Since it will be used on **rancher desktop** it will create links on **$HOME/.docker/certs.d** folder. Rancher will use this as the docker certificates

> Note: If you use a _host_ on certificate generate, remember to adjust it in /etc/hosts file

```sh
#!/bin/bash

CERT=docker-certs
HOST="bede-apps.com"

# Criar a pasta do certificado
[ -d $CERT ] && rm -rf $CERT
mkdir -p $CERT

# ---- Server Certificate ----
openssl req -x509 \
-sha256 -days 356 \
-nodes \
-newkey rsa:4096 \
-subj "/CN=$HOST/C=BR/L=Sao Paulo" \
-keyout $CERT/ca-key.pem \
-out $CERT/ca.pem 

openssl genrsa -out $CERT/server-key.pem 4096
openssl req -subj "/CN=$HOST" -sha256 -new -key $CERT/server-key.pem -out $CERT/server.csr

echo "subjectAltName = DNS:$HOST,IP:127.0.0.1,IP:192.168.5.2" >> $CERT/extfile.cnf
echo 'extendedKeyUsage = serverAuth' >> $CERT/extfile.cnf

openssl x509 -req -days 365 -sha256 \
-in $CERT/server.csr \
-CA $CERT/ca.pem \
-CAkey $CERT/ca-key.pem \
-CAcreateserial \
-out $CERT/server-cert.pem \
-extfile $CERT/extfile.cnf

# ---- Client Certificate ----
openssl genrsa -out $CERT/key.pem 4096
openssl req -subj "/CN=client" -sha256 -new -key $CERT/key.pem -out $CERT/client.csr

echo 'extendedKeyUsage = clientAuth' > $CERT/extfile-client.cnf

openssl x509 -req -days 365 \
-sha256 \
-in $CERT/client.csr \
-CA $CERT/ca.pem \
-CAkey $CERT/ca-key.pem \
-CAcreateserial \
-out $CERT/cert.pem \
-extfile $CERT/extfile-client.cnf

rm -v $CERT/*.csr $CERT/*.cnf

chmod -v 0400 $CERT/*key.pem 
chmod -v 0444 $CERT/ca.pem $CERT/*cert.pem

# Generate the links
DOCKER_CERTS_PATH=$HOME/.docker/certs.d

[ -d $DOCKER_CERTS_PATH ] && rm -rf $DOCKER_CERTS_PATH
mkdir -p $DOCKER_CERTS_PATH

for file in ca.pem cert.pem key.pem server-cert.pem server-key.pem; do
echo  $file
    ln -s $PWD/$CERT/$file $DOCKER_CERTS_PATH/$file
done

cd -

```