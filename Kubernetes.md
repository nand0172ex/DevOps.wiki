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


