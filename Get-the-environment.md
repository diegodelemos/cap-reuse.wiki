# Install minikube
1. Check whether T-x/AMD-v virtualization is enabled in BIOS.
    - Linux
    `cat /proc/cpuinfo | grep 'vmx\|svm'`
    - OS X
    `sysctl -a | grep machdep.cpu.features | grep VMX`
2. Install latest `Virtualbox` version.
3. Install Kubernetes client.
```
# linux/amd64
curl -Lo kubectl http://storage.googleapis.com/kubernetes-release/release/v1.3.0/bin/linux/amd64/kubectl && chmod +x kubectl && sudo mv kubectl /usr/local/bin/
# OS X/amd64 
curl -Lo kubectl http://storage.googleapis.com/kubernetes-release/release/v1.3.0/bin/darwin/amd64/kubectl && chmod +x kubectl && sudo mv kubectl /usr/local/bin/
  ```
# Start minikube
Start the vm which is going to run the containers (playing the role of a cluster):

`minikube start`

Test if it is working:

```
$ kubectl get nodes
NAME       STATUS    AGE
minikube   Ready     28d
```
# Docker configuration (optional)
Minikube contains a built-in Docker daemon for running containers. Run the following command to use local built images. If your images are in a public registry you can avoid this step since Kubernetes is going to pull them.

`eval $(minikube docker-env)`