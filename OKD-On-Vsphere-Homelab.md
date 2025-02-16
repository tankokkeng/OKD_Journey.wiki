

No, the **bootstrap node** is **not included in HAProxy** because it is a temporary node used only during cluster installation. Once the OKD cluster is up, the bootstrap node is no longer needed and should be removed.

### **What Bootstrap Does**
- Serves the ignition configs to master nodes (via **port 22623**).
- Helps initialize the control plane before the master nodes take over.
- Once the master nodes are running, the bootstrap node can be **shut down**.

---

### **HAProxy Configuration (No Bootstrap)**
In your **HAProxy configuration**, you only include **master nodes** because they take over API and MCS services after bootstrap.

#### **Example HAProxy Configuration (`/etc/haproxy/haproxy.cfg`)**
```cfg
frontend api_front
    bind *:6443
    default_backend api_backend

frontend mcs_front
    bind *:22623
    default_backend mcs_backend

backend api_backend
    balance roundrobin
    server master-1 192.168.1.100:6443 check
    server master-2 192.168.1.101:6443 check
    server master-3 192.168.1.102:6443 check

backend mcs_backend
    balance roundrobin
    server master-1 192.168.1.100:22623 check
    server master-2 192.168.1.101:22623 check
    server master-3 192.168.1.102:22623 check
```
💡 **Why No Bootstrap?**
- If you include **bootstrap**, HAProxy might forward API/MCS traffic to it after installation, causing issues.
- The bootstrap node is **temporary** and should not handle cluster traffic.

---

### **How Does Bootstrap Communicate?**
During installation:
- Master nodes pull their configuration from **bootstrap** on **port 22623**.
- Bootstrap communicates directly with the master nodes.

After installation:
- Masters take over **port 6443** (API) and **22623** (MCS).
- Bootstrap is **removed**.

---

### **Verifying Bootstrap Role**
To check if the bootstrap is still serving configs:
```bash
curl -k https://<bootstrap_IP>:22623/config/master
```
If installation is complete, this should **no longer** be reachable.

---

### **Next Steps**
1. **Keep Bootstrap Running** until the install completes.
2. **Once the install is successful**, delete the bootstrap node:
   ```bash
   openshift-install wait-for bootstrap-complete
   openshift-install destroy bootstrap
   ```
3. **Verify cluster health**:
   ```bash
   oc get nodes
   ```

Let me know if you need more details! 🚀