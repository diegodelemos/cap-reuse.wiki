1. Download the code
```
git clone https://github.com/diegodelemos/cap-reuse.git
git checkout tags/v0.1.0 -b local-test
```
2. Create the Kubernetes resources defined by the configuration files under kubernetes/
  - ReplicationControllers:

    `kubectl create -f kubernetes/rcs/`
  - Services:

    `kubectl create -f kubernetes/services/`
  - Namespaces:

    `kubectl create -f kubernetes/namespaces/`
  - Create a Resource quota per namespace:

    `kubectl create -f kubernetes/resourcequotas/default-rq.yaml --namespace=alice`
   