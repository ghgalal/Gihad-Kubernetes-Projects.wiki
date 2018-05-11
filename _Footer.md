[Home](Home)

## Network
Make sure that /etc/systemd/system/kubelet.service.d/10-kubeadm.conf has this line
_ENVIRONMENT="KUBELET_CGROUP_ARGS=--cgroup-driver=cgroupfs"

This matches docker cgroup
_docker info | grep -i cgroup

## Connection Refused
> The connection to the server localhost:8080 was refused - did you specify the right host or port?

Make sure that you execute the step after kubeadm init, I had to do it two times for some reason
_mkdir -p $HOME/.kube_
_sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config_
_sudo chown $(id -u):$(id -g) $HOME/.kube/config_