## Flux configurations usning bitbucket repo

Install flux

```sh
# Create secret to vault access
kubectl create ns vault \
  --dry-run=client -o yaml |\
  kubectl apply -f -

kubectl create secret generic flux-app-role \
  -n vault \
  --from-literal=secret-id='97b90f49-1981-6da4-72a9-01e4b24ed73c' \
  --dry-run=client -o yaml |\
  kubectl apply -f -

# Install flux
flux install

# Create secret to access bitbucket
flux create secret git flux-bb-auth \
--url=ssh://git@bitbucket.org/fred-bede/cluster-apps \
--private-key-file=/tmp/ssh-keys/read-only \
--password=$SSH_KEY_PASS

# Bootstrap flux in the cluster
flux bootstrap git \
--url=https://bitbucket.org/fred-bede/flux-controllers \
--password=$BB_PASS \
--username=$BB_USER \
--token-auth=true \
--path=clusters/my-cluster
```

Configure access to bitbucket

```sh
# Generate ssh key
ssh-keygen -t rsa -b 2048 -f $HOME/self-certificates/bitbucket/read-only

# Get key.pub and publish on repo
cat $HOME/self-certificates/bitbucket/read-only.pub | pbcopy

# Get SHA256 format
curl https://bitbucket.org/site/ssh | grep ssh-rsa
```

Install flux by using a read only user
```sh
# Create secret to vault access
kubectl create ns vault \
  --dry-run=client -o yaml |\
  kubectl apply -f -

kubectl create secret generic flux-app-role \
  -n vault \
  --from-literal=secret-id='97b90f49-1981-6da4-72a9-01e4b24ed73c' \
  --dry-run=client -o yaml |\
  kubectl apply -f -

[ -d $LOCAL_FLUX_DIR ] && rm -rf $LOCAL_FLUX_DIR
mkdir -p $LOCAL_FLUX_DIR

# Install flux
flux install --export > $LOCAL_FLUX_DIR/gotk-components.yaml

# Create secret to access bitbucket
flux create secret git flux-bb-auth \
--url=ssh://git@bitbucket.org/fred-bede/flux-controllers \
--private-key-file=/tmp/ssh-keys/read-only \
--password=$SSH_KEY_PASS \
--export > $LOCAL_FLUX_DIR/gotk-secret.yaml

flux create source git flux-system \
 --url=ssh://git@bitbucket.org/fred-bede/flux-controllers \
 --branch=test-user-ro \
 --secret-ref flux-bb-auth \
 --export > $LOCAL_FLUX_DIR/gotk-sync.yaml \
&& \
flux create kustomization flux-system \
 --source=GitRepository/flux-system \
 --path="clusters/local-cluster" \
 --prune=true \
 --interval=10m \
 --export >> $LOCAL_FLUX_DIR/gotk-sync.yaml

kubectl apply -f $LOCAL_FLUX_DIR/gotk-components.yaml
kubectl apply -f $LOCAL_FLUX_DIR/gotk-secret.yaml
kubectl apply -f $LOCAL_FLUX_DIR/gotk-sync.yaml
```

Manually applying shard

```sh
#!/bin/bash

GOTK_TMP_FILE=gotk-components.tmp.yaml
GOTK_FILE=gotk.yaml
DEPLOY_TML_FILE=deploy.tmp.yaml
DEPLOY_FILE=deploy.yaml
K_FILE=kustomization.yaml
OUT_FOLDER=shard
[ -d $OUT_FOLDER ] && rm -rf $OUT_FOLDER

mkdir $OUT_FOLDER && cd $OUT_FOLDER

kubectl get deploy source-controller kustomize-controller helm-controller \
-o yaml \
-n flux-system > $DEPLOY_TML_FILE

kubectl get Namespace,CustomResourceDefinition,ClusterRole,ClusterRoleBinding,ServiceAccount,NetworkPolicy,ResourceQuota \
-l app.kubernetes.io/part-of=flux -o yaml \
-n flux-system > $GOTK_TMP_FILE

echo "---" >> $GOTK_TMP_FILE

kubectl get deploy -o yaml \
-n flux-system >> $GOTK_TMP_FILE

echo "---" >> $GOTK_TMP_FILE

kubectl get svc/source-controller -o yaml \
-n flux-system >> $GOTK_TMP_FILE


cat <<EOF > $K_FILE
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: flux-system
resources:
  - ./$GOTK_TMP_FILE
nameSuffix: "-shard1"
commonAnnotations:
  sharding.fluxcd.io/role: "shard"
patches:
  - target:
      kind: (Namespace|CustomResourceDefinition|ClusterRole|ClusterRoleBinding|ServiceAccount|NetworkPolicy|ResourceQuota)
      labelSelector: "app.kubernetes.io/part-of=flux"
    patch: |
      apiVersion: v1
      kind: all
      metadata:
          name: all
      \$patch: delete
  - target:
      labelSelector: "app.kubernetes.io/component=notification-controller"
    patch: |
      apiVersion: v1
      kind: all
      metadata:
        name: all
      \$patch: delete
  - target:
      kind: Deployment
      name: (image-reflector-controller|image-automation-controller)
    patch: |
      apiVersion: v1
      kind: Deployment
      metadata:
        name: all
      \$patch: delete
  - target:
      kind: Service
      name: source-controller
    patch: |
      - op: replace
        path: /spec/selector/app
        value: source-controller-shard1
    patch: |
      - op: replace
        path: /spec/clusterIP
        value: null
      - op: replace
        path: /spec/clusterIPs
        value: []
  - target:
      kind: Deployment
      name: source-controller
    patch: |
      - op: replace
        path: /spec/selector/matchLabels/app
        value: source-controller-shard1
      - op: replace
        path: /spec/template/metadata/labels/app
        value: source-controller-shard1
      - op: replace
        path: /spec/template/spec/containers/0/args/6
        value: --storage-adv-addr=source-controller-shard1.\$(RUNTIME_NAMESPACE).svc.cluster.local.
  - target:
      kind: Deployment
      name: kustomize-controller
    patch: |
      - op: replace
        path: /spec/selector/matchLabels/app
        value: kustomize-controller-shard1
      - op: replace
        path: /spec/template/metadata/labels/app
        value: kustomize-controller-shard1
  - target:
      kind: Deployment
      name: helm-controller
    patch: |
      - op: replace
        path: /spec/selector/matchLabels/app
        value: helm-controller-shard1
      - op: replace
        path: /spec/template/metadata/labels/app
        value: helm-controller-shard1
  - target:
      kind: Deployment
      name: (source-controller|kustomize-controller|helm-controller)
    patch: |
      - op: add
        path: /spec/template/spec/containers/0/args/-
        value: --watch-label-selector=sharding.fluxcd.io/key=shard1
EOF

kubectl kustomize -o $GOTK_FILE

cat <<EOF > $K_FILE
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: flux-system
resources:
  - ./$DEPLOY_TML_FILE
patches:
  - target:
      kind: Deployment
      name: "(source-controller|kustomize-controller|helm-controller)"
      annotationSelector: "!sharding.fluxcd.io/role"
    patch: |
      - op: add
        path: /spec/template/spec/containers/0/args/0
        value: --watch-label-selector=!sharding.fluxcd.io/key
EOF

kubectl kustomize -o $DEPLOY_FILE

kubectl apply -f $GOTK_FILE
kubectl apply -f $DEPLOY_FILE

cd -

rm -rf $OUT_FOLDER
```

## Reference

- [Flux sharding][flux-shards]

[flux-shards]: <https://fluxcd.io/flux/installation/configuration/sharding/#bootstrap-with-sharding>