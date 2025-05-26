### ❓ 1. What is a Container?

**✅ Answer:**
Container ek lightweight aur portable unit hoti hai jisme:
- Application ka code
- Uske dependencies (libraries, binaries)
- Aur system-level settings hote hain

Yeh sab kuch ek package me hota hai jo **any environment me same tarike se chalta hai** — chahe dev ho ya production.

**🛠 Example:** Docker container, containerd

**🔥 Advantages:**
- Fast start hota hai
- Lightweight hote hain (VM se chhote)
- Easy to scale and deploy

---

### ❓ 2. What is a Virtual Machine (VM)?

**✅ Answer:**
VM ek full-fledged OS hoti hai jo ek **hypervisor** ke upar chalti hai.

VM me hota hai:
- Full Operating System (Linux/Windows)
- Apna virtual hardware (CPU, RAM, Disk)
- Aur application

**📦 Stack Example:**

**⚠️ Downsides:**
- Heavyweight (slow boot, zyada RAM/CPU usage)
- Har VM ka apna OS hota hai — overhead zyada

---

### ❓ 3. What are the Main Components of a Kubernetes Cluster?

**✅ Answer:**
Kubernetes cluster do parts me divided hota hai:

#### 🧠 Control Plane:
1. **kube-apiserver** – Sabse important component; sab communication isi ke through hoti hai
2. **etcd** – Cluster ka dimag; yeh data store karta hai
3. **kube-scheduler** – Pod ko kaunse node pe chalega, yeh decide karta hai
4. **kube-controller-manager** – Cluster state manage karta hai (e.g., pod replica, node status)
5. **cloud-controller-manager** – Cloud-specific tasks handle karta hai (optional)

#### 💪 Worker Node:
1. **kubelet** – Node ke andar chalne wale pods ko manage karta hai
2. **kube-proxy** – Networking rules manage karta hai (ClusterIP, LoadBalancer, etc.)
3. **Container Runtime** – Jaise Docker ya containerd, yeh actual containers run karta hai

---

### ❓ 4. What is ETCD & Why is it Important in Kubernetes?

**✅ Answer:**
**etcd** ek **key-value database** hai jo pura Kubernetes cluster ka data store karta hai.

**🧠 Yeh store karta hai:**
- Sabhi pods, services, secrets, config maps ka data
- Cluster ka current state
- Control plane ke liye single source of truth

**💡 Kyu important hai?**
- Agar etcd down ho gaya, to pura cluster fail ho sakta hai
- Isliye etcd ka backup lena bahut important hota hai
- Yeh Raft algorithm use karta hai taaki sab nodes me consistent data rahe

---
### ❓ 5. Describe the Role of Container Runtime in Kubernetes?

**✅ Answer:**
Container Runtime wo software hota hai jo actual containers ko create, run aur stop karta hai.

**📦 Kubernetes me:**
- Kubernetes khud containers directly nahi chalata
- Yeh **container runtime** (jaise Docker, containerd, CRI-O) ko use karta hai via **kubelet**

**🛠 Common Container Runtimes:**
- Docker (legacy)
- containerd (lightweight aur CNCF recommended)
- CRI-O (specially designed for Kubernetes)

**🧠 Summary:**
Without container runtime, Kubernetes sirf planning kar sakta hai — execute nahi.

---

### ❓ 6. Explain Steps to Install a Kubernetes Cluster using kubeadm?

**✅ Answer:**
Yeh steps master node ke liye hain (similar worker pe bhi lagte hain):

#### 🔧 Basic Prerequisites:
- 2 ya zyada Linux nodes (Ubuntu/CentOS)
- Swap disabled
- Hostname, firewall, container runtime (e.g., containerd) set

---

### ❓ 7. What is a Kubernetes Pod and How is it Related to Containers?

**✅ Answer:**
**Pod** Kubernetes ka **smallest deployable unit** hota hai. Ek pod ke andar:
- Ek ya zyada containers ho sakte hain
- Sab containers same **network namespace** (IP, port) aur volumes share karte hain

**🧩 Example:**
Agar tumhare paas ek app container hai aur ek logging sidecar container — dono **ek hi pod** me rahenge.

**🔁 Relation with Containers:**
- Kubernetes containers ko directly deploy nahi karta
- Har container ko **ek pod ke andar** chalaya jaata hai

**🧠 Samajhne ke liye:**
> **Pod = Container(s) + Shared Environment**

---

### ❓ 8. Describe the Function of the kube-scheduler?

**✅ Answer:**
**kube-scheduler** Kubernetes control plane ka part hai jo decide karta hai ki **kaunsa pod, kaunse node pe chalega**.

**📋 Scheduler kya check karta hai:**
- Resource request (CPU, Memory)
- Taints & Tolerations
- Node Affinity / Anti-Affinity
- Pod Affinity / Anti-Affinity
- Node ka health status (Ready / NotReady)
- Constraints and custom policies

