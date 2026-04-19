# Kubernetes Services Demo with Minikube + Kubeshark

## 🚀 Objective

This demo shows how to:

* Deploy an application using Kubernetes Deployment
* Expose it via a Service (NodePort & ClusterIP)
* Generate traffic
* Observe network traffic using Kubeshark

---

## 🧰 Prerequisites

* Minikube installed
* kubectl installed
* Kubeshark installed

```bash
brew install kubeshark
```

---

## 🟢 Step 1: Start Minikube

```bash
minikube start
```

Verify:

```bash
kubectl get nodes
```

---

## 📦 Step 2: Create Deployment

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo
  template:
    metadata:
      labels:
        app: demo
    spec:
      containers:
      - name: demo-container
        image: hashicorp/http-echo
        args:
          - "-text=Hello from Kubernetes!"
        ports:
          - containerPort: 5678
```

Apply:

```bash
kubectl apply -f deployment.yaml
```

---

## 🌐 Step 3: Create Service (NodePort)

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: demo-service
spec:
  type: NodePort
  selector:
    app: demo
  ports:
    - protocol: TCP
      port: 80
      targetPort: 5678
```

Apply:

```bash
kubectl apply -f service.yaml
```

Check:

```bash
kubectl get svc
```

---

## 🔗 Step 4: Access Service (External)

```bash
minikube service demo-service
```

OR:

```bash
curl $(minikube ip):<nodeport>
```

---

## 🧪 Step 5: Generate Traffic

### Single Request

```bash
curl $(minikube ip):<nodeport>
```

### Continuous Traffic

```bash
while true; do
  curl $(minikube ip):<nodeport>
  sleep 1
done
```

---

## 🦈 Step 6: Start Kubeshark

```bash
kubeshark tap
```

* Opens UI in browser
* Captures network traffic inside cluster

---

## 👀 Step 7: Observe Traffic

Kubeshark shows:

* HTTP requests
* Response payloads
* Pod-to-pod communication
* Load balancing behavior

---

# 🔗 How Deployment and Service Communicate

### Label Matching

Deployment:

```yaml
labels:
  app: demo
```

Service:

```yaml
selector:
  app: demo
```

👉 Service finds Pods using label selector.

---

## 📡 Internal Flow (NodePort)

```
External Request
      ↓
NodePort
      ↓
ClusterIP (Service)
      ↓
Pods
```

---

# 🧠 ClusterIP Explained (IMPORTANT)

## What is ClusterIP?

* Default Service type in Kubernetes
* Provides an **internal virtual IP**
* Accessible **only inside the cluster**

```yaml
type: ClusterIP
```

---

## 🔒 Key Characteristics

* ❌ Not accessible from your laptop/browser
* ✅ Only accessible from Pods inside cluster
* ✅ Used for **microservice communication**

---

## 🔁 How ClusterIP Works

When a request is made inside the cluster:

```
Pod → Service (ClusterIP) → Pod
```

* Service acts as a **stable endpoint**
* Load balances across Pods
* Uses kube-proxy internally

---

## 🧪 Demo: Using ClusterIP

Run a temporary pod:

```bash
kubectl run test-pod --image=busybox -it --rm -- sh
```

Inside the pod:

```sh
wget -qO- demo-service
```

👉 This works because DNS inside Kubernetes resolves:

```
demo-service → ClusterIP
```

---

## 🌍 DNS Resolution (Very Important)

Inside cluster:

```
demo-service.default.svc.cluster.local
```

👉 Kubernetes DNS automatically maps service names to ClusterIP.

---

## 🔍 Verify ClusterIP

```bash
kubectl get svc demo-service
```

Example:

```
NAME           TYPE        CLUSTER-IP     PORT(S)
demo-service   NodePort    10.96.12.45    80:31245/TCP
```

👉 Even NodePort has a ClusterIP internally.

---

# ⚙️ NodePort Explained

* Range: `30000–32767`
* Automatically assigned if not specified

### Optional Manual NodePort

```yaml
nodePort: 30007
```

---

## 🔌 Port Mapping

| Field      | Meaning              |
| ---------- | -------------------- |
| nodePort   | External access port |
| port       | Service port         |
| targetPort | Container port       |

Flow:

```
<NodeIP>:NodePort → Service:port → Pod:targetPort
```

---

# ⚖️ ClusterIP vs NodePort

| Feature         | ClusterIP              | NodePort         |
| --------------- | ---------------------- | ---------------- |
| Default         | ✅ Yes                  | ❌ No             |
| External Access | ❌ No                   | ✅ Yes            |
| Use Case        | Internal communication | External testing |
| Used in Demo    | ✅ (internally)         | ✅ (externally)   |

---

## 🔍 Verify Setup

### Pods

```bash
kubectl get pods -o wide
```

### Service

```bash
kubectl get svc
```

### Endpoints

```bash
kubectl get endpoints demo-service
```

---

## 🧠 Key Concepts

* Service uses **label selectors** to find Pods
* ClusterIP enables internal communication
* NodePort exposes service externally
* kube-proxy handles routing using iptables/IPVS
* Traffic must be generated to observe behavior

---

## 🔥 Demo Enhancements

### Scale Deployment

```bash
kubectl scale deployment demo-app --replicas=5
```

### Delete Pod (test load balancing)

```bash
kubectl delete pod <pod-name>
```

---

## ❌ Common Mistakes

* Not generating traffic → nothing in Kubeshark
* Using ClusterIP externally
* Forgetting NodePort
* Misconfigured labels

---

## 🎯 One-line Summary

> Kubernetes Services use ClusterIP for internal communication and NodePort for external access, while Kubeshark helps visualize real-time traffic flow.

---
