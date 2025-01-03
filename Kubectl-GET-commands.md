get commands 

kubectl version<br>
kubectl version --client<br>
kubectl cluster-info<br>

kubectl get pods<br>
kubectl get nodes<br>

kubectl get service<br>
kubectl get svc<br>

kubectl get deployment<br>
kubectl get deploy<br>

kubectl get replicationcontroller (deprecated)<br>
kubectl get replicaset<br>
kubectl get rs<br>

kubectl describe pod [pod-name]<br>
kubectl describe replicaset [replicaset-name]<br>

kubectl explain replicaset<br>

kubectl get pod [pod-name] -o yaml > pod-definition.yaml<br>


kubectl command's output is in plain text by default which can be changed.<br>
**pseudo command** - kubectl [command] [type] [name] -o [output-format]<br>

ex.<br>
kubectl get pod [pod-name] **-o json** (converts plaintext to json)<br>
kubectl get pod [pod-name] **-o name** (prints only the name of the resource)<br>
kubectl get pod [pod-name] **-o wide** (output in plaintext with additional information)<br>
kubectl get pod [pod-name] **-o yaml** (converts plaintext to yaml)<br>



