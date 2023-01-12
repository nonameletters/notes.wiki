**Add role to existing node:**  
`kubectl label node [NODE_NAME] node-role.kubernetes.io/[ROLE]=[KEY]`
> NODE_NAME = Name of the node you want set up ROLE  
> ROLE = worker/control-plane  
> KEY = any string for example 'worker'  
#
**Create k8s cluster without kube-proxy:**  
`sudo kubeadm init --pod-network-cidr=10.217.0.0/16 --skip-phases=addon/kube-proxy --cri-socket="unix:///var/run/cri-dockerd.sock" | tee kube_inst.log`

**Helm cilium config params**  
[https://github.com/cilium/cilium/blob/master/install/kubernetes/cilium/values.yaml](https://github.com/cilium/cilium/blob/master/install/kubernetes/cilium/values.yaml)

