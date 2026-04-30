# 5G Testbed - Enabler platform for the exploration of 5G in military scenarios


## Table of Contents

- [Build a K3s cluster](#build-a-k3s-cluster)
- [Tools Setup](#tools-setup)
- [Scenario1](#scenario1)
- [Scenario2](#scenario2)
- [IAB](#iab)
- [Sidelink](#sidelink)
- [DSS](#dss)
- [Monitoring](#monitoring)
- [Tests](#generate-traffic-using-iperf3)
- [Clean the cluster](#clean-the-cluster)


# Build a K3S cluster
K3S is a lightweight, certified Kubernetes distribution designed for production workloads in resource-constrained environments.  
It packages all the essential Kubernetes components into a single binary, reduces memory footprint, and simplifies cluster setup.  
K3S is ideal for edge computing, IoT, labs, or single-node clusters, while remaining fully compatible with standard Kubernetes APIs and tools. You can find more in : https://docs.k3s.io/


## Requirements
- Architecture: **AMD64 (x86_64)**
- A Linux distribution (tested on **Ubuntu 24.04**) running on a physical machine or virtual machine.
- **Sudo privileges**  
- **UFW (Uncomplicated Firewall)** must be disabled on k3s server and agents:
```bash
sudo ufw disable
```

1. **Install K3S on the server:**
```bash
curl -sfL https://get.k3s.io | sh -
```

Configure k3s:

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
```


You can create a K3S cluster using just a single server node, or optionally add agent nodes for distributing workloads.


2. **Add agent nodes:** 
**NOTE**: On the agent machines, disable UFW and join the agent to the K3s cluster. All remaining commands from this repository should be executed on the server machine.

```bash
curl -sfL https://get.k3s.io | K3S_URL=https://<SERVER_IP>:6443 K3S_TOKEN=<NODE_TOKEN> sh -
```
- <MASTER_IP>: IP address of the server node using "ip a"
- <NODE_TOKEN>: Retrieve from server with "sudo cat /var/lib/rancher/k3s/server/node-token"

3. **Check all nodes in the cluster:**
```bash
sudo k3s kubectl get nodes
```

**Note**: Several screenshots were taken from the **main** branch of NexSlice, which uses standard kubectl commands. When running NexSlice on **k3s**, make sure to prepend "sudo k3s" to each kubectl command (unless it already works without it on your setup).

# Tools Setup

1.  Install the Helm CLI using this link: https://helm.sh/docs/intro/install/

Helm CLI (Command-Line Interface) is a command-line tool used for managing applications on Kubernetes clusters. It is part of the Helm package manager, which helps you package, deploy, and manage applications as reusable units called Helm charts.

Helm provides a straightforward way to define, install, and upgrade complex Kubernetes applications. With Helm, you can define the desired state of your application using a declarative YAML-based configuration file called a Helm chart. A Helm chart contains all the necessary Kubernetes manifests, configurations, and dependencies required to deploy and run your application.

2.  Install Helm Spray using this command: 
```bash[language=bash]
helm plugin install https://github.com/ThalesGroup/helm-spray
```
Helm Spray is a Helm plugin that simplifies the deployment of Kubernetes applications using Helm charts. Helm is a package manager for Kubernetes that allows you to define, install, and manage applications as reusable units called charts. Helm Spray extends Helm's functionality by providing additional features and capabilities for managing the lifecycle of complex deployments. The command helm plugin install installs the Helm Spray plugin, enabling you to use its functionalities alongside Helm.
    ```
3. Create nexslice namespace using the below command: 
    ```bash[language=bash]
    sudo k3s kubectl create namespace nexslice
    ```



# Deployment1 
enter to deployment1  folder, monolithic gnb
1. Open a terminal inside the folder "NexSlice" and run the following commands to deploy the 5g core:
```bash[language=bash]
helm dependency update 5g_core/oai-5g-advance/
helm install 5gc 5g_core/oai-5g-advance/ -n nexslice
```
These commands update chart dependencies and deploy the full OAI 5G SA Core into your cluster.

To confirm the deployment status of the core components:
```bash[language=bash]
sudo k3s kubectl get pods -n nexslice 
```

<div align="center">
    <img src="fig/5gc.png" alt="AIDY-F2N">
</div>

2. Run monolothic oai-gnb
```bash[language=bash]
helm install gnb oai-gnb/ -n nexslice
```

3. Run oai-nrue
```bash[language=bash]
helm install nrue oai-nr-ue1/ -n nexslice
```
4. You can verify amf logs, to see gnb and ue connection

```bash[language=bash]
sudo k3s kubectl logs <oai-amf-pod> -n nexslice
```

5. You can verify that NR-UEs received an IP address using:

```bash[language=bash]
sudo k3s kubectl exec -it -n nexslice -c nr-ue $(sudo k3s kubectl get pods -n nexslice | grep oai-nr-ue | awk '{print $1}') -- ifconfig oaitun_ue1 |grep -E '(^|\s)inet($|\s)' | awk {'print $2'}
```
6. To confirm successful connection to the Internet:

```bash[language=bash]
sudo k3s kubectl exec -it -n nexslice -c nr-ue $(sudo k3s kubectl get pods -n nexslice | grep oai-nr-ue | awk '{print $1}') -- ping -I oaitun_ue1 -c4 google.fr
```

# Deployment2
enter to deployment2 folder, CU-DU split
1. Open a terminal inside the folder "NexSlice" and run the following commands to deploy the 5g core:
```bash[language=bash]
helm dependency update 5g_core/oai-5g-advance/
helm install 5gc 5g_core/oai-5g-advance/ -n nexslice
```
These commands update chart dependencies and deploy the full OAI 5G SA Core into your cluster.

To confirm the deployment status of the core components:
```bash[language=bash]
sudo k3s kubectl get pods -n nexslice 
```

<div align="center">
    <img src="fig/5gc.png" alt="AIDY-F2N">
</div>

2. Run oai-cu
```bash[language=bash]
helm install cu oai-cu/ -n nexslice
```

3. Run oai-du
```bash[language=bash]
helm install du oai-du/ -n nexslice
```

4. Run oai-nrue
```bash[language=bash]
helm install nrue oai-nr-ue1/ -n nexslice
```

5. You can verify amf logs, to see gnb and ue connection

```bash[language=bash]
sudo k3s kubectl logs <oai-amf-pod> -n nexslice
```

6. You can verify that NR-UEs received an IP address using:

```bash[language=bash]
sudo k3s kubectl exec -it -n nexslice -c nr-ue $(sudo k3s kubectl get pods -n nexslice | grep oai-nr-ue | awk '{print $1}') -- ifconfig oaitun_ue1 |grep -E '(^|\s)inet($|\s)' | awk {'print $2'}
```
7. To confirm successful connection to the Internet:

```bash[language=bash]
sudo k3s kubectl exec -it -n nexslice -c nr-ue $(sudo k3s kubectl get pods -n nexslice | grep oai-nr-ue | awk '{print $1}') -- ping -I oaitun_ue1 -c4 google.fr
```

# IAB
enter to IAB folder
1. Open a terminal inside the folder "NexSlice" and run the following commands to deploy the 5g core:
```bash[language=bash]
helm dependency update 5g_core/oai-5g-advance/
helm install 5gc 5g_core/oai-5g-advance/ -n nexslice
```
These commands update chart dependencies and deploy the full OAI 5G SA Core into your cluster.

To confirm the deployment status of the core components:
```bash[language=bash]
sudo k3s kubectl get pods -n nexslice 
```

<div align="center">
    <img src="fig/5gc.png" alt="AIDY-F2N">
</div>

2. Run oai-cu
```bash[language=bash]
helm install cu oai-cu/ -n nexslice
```

3. Run oai-du
```bash[language=bash]
helm install du oai-du/ -n nexslice
```

4. Run oai-nrue
```bash[language=bash]
helm install nrue oai-nr-ue1/ -n nexslice
```

5. Run oai-du2
```bash[language=bash]
helm install du2 oai-du2/ -n nexslice
```

6. Run oai-nrue2
```bash[language=bash]
helm install nrue2 oai-nr-ue2/ -n nexslice
```

7. You can verify amf logs, to see gnb and ue connection

```bash[language=bash]
sudo k3s kubectl logs <oai-amf-pod> -n nexslice
```

8. You can verify that NR-UEs received an IP address using:

```bash[language=bash]
sudo k3s kubectl exec -it -n nexslice -c nr-ue $(sudo k3s kubectl get pods -n nexslice | grep oai-nr-ue | awk '{print $1}') -- ifconfig oaitun_ue1 |grep -E '(^|\s)inet($|\s)' | awk {'print $2'}
```
9. To confirm successful connection to the Internet:

```bash[language=bash]
sudo k3s kubectl exec -it -n nexslice -c nr-ue $(sudo k3s kubectl get pods -n nexslice | grep oai-nr-ue | awk '{print $1}') -- ping -I oaitun_ue1 -c4 google.fr
```

10. Tests de métriques
```bash[language=bash]
sudo k3s kubectl exec -it -n nexslice -c nr-ue $(sudo k3s kubectl get pods -n nexslice | grep oai-nr-ue | awk '{print $1}') -- ping -I oaitun_ue1 -c20 google.fr

kubectl exec -n nexslice oai-nr-ue-685db5897b-nvbfp -- iperf3 -c 10.42.0.32 -B 12.1.1.2 -p 5206 -t 60 #iperf test
```


# Sidelink

# DSS

# Monitoring
To enable observability of the system, NexSlice integrates Prometheus for metrics collection and Grafana for real-time visualization of the cluster, network slices, and VNF behavior.

```bash[language=bash]
sudo k3s kubectl create ns monitoring
helm install monitoring monitoring/ -n monitoring
```

Now you should be able to access the Grafana dashboard. You can use port forwarding using the following command (Replace <grafana-pod-name> by the name of your grafana pod )

```bash[language=bash]
sudo k3s kubectl get pods -n monitoring
sudo k3s kubectl port-forward -n monitoring <grafana-pod-name> 3000 &
```

<div align="center">
    <img src="fig/monitoring.png" alt="OAI-RAN">
</div>


Make sure the port is allowed in the firewall to be accessed from your workstation.

You will be able to access Grafana from http://localhost:3000
```bash[language=bash]
User: admin
Password: prom-operator
```

<div align="center">
    <img src="fig/grafana.png" alt="OAI-RAN">
</div>

Go to Dashboards and click on it — you’ll find multiple dashboards covering the entire cluster, nodes, pods, etc. When selecting a dashboard, make sure to choose the correct namespace if applicable (**not default** — use NexSlice instead), and then select the pod whose resources you want to monitor.

## Lens UI
Once your cluster is ready, use Lens — a powerful Kubernetes IDE — to manage your cluster visually instead of using `kubectl` in the CLI.

1. **Download Lens**: [https://k8slens.dev/download](https://k8slens.dev/download)  
2. **Launch the application.**  
3. Lens will automatically detect your kubeconfig file (`~/.kube/config`).  
4. Click **“Add Cluster”** and select your cluster from the list.  
5. You're ready to view **workloads, logs, nodes, CPU/memory usage**, and much more — all in a visual interface.

<div align="center">
    <img src="fig/ui.png" alt="Lens">
</div>


## iPerf3 Throughput Test

1. Deploy iperf3 server using the following command : 
```bash[language=bash]
sudo k3s kubectl run iperf3 --image=maitaba/iperf3:latest
```

iperf3 pod acts as server which is listening to 100 ports from 5201 to 5301. By default, the iPerf3 server will listen to all active interfaces of the host for new connections. 


# Clean the cluster
To remove resources (pods, deployments, Helm charts, etc.), you can proceed as follows:
1. Delete Helm charts
```bash[language=bash]
helm ls -A   # List all Helm charts across namespaces
helm uninstall <chartName> -n <namespace>
```
This applies to all deployed charts such as: 5gc, cuup, cucp, du, monitoring, nrue1, nrue2, ueransim-gnb, ueransim-ue1, ueransim-ue2, ueransim-ue3

2. Delete resources applied with kubectl
```bash[language=bash]
sudo k3s kubectl delete -f <file> # Examples: metricserver.yaml, multus-cni/deployments/multus-daemonset-thick.yml
```

3. Remove a k3s agent (worker) node
```bash[language=bash]
sudo /usr/local/bin/k3s-agent-uninstall.sh
```

4. Remove the k3s server (control-plane) node
```bash[language=bash]
sudo /usr/local/bin/k3s-uninstall.sh
```

# Contact
- Yasser BRAHMI, abdenour-yasser.brahmi@telecom-sudparis.eu
