## 1. Download the code

 ```
 git clone https://github.com/diegodelemos/cap-reuse.git
 git checkout tags/v0.1.0 -b local-test
 ```
## 2. Create the Kubernetes resources
  - ReplicationControllers:

    `kubectl create -f kubernetes/rcs/`
  - Services:

    `kubectl create -f kubernetes/services/`
  - Namespaces:

    `kubectl create -f kubernetes/namespaces/`
  - Create a ResourceQuota per namespace:

    `kubectl create -f kubernetes/resourcequotas/default-rq.yaml --namespace=alice`

## 3. Get the API ip address and port

 ```
 $ kubectl describe services web-service | grep NodePort
 NodePort:		http	32313/TCP
 $ kubectl describe node minikube | grep Addresses
 Addresses:		192.168.99.100,192.168.99.100
 ```
So this web server container can be accesses through `192.168.99.100:32313`

## 4. Launch jobs against the API

  First of all open a terminal and run:

  `watch kubectl get jobs --all-namespaces`

  Then, in other terminal enter the `tests` directory and call cli.py (requires `click` and `requests` packages) with the  following parameters:

  `python cli.py --url 192.168.99.100:32313 -d diegodelemos/capreuse_fibonacci -e alice -f fib_file -n 1`
  
  Once you run the command you should start seeing that Kubernetes has launched some jobs (It is never going to be more than 4 at a time since we have quotas per experiment)

  ```
Every 2.0s: kubectl get jobs --all-namespaces                 Fri Oct 28 13:53:26 2016

NAMESPACE   NAME                                     DESIRED   SUCCESSFUL   AGE
alice       36b9c0d4-7557-4b9d-b605-e798fdab8d2f-0   1         1            3m
alice       36b9c0d4-7557-4b9d-b605-e798fdab8d2f-1   1         1            3m
alice       36b9c0d4-7557-4b9d-b605-e798fdab8d2f-2   1         1            3m
alice       36b9c0d4-7557-4b9d-b605-e798fdab8d2f-3   1         1            3m
alice       36b9c0d4-7557-4b9d-b605-e798fdab8d2f-4   1         1            3m
alice       3f762fd2-1e46-450e-8ef5-7f98c8ea44fb-0   1         1            22s
alice       3f762fd2-1e46-450e-8ef5-7f98c8ea44fb-1   1         1            22s
alice       3f762fd2-1e46-450e-8ef5-7f98c8ea44fb-2   1         1            21s
alice       3f762fd2-1e46-450e-8ef5-7f98c8ea44fb-3   1         0            21s
alice       3f762fd2-1e46-450e-8ef5-7f98c8ea44fb-4   1         0            21s
  ```
  For checking the results you can connect through `ssh` to the minikube node which is hosting all the nodes:

  ```
  $ minikube ssh
  ~ cd data
  ~ ls -lR
  ```
  An example could be:
  - `/alice/alice-worker-jy120/3f762fd2-1e46-450e-8ef5-7f98c8ea44fb/2/input.dat`
  - `/alice/alice-worker-jy120/3f762fd2-1e46-450e-8ef5-7f98c8ea44fb/2/output.dat`
  - `/alice/alice-worker-jy120/3f762fd2-1e46-450e-8ef5-7f98c8ea44fb/workflow_result.dat`

  Where you can have a look on the input and output data for the step 3 of the workflow 3f762fd2-1e46-450e-8ef5-7f98c8ea44fb and the overall result of the workflow (file which just contains if every step has been successfully run and if not, which steps have failed)
  ```
  Job 3f762fd2-1e46-450e-8ef5-7f98c8ea44fb-0 ---> succeeded: False
  Job 3f762fd2-1e46-450e-8ef5-7f98c8ea44fb-1 ---> succeeded: False
  Job 3f762fd2-1e46-450e-8ef5-7f98c8ea44fb-2 ---> succeeded: True
  Job 3f762fd2-1e46-450e-8ef5-7f98c8ea44fb-3 ---> succeeded: True
  Job 3f762fd2-1e46-450e-8ef5-7f98c8ea44fb-4 ---> succeeded: False
  ```

## 5. Accessing web interfaces for Kubernetes and flower.
  - Open Kubernetes dashboard: `minikube dashboard`
  - Open flower web ui:

    1. Get minikube node ip address and flower service port:

       `kubectl describe node minikube | grep Addresses`

       `kubectl describe service flower-service | grep NodePort`

    2. Open http://\<minikube-node-ip>:\<flower-port>