**🧠 Important Point:**
> Scheduler sirf **pod assign** karta hai — run karne ka kaam **kubelet** karta hai.

---

### ❓ 9. StatefulSet Pod Management Policy?

**✅ Answer:**
**StatefulSet** ek controller hota hai jo **stateful apps** (jaise DBs, Kafka) ko manage karta hai — jisme pod identity important hoti hai.

**🧾 Pod Management Policy ke 2 mode hote hain:**

1. **OrderedReady (Default)**
   - Pods ek ke baad ek banenge (0 → 1 → 2…)
   - Agla pod tabhi banega jab pehla pod `Ready` ho jaaye
   - Useful for cases like DB cluster setup

2. **Parallel**
   - Sare pods ek saath create ho jaate hain
   - Order ka importance nahi hota
   - Fast rollout ke liye useful hai

**🛠 Example YAML:**
yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: my-app
spec:
  podManagementPolicy: Parallel

---

### ❓ 10. How do you update a deployment in Kubernetes?

**✅ Answer:**
Deployment update karne ke liye aap `kubectl apply` ya `kubectl set image` commands use kar sakte ho.

- YAML file me image version update karke:
  kubectl apply -f deployment.yaml
- Direct image update karne ke liye:
  kubectl set image deployment/<deployment-name> <container-name>=<new-image>:<tag>
Kubernetes rolling update strategy use karta hai, jisse downtime nahi hota.

---

### ❓ 11. Kubernetes autoscaling work with stateful applications?

**✅ Answer:**
Stateful applications ke liye autoscaling thoda tricky hota hai kyunki:

- StatefulSet pods ke unique identity hoti hai.
- Scale-out and scale-in order maintain karna zaroori hota hai.
- Horizontal Pod Autoscaler (HPA) StatefulSet pe use kar sakte hain, par custom metrics aur readiness probe sahi honi chahiye.

Kuch cases me vertical scaling ya custom operators better hote hain.

---

### ❓ 12. Discuss access modes in Kubernetes Storage?

**✅ Answer:**
Kubernetes me storage ke access modes 3 hote hain:

1. **ReadWriteOnce (RWO):**
   - Volume ek hi node se read/write ho sakta hai.
2. **ReadOnlyMany (ROX):**
   - Volume multiple nodes se read-only access ho sakta hai.
3. **ReadWriteMany (RWX):**
   - Volume multiple nodes se read/write access kar sakta hai.

Yeh modes PersistentVolume (PV) aur PersistentVolumeClaim (PVC) me define hote hain.

---

### ❓ 13. Explain node affinity and anti-affinity in Kubernetes?

**✅ Answer:**

- **Node Affinity:**
  Pods ko specific nodes pe schedule karne ke liye rules define karta hai.  
  Example: Pod sirf "zone=us-east-1a" wale nodes pe chale.

- **Node Anti-Affinity:**
  Pods ko avoid karne ke liye use hota hai ki woh same node ya group me na aaye.  
  Example: Same app ke pods ek hi node pe na rahe, to failure se bacha ja sake.

---

### ❓ 14. Kubernetes scheduler pod placement according to resource requirements?

**✅ Answer:**
Scheduler pods ko place karta hai nodes pe jo resource requirements match karein:

- CPU aur Memory requests/limits
- Node health (Ready)
- Node taints/tolerations
- Affinity/anti-affinity rules
- Custom scheduling policies

Scheduler pehla check karta hai available nodes, fir best fit node select karta hai.

---

### ❓ 15. How do you configure autoscaling in Kubernetes?

**✅ Answer:**

**Horizontal Pod Autoscaler (HPA)** configure karne ke liye:

1. Metric server install karo (resource metrics provide karega).
2. HPA resource create karo:
kubectl autoscale deployment <deployment-name> --cpu-percent=50 --min=1 --max=5
Yeh deployment ko scale karega CPU usage ke basis pe.

---

### ❓ 16. How do you configure network plugins in Kubernetes?

**✅ Answer:**
Kubernetes me network plugins (CNI) jaise Calico, Flannel, Weave Net install karne ke liye:

- Cluster init ke baad:
kubectl apply -f <network-plugin-yaml>
- Example (Calico):
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml
Plugin cluster me pod-to-pod networking, IP management, aur network policies handle karta hai.

---

### ❓ 17. How Setting up high availability in Kubernetes?

**✅ Answer:**
High Availability (HA) me multiple control-plane nodes hote hain:

- Control-plane nodes ko load balancer ke peeche rakho.
- Etcd cluster 3+ nodes pe configure karo.
- Worker nodes multiple control-plane nodes se connect hote hain.
- Ensure ki kube-apiserver, scheduler, controller-manager redundant ho.

