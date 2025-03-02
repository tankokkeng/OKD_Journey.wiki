Welcome to the OKD_Journey wiki!

Ensure the Master Node is 48GB. U have to edit the ingnition config

***


Adding vCenter Certificate to Helper Node
https://www.redhat.com/en/blog/installing-openshift-on-vmware-and-deploying-a-sample-application-part-1

* > sudo cp certs/lin/* /etc/pki/ca-trust/source/anchors
* > sudo update-ca-trust extract


***


### Download Installer

* tar xvf openshift-client-linux-4.15.0-0.okd-2024-03-10-010116.tar.gz
* mv oc kubectl /usr/local/bin/


* tar xvf openshift-install-linux-4.15.0-0.okd-2024-03-10-010116.tar.gz
* mv openshift-install /usr/local/bin/

* sudo chmod +x /usr/local/bin/oc
* sudo chmod +x /usr/local/bin/kubectl

***


### KeyGen
* https://docs.okd.io/4.15/installing/installing_vsphere/ipi/ipi-vsphere-preparing-to-install.html

### Installation
* openshift-install create install-config
* openshift-install create cluster
* openshift-install wait-for bootstrap-complete
* openshift-install create install-config
* openshift-install destroy cluster
* cp install-config.yaml.bak install-config.yaml
* openshift-install create manifests
* openshift-install create ignition-configs
* openshift-install create cluster
* openshift-install create cluster --log-level debug

edit ignition yaml
* > #master
* > memoryMiB: 40960
* > #bootstrap
* > macAddr: "00:50:56:8f:e8:1d"
* > #master
* > macAddr: "00:50:56:8f:e7:fd"

***


cat .clusterapi_output/envtest.kubeconfig

rm -rf cat .clusterapi_output/envtest.kubeconfig


test HA proxy config
sudo haproxy -c -f /etc/haproxy/haproxy.cfg


./openshift-install destroy cluster
./





https://docs.okd.io/latest/installing/installing_bare_metal/upi/installing-bare-metal-network-customizations.html#installation-dns-user-infra_installing-bare-metal-network-customizations

ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa -N ""

cat ~/.ssh/id_rsa.pub


sshKey: |
  ssh-rsa AAAAB3... your-public-key ... user@hostname

### Useful Read
* https://console.redhat.com/openshift/install/pull-secret
* https://www.linuxsysadmins.com/okd-cluster-openshift-installation/
* https://www.linuxsysadmins.com/single-node-okd-openshift-cluster/
* https://www.youtube.com/watch?v=d03xg2PKOPg