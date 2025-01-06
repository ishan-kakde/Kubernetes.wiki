###  **create**  

kubectl run nginx --image nginx<br>
kubectl run nginx --image=nginx<br>
kubectl run nginx --image=nginx -n=dev_namespace<br>

kubectl run redis --image=redis --dry-run=client -o yaml<br>
kubectl run redis --image=redis --dry-run=client -o yaml > pod-definition.yaml (creates a pod definition / manifest file)<br>

kubectl create -f pod-definition.yaml<br>
kubectl create -f deployment-definition.yaml<br>
kubectl create deployment httpd-frontend --image=httpd:2.4-alpine --replicas=3
kubectl create deployment httpd-frontend --image=httpd:2.4-alpine --replicas=3 --dry-run=client -o yaml > deployment-definition.yaml
kubectl create -f replicaset-definition.yaml<br>

kubectl create namespace [namespace-name]<br>

kubectl create service -> commands to be added check course #32 

### **exec**
kubectl exec [ubuntu-pod] -- whoami _(execute command run command inside the container)_ 


### **edit**  

kubectl edit pod [pod-name] _(this command opens an VI editor to make modifications)_<br>
kubectl edit rs [replicaset-name] _delete old pods for the change to take effect, new pods will automatically recreated <br>_

kubectl edit deployment [deployment-name]  _(since the pod template is child to deployment, with every change deployment will automatically delete old pod and create new pod with new changes)_<br>

_Or_<br>
_If the pod definition file is available, update the file using VI editor and then execute below command_

kubectl apply -f pod-definition.yaml<br>

_Or_<br>
_If the pod definition file is **not** available, use current pod to generate file and then make changes, then delete pod and recreate_

kubectl get pod [pod-name] -o yaml > pod-definition.yaml<br>
kubectl create -f pod-definition.yaml<br> 

### **replace**

kubectl replace --force -f updated-pod-definition.yaml _(this command deletes the existing pod and creates a new pod per the updated definition file)_<br>

### **version**

kubectl version<br>
kubectl version --client<br>
kubectl cluster-info<br>

### **get**  

kubectl get pods<br>
kubectl get po<br>
kubectl get po -A<br>
kubectl get pods -o wide (_provides additional node information_)<br>

kubectl get nodes<br>
kubectl get no<br>
kubectl get no -A<br>

kubectl get service<br>
kubectl get svc<br>

kubectl get deployment<br>
kubectl get deploy<br>

kubectl get replicationcontroller (_deprecated_)<br>
kubectl get replicaset<br>
kubectl get rs<br>

kubectl get all

### **namespaces** 

kubectl get namespaces<br>
kubectl get pods --namespace=[namespace_name]<br>
kubectl get service -n=[namespace_name]<br>
kubectl get pods --all-namespaces or -A<br>

### **describe** 

kubectl describe pod [pod-name] (_to fetch all the details about the pod_)<br>
kubectl describe replicaset [replicaset-name]<br>

### **explain**

kubectl explain [command]<br>
ex.<br>
kubectl explain pod<br>
kubectl explain replicaset<br>

### **create definition yaml file**  

kubectl get pod [pod-name] -o yaml > pod-definition.yaml (_fetch definition of an existing pod_)<br>
kubectl run redis --image=redis --dry-run=client -o yaml > pod-definition.yaml (_creates a pod definition / manifest file_)<br>
kubectl create deployment nginx-deploy --image=nginx --replicas=4 --dry-run -o yaml > deployment-definition.yaml<br> 

### **kubectl output format**  

kubectl command's output is in plain text by default which can be changed.<br>
**pseudo command** - kubectl [command] [type] [name] -o [output-format]<br>

ex.<br>
kubectl get pod [pod-name] **-o json** (converts plaintext to json)<br>
kubectl get pod [pod-name] **-o name** (prints only the name of the resource)<br>
kubectl get pod [pod-name] **-o wide** (output in plaintext with additional information)<br>
kubectl get pod [pod-name] **-o yaml** (converts plaintext to yaml)<br>

### **delete**  

kubectl delete pod [pod-name]<br>
kubectl delete pod [pod-name] --force _(to delete pod faster - not recommended to use in production)_<br>
kubectl delete replicaset [rs-name]<br>

### **scale**
kubectl scale rs [replica-set-name] --replicas=5<br>
_Or use edit command and update the replicaset._<br>
kubectl edit rs [replicaset-name] (_VI editor_)


### **help**
kubectl create deployment --help