---

### ❓ 18. How does the kube-controller-manager work?

**✅ Answer:**
kube-controller-manager multiple controllers ka collection hai jo cluster state maintain karta hai:

- Node controller (node health check)
- Replication controller (desired pod replicas maintain)
- Endpoints controller (service endpoints manage)
- Service account & token controllers

Yeh continuously cluster ke current state ko desired state ke saath match karta hai.

---

### ❓ 19. What is kubelet and its role in Kubernetes node?

**✅ Answer:**
**kubelet** node pe chalne wala agent hai jo:

- Control plane se commands receive karta hai
- Pods aur containers ko start/stop/manage karta hai
- Node health report karta hai
- Resource usage monitor karta hai

Node ki reliability me kubelet central role play karta hai.

---

### ❓ 20. Explain the function of Kube-proxy in Kubernetes?

**✅ Answer:**
Kube-proxy cluster me networking ke liye responsible hota hai:

- Node pe chalke services ke liye networking rules banata hai.
- Pod aur service ke beech traffic route karta hai.
- Load balancing provide karta hai multiple pods ke beech.
- IP tables ya IPVS use karta hai network traffic manage karne ke liye.

---

### ❓ 21. What is Helm and how is it related to Kubernetes installation?

**✅ Answer:**  
Helm ek package manager hai Kubernetes ke liye. Yeh Kubernetes applications ko easily deploy, configure, aur manage karne me madad karta hai. Helm charts predefined templates hote hain jo applications ko Kubernetes cluster me deploy karte hain.

Helm ki madad se complex apps ko ek command me install/update kar sakte hain, jisse deployment process fast aur error-free ho jata hai.

---

### ❓ 22. What is Kubernetes Deployment and how does it work?

**✅ Answer:**  
Deployment ek Kubernetes resource hai jo declarative way me pods aur replica sets ko manage karta hai. Iska kaam hai desired state define karna (kitne pods chahiye, kaunsi image use karni hai).

Deployment continuously cluster me desired state maintain karta hai:  
- Agar pod fail ho jaye to naye pods create karta hai.  
- Update karne par rolling update karta hai.  

---

### ❓ 23. Explain rolling updates and rollbacks in Kubernetes Deployment?

**✅ Answer:**  

- **Rolling Update:**  
  Deployment ke pods gradually update hote hain bina downtime ke. Old pods gradually terminate hote hain aur naye pods start hote hain.

- **Rollback:**  
  Agar update me problem aaye to deployment ko previous stable version pe wapas le ja sakte hain. Yeh `kubectl rollout undo deployment/<name>` se hota hai.

---

### ❓ 24. Explain rolling updates and rollbacks in Kubernetes Deployment?

**✅ Answer:**  
(Same as 23, duplicate question)  
Rolling updates me pod update gradual hota hai without downtime. Rollback se pichla stable version restore kar sakte hain agar naye update me koi problem aaye.

---

### ❓ 25. What are taints and tolerations in Kubernetes and how do they affect scheduling?

**✅ Answer:**  

- **Taints:**  
  Nodes ko mark karte hain jisse scheduler un nodes pe pods ko schedule karna avoid kare unless pods me matching tolerations ho.

- **Tolerations:**  
  Pods me define kiya jata hai taints ko tolerate karne ke liye. Agar pod me node ke taint ke liye toleration ho to pod us node pe schedule ho sakta hai.

Isse control milta hai ki pods kahan schedule ho sakte hain.

---

### ❓ 26. What is the role of the scheduler in Kubernetes?

**✅ Answer:**  
Scheduler decide karta hai ki pods ko kaunse nodes pe schedule karna hai based on:  
- Resource requests (CPU, memory)  
- Node health  
- Affinity/Anti-affinity rules  
- Taints and tolerations  
- Available resources  

Scheduler cluster me pod placement ke liye responsible hota hai.

---

### ❓ 27. How does Kubernetes ensure data persistence across pod rescheduling?

**✅ Answer:**  
Data persistence ke liye Kubernetes **Persistent Volumes (PV)** aur **Persistent Volume Claims (PVC)** use karta hai.  

- PV cluster me storage resources represent karta hai (NFS, Cloud disks, etc).  
- PVC pods ke liye storage request karta hai.

Jab pod reschedule hota hai, PVC usi PV ko attach karta hai jisse data loss nahi hota.

---

### ❓ 28. Difference between horizontal and vertical scaling?

**✅ Answer:**  

| Scaling Type      | Description                                   | Example                        |
|-------------------|-----------------------------------------------|-------------------------------|
| Horizontal Scaling | Pods ki sankhya badhakar workload distribute karna | 3 pods se 6 pods tak scale up  |
| Vertical Scaling   | Single pod ke resources (CPU, Memory) badhana | Pod ka CPU 1 core se 2 core karna |

