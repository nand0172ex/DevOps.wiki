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

