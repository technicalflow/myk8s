
technicalflow: Can I configure kubernetes cluster the way that pods would be in same network as nodes ?

GitHub Copilot: Yes, you can! This is typically achieved using **host networking** or **bridge CNI plugins** that don't use overlay networks. Here are your options:

## Option 1: Host Network Mode (Per Pod)

Pods can share the host's network namespace:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-host-network
spec:
  hostNetwork: true
  containers:
  - name: nginx
    image: nginx
    ports:
    - containerPort: 80
```

**Pros:** Simple, no NAT, pods get node IPs
**Cons:** Port conflicts possible, less isolation, not recommended for most workloads

## Option 2: Multus CNI with Bridge/Macvlan (Cluster-wide)

This is the **best approach** for production - gives pods IPs directly on your node network (192.168.63.0/24).

### Step 1: Install Multus CNI

```bash
kubectl apply -f https://raw.githubusercontent.com/k8snetworkplumbingwg/multus-cni/master/deployments/multus-daemonset.yml
```

### Step 2: Configure your kubeadm-config.yml 

Read [](file:///Users/marek/code/myk8s/kubeadm-config.yml)

## Option 3: Use Bridge CNI Instead of Overlay (Recommended for Your Setup)

For pods on the same network as nodes (192.168.63.0/24), modify your configuration: 


## After initialization, install Calico with BGP or bridge mode:

```bash
# Option A: Calico without overlay (BGP mode)
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/calico.yaml

# Then configure it for your network:
kubectl set env daemonset/calico-node -n kube-system IP_AUTODETECTION_METHOD=interface=eth0
kubectl set env daemonset/calico-node -n kube-system CALICO_IPV4POOL_CIDR=192.168.63.0/24
kubectl set env daemonset/calico-node -n kube-system CALICO_IPV4POOL_IPIP=Never
```

**OR**

```bash
# Option B: Use bridge CNI plugin (simpler)
# Create a NetworkAttachmentDefinition for bridge mode
```

## ⚠️ Important Considerations:

1. **IP Range Conflict**: You only have 254 IPs in 192.168.63.0/24. Nodes already use some. Consider:
   - Using a larger subnet (e.g., 192.168.0.0/16)
   - Reserving specific range for pods (e.g., 192.168.63.100-254)

2. **DHCP/Static IPs**: You'll need to manage IP allocation carefully to avoid conflicts with existing devices

3. **Gateway**: Pods will need proper gateway configuration to reach outside networks

## Best Recommendation:

For a **small lab setup** where you want pods on the same L2 network as nodes, I recommend:

1. Keep the overlay network (10.244.0.0/16) for internal pod communication
2. Use **MetalLB** for exposing services with real IPs from your 192.168.63.0/24 range
3. This gives you the best of both worlds - isolated pod network + accessible services

Would you like me to help you set up any of these specific options?
