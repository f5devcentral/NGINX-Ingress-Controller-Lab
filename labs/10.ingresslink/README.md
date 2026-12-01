# Using an F5 BIG-IP system as the external load balancer for NGINX Ingress Controller

The `IngressLink` object integrates NGINX Ingress Controller with [F5 BIG-IP Container Ingress Services](https://clouddocs.f5.com/containers/latest/)
to configure an [F5 BIG-IP system as the external load balancer for NGINX Ingress Controller](https://docs.nginx.com/nginx-ingress-controller/integrations/f5-ingresslink/)

In this lab, the [F5 IPAM Controller](https://clouddocs.f5.com/containers/latest/userguide/ipam/) allocates the address that BIG-IP listens on,
and an iRule preserves the original client address by forwarding it to NGINX using the PROXY protocol

Prerequisites:

* A Kubernetes cluster
* An F5 BIG-IP system running version 17.1.0.3 or later, and the `admin` account on it
* Network access from the cluster to the BIG-IP system, and from BIG-IP to the cluster node addresses
* Python 3.14 or later

## Architecture and Traffic Flow

The following diagram illustrates the architecture and traffic flow for this lab:

![Traffic Flow](10-ingresslink.svg)

`cd` into the lab directory
```code
cd ~/NGINX-Ingress-Controller-Lab/labs/10.ingresslink
```

## Deploy the test storage provider

```bash
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/master/deploy/local-path-storage.yaml
```

```bash
kubectl get pods -n local-path-storage
```

Output should be similar to
```bash
NAME                                      READY   STATUS    RESTARTS   AGE
local-path-provisioner-79b7b99b5d-w69vk   1/1     Running   0          24s
```

Set the `storageclass` as default
```bash
kubectl patch storageclass local-path -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

Check the storage class
```bash
kubectl get storageclass
```

Output should be similar to
```bash
NAME                   PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
local-path (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  17m
```

## Set BIG-IP configuration variables

```bash
export BIGIP_ADDRESS="<BIGIP_MGMT_ADDRESS:443>"
export BIGIP_USERNAME="admin"
export BIGIP_PASSWORD="<BIGIP_ADMIN_PASSWORD>"
```

For example
```bash
# Example
export BIGIP_ADDRESS="bigip1.nginx.lab:443"
export BIGIP_USERNAME="admin"
export BIGIP_PASSWORD="myPassword"
```

Get the BIG-IP `self ip` address and subnet
```bash
curl -sku "$BIGIP_USERNAME:$BIGIP_PASSWORD" "https://$BIGIP_ADDRESS/mgmt/tm/net/self" \
  | python3 -c 'import sys,json;[print(x["name"],x["address"]) for x in json.load(sys.stdin)["items"]]'
```

The output reports each self-IP with its prefix length
```bash
selfip_traffic 192.168.2.69/24
```

A self-IP of `192.168.2.69/24` means the allocated address must fall within `192.168.2.1` to `192.168.2.254`. Set `IPAM_ADDRESS_RANGE` to a free range inside that subnet
```bash
export IPAM_ADDRESS_RANGE="<BIGIP_LTM_VS_ADDRESS RANGE>"
```

For example
```bash
# Example
export IPAM_ADDRESS_RANGE="192.168.2.180-192.168.2.185"
```

## Install AS3 on BIG-IP

F5 Container Ingress Services configures BIG-IP by posting AS3 declarations, so AS3 must be installed before anything else
Follow Downloading and installing the BIG-IP AS3 package in the [F5 documentation](https://clouddocs.f5.com/products/extensions/f5-appsvcs-extension/latest/userguide/installation.html), then return here

## Create BIG-IP partition

Create the `k8s` user partition F5 Container Ingress Services owns on the F5 BIG-IP system
```bash
curl -sku "$BIGIP_USERNAME:$BIGIP_PASSWORD" -X POST "https://$BIGIP_ADDRESS/mgmt/tm/auth/partition" \
  -H "Content-Type: application/json" -d '{"name":"k8s"}'
```

Output should be similar to
```bash
{
    "name": "k8s",
    "fullPath": "k8s",
    "defaultRouteDomain": 0
}
```

## Create Proxy protocol iRule

Create the F5 BIG-IP iRule that takes care of adding the PROXY protocol header. This carries the original client address, so NGINX can report it instead of the BIG-IP self-IP address
```bash
curl -sku "$BIGIP_USERNAME:$BIGIP_PASSWORD" -X POST "https://$BIGIP_ADDRESS/mgmt/tm/ltm/rule" \
  -H "Content-Type: application/json" -d '{
    "name": "Proxy_Protocol_iRule",
    "apiAnonymous": "when SERVER_CONNECTED {\n  TCP::respond \"PROXY TCP[IP::version] [IP::client_addr] [clientside {IP::local_addr}] [TCP::client_port] [clientside {TCP::local_port}]\\r\\n\"\n}"
  }'
```

Output should be similar to
```bash
{
    "name": "Proxy_Protocol_iRule",
    "fullPath": "/Common/Proxy_Protocol_iRule",
    "apiAnonymous": "when SERVER_CONNECTED { ... }"
}
```

## Deploy F5 IPAM Controller

Deploy the `ipams.fic.f5.com` custom resource
```bash
kubectl apply -f 0.cis.yaml
```

Deploy the F5 IPAM Controller using the Helm chart
```bash
helm repo add f5-ipam-stable https://f5networks.github.io/f5-ipam-controller/helm-charts/stable --force-update
helm repo update

helm install f5-ipam-controller f5-ipam-stable/f5-ipam-controller \
  --namespace kube-system \
  --set image.version=0.1.13 \
  --set namespace=kube-system \
  --set rbac.create=true \
  --set serviceAccount.create=true \
  --set args.log_level=DEBUG \
  --set pvc.create=true \
  --set pvc.storage=100Mi \
  --set pvc.storageClassName=local-path \
  --set-string 'args.ip_range=\{"production":"'"$IPAM_ADDRESS_RANGE"'"\}' \
  --wait
```

Check the F5 IPAM Controller pod status
```bash
kubectl get pods -n kube-system | grep ipam
```

Pod should be in the `Running` state
```bash
f5-ipam-controller-5f6b96644d-mzkg7        1/1     Running   0              12d
```

Check the F5 IPAM Controller logs
```bash
kubectl logs -l app=f5-ipam-controller -n kube-system
```

Output should be similar to
```bash
2026/12/01 13:04:21 [DEBUG] [STORE] [ipaddress status ipam_label reference]
2026/12/01 13:04:21 [DEBUG] [STORE] 10.1.1.9 1 production 6fb67155-aa2c-40
2026/12/01 13:04:21 [DEBUG] [PROV] Provider Initialised
2026/12/01 13:04:21 [INFO] [CORE] Controller started
2026/12/01 13:04:21 [INFO] Starting IPAMClient Informer
I1201 13:04:21.320593       1 shared_informer.go:240] Waiting for caches to sync for F5 IPAMClient Controller
I1201 13:04:21.421708       1 shared_informer.go:247] Caches are synced for F5 IPAMClient Controller 
2026/12/01 13:04:21 [DEBUG] K8S Orchestrator Started
2026/12/01 13:04:21 [DEBUG] Starting Custom Resource Worker
2026/12/01 13:04:21 [DEBUG] Starting Response Worker
```


## Deploy F5 BIG-IP Container Ingress Services

Deploy F5 BIG-IP Container Ingress Services using the Helm chart
```bash
helm repo add f5-stable https://f5networks.github.io/charts/stable
helm repo update

helm install f5-cis f5-stable/f5-bigip-ctlr -n kube-system \
  --set bigip_secret.create=true \
  --set bigip_secret.username="$BIGIP_USERNAME" \
  --set bigip_secret.password="$BIGIP_PASSWORD" \
  --set rbac.create=true \
  --set serviceAccount.create=true \
  --set namespace=kube-system \
  --set args.bigip_url="$BIGIP_ADDRESS" \
  --set args.bigip_partition=k8s \
  --set args.pool_member_type=nodeport \
  --set args.custom_resource_mode=true \
  --set args.insecure=true \
  --set args.log_level=DEBUG \
  --set args.log-as3-response=true \
  --set args.ipam=true
```

Check the F5 BIG-IP Container Ingress Services pod status
```bash
kubectl get pods -n kube-system|grep cis
```

Pod should be in the `Running` state
```bash
f5-cis-f5-bigip-ctlr-545f7cbbd4-nrlcl      1/1     Running   0              12d
```

Check F5 BIG-IP Container Ingress Services pod logs
```bash
kubectl logs -n kube-system deploy/f5-cis-f5-bigip-ctlr | grep "authn/login"
```

When the pod starts it authenticates against the F5 BIG-IP system: a successful login is logged as a `200` response
```bash
2026/12/01 13:11:22 [DEBUG] [2026-12-01 13:11:22,979 urllib3.connectionpool DEBUG] https://10.1.1.9:8443 "POST /mgmt/shared/authn/login HTTP/1.1" 200 719
2026/12/01 13:11:24 [DEBUG] [2026-12-01 13:11:24,194 urllib3.connectionpool DEBUG] https://10.1.1.9:8443 "POST /mgmt/shared/authn/login HTTP/1.1" 200 719
```

## Deploy NGINX Ingress Controller

Create NGINX Ingress Controller namespace

```bash
kubectl create namespace nginx-ingress
```

Create Kubernetes secret to pull images from NGINX private registry
```bash
kubectl create secret docker-registry regcred --docker-server=private-registry.nginx.com --docker-username=`cat <nginx-one-eval.jwt>` --docker-password=none -n nginx-ingress
```

Create Kubernetes secret holding the NGINX Plus license
```bash
kubectl create secret generic license-token --from-file=license.jwt=<nginx-one-eval.jwt> --type=nginx.com/license -n nginx-ingress
```

Apply NGINX Ingress Controller custom resources (make sure the URI below references the latest available `5.x` NGINX Ingress Controller version)
```bash
kubectl apply -f https://raw.githubusercontent.com/nginx/kubernetes-ingress/v5.8.1/deploy/crds.yaml
```

Add the official NGINX Helm repository
```bash
helm repo add nginx-stable https://helm.nginx.com/stable
helm repo update
```

Install NGINX Ingress Controller
```bash
helm install nic nginx-stable/nginx-ingress \
  --version 2.9.1 \
  --skip-crds \
  --set controller.image.repository="private-registry.nginx.com/nginx-ic/nginx-plus-ingress" \
  --set controller.image.tag="5.8.1" \
  --set controller.nginxplus=true \
  --set controller.service.type=NodePort \
  --set-string controller.config.entries.proxy-protocol="True" \
  --set controller.config.entries.real-ip-header="proxy_protocol" \
  --set controller.config.entries.set-real-ip-from="0.0.0.0/0" \
  --set controller.service.customPorts[0].name=readinessport \
  --set controller.service.customPorts[0].port=8081 \
  --set controller.service.customPorts[0].targetPort=8081 \
  --set controller.service.customPorts[0].protocol=TCP \
  --set controller.reportIngressStatus.enable=true \
  --set controller.reportIngressStatus.ingressLink="nginx-ingress" \
  --set controller.service.type=NodePort \
  --set controller.service.externalTrafficPolicy=Cluster \
  --set controller.service.extraLabels.app=ingresslink \
  --set controller.mgmt.licenseTokenSecretName=license-token \
  --set controller.serviceAccount.imagePullSecretName=regcred \
  -n nginx-ingress
```

Wait for the controller pod to become ready
```bash
kubectl wait --for=condition=Ready pods \
  --namespace nginx-ingress \
  --selector app.kubernetes.io/name=nginx-ingress \
  --timeout=180s
```

Check the pod status
```bash
kubectl get pods --namespace nginx-ingress
```

Output should be similar to
```bash
NAME                                            READY   STATUS    RESTARTS   AGE
nic-nginx-ingress-controller-665cc9dc6f-jcqzh   1/1     Running   0          2m49s
```

## Deploy the test application

Apply the application manifest
```bash
kubectl apply -f 1.cafe.yaml
```

Verify that all pods are in the `Running` state

```code
kubectl get all
```

Output should be similar to

```
NAME                          READY   STATUS    RESTARTS   AGE
pod/coffee-55d67c9bc7-f5nlt   1/1     Running   0          4s
pod/coffee-55d67c9bc7-jxnzd   1/1     Running   0          4s
pod/tea-68b4c45cdc-9nxx7      1/1     Running   0          4s
pod/tea-68b4c45cdc-jdzfr      1/1     Running   0          4s
pod/tea-68b4c45cdc-jk44s      1/1     Running   0          4s

NAME                 TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)   AGE
service/coffee-svc   ClusterIP   10.105.196.253   <none>        80/TCP    4s
service/kubernetes   ClusterIP   10.96.0.1        <none>        443/TCP   654d
service/tea-svc      ClusterIP   10.96.63.222     <none>        80/TCP    4s

NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/coffee   2/2     2            2           4s
deployment.apps/tea      3/3     3            3           4s

NAME                                DESIRED   CURRENT   READY   AGE
replicaset.apps/coffee-55d67c9bc7   2         2         2       4s
replicaset.apps/tea-68b4c45cdc      3         3         3       4s
```

Create TLS certificate and key to be used for TLS offload
```code
kubectl apply -f 2.cafe-secret.yaml
```

Publish `coffee` and `tea` through NGINX Ingress Controller using the `Ingress` resource
```code
kubectl apply -f 3.cafe-ingress.yaml
```

Check the newly created `Ingress` resource
```code
kubectl get ingress
```

Output should be similar to
```code
NAME           CLASS   HOSTS              ADDRESS   PORTS     AGE
cafe-ingress   nginx   cafe.example.com             80, 443   13s
```

Apply the `ingresslink` Service
```bash
kubectl apply -f 4.ingresslink-svc.yaml
```

Apply the `IngressLink` object: a resource definition defined between BIG-IP and NGINX Ingress Controller to publish the application through BIG-IP
```bash
kubectl apply -f 5.ingresslink.yaml
```

## F5 BIG-IP configuration check

The F5 BIG-IP system should show the LTM Virtual Server correctly configured in the `k8s` user partition

![BIG-IP](https://raw.githubusercontent.com/f5devcentral/NGINX-Ingress-Controller-Lab/refs/heads/main/labs/10.ingresslink/bigip.png)


## Application access test

Retrieve the F5 BIG-IP LTM Virtual Server IP address
```bash
VS_ADDRESS=`kubectl get ingresslink nginx-ingress -n nginx-ingress -o jsonpath='{.status.vsAddress}'`
```

Send a test request to the F5 BIG-IP LTM Virtual Server
```bash
curl -k --resolve cafe.example.com:443:$VS_ADDRESS https://cafe.example.com:443/coffee
```

Output should be similar to
```bash
Server address: 192.168.36.67:8080
Server name: coffee-55d67c9bc7-vzfp8
Date: 01/Dec/2026:13:19:57 +0000
URI: /coffee
Request ID: e14d50fbfe981251a202c630ad860a3d
```

Send another request:
```bash
curl -k --resolve cafe.example.com:443:$VS_ADDRESS https://cafe.example.com:443/tea
```

Output should be similar to
```
Server address: 192.168.36.66:8080
Server name: tea-68b4c45cdc-qqt54
Date: 01/Dec/2026:13:20:02 +0000
URI: /tea
Request ID: 559dffe8a4b2ee1a4b781aa8173a60e5
```

## Delete the lab

```bash
kubectl delete -f 5.ingresslink.yaml
kubectl delete -f 4.ingresslink-svc.yaml
kubectl delete -f 3.cafe-ingress.yaml
kubectl delete -f 2.cafe-secret.yaml
kubectl delete -f 1.cafe.yaml

helm uninstall nic -n nginx-ingress
kubectl delete -f https://raw.githubusercontent.com/nginx/kubernetes-ingress/v5.8.1/deploy/crds.yaml
kubectl delete ns nginx-ingress

helm uninstall f5-cis -n kube-system
kubectl delete -f https://raw.githubusercontent.com/F5Networks/k8s-bigip-ctlr/v2.20.4/docs/config_examples/customResourceDefinitions/customresourcedefinitions.yml
helm uninstall f5-ipam-controller -n kube-system
kubectl delete -f 0.cis.yaml

kubectl delete -f https://raw.githubusercontent.com/rancher/local-path-provisioner/master/deploy/local-path-storage.yaml
```
