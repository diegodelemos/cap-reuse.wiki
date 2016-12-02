## 1. Create a Kubernetes cluster
Run OpenStack magnum docker client:
```
$ docker login gitlab-registry.cern.ch
$ sudo docker run -it gitlab-registry.cern.ch/cloud/ciadm /bin/bash
```
Once this is done, follow the [Cloud Docs](http://clouddocs.web.cern.ch/clouddocs/containers/quickstart.html#create-a-cluster) to create a Kubernetes cluster.
## 2. Download the code
Get git repo
 ```
 git clone https://github.com/diegodelemos/cap-reuse.git
 git checkout tags/v0.4.0 -b temp
 ```
And change Kubernetes service account token in step-broker node
```
$ kubectl get secrets
NAME                  TYPE                                  DATA      AGE
default-token-XXXXX   kubernetes.io/service-account-token   3         13d
$ sed 's/default-token-02p0z/default-token-XXXXX/' -i kubernetes/deployments/cap-system/step-broker-rc.yaml
``` 

## 3. Create the Kubernetes resources using manifest files
  - Cap system instances:

    `kubectl create -f kubernetes/deployments/cap-system`
  - Yadage workers (currently only one):

    `kubectl create -f kubernetes/deployments/yadage-workers/`
  - Fibonacci worker (Since Yadage workers are not launching jobs yet, add a fibonacci worker to see how it works).

    `kubectl create -f kubernetes/deployments/fibonacci-workers/alice-worker-rc.yaml`
  - Services:

    `kubectl create -f kubernetes/services/`

  - Secrets:

    `kubectl create -f kubernetes/secrets/`

## 4. Get the Workflow Controller (web node) ip address and port

 ```
 $ kubectl describe services web-service | grep NodePort
 NodePort:		http	32313/TCP
 $ kubectl get pods | grep web | cut -d" " -f 1 | xargs kubectl describe pod | grep 'Node:'
 Node:		192.168.99.100,192.168.99.100
 ```
So this web server container can be accesses through `192.168.99.100:32313`
```
sed 's/137.138.7.46:32331/192.168.99.100:32313/' -i tests/cli.py
```

## 5. Launch jobs against the API
### 5.1 Launch fibonacci workflows
  Enter the `tests` directory and call cli.py (requires `click` and `requests` packages) with the  following parameters (you can do this out of the OpenStack client it is just a call to the public API):

  `python cli.py fibonacci -f fib_file -e alice`
  
  Once you run the command you should start seeing that Kubernetes has launched some jobs.

  ```
kubectl get jobs --all-namespaces                      

NAMESPACE   NAME                                     DESIRED   SUCCESSFUL   AGE
default     bdfdbb1d-e832-46e3-9bf6-6e1ab8d57624-0   1         0            1m
default     bdfdbb1d-e832-46e3-9bf6-6e1ab8d57624-1   1         0            1m
default     bdfdbb1d-e832-46e3-9bf6-6e1ab8d57624-2   1         0            1m
default     bdfdbb1d-e832-46e3-9bf6-6e1ab8d57624-3   1         0            1m
default     bdfdbb1d-e832-46e3-9bf6-6e1ab8d57624-4   1         0            1m
  ```
  For checking the results you can connect to node the `storage-admin` node which is hosting all the nodes:

  ```
  $ kubectl exec -ti storage-admin bash
  ~ cd /mnt/ceph/alice
  ~ ls -lrt
  ```
  An example could be:
  - `/bdfdbb1d-e832-46e3-9bf6-6e1ab8d57624/0/input.dat`
  - `/bdfdbb1d-e832-46e3-9bf6-6e1ab8d57624/0/output.dat`

  Where you can have a look on the input and output data for the step 0 of the workflow bdfdbb1d-e832-46e3-9bf6-6e1ab8d57624.

### 5.2 Launch Yadage workflows
 
Enter the `tests` directory and call cli.py (requires `click` and `requests` packages) with the  following parameters (you can do this out of the OpenStack client it is just a call to the public API):

  `python cli.py yadage --experiment cms --toplevel some-text --workflow some-text --parameters '{"par1" : "val1"}'`

```
$ kubectl get pods | grep cms-yadage-worker | cut -d" " -f1 | xargs kubectl logs 
[2016-11-18 09:40:41,251: INFO/MainProcess] Received task: tasks.run_yadage_workflow[dddde31a-ce2f-46f8-b4dc-46a8a1e4f5f9]
[2016-11-18 09:40:41,256: WARNING/Worker-1] some-text
[2016-11-18 09:40:41,256: WARNING/Worker-1] some-text
[2016-11-18 09:40:41,256: WARNING/Worker-1] {"par1" : "val1"}
[2016-11-18 09:40:41,259: INFO/MainProcess] Task tasks.run_yadage_workflow[dddde31a-ce2f-46f8-b4dc-46a8a1e4f5f9] succeeded in 0.00235133804381s: None
```
This request has firstly passed through the web node executing [this](https://github.com/diegodelemos/cap-reuse/blob/development/web/app.py#L85-L103) and then received by the yadage-worker executing [this](https://github.com/diegodelemos/cap-reuse/blob/development/yadage-worker/tasks.py#L11-L14).