Horizontal scaling zyada common aur fault tolerant approach hai.

---

### ❓ 29. What is a reclaim policy in Kubernetes Storage?

**✅ Answer:**  
Reclaim Policy batata hai ki jab Persistent Volume release ho jata hai to uske saath kya karna hai:

- **Retain:** Volume data safe rakhta hai, manual cleanup zaroori hota hai.  
- **Recycle:** Volume ko clean kar ke dubara reuse karta hai (deprecated).  
- **Delete:** Volume delete ho jata hai (usually cloud storage).

---

### ❓ 30. Role of metrics server in Kubernetes Autoscaling?

**✅ Answer:**  
Metrics Server cluster-wide resource usage (CPU, Memory) ko collect karta hai. Yeh HPA (Horizontal Pod Autoscaler) ko real-time metrics provide karta hai, jisse pods ko scale karna possible hota hai.

Metrics Server bina install ke HPA nahi chalega.

---

### ❓ 31. How does cluster Autoscaler work in kubernetes?

Cluster Autoscaler automatically adjusts the number of nodes in your cluster when pods fail to launch due to lack of resources or when nodes are underutilized.

* It checks pending pods that can't be scheduled.
* Scales up nodes to accommodate those pods.
* Scales down underutilized nodes (based on thresholds).

### ❓ 32. Autoscaling in kubernetes and why is it important?

Autoscaling in Kubernetes ensures optimal resource usage by dynamically adjusting compute capacity.

* **HPA (Horizontal Pod Autoscaler)** scales pods based on CPU/memory.
* **VPA (Vertical Pod Autoscaler)** adjusts resource requests/limits.
* **Cluster Autoscaler** scales the number of nodes.

Importance:

* Cost-efficiency
* High availability
* Performance optimization

### ❓ 33. How do you configure a pod to use a PVC?

You need to define a PVC and use it in the pod spec under volumes and volumeMounts.

**PVC YAML**
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
name: mypvc
spec:
accessModes:
\- ReadWriteOnce
resources:
requests:
storage: 1Gi

**POD YAML**
apiVersion: v1
kind: Pod
metadata:
name: mypod
spec:
containers:
\- name: mycontainer
image: nginx
volumeMounts:
\- mountPath: "/usr/share/nginx/html"
name: mypvcvol
volumes:
\- name: mypvcvol
persistentVolumeClaim:
claimName: mypvc

### ❓ 34. How to share data between Containers in a pod?

Use a shared volume between containers defined inside the same pod.

* Define a volume in `volumes:`
* Mount it in each container via `volumeMounts:`

### ❓ 35. Monitor and log kubernetes Cluster in EKS?

* Use **CloudWatch Container Insights** for metrics and logs.
* Install **Prometheus + Grafana** for detailed monitoring.
* Use **FluentBit/Fluentd** to ship logs to CloudWatch or Elasticsearch.

### ❓ 36. What are Storage classes in kubernetes and its work?

StorageClass defines the type of storage (like SSD, HDD) and provisioner.

* Allows dynamic provisioning of volumes.
* Each class uses a provisioner (e.g. AWS EBS).

Example:
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
name: fast-ssd
provisioner: kubernetes.io/aws-ebs
parameters:
type: gp2

### ❓ 37. How does kubernetes handle dynamic volume provisioning?

When a PVC is created referencing a StorageClass, Kubernetes auto-provisions a PV using the provisioner defined in that StorageClass.

### ❓ 38. Networking capabilities of EKS?

* Uses **VPC CNI Plugin** for networking.
* Supports **NetworkPolicies** via Cilium/Calico.
* Integration with **ELB**, **PrivateLink**, **App Mesh**.

### ❓ 39. What is PV and PVC in kubernetes ?

* **PV (Persistent Volume)**: Pre-provisioned or dynamically provisioned volume.
* **PVC (Persistent Volume Claim)**: A request for storage by a user.

### ❓ 40. Migrate existing kubernetes cluster to EKS?

* Export manifests from existing cluster.
* Set up EKS via eksctl or console.
* Recreate PVs or migrate via Velero.
* Apply manifests in EKS.

### ❓ 41. Implement high availability in EKS?

* Use Multi-AZ setup in node groups.
* Enable control plane HA (default in EKS).
* Distribute workloads across zones.

### ❓ 42. Security features available in EKS?

* IAM roles for service accounts (IRSA).
* VPC-level isolation.
* Pod Security Policies or OPA/Gatekeeper.
* Encryption with KMS.

### ❓ 43. How does auto-scaling work in EKS?

* HPA scales pods.
* Cluster Autoscaler scales nodes.
* Works with EC2 Auto Scaling Groups.

### ❓ 44. Explain the different types of volumes in kubernetes?

