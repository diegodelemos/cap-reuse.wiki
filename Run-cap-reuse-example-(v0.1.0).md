1. Download the code

 ```
 git clone https://github.com/diegodelemos/cap-reuse.git
 git checkout tags/v0.1.0 -b local-test
 ```
2. Create the Kubernetes resources (defined by the configuration files under kubernetes directory)
  - ReplicationControllers:

    `kubectl create -f kubernetes/rcs/`
  - Services:

    `kubectl create -f kubernetes/services/`
  - Namespaces:

    `kubectl create -f kubernetes/namespaces/`
  - Create a ResourceQuota per namespace:

    `kubectl create -f kubernetes/resourcequotas/default-rq.yaml --namespace=alice`

3. Get the API ip address and port

 ```
 $ kubectl describe services web-service | grep NodePort
 NodePort:		http	32313/TCP
 $ kubectl describe node minikube | grep Addresses
 Addresses:		192.168.99.100,192.168.99.100
 ```
So this web server container can be accesses through `192.168.99.100:32313`

4. Launch jobs against the API

  First of all open a terminal and run:

  `watch kubectl get jobs --all-namespaces`

  Then, in other terminal enter the `tests` directory and call cli.py (requires `click` and `requests` packages) with the  following parameters:

  `python cli.py --url 192.168.99.100:32313 -d diegodelemos/cap-reuse_fibonacci -e alice -f fib_file -n 1`

  ```
Every 2.0s: kubectl get jobs --all-namespaces           Fri Oct 28 13:33:10 2016

NAMESPACE   NAME                                     DESIRED   SUCCESSFUL   AGE
alice       cc40a63d-7ef1-40cc-a917-5fb856f7a073-0   1         0            39s
alice       cc40a63d-7ef1-40cc-a917-5fb856f7a073-1   1         0            39s
alice       cc40a63d-7ef1-40cc-a917-5fb856f7a073-2   1         0            39s
alice       cc40a63d-7ef1-40cc-a917-5fb856f7a073-3   1         0            39s
alice       cc40a63d-7ef1-40cc-a917-5fb856f7a073-4   1         0            39s
  ```