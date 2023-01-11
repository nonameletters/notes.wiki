**Create k8s cluster without kube-proxy**
`sudo kubeadm init --pod-network-cidr=10.217.0.0/16 --skip-phases=addon/kube-proxy --cri-socket="unix:///var/run/cri-dockerd.sock" | tee kube_inst.log`