* emptyDir
* hostPath
* configMap
* secret
* persistentVolumeClaim
* awsElasticBlockStore, gcePersistentDisk etc.

### ❓ 45. Explain HPA in kubernetes?

HPA scales the number of pods based on CPU/memory or custom metrics.

kubectl autoscale deployment myapp --cpu-percent=50 --min=2 --max=5

### ❓ 46. What are Volume in kubernetes and its important?

Volumes in Kubernetes are used to store data that persists beyond container restarts.

Importance:

* Share data between containers.
* Persist data between pod restarts.

### ❓ 47. What factors considered when setting up autoscaling?

* Resource usage (CPU/memory)
* Application traffic pattern
* Pod startup time
* Min/Max replicas
* Cost constraints

### ❓ 48. What is the role of kubectl in a CI/CD pipeline?

* Apply deployment manifests
* Rollout updates
* Monitor deployment status
* Port-forward services for testing

### ❓ 49. Describe headless services and their use with statefulset?

* Headless Service has `clusterIP: None`
* Used with StatefulSets to provide DNS-based stable identities to pods.

Example:
apiVersion: v1
kind: Service
metadata:
name: myservice
spec:
clusterIP: None
selector:
app: myapp
ports:

* port: 80
  targetPort: 9376

### ❓ 50. Statefulset maintain Pod ordering and uniqueness?

* Ensures each pod has a sticky identity (name + hostname).
* Pod startup and termination happens in order.

### ❓ 51. What Happens to a statefulset when a node fails?

* The pod may not immediately reschedule.
* Once node is unreachable, controller schedules it to another node while preserving identity.

### ❓ 52. Update a statefulset and what are the risks involved?

* Updates are done pod-by-pod in order.
* Risk: Stateful apps may need careful coordination, downtime if misconfigured.

### ❓ 53. Significance of pod management policy in a statefulset?

* Two types:

  * OrderedReady: default, orderly scaling and update
  * Parallel: all at once

### ❓ 54. How to use contexts and configurations in kubectl?

* Context defines cluster, user, and namespace.

kubectl config get-contexts
kubectl config use-context mycluster

\~/.kube/config stores all configurations.

---

<html>
<body>
<!--StartFragment--><html><head></head><body><h3>❓ 55. Monitor the health status of Kubernetes cluster with kubectl?</h3>
<p>Kubernetes cluster ki health check karne ke liye aap <code inline="">kubectl</code> ka use kar sakte ho. Kuch basic commands:</p>
<ul>
<li>
<p>Cluster info check karne ke liye:<br>
kubectl cluster-info</p>
</li>
<li>
<p>Nodes ka status check karne ke liye:<br>
kubectl get nodes</p>
</li>
<li>
<p>Pods ka health status:<br>
kubectl get pods --all-namespaces</p>
</li>
<li>
<p>Specific component ka describe:<br>
kubectl describe pod  -n </p>
</li>
</ul>
<hr>
<h3>❓ 56. What is a ReplicaSet in Kubernetes?</h3>
<p>ReplicaSet ek controller hai jo ensure karta hai ki specified number of pod replicas running state me ho. Agar koi pod crash ho jaye, to ReplicaSet new pod create kar deta hai.</p>
<hr>
<h3>❓ 57. How does a ReplicaSet differ from Replication Controller?</h3>

Feature | ReplicaSet | Replication Controller
-- | -- | --
Label Selector | Supports set-based selectors | Only supports equality-based selectors
Usage | Newer and recommended | Old and deprecated
Integration | Used with Deployments | Not used with Deployments


