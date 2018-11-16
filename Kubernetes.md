## Kubernetes Concepts
Kubernetes has a client/server architecture. Kubernetes server runs on your cluster (a group of hosts) on which you will deploy your application. And you typically interact with the cluster using a client, such as the kubectl CLI.

### Pods
A pod is the basic unit that Kubernetes deals with, a group of containers. If there are two or more containers that always need to work together, and should be on the same machine, make them a pod. A pod is a useful abstraction and there was even a proposal to make them a first class docker object.

### Node
A node is a physical or virtual machine, running Kubernetes, onto which pods can be scheduled.

### Label
A label is a key/value pair that is used to identify a resource. You could label all your pods serving production traffic with “role=production”, for example.

### Selector
Selections let you search/filter resources by labels. Following on from the previous example, to get all production pods your selector would be “role=production”.

### Service
A service defines a set of pods (typically selected by a “selector”) and a means by which to access them, such as single stable IP address and corresponding DNS name.
https://www.sitepoint.com/kubernetes-deploy-node-js-docker-app/


### Port Forwarding

```
kubectl port-forward <pod name> <local machine port>:<pod container port>
```
https://www.assistanz.com/steps-to-create-port-forwarding-in-kubernetes/
