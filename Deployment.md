# Deployment Files

## Defining Environment Variables for your Pod
If you want to set values from your ConfigMap directly as env vars inside your pod use the following format

```
env:
  - name: MY_ENV_VAR
    valueFrom:
      configMapKeyRef:
        name: <your-configmap-name>
        key: <key-of-your-value>
```

### Viewing env vars in pod
To see what variables are available in your Pod and confirm they have been specified correctly, use:

```
# Get the name of the pod you want to access
$ kubectl get pods  # locate your pod and copy its <pod_name>

# Open a shell into the Pod
$ kubectl exec <pod_name> /bin/bash -it

# Once in the pod, at command line use:
`printenv`
```

### Sample `deployment.yaml` files
```
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  labels:
    app: foo
  name: foo-web
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
  template:
    metadata:
      labels:
        app: foo
        tier: backend
    spec:
      containers:
      - env:
        - name: LOG_LEVEL
          value: info
        - name: REDIS_URI
          valueFrom:
            secretKeyRef:
              key: uri
              name: redis
        image: gcr.io/my-project/foo-service:3adfa3e
        name: foo-web
        ports:
        - containerPort: 3001
          protocol: TCP
        readinessProbe:
          failureThreshold: 3
          httpGet:
            path: /healthz
            port: 3001
            scheme: HTTP
          initialDelaySeconds: 5
          periodSeconds: 10
          successThreshold: 1
          timeoutSeconds: 1
        livenessProbe:
          failureThreshold: 3
          httpGet:
            path: /healthz
            port: 3001
            scheme: HTTP
          initialDelaySeconds: 5
          periodSeconds: 10
          successThreshold: 1
          timeoutSeconds: 1
        resources:
          requests:
            cpu: 100m
            memory: 256Mi
```
https://github.com/RisingStack/kubernetes-nodejs-example/blob/master/kubernetes/deployment.yaml


```
Simply create a ConfigMap like this:

apiVersion: v1
kind: ConfigMap
metadata:
  name: test-pd-plus-cfgmap
data:
  file-from-cfgmap: file data
And then create a pod like this:

apiVersion: v1
kind: Pod
metadata:
  name: test-pd-plus-cfgmap
spec:
  containers:
  - image: ubuntu
    name: bash
    stdin: true
    stdinOnce: true
    tty: true
    volumeMounts:
    - mountPath: /mnt
      name: pd
    - mountPath: /mnt/file-from-cfgmap
      name: cfgmap
      subPath: file-from-cfgmap
  volumes:
  - name: pd
    gcePersistentDisk:
      pdName: testdisk
  - name: cfgmap
    configMap:
      name: test-pd-plus-cfgmap
```
https://stackoverflow.com/questions/33415913/whats-the-best-way-to-share-mount-one-file-into-a-pod

https://github.com/IBM/deploy-react-kubernetes/blob/master/deployment.yaml