<hr>
<h3>❓ 58. How do you define and use a ReplicaSet in Kubernetes?</h3>
<p>ReplicaSet ko aap YAML file ke through define karte ho. Example:</p>
<p>apiVersion: apps/v1<br>
kind: ReplicaSet<br>
metadata:<br>
name: my-replicaset<br>
spec:<br>
replicas: 3<br>
selector:<br>
matchLabels:<br>
app: myapp<br>
template:<br>
metadata:<br>
labels:<br>
app: myapp<br>
spec:<br>
containers:<br>
- name: myapp-container<br>
image: nginx</p>
<p>Apply karne ke liye:<br>
kubectl apply -f replicaset.yaml</p>
<hr>
<h3>❓ 59. How to use kubectl for debugging pods and service?</h3>
<ul>
<li>
<p>Pod logs dekhne ke liye:<br>
kubectl logs </p>
</li>
<li>
<p>Pod shell me jaane ke liye:<br>
kubectl exec -it  -- /bin/bash</p>
</li>
<li>
<p>Describe pod ya service:<br>
kubectl describe pod <br>
kubectl describe svc </p>
</li>
<li>
<p>Events dekhne ke liye:<br>
kubectl get events --sort-by='.metadata.creationTimestamp'</p>
</li>
</ul>
<hr>
<h3>❓ 60. What happens if a pod in a ReplicaSet fails?</h3>
<p>Agar ReplicaSet ke under koi pod fail ho jata hai to ReplicaSet automatically ek naya pod create karta hai taki desired replica count maintain rahe.</p>
<hr>
<h3>❓ 61. How to create and manage resources in Kubernetes using kubectl?</h3>
<ul>
<li>
<p>YAML file se resource create karne ke liye:<br>
kubectl apply -f resource.yaml</p>
</li>
<li>
<p>Resource ko edit karne ke liye:<br>
kubectl edit  </p>
</li>
<li>
<p>Resource ko delete karne ke liye:<br>
kubectl delete -f resource.yaml</p>
</li>
</ul>
<hr>
<h3>❓ 62. How do you ensure high availability with ReplicaSet?</h3>
<ul>
<li>
<p>Multiple replicas specify karo in YAML:<br>
replicas: 3</p>
</li>
<li>
<p>Pods ko multiple nodes par distribute karne ke liye anti-affinity rules ya taints/tolerations use karo.</p>
</li>
<li>
<p>Health checks use karo via livenessProbe and readinessProbe.</p>
</li>
</ul>
<hr>
<h3>❓ 63. How do you update pods in a ReplicaSet?</h3>
<p>Direct ReplicaSet ko update karne se disruption ho sakta hai. Best practice hai ki ReplicaSet ko Deployment ke through manage karo.</p>
<p>Agar direct update karna ho:</p>
<ul>
<li>
<p>YAML me image ya config update karo</p>
</li>
<li>
<p>Dubara apply karo:<br>
kubectl apply -f replicaset.yaml</p>
</li>
</ul>
<p>Ya phir:<br>
kubectl set image rs/my-replicaset myapp-container=nginx:1.21</p>
<p>But preferred approach hai Deployment ka use karna for rolling updates.</p>
<hr></body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><h3>❓ 64. What are the use cases for a replicaset?</h3>
<p>ReplicaSet ka use tab hota hai jab hume ensure karna ho ki kuch specific number of pod replicas hamesha cluster me running ho. Kuch common use cases:</p>
<ul>
<li>
<p>High availability ensure karne ke liye</p>
</li>
<li>
<p>Load balancing across multiple pod replicas</p>
</li>
<li>
<p>Automatic pod replacement on failure</p>
</li>
</ul>
<hr>
<h3>❓ 65. How does a replicaset work with a deployment?</h3>
<p>Deployment ek higher-level abstraction hai jo ReplicaSet ko manage karta hai. Deployment se hum:</p>
<ul>
<li>
<p>ReplicaSets create/update karte hain</p>
</li>
<li>
<p>Rolling updates aur rollbacks perform karte hain</p>
</li>
</ul>
<p>Deployment specification me ReplicaSet ka template diya jata hai.</p>
<hr>
<h3>❓ 66. Can you scale a replicaset?</h3>
<p>Haan, ReplicaSet ko manually ya programmatically scale kiya ja sakta hai.</p>
<p>Text command:</p>
<p>kubectl scale rs  --replicas=5</p>
<hr>
<h3>❓ 67. What is the role of persistent volumes in statefulset?</h3>
<p>StatefulSet me Persistent Volumes (PV) ka role crucial hota hai, kyunki ye har pod ke liye unique data persistence ensure karta hai. Agar pod delete ho bhi jaye, uska volume preserve rehta hai.</p>
<hr>
<h3>❓ 68. Kubernetes manage the pod Identity in a statefulset?</h3>
<p>Kubernetes har StatefulSet pod ko ek stable identity deta hai jisme:</p>
<ul>
<li>
<p>Stable DNS name (jaise <code inline="">web-0</code>, <code inline="">web-1</code>)</p>
</li>
<li>
<p>Stable Storage (PVC)</p>
</li>
</ul>
<p>Isse pods ko reschedule hone par bhi same identity rehti hai.</p>
<hr>
<h3>❓ 69. Statefulset in kubernetes and how differ from deployment?</h3>

Feature | Deployment | StatefulSet
-- | -- | --
Pod identity | Dynamic | Stable
Storage | Shared/Ephemeral | Persistent per pod
Use case | Stateless apps | Stateful apps


