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
[[https://github.com/cilium/cilium/blob/master/Documentation/cmdref/cilium-agent.md]]([https://github.com/cilium/cilium/blob/master/Documentation/cmdref/cilium-agent.md])

**Connect node to existing cluster**  
On master node: `kubeadm token create --print-join-command`  
Output will be the command you need to run on the node we need to join  
Ex: `sudo kubeadm join 192.168.23.131:6443 --token 2iihgu.36mhj1s22qqocnb6 --discovery-token-ca-cert-hash sha256:e977bcfd6041a685846057fea79cefdcc1c17492db3cc44d0dec11c33128927d --cri-socket="unix:///var/run/cri-dockerd.sock"` 

**Cilium check drop**  
sudo kubectl -n kube-system exec cilium-tgwhm -- cilium monitor --type drop  

**Cilium service list**  
sudo kubectl  -n kube-system exec cilium-tgwhm -- cilium service list  
