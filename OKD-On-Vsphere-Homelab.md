## # DNS
API VIP - 192.168.1.61
Ingress VIP - 192.168.1.62

## Bastion Host
* 192.168.1.232
* /tmp/okd-4.19

OKD Create/Destroy Cluster
* ./openshift-install destroy cluster
* ./openshift-install create cluster

* openshift-install wait-for bootstrap-complete
* openshift-install destroy bootstrap
* oc get nodes