<hr>
<h3>❓ 70. What happens to deployments when a node fails?</h3>
<p>Deployment ke pods agar failed node me hain, to kube-scheduler unhe automatically healthy nodes me reschedule karta hai — provided unke liye resources available hain.</p>
<hr>
<h3>❓ 71. Concept of desired state in kubernetes Deployments?</h3>
<p>Desired state wo configuration hai jo user define karta hai — jaise number of replicas, image version, etc. Kubernetes controllers constantly current state ko desired state ke saath match karne ki koshish karte hain.</p>
<hr>
<h3>❓ 72. Significance of replicates in kubernetes Deployment?</h3>
<p>Replicas ensure karte hain ki application highly available ho. Agar koi pod fail ho jaye to Deployment automatically naye pod create karta hai to match desired replica count.</p>
<hr>
<h3>❓ 73. What is POD privileged?</h3>
<p>Privileged pod wo hota hai jisko host machine ke low-level resources ka access milta hai jaise:</p>
<ul>
<li>
<p>Host network</p>
</li>
<li>
<p>Kernel modules</p>
</li>
<li>
<p>System devices</p>
</li>
</ul>
<p>YAML Example:</p>
<p>securityContext:<br>
privileged: true</p>
<hr>
<h3>❓ 74. What happens if pod cannot be scheduled?</h3>
<p>Agar pod schedule nahi ho pata (due to lack of resources, node taints, etc.) to:</p>
<ul>
<li>
<p>Wo <code inline="">Pending</code> state me rehta hai</p>
</li>
<li>
<p>Scheduler repeatedly try karta hai jab tak suitable node mil jaye</p>
</li>
<li>
<p><code inline="">kubectl describe pod</code> se failure ka reason mil sakta hai</p>
</li>
</ul>
<hr>
<h3>❓ 75. What is daemonset and how is its scheduling unique?</h3>
<p>DaemonSet har node pe ek pod run karta hai. Ye typically use hota hai logging, monitoring, aur network agents ke liye.</p>
<ul>
<li>
<p>Jaise hi naya node join kare, DaemonSet ka pod usme deploy ho jata hai</p>
</li>
</ul>
<hr>
<h3>❓ 76. How does kubernetes handle pod scheduling failure?</h3>
<p>Kubernetes pod scheduling fail hone par retry karta hai jab tak:</p>
<ul>
<li>
<p>Resources available ho jayein</p>
</li>
<li>
<p>Taints/tolerations ya affinity rules satisfy ho jayein</p>
</li>
</ul>
<p>Pod <code inline="">Pending</code> state me rehta hai aur <code inline="">kubectl describe</code> me failure ka cause dikhata hai.</p>
<hr>
<h3>❓ 77. What happens if a pod cannot be scheduled?</h3>
<p>Same as Q74. Pod <code inline="">Pending</code> state me rehta hai jab tak scheduler uske liye node nahi dhoondh pata. Common causes:</p>
<ul>
<li>
<p>Resource shortage</p>
</li>
<li>
<p>Taints/No matching tolerations</p>
</li>
<li>
<p>Affinity/Anti-affinity mismatch</p>
</li>
</ul>
<hr>
<h3>❓ 78. How do you monitor containers and their performance?</h3>
<p>Tools like:</p>
<ul>
<li>
<p>Prometheus + Grafana</p>
</li>
<li>
<p>EFK stack (Elasticsearch, Fluentd, Kibana)</p>
</li>
<li>
<p>Metrics Server</p>
</li>
</ul>
<p>Commands:</p>
<p>kubectl top pod<br>
kubectl logs </p>
<hr>
<h3>❓ 79. What are microservices and how do containers benefit them?</h3>
<p>Microservices architecture me app multiple independent services me split hoti hai. Containers isme benefit dete hain:</p>
<ul>
<li>
<p>Isolation</p>
</li>
<li>
<p>Scalability</p>
</li>
<li>
<p>Easy CI/CD and rollback</p>
</li>
<li>
<p>Language/runtime independence</p>
</li>
</ul>
<hr>
<h3>❓ 80. Explain the role of Dockerfile?</h3>
<p>Dockerfile ek script hai jo container image build karne ke liye instructions deta hai.</p>
<p>Example:<br>
FROM nginx:latest<br>
COPY ./index.html /usr/share/nginx/html<br>
CMD ["nginx", "-g", "daemon off;"]</p>
<hr>
<h3>❓ 81. Describe Container Networking - How do Containers communicate?</h3>
<ul>
<li>
<p>Same Pod: localhost (inter-container communication)</p>
</li>
<li>
<p>Same Node: Bridge network</p>
</li>
<li>
<p>Across Nodes: CNI plugin (Calico, Flannel, etc.)</p>
</li>
<li>
<p>Services provide stable DNS/IP for accessing pods</p>
</li>
</ul>
<p>Example:<br>
kubectl exec -it  -- curl :</p></body></html><!--EndFragment-->
</body>
</html>

### ❓ 82. What are namespaces in the context of containers?

Namespaces container ke resources ko isolate karte hain. Har container ko ek alag environment milta hai jisme uska apna network, PID, mount points, etc. hota hai.

---

### ❓ 83. How does a container registry work?

