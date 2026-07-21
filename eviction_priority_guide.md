# Kubernetes Pod Eviction Priority Guide

When a Kubernetes node runs out of resources (CPU or Memory), the `kubelet` must reclaim resources to keep the node stable. It does this by evicting (terminating) pods. The order of eviction is determined by the **Quality of Service (QoS) Class** assigned to the pod.

## 1. QoS Classes and Eviction Order

Kubernetes assigns one of three QoS classes to every pod based on its resource requests and limits.

### **1. BestEffort** (First to be evicted)
*   **Definition**: Pods that have **no** resource requests or limits defined for any of their containers.
*   **Eviction**: These are the first to be killed when the node is under pressure.
*   **Risk**: High. Use only for non-critical background tasks.

### **2. Burstable** (Second to be evicted)
*   **Definition**: Pods where:
    *   Requests are defined, but limits are not.
    *   OR Limits are defined but are **greater than** requests (e.g., Request 100Mi, Limit 200Mi).
*   **Eviction**: These are evicted if the node is under pressure and no BestEffort pods exist (or releasing them wasn't enough).
    *   **Tie-breaker**: Within this class, pods using more resources relative to their requests are prioritized for eviction.
*   **Example**: Your `1stpod.yml` falls into this category because `requests` (100Mi) are less than `limits` (200Mi).

### **3. Guaranteed** (Last to be evicted)
*   **Definition**: Pods where **every** container has:
    *   Limits defined.
    *   Requests equal to Limits (or requests omitted, defaulting to limits).
*   **Eviction**: These are very safe. They are only evicted if the node is still under pressure after removing all BestEffort and Burstable pods, and the Guaranteed pods themselves are using more than their limits (which shouldn't happen often if limits are enforced correctly) or system daemons need the resources.

## 2. How to Check Your Pod's QoS Class

You don't need to guess. Kubernetes calculates this for you.

### Command to check a specific pod:
```bash
kubectl get pod <pod-name> -o jsonpath='{.status.qosClass}'
```

### Command to check all pods in a namespace:
```bash
kubectl get pods -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass
```

### Detailed view:
```bash
kubectl describe pod <pod-name>
# Look for the "QoS Class" line near the top.
```

## 3. Example Analysis (Your `1stpod.yml`)

In your `1stpod.yml`:
```yaml
resources:
  limits:
    cpu: "0.5"
    memory: 200Mi
  requests:
    cpu: "0.1"
    memory: 100Mi
```
*   **Class**: **Burstable**
*   **Reason**: Requests are set, but they are lower than the limits.
*   **Behavior**: If the node runs out of memory, this pod is safer than a `BestEffort` pod, but more at risk than a `Guaranteed` pod.
