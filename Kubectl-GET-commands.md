**version commands -**

kubectl version<br>
kubectl version --client<br>
kubectl cluster-info<br>

**pods, nodes, deploy, replicaset commands** - 

kubectl get pods<br>
kubectl get po<br>
kubectl get po -A<br>

kubectl get nodes<br>
kubectl get no<br>
kubectl get no -A<br>

kubectl get service<br>
kubectl get svc<br>

kubectl get deployment<br>
kubectl get deploy<br>

kubectl get replicationcontroller (deprecated)<br>
kubectl get replicaset<br>
kubectl get rs<br>

**namespaces** -

kubectl get namespaces<br>
kubectl get pods --namespace=[namespace_name]<br>
kubectl get service -n=[namespace_name]<br>
kubectl get pods --all-namespaces or -A<br>

**describe & explain** -

kubectl describe pod [pod-name]<br>
kubectl describe replicaset [replicaset-name]<br>

kubectl explain replicaset<br>

**create definition yaml file** - 

kubectl get pod [pod-name] -o yaml > pod-definition.yaml<br>

**change kubectl output format** - 

kubectl command's output is in plain text by default which can be changed.<br>
**pseudo command** - kubectl [command] [type] [name] -o [output-format]<br>

ex.<br>
kubectl get pod [pod-name] **-o json** (converts plaintext to json)<br>
kubectl get pod [pod-name] **-o name** (prints only the name of the resource)<br>
kubectl get pod [pod-name] **-o wide** (output in plaintext with additional information)<br>
kubectl get pod [pod-name] **-o yaml** (converts plaintext to yaml)<br>