Container registry ek storage location hoti hai jahan Docker images ko push aur pull kiya jata hai. Popular registries: Docker Hub, ECR, GCR.

---

### ❓ 84. Explain the concept of container orchestration?

Container orchestration ka matlab hai multiple containers ko manage karna — unka deployment, scaling, networking, aur health management. Kubernetes is a leading tool for this.

---

### ❓ 85. What is Kubernetes namespaces and how relate to security?

Namespaces cluster ke resources ko logical groups me divide karte hain. Har namespace ka apna RBAC, Network Policies wagairah ho sakta hai. Isse security aur isolation achieve hoti hai.

---

### ❓ 86. Explain Role-Based Access Control (RBAC) in Kubernetes?

RBAC define karta hai ki kaun kya kar sakta hai Kubernetes cluster me. Ye roles, clusterRoles, roleBindings, aur clusterRoleBindings ke through kaam karta hai.

---

### ❓ 87. What is pod security policy in Kubernetes?

PodSecurityPolicy (PSP) ek cluster-level resource tha jo define karta tha ki pod ko kis tarah ka access mil sakta hai — jaise privileged access, hostNetwork, etc. (Note: PSP deprecated hai, alternatives: OPA/Gatekeeper)

---

### ❓ 88. How do network policies work in Kubernetes?

NetworkPolicy define karta hai ki kaun se pods ek dusre se communicate kar sakte hain. Ye ingress aur egress rules ke through define hota hai.

---

### ❓ 89. What is the importance of secrets management in Kubernetes?

Secrets sensitive data (passwords, tokens, keys) ko securely store karne ke liye use hote hain. Ye base64 encoded hote hain aur pods me as env var ya volume mount ki tarah inject kiye ja sakte hain.

---

### ❓ 90. How does Kubernetes certificate management work?

Kubernetes TLS certificates use karta hai authentication aur encryption ke liye. kubeadm, cert-manager jaise tools help karte hain certs ko manage karne me.

---

### ❓ 91. Discuss the best practices for Kubernetes security?

* RBAC ka use karo
* Network Policies apply karo
* Secrets ko encrypt karo
* Least privilege access principle follow karo
* Image scanning karo

---

### ❓ 92. How implement logging and monitoring for security in Kubernetes?

* Fluentd, Prometheus, Grafana, ELK stack use karo
* Audit Logs enable karo
* Falco jaisa runtime security tool use karo

---

### ❓ 93. What is RBAC in Kubernetes and why important?

RBAC se hum control kar sakte hain ki user ya service account ko kya access milta hai. Ye security ko tightly control karne ke liye zaroori hai.

---

### ❓ 94. Explain Role and RoleBindings in Kubernetes RBAC?

* Role: Specific namespace ke liye permissions define karta hai
* RoleBinding: Role ko user/service account se bind karta hai

---

### ❓ 95. How do you configure a pod to use a PVC?

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  containers:
  - name: mycontainer
    image: nginx
    volumeMounts:
    - mountPath: "/usr/share/nginx/html"
      name: mypvc
  volumes:
  - name: mypvc
    persistentVolumeClaim:
      claimName: myclaim
```

---

### ❓ 96. How To Set HostPath as Volume In Kubernetes?

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  containers:
  - name: mycontainer
    image: busybox
    command: ["sleep", "3600"]
    volumeMounts:
    - mountPath: /data
      name: myvolume
  volumes:
  - name: myvolume
    hostPath:
      path: /tmp/data
      type: Directory
```

---

### ❓ 97. K8s Persistent Volumes with NFS mount inside Deployment or Pod?

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: nfs-pv
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteMany
  nfs:
    path: /nfs/data
    server: 192.168.1.100
```

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nfs-pvc
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 5Gi
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 1
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: app
        image: nginx
        volumeMounts:
        - mountPath: "/usr/share/nginx/html"
          name: nfs-vol
      volumes:
      - name: nfs-vol
        persistentVolumeClaim:
          claimName: nfs-pvc
```

---

### ❓ 98. Kubernetes Mount your RAM DISK EmptyDir?

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ramdisk-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ["sleep", "3600"]
    volumeMounts:
    - mountPath: /tmp
      name: dshm
  volumes:
  - name: dshm
    emptyDir:
      medium: Memory
```

---

### ❓ 99. Is Container Recreate or Container Restart?

Kubernetes container ko recreate karta hai agar liveness probe fail hoti hai ya pod delete ho jata hai. Restart policy bhi decide karti hai behavior: Always, OnFailure, Never.

---

### ❓ 100. How To Disable Container Communication To API Server?

* Network policy laga ke egress restrict karo
* RBAC me access deny karo
* Service Account me unneeded tokens na inject karo (automountServiceAccountToken: false)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  automountServiceAccountToken: false
  containers:
  - name: app
    image: busybox
    command: ["sleep", "3600"]
```
