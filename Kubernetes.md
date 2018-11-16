
### Configmaps

The ConfigMap’s data field contains the configuration data. As shown in the example below, this can be simple – like individual properties defined using --from-literal – or complex – like configuration files or JSON blobs defined using --from-file.

```
kind: ConfigMap
apiVersion: v1
metadata:
  creationTimestamp: 2016-02-18T19:14:38Z
  name: example-config
  namespace: default
data:
  # example of a simple property defined using --from-literal
  example.property.1: hello
  example.property.2: world
  # example of a complex property defined using --from-file
  <filename_with_extension>: |-
    property.1=value-1
    property.2=value-2
    property.3=value-3
```
https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/


### Deployment Files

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