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

#### 🪜 Steps:

1. **Install kubeadm, kubelet, kubectl:**
```bash
apt-get update && apt-get install -y kubelet kubeadm kubectl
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
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: my-app
spec:
  podManagementPolicy: Parallel

