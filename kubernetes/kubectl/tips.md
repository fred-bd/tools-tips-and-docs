```sh

# Getting all resources defined in a namespace
kubectl get Namespace,CustomResourceDefinition,ClusterRole,ClusterRoleBinding,ServiceAccount,NetworkPolicy,ResourceQuota \
-l app.kubernetes.io/part-of=flux -o yaml \
-n flux-system > flux-system.yaml
```

```sh
# yq tips
yq '.items[] |= del(.metadata["creationTimestamp","resourceVersion","uid","annotations"],.spec,.status)'
```

```sh
# discover k8s audience
# in a pod
cat /var/run/secrets/kubernetes.io/serviceaccount/token | cut -d '.' -f2 | base64 -d
```

```sh
# Making custom queries
kubectl get gitepo -o custom-columns=NAME:.metadata.name,URL:.spec.url,REVISION:.status.artifact.revision

kubectl get hr -n flux-system -o 'custom-columns=NAME:.metadata.name,STATUS:.status.conditions[?(@.type=="Ready")].status'

kubectl get pods <pod-name> -n <namespace> -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}'

kubectl get gitrepo -o go-template='{{range .items}}|{{.metadata.name}}|{{.spec.url}}|{{.status.artifact.revision}}|{{printf "\n"}}{{end}}'

kubectl -n podinfo1 set image deployment/podinfo podinfo=artifacts/stefanprodan/podinfo:6.9.0


for es in $(k get es -A -o go-template='{{range .items}}{{.metadata.namespace}}:{{.metadata.name}}{{printf "\n"}}{{end}}')
do
  ns=$(echo $es | cut -d ':' -f1)
  n=$(echo $es | cut -d ':' -f2)
  kubectl annotate es $n -n $ns force-sync=$(date +%s) --overwrite
done

  kubectl annotate clustersecretstore az-kv-secret-store   force-sync=$(date +%s) --overwrite

for es in $(k get es -A -o name)
do
  kubectl annotate $es -n test force-sync=$(date +%s) --overwrite
done

kubectl annotate secretstore/test force-sync=$(date +%s) --overwrite

# Patching by labelSelector
k get ns -lbilling_code=Tools -o json | \
k patch --type=json -p='[{"op": "remove", "path": "/metadata/labels/billing_code"}]' -f -

k get deploy \
-lapp.kubernetes.io/part-of=flux,app.kubernetes.io/component!=notification-controller \
-n flux-system -o json | \
k patch --type=json -p='[{"op": "add", "path": "/spec/template/spec/containers/0/args/-", "value":"--concurrent=10" }]' -f - 

k get deploy \
-lapp.kubernetes.io/part-of=flux,app.kubernetes.io/component!=notification-controller \
-n flux-system -o json | \
k patch --type=json -p='[{"op": "add", "path": "/spec/template/spec/containers/0/args/-", "value":"--concurrent=10" }, {"op": "add", "path": "/spec/template/spec/containers/0/args/-","value":"--requeue-dependency=5s"}]' -f - 

for deploy in $(k get deploy \
-l 'app.kubernetes.io/part-of=flux,app.kubernetes.io/component notin (notification-controller,image-reflector-controller,image-automation-controller)' \
-n flux-system -o name)
do 
  k patch $deploy --type=json -p='[{"op":"add","path": "/spec/template/spec/containers/0/args/-","value":"--concurrent=10"},{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--requeue-dependency=5s"}]' -n flux-system
done


k get deploy \
-lapp.kubernetes.io/part-of=flux,app.kubernetes.io/component!=notification-controller \
-n flux-system -o json > deploy.json


for n in $(k get ns -l istio.io/dataplane-mode=ambient -o name); do
  echo "patching: $n"
  k patch $n --type='json' -p='[{"op": "remove", "path": "/metadata/labels/istio.io~1dataplane-mode"}]'
done


k get ns -listio.io~1dataplane-mode=ambient -o name | \
k patch --type=json -p='[{"op": "remove", "path": "/metadata/labels/istio.io~1dataplane-mode"}]' -f -

k port-forward --address 0.0.0.0 svc/podinfo -n podinfo 9898:9898


k patch svc nginx-ingress-ingress-nginx-controller -n nginx-ingress --type=json -p='[{"op":"replace","path":"/spec/type","value":"LoadBalancer"}]'


kubectl auth can-i list gateways --as=system:serviceaccount:my-system:external-dns

kubectl annotate clusterissuer/manual-vault-issuer force-sync=$(date +%s) --overwrite

# Getting all po's images names and tags
kubectl get po -A -o jsonpath='{.items[*].spec.containers[*].image}' | tr -s ' ' '\n' && echo
kubectl get po -n olo-redesign-perf2 -o jsonpath='{.items[*].spec.containers[*].image}' | tr -s ' ' '\n' > images.txt


k get po -n flagger-system -o jsonpath='{.items[*].spec.containers[*].image}' | tr -s ' ' '\n' > images.txt
echo >> images.txt
k get po -n flagger-lt -o jsonpath='{.items[*].spec.containers[*].image}' | tr -s ' ' '\n' >> images.txt

k get deploy -o custom-columns=NAME:.metadata.name,NS:.metadata.namespace --no-headers -A

k get deploy -A -o go-template='{{range .items}}{{.metadata.name}}:{{.metadata.namespace}}{{printf "\n"}}{{end}}'
```

```sh
#!/bin/bash

deploys=$(kubectl get deploy \
-A \
-o go-template='{{range .items}}{{.metadata.name}}:{{.metadata.namespace}}{{printf "\n"}}{{end}}'
)

for d in $deploys
do
  echo "restarting $d"
  dep=$(echo $d | cut -d ':' -f1)
  ns=$(echo $d | cut -d ':' -f2)

  kubectl rollout restart -n $ns deploy/$dep
done
```

```sh
# Node taints
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{.spec.taints}{"\n\n"}{end}'
```