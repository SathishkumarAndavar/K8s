# 200 CKA Practice Questions

These are original hands-on practice scenarios based on common CKA and Kubernetes administrator interview patterns. They are **not** leaked, recalled, or official past-exam questions. Attempt each in a disposable cluster, record the commands you used, and validate the requested outcome before viewing any notes.

## Cluster architecture, installation, and administration (1–40)

1. Identify every control-plane component on a kubeadm control-plane node and state its responsibility.

    *   **Answer:** On a standard `kubeadm` cluster, the control plane components run as static Pods in the `kube-system` namespace.
        *   **`kube-apiserver`**: The front-end for the control plane. It exposes the Kubernetes API, processes requests, and validates them before persisting state in etcd.
        *   **`etcd`**: A consistent and highly-available key-value store used as Kubernetes' backing store for all cluster data.
        *   **`kube-scheduler`**: Watches for newly created Pods with no assigned node and selects a node for them to run on based on resource requirements, policies, and affinity rules.
        *   **`kube-controller-manager`**: Runs all the built-in Kubernetes controllers (e.g., Deployment controller, Node controller). These controllers watch the cluster state and work to move the current state towards the desired state.
    *   **Verification:**
        ```sh
        # List the static pods running on the control plane node
        kubectl get pods -n kube-system
        ```

2. Show how the API server discovers and persists a newly created Deployment.

    *   **Answer:** This is a multi-step process involving client interaction, authentication, authorization, admission control, and finally persistence.
        1.  **Client Request**: `kubectl` sends the `Deployment` manifest as an HTTP POST request to the `kube-apiserver`.
        2.  **Authentication**: The API server authenticates the user (e.g., via client certificate or token).
        3.  **Authorization**: It checks if the authenticated user is authorized to create Deployments in the specified namespace (e.g., via RBAC).
        4.  **Admission Control**: A series of admission controllers (mutating and validating) inspect the request. They can modify the object (e.g., inject a sidecar) or reject it if it violates policy (e.g., exceeds a `ResourceQuota`).
        5.  **Persistence**: If the request passes all checks, the API server writes the `Deployment` object into its backing data store, `etcd`.
        6.  **Response**: The API server sends a success response back to the client.
    *   **Verification:** You can trace this by increasing the API server's log level.
        ```sh
        # Use -v=9 on kubectl to see the HTTP request being made
        kubectl apply -f deployment.yaml -v=9

        # On the control plane node, you can inspect the API server logs
        kubectl logs kube-apiserver-controlplane -n kube-system
        ```

3. Find the etcd data directory and client certificate paths from a static Pod manifest.

    *   **Answer:** The `etcd` static Pod manifest is located at `/etc/kubernetes/manifests/etcd.yaml` on a `kubeadm` control-plane node. You can inspect this file to find the volume mounts and command arguments that specify these paths.
    *   **Verification:**
        ```sh
        # SSH into the control-plane node and inspect the manifest
        cat /etc/kubernetes/manifests/etcd.yaml
        ```

4. Take an etcd snapshot, verify its status, and explain where it must be stored securely.

    *   **Answer:** Use the `etcdctl` utility with the correct API version and credentials to create a snapshot. The snapshot is a single file containing a full backup of the etcd database. This file must be stored securely **off-cluster** (e.g., in a secure object storage bucket or an encrypted backup server), as it contains all cluster state, including Secrets.
    *   **Verification:**
        ```sh
        # Define credentials for etcdctl (paths from the etcd.yaml manifest)
        export ETCDCTL_API=3
        export ETCDCTL_ENDPOINTS=https://127.0.0.1:2379
        export ETCDCTL_CACERT=/etc/kubernetes/pki/etcd/ca.crt
        export ETCDCTL_CERT=/etc/kubernetes/pki/etcd/server.crt
        export ETCDCTL_KEY=/etc/kubernetes/pki/etcd/server.key

        # Take the snapshot and verify its integrity
        sudo etcdctl snapshot save /tmp/etcd-snapshot.db
        sudo etcdctl snapshot status /tmp/etcd-snapshot.db -w table
        ```

5. Restore an etcd snapshot to a new data directory in a single-control-plane lab.

    *   **Answer:** Restoring a snapshot is a destructive operation that replaces the cluster state. The general process is to stop the control plane, restore the data to a *new* directory, and reconfigure the `etcd` static Pod to use that new directory.
    *   **Verification:**
        1.  Stop the `kube-apiserver` and `etcd` static Pods by moving their manifests out of `/etc/kubernetes/manifests/`.
        2.  Run the restore command, pointing to a new data directory.
        3.  Update `/etc/kubernetes/manifests/etcd.yaml` to point its `hostPath` volume to the new restored directory.
        4.  Move the `etcd.yaml` and `kube-apiserver.yaml` manifests back into `/etc/kubernetes/manifests/`.
        5.  The kubelet will restart the control plane components. Verify cluster health with `kubectl get nodes` and `kubectl get pods -A`.
        ```sh
        # (On the control plane node)
        # Step 1: Stop the control plane
        sudo mv /etc/kubernetes/manifests/etcd.yaml /tmp/
        sudo mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/

        # Step 2: Restore to a new directory
        sudo etcdctl snapshot restore /tmp/etcd-snapshot.db --data-dir /var/lib/etcd-new

        # Step 3: Update etcd.yaml to use /var/lib/etcd-new
        sudo sed -i 's|/var/lib/etcd|/var/lib/etcd-new|g' /tmp/etcd.yaml

        # Step 4: Restart the control plane
        sudo mv /tmp/etcd.yaml /etc/kubernetes/manifests/
        sudo mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/

        # Step 5: Verify from a machine with kubectl
        kubectl get nodes
        ```

6. Diagnose an API server that is not becoming Ready after an etcd restore.

    *   **Answer:** After restoring etcd, check API-server static-manifest and container logs, etcd member health, and the certificate/endpoint configuration. Confirm `/var/lib/etcd` (or the restored directory) ownership and hostPath mapping, and ensure the API server can reach a healthy etcd endpoint.
    *   **Verification:**
        ```sh
        sudo mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/ 2>/dev/null
        sleep 5
        sudo mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/
        sudo crictl ps -a | grep kube-apiserver
        sudo crictl logs <api-server-container-id>
        ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key endpoint health
        ```
7. Explain why only the API server should directly access etcd.

    *   **Answer:** Only the API server should access etcd because etcd is the authoritative store and bypassing validation, authorization, admission, watch semantics, and backup compatibility would corrupt or expose cluster state. Clients use the API; expose no etcd service and restrict peer/client ports to control-plane nodes.
    *   **Verification:**
        ```sh
        sudo ss -lntp | grep -E '2379|2380'
        sudo iptables -L -n | grep 2379
        ```
8. Compare stacked and external-etcd high-availability topologies.

    *   **Answer:** A stacked etcd topology co-locates etcd with each control-plane node and shares node failure domains. External etcd uses separate nodes, gives independent failure domains and scaling, and requires more hosts and certificate management. Both need an odd etcd member count and a load-balanced Kubernetes API endpoint.
    *   **Verification:**
        ```sh
        kubectl get nodes -l node-role.kubernetes.io/control-plane
        ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --cacert=... --cert=... --key=... member list
        ```
9. Add a worker node using the supplied kubeadm join command.

    *   **Answer:** On the control-plane, obtain a join command with `kubeadm token create --print-join-command`; run it on the worker as root, then validate kubelet and node registration.
    *   **Verification:**
        ```sh
        kubeadm token create --print-join-command
        sudo <join-command>
        kubectl get nodes -w
        ```
10. Generate a new worker join command when the old token has expired.

    *   **Answer:** Create a fresh bootstrap token and print the complete join command. If required, also verify the discovery CA hash or CA certificate.
    *   **Verification:**
        ```sh
        kubeadm token create --ttl 24h --print-join-command
        openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt | openssl rsa -pubin -outform der 2>/dev/null | sha256sum
        ```
11. Upgrade a kubeadm control-plane node one supported minor version.

    *   **Answer:** Upgrade control-plane packages and kubeadm to the target minor, `kubeadm upgrade apply`, then drain, replace kubelet/kubectl packages, restart kubelet, and uncordon. Upgrade one minor at a time and review the kubeadm version-skew policy.
    *   **Verification:**
        ```sh
        sudo kubeadm upgrade plan
        sudo kubeadm upgrade apply v<X.Y.Z>
        sudo apt-mark hold kubelet kubectl kubeadm
        sudo apt-get install kubeadm=<target> kubelet=<target> kubectl=<target>
        sudo systemctl restart kubelet
        ```
12. Upgrade a worker node after the control plane.

    *   **Answer:** After upgrading the control plane, upgrade each worker's kubeadm/kubelet/kubectl packages and run `kubeadm upgrade node`; rotate the worker's certificates by kubelet if needed. Upgrade workers only after the control plane supports their version.
    *   **Verification:**
        ```sh
        sudo kubeadm upgrade node
        sudo apt-get install kubeadm=<target> kubelet=<target> kubectl=<target>
        sudo systemctl restart kubelet
        ```
13. Safely drain, upgrade, and uncordon a worker node.

    *   **Answer:** Cordon the node, drain workloads while respecting PDBs and local data, upgrade components, restart kubelet, uncordon, and verify readiness and Pods.
    *   **Verification:**
        ```sh
        kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
        # upgrade
        kubectl uncordon <node>
        kubectl get node <node>
        kubectl get pods -A -o wide | grep <node>
        ```
14. Explain when `--ignore-daemonsets` and `--delete-emptydir-data` are appropriate during drain.

    *   **Answer:** Use `--ignore-daemonsets` because draining need not evict DaemonSet-managed Pods that would immediately return. Use `--delete-emptydir-data` only when emptyDir contents are disposable and no workload state is stored there; otherwise refuse or back it up.
    *   **Verification:**
        ```sh
        kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
        ```
15. Cordon a node, prove new regular Pods do not schedule there, then uncordon it.

    *   **Answer:** Cordon prevents new Pods from being scheduled, while existing Pods remain. Verify the scheduler event or placement, then uncordon.
    *   **Verification:**
        ```sh
        kubectl cordon <node>
        kubectl create deployment <name> --image=<image> --replicas=<n>
        kubectl get pods -o wide
        kubectl describe pod <pod>
        kubectl uncordon <node>
        ```
16. Create a static Pod and locate its mirror Pod in the API.

    *   **Answer:** Create a manifest in `/etc/kubernetes/manifests`; kubelet creates it and exposes a mirror Pod in the API, whose name is suffixed by the node name.
    *   **Verification:**
        ```sh
        sudo cp pod.yaml /etc/kubernetes/manifests/
        kubectl get pods -A -o wide
        kubectl get pod <pod>-<node> -n kube-system
        ```
17. Diagnose why a static Pod manifest is not producing a running Pod.

    *   **Answer:** Check the manifest path, YAML and kubelet logs, kubelet configuration, file permissions, Pod phase, and runtime errors. Static Pods can only reference local Secret/ConfigMap differences and should not use normal API-deployed restart behavior.
    *   **Verification:**
        ```sh
        sudo ls -l /etc/kubernetes/manifests
        sudo kubelet --help >/dev/null 2>&1
        sudo journalctl -u kubelet -n 100 --no-pager
        sudo crictl pods
        ```
18. Find the kubelet configuration and inspect its active flags.

    *   **Answer:** On kubeadm nodes, kubelet reads `/var/lib/kubelet/config.yaml` plus drop-ins or systemd flags. Inspect effective startup settings and runtime configuration.
    *   **Verification:**
        ```sh
        sudo cat /var/lib/kubelet/config.yaml
        systemctl cat kubelet
        sudo systemctl show kubelet -p ExecStart
        ```
19. Check whether a node is using containerd and list its running containers with `crictl`.

    *   **Answer:** Verify containerd is active and its socket is configured, then use crictl to list containers and Pods.
    *   **Verification:**
        ```sh
        systemctl status containerd
        sudo crictl ps -a
        sudo crictl pods
        sudo crictl info
        ```
20. Explain the relationship between kubelet, CRI, and the  container runtime.

    *   **Answer:** Kubelet talks to the configured CRI implementation (for example containerd), and CRI translates Pod lifecycle operations into runtime calls. The runtime pulls images and manages namespaces, cgroups, containers, and sandboxes.
    *   **Verification:**
        ```sh
        systemctl cat kubelet | grep -E 'container-runtime|containerd|cri'
        sudo crictl info
        ```
21. Verify a node can reach the API server and identify the control-plane endpoint it uses.

    *   **Answer:** Verify DNS/IP routing to the control-plane endpoint, kubelet status and kubeconfig, and API TLS connectivity.
    *   **Verification:**
        ```sh
        kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}{"\n"}'
        curl -k -I $(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')/readyz
        sudo cat /var/lib/kubelet/kubeconfig
        ```
22. Rotate an expired kubelet client certificate in a kubeadm lab.

    *   **Answer:** On a kubeadm node, renew or bootstrap the kubelet certificate. Set `rotateCertificates: true` and restart kubelet; use `kubeadm certs renew` only for cluster PKI, not as a substitute for kubelet renewal.
    *   **Verification:**
        ```sh
        sudo grep rotateCertificates /var/lib/kubelet/config.yaml
        sudo systemctl restart kubelet
        sudo ls -l /var/lib/kubelet/pki
        kubectl get csr
        ```
23. Identify which certificates are nearing expiry and plan a safe renewal.

    *   **Answer:** Use `kubeadm certs check-expiration`, inventory every kubeconfig/PKI certificate, back up `/etc/kubernetes/pki`, renew in a maintenance window, and restart affected static Pods/services.
    *   **Verification:**
        ```sh
        sudo kubeadm certs check-expiration
        sudo cp -a /etc/kubernetes/pki /safe/backup/pki
        sudo kubeadm certs renew all
        ```
24. Explain the role of the cloud-controller-manager in a cloud cluster.

    *   **Answer:** The cloud-controller-manager reconciles Kubernetes objects with cloud-provider APIs, normally managing node lifecycle, routes, and cloud LoadBalancer Services. It runs outside legacy kube-controller-manager logic in cloud clusters.
    *   **Verification:**
        ```sh
        kubectl get pods -n kube-system | grep cloud-controller
        kubectl get nodes -o wide
        ```
25. Identify the CNI configuration directory and explain its effect on Pod networking.

    *   **Answer:** CNI binary and config locations are normally `/opt/cni/bin` and `/etc/cni/net.d`. The selected CNI config tells kubelet which plugin creates Pod interfaces and assigns addresses.
    *   **Verification:**
        ```sh
        sudo ls -l /opt/cni/bin /etc/cni/net.d
        sudo cat /etc/cni/net.d/*
        ```
26. Create a local kind or kubeadm lab with one control plane and two workers.

    *   **Answer:** For kind, create a multi-node config and `kind create cluster`; for kubeadm, use `kubeadm init` then join workers and install CNI. Verify all nodes and CoreDNS.
    *   **Verification:**
        ```sh
        kind create cluster --config=kind.yaml
        kubeadm init --pod-network-cidr=...
        kubectl get nodes -w
        kubectl get pods -n kube-system
        ```
27. Use `kubectl api-resources` to find the correct API group for a requested resource.

    *   **Answer:** Use `kubectl api-resources` to find the resource, short name, namespaced scope, and API group; then test `kubectl get <resource>.<group> -A`.
    *   **Verification:**
        ```sh
        kubectl api-resources | grep -i <name>
        kubectl api-resources --api-group=<group>
        ```
28. Show the Kubernetes server and client versions and explain version-skew concerns.

    *   **Answer:** Show client/server versions and compare supported skew: generally client-server skew is limited, kubelet matches the supported minor window, and kubeadm upgrades one minor at a time.
    *   **Verification:**
        ```sh
        kubectl version
        kubeadm version
        kubelet --version
        ```
29. Identify the current context and switch to a named context safely.

    *   **Answer:** Inspect the current context and exact kubeconfig entries, then switch only after verifying the destination cluster.
    *   **Verification:**
        ```sh
        kubectl config current-context
        kubectl config get-contexts
        kubectl config use-context <name>
        kubectl cluster-info
        ```
30. Set the default namespace for the current context and undo the change.

    *   **Answer:** Set or unset the namespace field in the current context, preserving the original context for undo.
    *   **Verification:**
        ```sh
        kubectl config set-context --current --namespace=<ns>
        kubectl config set-context --current --namespace=default
        ```
31. Explain how a Lease is used for node heartbeats and leader election.

    *   **Answer:** A Lease in `kube-node-lease` is periodically renewed by kubelet for node heartbeat status. Components such as controllers/schedulers also use Lease objects for leader election, with one lock holder.
    *   **Verification:**
        ```sh
        kubectl get leases -A
        kubectl describe lease <name> -n <ns>
        kubectl get nodes
        ```
32. Find the current leader-election Lease for a control-plane component.

    *   **Answer:** List Lease objects in `kube-system` and inspect `holderIdentity`; scheduler and controller-manager may store separate locks.
    *   **Verification:**
        ```sh
        kubectl get leases -n kube-system
        kubectl get lease kube-scheduler -n kube-system -o yaml
        kubectl get lease kube-controller-manager -n kube-system -o yaml
        ```
33. Compare cgroup v1 and cgroup v2 implications for a Kubernetes node.

    *   **Answer:** cgroup v2 is a unified hierarchy and is the modern default; cgroup v1 uses separate controllers. Kubernetes/runtime versions must support the chosen mode, and metrics, PID limits, and eviction behavior differ.
    *   **Verification:**
        ```sh
        stat -fc %T /sys/fs/cgroup
        cat /proc/cgroups
        kubectl describe node <node>
        ```
34. Inspect node capacity, allocatable resources, and system-reserved pressure.

    *   **Answer:** Node capacity is hardware/kernel-reported, allocatable subtracts reserved or unavailable resources, and kubelet/system-reserved values determine Pod pressure budget.
    *   **Verification:**
        ```sh
        kubectl get node <node> -o yaml | grep -A15 -E 'capacity|allocatable'
        kubectl describe node <node>
        kubectl top node
        ```
35. Create a taint that reserves a node for a platform workload.

    *   **Answer:** Add a taint key/value/effect to reserve a node; workloads need a matching toleration and usually an affinity or selector.
    *   **Verification:**
        ```sh
        kubectl taint nodes <node> dedicated=platform:NoSchedule
        kubectl describe node <node> | grep Taints
        ```
36. Configure a node label and schedule a matching Pod.

    *   **Answer:** Label the node and use `nodeSelector` or affinity. Verify placement and remove the label if testing only.
    *   **Verification:**
        ```sh
        kubectl label node <node> disk=ssd --overwrite
        kubectl run test --image=<image> --overrides='{"spec":{"nodeSelector":{"disk":"ssd"}}}'
        ```
37. Explain the control-plane failure domains that matter for multi-zone clusters.

    *   **Answer:** Control-plane failure domains include control-plane node/rack/AZ, etcd quorum, API load balancer, and network zone; distribute members and protect quorum. Multi-zone workers need topology-aware storage/network and Pod spread.
    *   **Verification:**
        ```sh
        kubectl get nodes -L topology.kubernetes.io/zone
        kubectl get endpointslices -A
        ```
38. Plan an etcd backup and restore drill with a stated RPO and RTO.

    *   **Answer:** Choose RPO from snapshot frequency and RTO from restore testing, encrypt and off-cluster-store snapshots, test restore, and document restore owner/health checks. Automate, monitor, and rotate.
    *   **Verification:**
        ```sh
        ETCDCTL_API=3 etcdctl snapshot save /secure/backup.db
        etcdctl snapshot status /secure/backup.db -w table
        ```
39. List the cluster add-ons required for DNS, metrics, and network policy in a minimal cluster.

    *   **Answer:** A minimal cluster needs CoreDNS, CNI, metrics-server for `kubectl top`/CPU HPA, and a network-policy-capable CNI. Ingress and CSI are optional feature add-ons.
    *   **Verification:**
        ```sh
        kubectl get pods -n kube-system
        kubectl get ds,deploy -A
        ```
40. Explain how to verify the health of the control plane without relying only on `kubectl get nodes`.

    *   **Answer:** Combine static-Pod health, API health, etcd health, component status, logs, node readiness, and service reachability.
    *   **Verification:**
        ```sh
        kubectl get --raw=/healthz
        kubectl get --raw=/readyz
        kubectl get nodes -o wide
        kubectl get pods -n kube-system
        ```

## Workloads, Pods, and lifecycle (41–80)

41. Create a Pod from a manifest and inspect all of its status conditions.

    *   **Answer:** Create the manifest, then inspect Pod spec, conditions, events, logs, and container statuses.
    *   **Verification:**
        ```sh
        kubectl apply -f pod.yaml
        kubectl get pod <pod> -o wide
        kubectl describe pod <pod>
        kubectl get pod <pod> -o jsonpath='{.status.conditions}'
        ```
42. Create a Deployment with three replicas and verify its ReplicaSet ownership.

    *   **Answer:** Create a Deployment and trace its ReplicaSet owner via `ownerReferences`, then Pod ownership.
    *   **Verification:**
        ```sh
        kubectl create deployment app --image=<image> --replicas=3
        kubectl get rs,po -o wide
        kubectl get rs <rs> -o jsonpath='{.metadata.ownerReferences}'
        ```
43. Perform a rolling update and watch the old and new ReplicaSets.

    *   **Answer:** Start the rollout, watch Deployment/ReplicaSets/Pods, and correlate ReplicaSet revisions and image values.
    *   **Verification:**
        ```sh
        kubectl set image deploy/app app=<new-image>
        kubectl rollout status deploy/app -w
        kubectl get rs -w
        ```
44. Pause a Deployment rollout, make a second change, then resume it.

    *   **Answer:** Pause after a revision change, apply the second change, verify `paused=true`, then resume and watch the rollout.
    *   **Verification:**
        ```sh
        kubectl rollout pause deploy/app
        kubectl set image deploy/app ...
        kubectl rollout resume deploy/app
        ```
45. Roll back a failed Deployment to the previous revision.

    *   **Answer:** Inspect rollout history and revert to the previous revision or a specific revision, then verify all Pods are healthy.
    *   **Verification:**
        ```sh
        kubectl rollout history deploy/app
        kubectl rollout undo deploy/app --to-revision=<n>
        kubectl rollout status deploy/app
        ```
46. Configure `maxSurge` and `maxUnavailable` for a zero-downtime rollout.

    *   **Answer:** Set `strategy.rollingUpdate.maxSurge` and `maxUnavailable` so capacity and availability meet the SLO. `maxUnavailable: 0` avoids unplanned unavailable replicas, while surge is extra capacity.
    *   **Verification:**
        ```sh
        kubectl patch deploy/app --type merge -p '{"spec":{"strategy":{"type":"RollingUpdate","rollingUpdate":{"maxSurge":"25%","maxUnavailable":0}}}}'
        kubectl rollout status deploy/app
        ```
47. Explain why a Deployment is preferred over individually managed Pods for a stateless API.

    *   **Answer:** A Deployment provides declarative desired state, ReplicaSet replacement, rolling updates, rollback, and scale semantics for stateless replicas; bare Pods lack self-healing and rollout management.
    *   **Verification:**
        ```sh
        kubectl get deploy,rs,po
        ```
48. Create a StatefulSet with a headless Service and one PVC per replica.

    *   **Answer:** Use a StatefulSet with an ordered identity and a headless Service (`clusterIP: None`), plus `volumeClaimTemplates`. Verify stable podnames and per-replica PVCs.
    *   **Verification:**
        ```sh
        kubectl apply -f sts.yaml
        kubectl get sts,pvc,po -o wide
        ```
49. Scale a StatefulSet down and explain what happens to its PVCs.

    *   **Answer:** Scaling down removes Pod identities in reverse order and does not delete StatefulSet PVCs. Retention is useful for data recovery; delete PVCs explicitly only after backup/approval.
    *   **Verification:**
        ```sh
        kubectl scale sts/app --replicas=1
        kubectl get sts,pvc,po
        ```
50. Create a DaemonSet that runs a log agent on all Linux worker nodes.

    *   **Answer:** Create a Linux-node DaemonSet that uses tolerations only for intended taints and verify one eligible Pod per node.
    *   **Verification:**
        ```sh
        kubectl apply -f ds.yaml
        kubectl get ds,pods -A -o wide
        ```
51. Restrict a DaemonSet to a selected node pool.

    *   **Answer:** Use node labels with `nodeSelector` or `requiredDuringSchedulingIgnoredDuringExecution` affinity in the DaemonSet Pod spec.
    *   **Verification:**
        ```sh
        kubectl label node <pool-node> role=logs=true
        kubectl apply -f ds.yaml
        ```
52. Create a Job that runs to completion and inspect its completion status.

    *   **Answer:** Create a Job and monitor `succeeded`, `failed`, completions, and Job conditions.
    *   **Verification:**
        ```sh
        kubectl apply -f job.yaml
        kubectl wait --for=condition=Complete job/<job> --timeout=300s
        kubectl get job,po
        ```
53. Configure a Job with retries, backoff, and a deadline.

    *   **Answer:** Set `backoffLimit`, `activeDeadlineSeconds`, and restartPolicy. Backoff applies to Pods/retries; deadlines stop active execution.
    *   **Verification:**
        ```sh
        kubectl apply -f job.yaml
        kubectl describe job <job>
        kubectl get pods
        ```
54. Create a CronJob that runs every five minutes without overlapping executions.

    *   **Answer:** Use a CronJob schedule, e.g. `*/5 * * * *`, and `concurrencyPolicy: Forbid` to prevent overlap.
    *   **Verification:**
        ```sh
        kubectl apply -f cronjob.yaml
        kubectl get cronjob
        kubectl get jobs
        ```
55. Suspend a CronJob, inspect its history, and resume it.

    *   **Answer:** Suspend the CronJob, inspect Jobs/history and active status, then resume with `spec.suspend: false`.
    *   **Verification:**
        ```sh
        kubectl patch cronjob <name> -p '{"spec":{"suspend":true}}'
        kubectl get jobs
        kubectl patch cronjob <name> -p '{"spec":{"suspend":false}}'
        ```
56. Configure automatic cleanup for finished Jobs using TTL.

    *   **Answer:** Set `ttlSecondsAfterFinished` on the Job. A controller deletes eligible finished Job objects after the TTL.
    *   **Verification:**
        ```sh
        kubectl apply -f job.yaml
        kubectl get jobs -w
        ```
57. Explain the difference between a Pod restart and controller-created replacement Pod.

    *   **Answer:** Container restart keeps the same Pod and container identity. Controller replacement creates a new Pod due to eviction, deletion, or unrecoverable failure and may get a new IP.
    *   **Verification:**
        ```sh
        kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[*].restartCount}{"\n"}'
        kubectl get rs,deploy
        ```
58. Create an init container that blocks startup until a dependency is reachable.

    *   **Answer:** An init container runs to completion before app containers and can poll a dependency. Use retries/sleep and do not mask readiness with liveness.
    *   **Verification:**
        ```sh
        kubectl apply -f pod.yaml
        kubectl get pod <pod> -o jsonpath='{.status.initContainerStatuses}'
        ```
59. Add a sidecar container and explain shared network and volume behavior inside a Pod.

    *   **Answer:** Containers share Pod IP and network namespace, can communicate over localhost, and share explicitly mounted volumes; process/cgroup/container filesystem isolation remains.
    *   **Verification:**
        ```sh
        kubectl exec pod/<pod> -c <container> -- cat <file>
        kubectl describe pod <pod>
        ```
60. Add liveness, readiness, and startup probes to a slow-starting service.

    *   **Answer:** Configure startup probe for initial slowness, readiness to control endpoints, and liveness for crash recovery with appropriate thresholds and periods.
    *   **Verification:**
        ```sh
        kubectl apply -f pod.yaml
        kubectl describe pod <pod>
        kubectl get pod <pod> -o yaml
        ```
61. Demonstrate why a failing readiness probe removes an endpoint without restarting the container.

    *   **Answer:** A failed readiness probe removes the Pod from Service endpoints but does not restart the container. Liveness controls restart; startup gates both.
    *   **Verification:**
        ```sh
        kubectl patch pod <pod> --type merge -p '{...}' 2>/dev/null
        kubectl get endpointslice
        ```
62. Diagnose a liveness probe that causes `CrashLoopBackOff`.

    *   **Answer:** Check liveness probe timing, endpoint, command, and logs; a probe against a long startup or wrong port repeatedly kills containers.
    *   **Verification:**
        ```sh
        kubectl describe pod <pod>
        kubectl logs <pod> --previous
        ```
63. Use an ephemeral container to debug a distroless application container.

    *   **Answer:** Run an ephemeral debug container on the target Pod, sharing namespaces according to Kubernetes debug behavior.
    *   **Verification:**
        ```sh
        kubectl debug <pod> -it --image=<debug-image> --target=<app-container> -- sh
        ```
64. Explain the limitations of ephemeral containers for resource and port changes.

    *   **Answer:** Ephemeral containers cannot change existing resources, ports, command, or immutable Pod spec fields and are generally not suitable as persistent sidecars.
    *   **Verification:**
        ```sh
        kubectl debug <pod> -it --image=<debug-image> -- sh
        ```
65. Configure graceful termination with `terminationGracePeriodSeconds` and a `preStop` hook.

    *   **Answer:** Set termination grace and implement `preStop` to drain/notify dependencies. The kubelet sends SIGTERM, then SIGKILL after the grace period.
    *   **Verification:**
        ```sh
        kubectl delete pod <pod> --grace-period=30 --wait=false
        kubectl describe pod <pod>
        ```
66. Explain Pod phases versus container states and readiness conditions.

    *   **Answer:** Pod phase is coarse lifecycle state; container statuses are per-container running/waiting/terminated; Ready conditions summarize probes and Pod readiness, and can differ from phase.
    *   **Verification:**
        ```sh
        kubectl get pod <pod> -o jsonpath='{.status.phase}{"\n"}{.status.containerStatuses}{"\n"}{.status.conditions}'
        ```
67. Create a Pod with a custom hostname and subdomain and inspect DNS results.

    *   **Answer:** Set `hostname` and `subdomain`, and use a matching headless Service for `hostname.subdomain.namespace.svc.cluster.local` DNS records.
    *   **Verification:**
        ```sh
        kubectl apply -f pod.yaml
        kubectl exec <pod> -- getent hosts <pod>.headless.default.svc.cluster.local
        ```
68. Identify the QoS class of Pods with Guaranteed, Burstable, and BestEffort resources.

    *   **Answer:** Guaranteed: every container requests=limits for CPU/memory; Burstable: some resources requested/limited without Guaranteed rules; BestEffort: no requests or limits.
    *   **Verification:**
        ```sh
        kubectl get pod <pod> -o jsonpath='{.status.qosClass}{"\n"}'
        kubectl describe pod <pod>
        ```
69. Use the Downward API to inject a Pod name and label into a container.

    *   **Answer:** Use the Downward API `fieldRef` for Pod name and label `metadata.labels['key']` (labels require volume-based downward API unless projected) and inspect environment/files.
    *   **Verification:**
        ```sh
        kubectl apply -f pod.yaml
        kubectl exec <pod> -- sh -c 'env | grep POD'
        ```
70. Use a ConfigMap as an environment source and as a mounted volume.

    *   **Answer:** Reference a ConfigMap with `envFrom` or `configMapKeyRef` for environment variables and `configMap` volume for files.
    *   **Verification:**
        ```sh
        kubectl create configmap app --from-literal=x=y --from-file=app.conf
        kubectl apply -f pod.yaml
        ```
71. Explain when a ConfigMap volume update is visible and when an environment variable update is not.

    *   **Answer:** Mounted ConfigMap values update periodically as the kubelet syncs, but environment variables are captured at container start and require a restart or replacement to change.
    *   **Verification:**
        ```sh
        kubectl exec <pod> -- cat /config/app.conf
        kubectl exec <pod> -- env
        ```
72. Create a Secret and mount it as a read-only file.

    *   **Answer:** Create a Secret and mount it read-only with a Secret volume or env reference; prefer projected/short-lived credentials and RBAC.
    *   **Verification:**
        ```sh
        kubectl create secret generic app-secret --from-literal=password=<value>
        kubectl apply -f pod.yaml
        ```
73. Configure a Pod with resource requests, limits, and an `emptyDir` size limit.

    *   **Answer:** Set container requests and limits and an `emptyDir.sizeLimit`; emptyDir sizeLimit is enforced by filesystem semantics where supported and is not physical disk isolation on every runtime.
    *   **Verification:**
        ```sh
        kubectl apply -f pod.yaml
        kubectl describe pod <pod>
        ```
74. Diagnose a Pod evicted for ephemeral-storage pressure.

    *   **Answer:** Check node ephemeral-storage pressure, container filesystem usage, logs/events, and evicted Pods; clean known caches/logs or increase node/storage capacity safely.
    *   **Verification:**
        ```sh
        kubectl describe pod <pod>
        kubectl get ev <pod>
        kubectl describe node <node>
        ```
75. Create a PodDisruptionBudget and explain voluntary versus involuntary disruption.

    *   **Answer:** A PDB limits voluntary disruptions (drains/evictions) while not protecting from involuntary node failures or runtime faults. `minAvailable` or `maxUnavailable` sets availability.
    *   **Verification:**
        ```sh
        kubectl apply -f pdb.yaml
        kubectl get pdb
        ```
76. Drain a node containing a PDB-protected Deployment and interpret the result.

    *   **Answer:** Drain obeys PDB and may block or timeout eviction. Inspect PDB allowed disruptions and which replica blocks it, then scale or fix availability before retrying.
    *   **Verification:**
        ```sh
        kubectl drain <node> --ignore-daemonsets --delete-emptydir-data --timeout=60s
        kubectl get pdb
        ```
77. Use `kubectl debug node/<node>` to investigate a node, if the cluster permits it.

    *   **Answer:** Use node debug to mount host namespaces where allowed; this is privileged and should be policy-controlled.
    *   **Verification:**
        ```sh
        kubectl debug node/<node> -it --image=<debug-image> -- chroot /host
        ```
78. Explain why a bare Pod is unsuitable for long-running production work.

    *   **Answer:** A bare Pod has no controller for replacement, scaling, rolling update, or rollback; production workloads should use Deployment, StatefulSet, DaemonSet, Job, or CronJob.
    *   **Verification:**
        ```sh
        kubectl get pod <pod> -o yaml
        ```
79. Configure a multi-container Pod that shares an `emptyDir` volume.

    *   **Answer:** Mount the same `emptyDir` at different container paths; it is Pod-lifetime storage and disappears with the Pod.
    *   **Verification:**
        ```sh
        kubectl apply -f pod.yaml
        kubectl exec pod/<pod> -c app1 -- sh -c 'echo hi >/work/message'
        ```
80. Given a Pod stuck in `ContainerCreating`, isolate whether the cause is image, volume, CNI, or runtime related.

    *   **Answer:** Describe events and verify image, volume/PV/PVC, CNI sandbox, and runtime. `ContainerCreating` is before container start, so distinguish attach/mount/runtime/sandbox failures.
    *   **Verification:**
        ```sh
        kubectl describe pod <pod>
        kubectl get pvc,pv
        sudo journalctl -u kubelet -n 100
        ```

## Scheduling, resources, and autoscaling (81–115)

81. Explain the scheduler filter and score phases with one example constraint for each.

    *   **Answer:** Filtering removes nodes that cannot satisfy hard requirements (resources, taints, affinity, volume topology). Scoring ranks remaining nodes (spread, requested resources, affinity, plugins).
    *   **Verification:**
        ```sh
        kubectl describe pod <pending>
        kubectl get nodes
        ```
82. Diagnose a Pending Pod with `Insufficient cpu` events.

    *   **Answer:** Check scheduler events for CPU request vs allocatable and node capacity. Optionally reduce requests, add nodes, or adjust quotas/taints.
    *   **Verification:**
        ```sh
        kubectl describe pod <pod>
        kubectl top node
        kubectl get node -o custom-columns=NAME:.metadata.name,CPU:.status.allocatable.cpu
        ```
83. Schedule a Pod only on nodes labeled `disk=ssd`.

    *   **Answer:** Label nodes and use `nodeSelector` or required node affinity.
    *   **Verification:**
        ```sh
        kubectl label node <node> disk=ssd
        kubectl apply -f pod.yaml
        kubectl get pod -o wide
        ```
84. Use required node affinity to choose a zone and preferred affinity to favor a node type.

    *   **Answer:** Use `requiredDuringSchedulingIgnoredDuringExecution` for the zone and `preferredDuringSchedulingIgnoredDuringExecution` for node type.
    *   **Verification:**
        ```sh
        kubectl apply -f pod.yaml
        kubectl get pod -o wide
        ```
85. Create a Pod anti-affinity rule that spreads replicas by hostname.

    *   **Answer:** Use Pod anti-affinity `required` or `preferred` with `topologyKey: kubernetes.io/hostname` and matching labels to spread replicas.
    *   **Verification:**
        ```sh
        kubectl apply -f pod.yaml
        kubectl get po -o wide
        ```
86. Taint a node with `NoSchedule` and add the minimum needed toleration.

    *   **Answer:** A taint blocks ordinary Pods; add a matching toleration to the Pod (with matching key/effect and optional value/operator).
    *   **Verification:**
        ```sh
        kubectl taint nodes <node> dedicated=platform:NoSchedule
        kubectl apply -f pod.yaml
        ```
87. Compare `NoSchedule`, `PreferNoSchedule`, and `NoExecute` taint effects.

    *   **Answer:** `NoSchedule` rejects new Pods, `PreferNoSchedule` soft-avoids, and `NoExecute` rejects new Pods and evicts non-tolerating existing Pods.
    *   **Verification:**
        ```sh
        kubectl describe node <node> | grep Taints
        ```
88. Evict existing Pods with a `NoExecute` taint and a bounded `tolerationSeconds`.

    *   **Answer:** Use `NoExecute` and a bounded tolerationSeconds on critical Pods to allow graceful eviction and taint-based drain.
    *   **Verification:**
        ```sh
        kubectl taint nodes <node> maintenance=true:NoExecute
        kubectl get pods -A -o wide
        ```
89. Use `topologySpreadConstraints` to spread an application across zones.

    *   **Answer:** Set `topologySpreadConstraints` with topology key zone and `maxSkew`, label selector, and schedule policy.
    *   **Verification:**
        ```sh
        kubectl apply -f pod.yaml
        kubectl get po -o wide
        ```
90. Explain `DoNotSchedule` versus `ScheduleAnyway` for topology spread.

    *   **Answer:** `DoNotSchedule` is `WhenUnsatisfiable: DoNotSchedule`; `ScheduleAnyway` prefers the constraint and tolerates imbalance. It is not a guaranteed topology.
    *   **Verification:**
        ```sh
        kubectl get pod -o yaml | grep -A12 topologySpreadConstraints
        ```
91. Define a PriorityClass for a platform-critical workload.

    *   **Answer:** Create a PriorityClass, reference `priorityClassName`, and ensure the platform workload is authorized to use it. Avoid granting high priority broadly.
    *   **Verification:**
        ```sh
        kubectl create priorityclass platform-critical --value=100000 --global-default=false --description='...'
        kubectl apply -f pod.yaml
        ```
92. Explain why preemption may still fail to schedule a high-priority Pod.

    *   **Answer:** Preemption can be blocked by PDB, anti-affinity, taint/toleration, scheduling gate, no suitable lower-priority victim, or Pod affinity constraints.
    *   **Verification:**
        ```sh
        kubectl describe pod <pod>
        kubectl get pdb -A
        ```
93. Configure a Pod with an explicit `preemptionPolicy: Never` and explain the trade-off.

    *   **Answer:** `preemptionPolicy: Never` means the Pod waits for resources instead of displacing lower-priority Pods; it reduces disruption but may remain Pending.
    *   **Verification:**
        ```sh
        kubectl apply -f pod.yaml
        kubectl describe pod <pod>
        ```
94. Use a ResourceQuota to cap namespace CPU, memory, and object count.

    *   **Answer:** Create a Namespace, ResourceQuota and workloads; quotas count objects and aggregate requests/limits according to configured fields.
    *   **Verification:**
        ```sh
        kubectl create ns <ns>
        kubectl create quota -n <ns> ...
        kubectl describe quota -n <ns>
        ```
95. Use a LimitRange to set default container requests and limits.

    *   **Answer:** A LimitRange can default or constrain container/PVC requests and limits. Defaults apply only when a Pod omits values.
    *   **Verification:**
        ```sh
        kubectl apply -f limitrange.yaml
        kubectl describe limitrange -n <ns>
        ```
96. Diagnose a rejected Pod caused by ResourceQuota or LimitRange.

    *   **Answer:** Describe the rejected Pod and namespace quota/events. A ResourceQuota can reject create; LimitRange may reject invalid or missing values.
    *   **Verification:**
        ```sh
        kubectl describe pod <pod>
        kubectl describe quota -n <ns>
        kubectl describe limitrange -n <ns>
        ```
97. Explain how resource requests influence scheduling and HPA CPU utilization.

    *   **Answer:** Scheduling uses requests, not actual usage. HPA CPU utilization compares usage metrics against the requested CPU; no CPU request often makes utilization unknown.
    *   **Verification:**
        ```sh
        kubectl top pod
        kubectl get hpa
        ```
98. Create an HPA targeting a Deployment using `autoscaling/v2`.

    *   **Answer:** Create an HPA in `autoscaling/v2` with CPU or custom metrics and verify targets/current/desired.
    *   **Verification:**
        ```sh
        kubectl autoscale deploy app --cpu-percent=70 --min=2 --max=10
        kubectl get hpa app -w
        ```
99. Diagnose an HPA with unknown CPU metrics.

    *   **Answer:** Unknown metrics usually mean metrics-server/Metrics API outage or missing resource requests/incorrect service metrics. Check HPA conditions and APIService.
    *   **Verification:**
        ```sh
        kubectl get hpa
        kubectl describe hpa <name>
        kubectl get apiservice v1beta1.metrics.k8s.io
        ```
100. Configure HPA scale-up and scale-down behavior to reduce flapping.

    *   **Answer:** Configure HPA `behavior.scaleUp` and `scaleDown` policies, stabilization windows, and percentage/pod limits to reduce flapping.
    *   **Verification:**
        ```sh
        kubectl apply -f hpa.yaml
        kubectl describe hpa <name>
        ```
101. Explain what happens when several HPA metrics recommend different replica counts.

    *   **Answer:** HPA evaluates metrics and chooses the largest desired replica count among metrics that indicate scale-up or scale-down, subject to behavior policies and bounds.
    *   **Verification:**
        ```sh
        kubectl get hpa -o yaml
        ```
102. Explain when VPA recommendation-only mode is safer than automatic updates.

    *   **Answer:** Recommendation-only VPA avoids automatic Pod restarts and is safer for stateful, latency-sensitive, or poorly tested workloads; recommendations guide requests manually.
    *   **Verification:**
        ```sh
        kubectl get verticalpodautoscalers
        ```
103. Combine HPA and node autoscaling and describe the event sequence under load.

    *   **Answer:** HPA observes load, creates or scales Pods; scheduling and cluster autoscaler jointly add nodes if Pods remain Pending. Scale-down waits for stabilization and safe eviction.
    *   **Verification:**
        ```sh
        kubectl get hpa,pods,nodes -w
        ```
104. Diagnose a Pod that remains Pending even though node CPU usage looks low.

    *   **Answer:** Low actual CPU does not imply capacity for the requested CPU. Check allocatable, taints, affinity, topology, PDB/scheduler gates, storage, and admission quota.
    *   **Verification:**
        ```sh
        kubectl describe pod <pod>
        kubectl get node -o custom-columns=NAME:.metadata.name,ALLOCATABLE:.status.allocatable.cpu
        ```
105. Explain Pod overhead and when it affects scheduling.

    *   **Answer:** Pod overhead is runtime-added resource cost from Pod-level infrastructure; scheduler subtracts it by including overhead in the Pod's effective request.
    *   **Verification:**
        ```sh
        kubectl get pod <pod> -o jsonpath='{.spec.overhead}{"\n"}{.status.qosClass}'
        ```
106. Reserve CPU and memory for kubelet and system daemons on a node.

    *   **Answer:** Set kubelet `systemReserved` and `kubeReserved` and optionally `evictionHard`, then reserve on node systemd and verify allocatable.
    *   **Verification:**
        ```sh
        sudo systemctl cat kubelet
        sudo grep -E 'kubeReserved|systemReserved|evictionHard' /var/lib/kubelet/config.yaml
        ```
107. Identify node memory, disk, PID, and network pressure conditions.

    *   **Answer:** Node pressure Conditions include MemoryPressure, DiskPressure, PIDPressure, and network plugin/node reachability status. Inspect status and kubelet logs.
    *   **Verification:**
        ```sh
        kubectl describe node <node>
        kubectl get node <node> -o jsonpath='{.status.conditions}'
        ```
108. Tune a workload request after observing OOMKills and throttling.

    *   **Answer:** Correlate OOMKill/restarts with memory request/limits and throttling with CPU metrics/usage. Set requests near observed usage and limits based on burst/SLO.
    *   **Verification:**
        ```sh
        kubectl describe pod <pod>
        kubectl top pod <pod>
        kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[*].restartCount}'
        ```
109. Explain the difference between descheduling and scheduling.

    *   **Answer:** Scheduling places new workloads on nodes; descheduling removes/evicts existing Pods so the scheduler can place them more evenly or onto compliant nodes.
    *   **Verification:**
        ```sh
        kubectl get pods -A -o wide
        ```
110. Use the descheduler safely to rebalance an underutilized cluster.

    *   **Answer:** Run descheduler in dry-run/report mode first, restrict namespaces and policies, respect PDB/priority/taints, and monitor evictions.
    *   **Verification:**
        ```sh
        kubectl apply -f descheduler.yaml
        kubectl get pods -A -w
        ```
111. Explain gang scheduling and why the default scheduler does not provide it as a core primitive.

    *   **Answer:** Gang scheduling ensures all Pods of a group are placeable together or none start. The default scheduler schedules Pods individually and does not atomically reserve a gang.
    *   **Verification:**
        ```sh
        kubectl get pods -l gang=<name> -o wide
        ```
112. Diagnose volume topology preventing a Pod from scheduling.

    *   **Answer:** Check provisioner/StorageClass topology, allowed topologies, node labels, CSI events, and PV node affinity. Unbound or topology mismatch leaves a Pod Pending.
    *   **Verification:**
        ```sh
        kubectl describe pod <pod>
        kubectl describe pvc <pvc>
        kubectl describe pv
        ```
113. Explain how `WaitForFirstConsumer` participates in scheduling decisions.

    *   **Answer:** `WaitForFirstConsumer` delays PVC binding until Pod scheduling chooses a node, so PV topology and node affinity are considered together.
    *   **Verification:**
        ```sh
        kubectl get sc -o wide
        kubectl describe pvc <pvc>
        ```
114. Use `kubectl top` and explain what it does not tell you about requests.

    *   **Answer:** `kubectl top` reports recent CPU/memory usage from metrics-server. It does not show reservations, all-time usage, throttling, QoS, or guaranteed capacity.
    *   **Verification:**
        ```sh
        kubectl top pod -A
        kubectl top node
        ```
115. Build a checklist for a Pod that is unschedulable due to multiple constraints.

    *   **Answer:** Build a checklist: requests/limits, quota, nodes, taints/tolerations, affinity/anti-affinity, topology spread, scheduling gates, runtime, PDB, and volume topology.
    *   **Verification:**
        ```sh
        kubectl describe pod <pod>
        kubectl get events --sort-by=.lastTimestamp
        ```
115a. Configure a Pod with `podSchedulingGate` and explain how an external controller would use it to manage scheduling readiness.

    *   **Answer:** A `schedulingGate` keeps a Pod unscheduled until controllers remove the gate, allowing external admission/readiness (dependencies, quotas, placement).
    *   **Verification:**
        ```sh
        kubectl apply -f gated-pod.yaml
        kubectl patch pod <pod> --type=json -p='[{"op":"remove","path":"/spec/schedulingGates"}]'
        ```
115b. Explain the concept of "gang scheduling" and how it can be implemented using a custom scheduler or framework plugins.

    *   **Answer:** Gang scheduling can be implemented with a custom scheduler/framework such as Volcano/Kueue or custom resource controllers that atomically place or gate Pods.
    *   **Verification:**
        ```sh
        kubectl get pods -l gang=<name> -o wide
        ```
115c. Describe a scenario where resource bin packing is desirable and how to encourage it via scheduler configuration.

    *   **Answer:** Bin packing helps dense workloads on a few nodes to reduce cost or leave nodes available for burst. Encourage via tighter affinity/spread removal and node autoscaler policy, balancing disruption.
    *   **Verification:**
        ```sh
        kubectl get pods -A -o wide
        ```
115d. Diagnose a node under `MemoryPressure` and explain how node-pressure eviction works.

    *   **Answer:** A node under MemoryPressure has insufficient available memory. Inspect conditions and kubelet eviction thresholds; reclaim known cache/log data and ensure requests/limits and evictions are correct.
    *   **Verification:**
        ```sh
        kubectl describe node <node>
        sudo dmesg | tail -n 100
        kubectl get pods -A --field-selector=status.phase=Failed
        ```

## Services, networking, DNS, and ingress (116–145)

116. Create a ClusterIP Service for a Deployment and verify EndpointSlices.

    *   **Answer:** Create a ClusterIP Service with selectors matching the Deployment, then verify EndpointSlices and Pod connectivity.
    *   **Verification:**
        ```sh
        kubectl expose deploy/app --port=80 --target-port=8080
        kubectl get endpointslices -l kubernetes.io/service-name=app
        ```
117. Explain the difference between a Service selector and manually managed EndpointSlices.

    *   **Answer:** A selector-generated Service manages EndpointSlices automatically. Manual EndpointSlices can target non-Pod or external endpoints, but must use labels/addresses and conditions consistently.
    *   **Verification:**
        ```sh
        kubectl get endpointslice -l kubernetes.io/service-name=<svc> -o yaml
        ```
118. Expose a Service with NodePort and test it from a node.

    *   **Answer:** A NodePort opens a cluster-wide port on every node and forwards to Service endpoints. Test with a node IP and the allocated port.
    *   **Verification:**
        ```sh
        kubectl expose deploy/app --type=NodePort --port=80 --target-port=8080
        kubectl get svc app
        ```
119. Explain the responsibilities of a cloud LoadBalancer Service versus an Ingress controller.

    *   **Answer:** A cloud LoadBalancer Service asks the provider for an external load balancer and programs backend targets. An Ingress controller receives HTTP(S) routing and configures routes to Services.
    *   **Verification:**
        ```sh
        kubectl get svc,ingress -A
        ```
120. Diagnose a Service with no endpoints.

    *   **Answer:** No endpoints means selectors match no ready Pods or the Pods are not Ready. Check selector labels, readiness, EndpointSlices, and Pod status.
    *   **Verification:**
        ```sh
        kubectl get svc <svc> -o jsonpath='{.spec.selector}'
        kubectl get endpointslice -l kubernetes.io/service-name=<svc>
        kubectl get po -l <selector>
        ```
121. Diagnose a Service with endpoints but no reachable traffic.

    *   **Answer:** Endpoints exist but traffic fails, so check targetPort/protocol, kube-proxy rules, NetworkPolicy, CNI, readiness, application listener, and endpoint addresses.
    *   **Verification:**
        ```sh
        kubectl run test --rm -it --image=curlimages/curl --restart=Never -- curl -v http://<svc>:<port>
        sudo iptables-save
        ```
122. Verify DNS resolution for `kubernetes.default.svc.cluster.local` from a Pod.

    *   **Answer:** Create a debug Pod and resolve both short and fully qualified names.
    *   **Verification:**
        ```sh
        kubectl run dns-test --rm -it --image=busybox --restart=Never -- nslookup kubernetes.default.svc.cluster.local
        ```
123. Debug a CoreDNS outage using Pods, Service, EndpointSlices, and logs.

    *   **Answer:** Check CoreDNS Pods, Service, EndpointSlices, logs, kube-proxy/CNI, and DNS configuration. Restart only after collecting evidence.
    *   **Verification:**
        ```sh
        kubectl get po,svc,endpointslice -n kube-system
        kubectl logs -n kube-system -l k8s-app=kube-dns
        ```
124. Explain how `ndots` and search domains affect Pod DNS lookups.

    *   **Answer:** Pod resolv.conf search domains expand relative names before DNS. `ndots:5` means names with fewer than five dots try search domains first, which can add latency.
    *   **Verification:**
        ```sh
        kubectl exec <pod> -- cat /etc/resolv.conf
        ```
125. Create a headless Service and explain its DNS behavior for a StatefulSet.

    *   **Answer:** A headless Service has no virtual ClusterIP; DNS returns EndpointSlice Pod IPs. StatefulSet DNS supports stable Pod identities when `publishNotReadyAddresses` or readiness rules permit.
    *   **Verification:**
        ```sh
        kubectl apply -f headless.yaml
        kubectl exec <pod> -- nslookup <sts>-0.<service>
        ```
126. Explain how kube-proxy routes Service traffic in iptables or IPVS mode.

    *   **Answer:** iptables mode creates rules mapping ClusterIP/NodePort to endpoints; IPVS mode uses IPVS virtual servers with a chosen load-balancing algorithm. Both rely on EndpointSlices and Service objects.
    *   **Verification:**
        ```sh
        sudo iptables-save | grep <svc-ip>
        sudo ipvsadm -Ln
        ```
127. Explain the role of a CNI plugin versus kube-proxy.

    *   **Answer:** CNI creates Pod network interfaces, addresses, routes, and network namespaces. kube-proxy programs Service/NodePort routing; NetworkPolicy support may be CNI-specific.
    *   **Verification:**
        ```sh
        kubectl get pods -n kube-system
        sudo crictl ps
        ```
128. Create a NetworkPolicy that allows ingress only from one namespace.

    *   **Answer:** Use namespace labels and a namespaced ingress NetworkPolicy selecting Pods. A policy is additive and ingress denial depends on a policy selecting the Pod.
    *   **Verification:**
        ```sh
        kubectl apply -f netpol.yaml
        kubectl exec <pod> -- curl -v <target>
        ```
129. Add an egress rule that permits DNS and one external CIDR.

    *   **Answer:** Allow UDP/TCP port 53 to CoreDNS and only the required destination CIDR/port for external egress.
    *   **Verification:**
        ```sh
        kubectl apply -f netpol.yaml
        kubectl exec <pod> -- nslookup kubernetes.default
        ```
130. Explain why a NetworkPolicy may have no effect in a particular cluster.

    *   **Answer:** NetworkPolicy has no effect if the CNI lacks enforcement or if no policy selects the Pod. Check CNI capability and policy implementation.
    *   **Verification:**
        ```sh
        kubectl get pods -n kube-system
        kubectl describe netpol
        ```
131. Create an Ingress with host, path, Service backend, and TLS secret.

    *   **Answer:** Create a TLS secret and Ingress with `IngressClass`, host, path, backend, and TLS hosts. The controller must support the requested fields.
    *   **Verification:**
        ```sh
        kubectl create secret tls app-tls --cert=tls.crt --key=tls.key
        kubectl apply -f ingress.yaml
        ```
132. Diagnose an Ingress returning 404, 502, or 503 in a controller-backed cluster.

    *   **Answer:** 404 means routing mismatch or host/path not matched; 502/503 means controller-backend or health/network failure. Inspect controller logs, Ingress status, Service and endpoints.
    *   **Verification:**
        ```sh
        kubectl describe ingress <name>
        kubectl logs -n ingress-nginx deploy/ingress-nginx-controller
        ```
133. Explain the difference between the Ingress object and Ingress controller.

    *   **Answer:** Ingress is a Kubernetes API routing resource. The Ingress controller watches it and configures a proxy/load balancer implementation.
    *   **Verification:**
        ```sh
        kubectl get ingressclass
        kubectl get pods -A | grep ingress
        ```
134. Compare Ingress and Gateway API at a high level.

    *   **Answer:** Ingress is the stable HTTP routing API with controller-specific extensions. Gateway API adds role-oriented, richer L4/L7 routing, typed routes, listeners, and classes.
    *   **Verification:**
        ```sh
        kubectl api-resources | grep gateway
        ```
135. Inspect an `IngressClass` and select it explicitly in an Ingress manifest.

    *   **Answer:** Use `spec.ingressClassName` or the legacy annotation and verify the class is accepted by the controller.
    *   **Verification:**
        ```sh
        kubectl get ingressclass
        kubectl apply -f ingress.yaml
        ```
136. Explain internal versus external traffic policy for a Service.

    *   **Answer:** `internalTrafficPolicy: Local` keeps Service traffic local to the node and may drop it if no local endpoint. `externalTrafficPolicy: Local` preserves source IP and local-only routing.
    *   **Verification:**
        ```sh
        kubectl get svc <svc> -o yaml | grep trafficPolicy
        ```
137. Explain topology-aware routing and when EndpointSlice hints are useful.

    *   **Answer:** Topology-aware routing uses EndpointSlice hints and proxy/CNI support to prefer nearby endpoints. It helps latency and cost but may fall back when no safe local endpoints exist.
    *   **Verification:**
        ```sh
        kubectl get endpointslice -l kubernetes.io/service-name=<svc> -o yaml
        ```
138. Describe dual-stack Service and Pod addressing requirements.

    *   **Answer:** Dual-stack requires cluster, CNI, Service, and Pod address-family support. Configure `ipFamilies`/`ipFamilyPolicy` and verify both Service/Pod addresses.
    *   **Verification:**
        ```sh
        kubectl get svc <svc> -o yaml | grep -A8 ipFamily
        kubectl get pods -o wide
        ```
139. Diagnose a Pod-to-Pod connectivity failure across nodes.

    *   **Answer:** Check node reachability, routes, CNI, IP allocation, NetworkPolicy, and runtime; test DNS, Pod IP ping/curl, and inter-node Pods.
    *   **Verification:**
        ```sh
        kubectl exec <pod-a> -- ping -c2 <pod-b-ip>
        kubectl exec <pod-a> -- curl -v <pod-b-ip>:<port>
        ```
140. Trace traffic from an external client through load balancer, Ingress, Service, EndpointSlice, and Pod.

    *   **Answer:** Trace external LB health to Ingress class/controller, Ingress host/path to Service ClusterIP, selector to EndpointSlice/Pod IP, and Pod application listener.
    *   **Verification:**
        ```sh
        kubectl get svc,endpointslice,ingress,po -A
        ```
141. Explain why readiness affects Service traffic while liveness does not directly.

    *   **Answer:** Readiness controls whether a Pod is included in endpoints. Liveness controls container restart and does not remove a container immediately from Service endpoints.
    *   **Verification:**
        ```sh
        kubectl get endpointslice -l kubernetes.io/service-name=<svc>
        kubectl describe pod <pod>
        ```
142. Create a ServiceAccount-based debug Pod and test in-cluster API DNS.

    *   **Answer:** Create a ServiceAccount, Pod, and RBAC only if API access is needed; the Pod should use projected credentials and test DNS/API with least privilege.
    *   **Verification:**
        ```sh
        kubectl run debug --rm -it --serviceaccount=debug --image=curlimages/curl -- sh
        ```
143. Inspect `resolv.conf` in a Pod and identify a wrong DNS configuration.

    *   **Answer:** Inspect Pod `/etc/resolv.conf` and search/ndots values; compare with node and CoreDNS configuration and test both short/FQDN names.
    *   **Verification:**
        ```sh
        kubectl exec <pod> -- cat /etc/resolv.conf
        ```
144. Explain how a `hostNetwork` Pod changes DNS and network isolation considerations.

    *   **Answer:** A `hostNetwork` Pod shares the node network namespace and IP, so it cannot rely on normal Pod DNS assumptions and may conflict with ports/NetworkPolicy behavior.
    *   **Verification:**
        ```sh
        kubectl apply -f hostnet.yaml
        kubectl exec <pod> -- cat /etc/resolv.conf
        ```
145. Compare `externalTrafficPolicy: Cluster` and `Local` for source IP preservation.

    *   **Answer:** `Cluster` can load-balance to remote endpoints and does not preserve source IP reliably. `Local` preserves source IP and only chooses node-local endpoints.
    *   **Verification:**
        ```sh
        kubectl patch svc <svc> -p '{"spec":{"externalTrafficPolicy":"Local"}}'
        kubectl get svc <svc>
        ```

## Storage, configuration, and security (146–170)

146. Create a PVC using an existing StorageClass and mount it in a Pod.

    *   **Answer:** Create or select a StorageClass-compatible PVC and mount it into a Pod; wait for Bound before validating data persistence.
    *   **Verification:**
        ```sh
        kubectl apply -f pvc.yaml
        kubectl get pvc -w
        ```
147. Diagnose a PVC stuck in Pending.

    *   **Answer:** Check PVC events, StorageClass, provisioner, quota, node topology, and existing PV compatibility. Pending is provisioning or binding, not Pod scheduling by itself.
    *   **Verification:**
        ```sh
        kubectl describe pvc <pvc>
        kubectl get sc,pv
        ```
148. Explain PV, PVC, StorageClass, CSI driver, and volume provisioning roles.

    *   **Answer:** PV is cluster storage, PVC is a request, StorageClass is provisioning policy, and CSI is the external driver implementation. Provisioner binds or dynamically creates a PV.
    *   **Verification:**
        ```sh
        kubectl get pv,pvc,sc
        kubectl get csidrivers
        ```
149. Compare `ReadWriteOnce`, `ReadOnlyMany`, and `ReadWriteMany` with provider limitations.

    *   **Answer:** RWO permits attachment to one node, ROX is read-only multi-node, RWX supports multi-node reads/writes. Provider CSI capabilities and filesystems determine support.
    *   **Verification:**
        ```sh
        kubectl get pv,pvc -o wide
        ```
150. Configure a StorageClass reclaim policy and explain `Delete` versus `Retain`.

    *   **Answer:** Configure `reclaimPolicy: Delete` for provider-allocated disposable storage or `Retain` for recovery-oriented data; verify policy on PV and StorageClass.
    *   **Verification:**
        ```sh
        kubectl patch sc <sc> -p '{"reclaimPolicy":"Retain"}'
        kubectl get pv
        ```
151. Restore a PVC from a VolumeSnapshot in a CSI-capable cluster.

    *   **Answer:** Create a VolumeSnapshot, verify ReadyToUse, then provision a new PVC with `dataSource` referring to the snapshot in a CSI-capable cluster.
    *   **Verification:**
        ```sh
        kubectl get volumesnapshot
        kubectl apply -f restore-pvc.yaml
        ```
152. Explain application-consistent versus crash-consistent snapshots.

    *   **Answer:** Crash-consistent snapshots capture block state after a crash-like point. Application-consistent snapshots quiesce or coordinate apps for logical consistency.
    *   **Verification:**
        ```sh
        kubectl get volumesnapshot
        ```
153. Use an `emptyDir`, `hostPath`, and PVC; state the risk and suitable use case for each.

    *   **Answer:** emptyDir is Pod-lifetime ephemeral, hostPath exposes node files and is not portable/safe, and PVC provides durable provisioned storage subject to access modes.
    *   **Verification:**
        ```sh
        kubectl apply -f volume-pod.yaml
        kubectl describe pod
        ```
154. Diagnose a Pod that cannot mount a bound PVC.

    *   **Answer:** Check PVC binding, PV node affinity, CSI events and logs, mount propagation, SELinux/permissions, and kubelet volume errors.
    *   **Verification:**
        ```sh
        kubectl describe pod <pod>
        kubectl describe pvc <pvc>
        sudo journalctl -u kubelet
        ```
155. Explain local ephemeral storage accounting and eviction risk.

    *   **Answer:** Ephemeral storage includes writable container layers and emptyDir/log data. Eviction uses node thresholds and Pod/container limits; monitor disk and Pod metrics.
    *   **Verification:**
        ```sh
        kubectl describe node <node>
        kubectl get po -A -o wide
        ```
156. Create a ConfigMap from literals and a file, then consume it in a Pod.

    *   **Answer:** Create ConfigMaps from literals/files and consume via env or volume. Verify that mounted values exist and environment values remain fixed.
    *   **Verification:**
        ```sh
        kubectl create configmap app --from-literal=mode=prod --from-file=config.txt
        kubectl apply -f pod.yaml
        ```
157. Create a generic Secret and explain why base64 encoding is not encryption.

    *   **Answer:** A Secret stores structured values and API base64 encodes/decodes payloads. It is not encrypted by default and must use RBAC, encryption at rest, and safe delivery.
    *   **Verification:**
        ```sh
        kubectl create secret generic app --from-literal=password=<value>
        kubectl get secret app -o jsonpath='{.data.password}' | base64 -d
        ```
158. Enable or verify encryption at rest for Secrets conceptually.

    *   **Answer:** Encryption at rest requires an EncryptionConfiguration for Secrets and key provider configuration, a kube-apiserver reload/rotation, and rewriting existing Secrets.
    *   **Verification:**
        ```sh
        sudo grep -n 'resources|secrets|aescbc|kms' /etc/kubernetes/enc.yaml
        kubectl get secrets -A
        ```
159. Create a ServiceAccount and inspect the projected token volume behavior.

    *   **Answer:** A ServiceAccount controls API identity; projected token volumes are audience/bound and expire/rotate automatically. Mount only the audience-required token.
    *   **Verification:**
        ```sh
        kubectl create sa debug
        kubectl apply -f pod.yaml
        kubectl exec <pod> -- cat /var/run/secrets/kubernetes.io/serviceaccount/token
        ```
160. Create a Role and RoleBinding that allow read-only Pod access in one namespace.

    *   **Answer:** Create a namespace Role granting get/list/watch Pods and bind it to a subject with RoleBinding.
    *   **Verification:**
        ```sh
        kubectl create role pod-reader --verb=get,list,watch --resource=pods -n <ns>
        kubectl create rolebinding pod-reader --role=pod-reader --serviceaccount=<ns>:<sa> -n <ns>
        ```
161. Explain the difference between RoleBinding and ClusterRoleBinding.

    *   **Answer:** RoleBinding grants within one namespace. ClusterRoleBinding grants across the cluster and should be rare and closely audited.
    *   **Verification:**
        ```sh
        kubectl get rolebinding,clusterrolebinding -A
        ```
162. Use `kubectl auth can-i` to debug an authorization failure.

    *   **Answer:** Use `auth can-i` as the same user/ServiceAccount and identify the missing verb/resource/group/namespace.
    *   **Verification:**
        ```sh
        kubectl auth can-i list pods -n <ns>
        kubectl auth can-i --as=system:serviceaccount:<ns>:<sa> get pods -n <ns>
        ```
163. Explain authentication, authorization, admission, and validation in API request order.

    *   **Answer:** API request order is TLS/authentication, authorization (RBAC), admission mutation/validation, schema validation, storage, and watch notification.
    *   **Verification:**
        ```sh
        kubectl -v=9 apply -f pod.yaml
        ```
164. Create a Namespace with Pod Security Admission labels for the baseline profile.

    *   **Answer:** Add namespace labels for enforce/audit/warn baseline versions; baseline rejects known unsafe settings and warn/audit log policy outcomes.
    *   **Verification:**
        ```sh
        kubectl label ns <ns> pod-security.kubernetes.io/enforce=baseline --overwrite
        ```
165. Identify a Pod manifest that violates restricted Pod Security Standards.

    *   **Answer:** Restricted violations include privileged containers, host namespaces, hostPath, added capabilities, runAsNonRoot omitted, and forbidden seccomp/SELinux settings.
    *   **Verification:**
        ```sh
        kubectl apply --dry-run=server -f restricted.yaml
        ```
166. Explain why PodSecurityPolicy is not the current mechanism for admission control.

    *   **Answer:** PodSecurityPolicy was removed. Pod Security Admission and policy engines such as validating admission replace it; PSA is namespace-level and built in.
    *   **Verification:**
        ```sh
        kubectl apply --dry-run=server -f pod.yaml
        ```
167. Configure a `securityContext` with non-root execution, dropped capabilities, and read-only root filesystem.

    *   **Answer:** Set `runAsNonRoot`, drop `ALL` capabilities, set readOnlyRootFilesystem, and disable privilege escalation where the app permits.
    *   **Verification:**
        ```sh
        kubectl apply -f secure-pod.yaml
        kubectl get pod <pod> -o jsonpath='{.spec.containers[0].securityContext}'
        ```
168. Explain how NetworkPolicy, RBAC, and Pod Security Standards address different security layers.

    *   **Answer:** NetworkPolicy controls network paths, RBAC controls API permissions, and Pod Security Standards control workload security settings. They are complementary.
    *   **Verification:**
        ```sh
        kubectl get netpol,role,rolebinding -n <ns>
        kubectl label ns <ns> --list
        ```
169. Diagnose an image pull failure caused by a private registry credential.

    *   **Answer:** Verify imagePullSecrets, registry credentials, ServiceAccount linkage, image name/tag, and registry reachability. Recreate secrets if credentials expire.
    *   **Verification:**
        ```sh
        kubectl describe pod <pod>
        kubectl get secret -n <ns>
        kubectl logs <pod>
        ```
170. Build a namespace onboarding checklist covering quota, limits, RBAC, PSA, and network policy.

    *   **Answer:** Onboard a namespace with ResourceQuota, LimitRange, least-privilege Roles, PSA labels, default-deny NetworkPolicies plus explicit DNS/app ingress/egress, and audit ownership.
    *   **Verification:**
        ```sh
        kubectl apply -f namespace.yaml
        kubectl get ns,quota,limitrange,role,rolebinding,netpol -n <ns>
        ```
170a. Explain the risks of allowing Pods to bypass the API server to access etcd and how to prevent it.

    *   **Answer:** Etcd bypasses API authorization/admission and exposes cluster Secrets/control state. Restrict etcd listener access, firewall ports 2379/2380, use client mTLS, avoid workload connectivity, and audit certificates.
    *   **Verification:**
        ```sh
        sudo ss -lntp | grep -E '2379|2380'
        sudo iptables -L -n
        ```
170b. Create a `ValidatingAdmissionPolicy` that rejects any Pod that uses a `hostPath` volume.

    *   **Answer:** Use a `ValidatingAdmissionPolicy` and binding that rejects Pods with `spec.volumes[*].hostPath`. Test with a dry-run server apply and allow only reviewed exemptions.
    *   **Verification:**
        ```sh
        kubectl apply -f validatingadmissionpolicy.yaml
        kubectl apply --dry-run=server -f bad-hostpath-pod.yaml
        ```
170c. Describe the purpose of `CertificateSigningRequest` and demonstrate how to manually approve one.

    *   **Answer:** A CSR requests an X.509 identity/certificate. A cluster or admin validates the identity/usages, approves, signs (external signer or built-in) and then exports/uses the certificate.
    *   **Verification:**
        ```sh
        kubectl get csr
        kubectl certificate approve <csr>
        kubectl get csr <csr> -o jsonpath='{.status.certificate}' | base64 -d
        ```
170d. Explain the difference between `ProcessID` limits at the node level and Pod level.

    *   **Answer:** Node-level PID limits protect all processes/Pod sandboxes on the node, while Pod/container `pidsLimit` constrains a workload. Use kubelet cgroup PID limits plus per-Pod limits.
    *   **Verification:**
        ```sh
        sudo cat /sys/fs/cgroup/pids.max 2>/dev/null
        kubectl describe node <node>
        ```

## Troubleshooting and production scenarios (171–200)

171. Triage a `CrashLoopBackOff` using describe, previous logs, events, and resource status.

    *   **Answer:** Collect describe, previous logs, events, resource status, probe config, and image state. Distinguish application crash, probe failure, OOM, startup, config, and volume/runtime issues.
    *   **Verification:**
        ```sh
        kubectl describe pod <pod>
        kubectl logs <pod> --previous
        kubectl get pod <pod> -o yaml
        ```
172. Triage an `ImagePullBackOff` caused by a bad tag, registry access, or imagePullSecret.

    *   **Answer:** Verify tag exists, pull secret, registry DNS/TLS, and node credentials. Fix the image reference or secret and recreate Pods.
    *   **Verification:**
        ```sh
        kubectl describe pod <pod>
        kubectl get secret <pull-secret> -o yaml
        ```
173. Triage a `CreateContainerConfigError` caused by a missing ConfigMap or Secret.

    *   **Answer:** For missing ConfigMap/Secret, inspect Pod events and object names/namespaces. Create or correct the object and restart the Pod if needed.
    *   **Verification:**
        ```sh
        kubectl describe pod <pod>
        kubectl get cm,secret -n <ns>
        ```
174. Triage a `CreateContainerError` caused by an invalid command or volume mount.

    *   **Answer:** Check command/args, volume mount names, permissions, runtime and events. Fix the manifest or mounted source rather than retrying endlessly.
    *   **Verification:**
        ```sh
        kubectl describe pod <pod>
        kubectl get pod <pod> -o jsonpath='{.status.containerStatuses}'
        ```
175. Triage a Pod stuck in Pending because of an unbound immediate PVC.

    *   **Answer:** An immediate PVC must bind before scheduling. Inspect StorageClass/provisioner/PV and fix binding or topology; change to WaitForFirstConsumer only if topology-aware.
    *   **Verification:**
        ```sh
        kubectl describe pvc <pvc>
        kubectl get sc,pv
        ```
176. Triage a Pod stuck in Terminating because of finalizers or an unreachable node.

    *   **Answer:** A finalizer blocks deletion until cleanup completes; unreachable nodes can leave Pods terminating. Inspect deletionTimestamp/finalizers/node and force-delete only after confirming it is safe.
    *   **Verification:**
        ```sh
        kubectl get pod <pod> -o yaml | grep -A8 -E 'deletionTimestamp|finalizers'
        kubectl get node
        ```
177. Recover a node that is NotReady because kubelet is stopped.

    *   **Answer:** Check kubelet service, logs, certificates, runtime, disk/memory/PID pressure, then restart kubelet and verify node registration.
    *   **Verification:**
        ```sh
        sudo systemctl status kubelet
        sudo journalctl -u kubelet -n 100 --no-pager
        sudo systemctl restart kubelet
        ```
178. Recover a node reporting `DiskPressure` without deleting unknown data.

    *   **Answer:** Identify disk consumers with node tools, retain unknown/audit evidence, and remove only approved kubelet/container/log/cache artifacts. Restart components if required.
    *   **Verification:**
        ```sh
        kubectl describe node <node>
        df -hT
        sudo du -xhd1 /var/lib /var/log 2>/dev/null | sort -h
        ```
179. Diagnose a node whose container runtime socket is unavailable.

    *   **Answer:** Verify containerd/cri-o socket exists and permissions, systemd status, kubelet runtime-endpoint config, and journal entries.
    *   **Verification:**
        ```sh
        sudo systemctl status containerd
        sudo ls -l /run/containerd/containerd.sock
        sudo crictl ps
        ```
180. Diagnose a CNI failure that prevents sandbox creation.

    *   **Answer:** Inspect CNI config/binaries, Pod sandbox events, CNI logs, IPAM state, routes, runtime socket and kubelet logs. Verify CNI Pods on nodes.
    *   **Verification:**
        ```sh
        kubectl describe pod <pod>
        sudo journalctl -u kubelet -n 100
        ```
181. Diagnose a CoreDNS failure that affects only some namespaces.

    *   **Answer:** If only some namespaces fail, check NetworkPolicy, DNS search/ndots, namespace-specific egress policies, CoreDNS upstream/affinity, and workload resolv.conf.
    *   **Verification:**
        ```sh
        kubectl exec <pod> -n <ns> -- nslookup kubernetes.default
        ```
182. Diagnose a Service that selects the wrong Pods after a label change.

    *   **Answer:** Compare Service selector and Pod labels; label changes do not update EndpointSlices until selectors re-match. Restore or update both consistently.
    *   **Verification:**
        ```sh
        kubectl get svc <svc> -o jsonpath='{.spec.selector}'
        kubectl get po --show-labels
        ```
183. Diagnose an Ingress that reaches the controller but not the backend Service.

    *   **Answer:** Controller reaches Ingress backend but backend traffic fails, so verify Service ClusterIP/ports, EndpointSlices, readiness, NetworkPolicy and application listener.
    *   **Verification:**
        ```sh
        kubectl get svc,endpointslice -n <ns>
        kubectl run test --rm -it --image=curlimages/curl --restart=Never -- curl -v http://<svc>
        ```
184. Diagnose a NetworkPolicy that blocks DNS unexpectedly.

    *   **Answer:** Default-deny or missing DNS egress UDP/TCP/53 can break resolution. Allow CoreDNS Service or namespace/Pod endpoints explicitly.
    *   **Verification:**
        ```sh
        kubectl get netpol -A
        kubectl exec <pod> -- nslookup kubernetes.default
        ```
185. Diagnose a rollout that stalls because new Pods never become Ready.

    *   **Answer:** Check unready new Pods, probes, rollout events, PDBs, resources, image/config, and scheduler status. Pause or roll back if user impact is unacceptable.
    *   **Verification:**
        ```sh
        kubectl rollout status deploy/<name>
        kubectl describe rs <rs>
        kubectl get pods
        ```
186. Diagnose an HPA that refuses to scale because the target lacks resource requests.

    *   **Answer:** HPA requires resource requests for resource metrics and Metrics API availability. Add CPU/memory requests and verify metrics-server.
    *   **Verification:**
        ```sh
        kubectl describe hpa <name>
        kubectl top pods
        ```
187. Diagnose a Deployment unable to progress because of quota exhaustion.

    *   **Answer:** Deployment creation or scaling can be rejected or Pods Pending due to namespace quota. Inspect quota usage and events, then adjust workload or quota safely.
    *   **Verification:**
        ```sh
        kubectl describe quota -n <ns>
        kubectl describe deploy <name>
        ```
188. Diagnose a StatefulSet blocked by ordered startup and a broken first replica.

    *   **Answer:** StatefulSet `OrderedReady` waits for the first/previous replica Ready. Fix or replace the broken replica, PVC, probe/config, then verify ordered progression.
    *   **Verification:**
        ```sh
        kubectl get sts,po,pvc -w
        kubectl describe pod <sts>-0
        ```
189. Diagnose a Job that keeps retrying and decide whether to change code or backoff settings.

    *   **Answer:** Separate application failures from retry policy. Fix code/config first, tune `backoffLimit`, activeDeadline, restartPolicy and idempotency.
    *   **Verification:**
        ```sh
        kubectl describe job <job>
        kubectl logs job/<job>
        ```
190. Diagnose a CronJob that misses schedules or creates too many concurrent Jobs.

    *   **Answer:** Check CronJob schedule, timezone/clock, suspend state, concurrencyPolicy, deadline, active Jobs, and controller logs.
    *   **Verification:**
        ```sh
        kubectl get cronjob,job -A -o wide
        kubectl describe cronjob <name>
        ```
191. Diagnose a DaemonSet with fewer Pods than eligible nodes.

    *   **Answer:** Compare eligible nodes with nodeSelector/affinity, taints/tolerations, scheduling gates, PDB and Pod resources. DaemonSet Pods may intentionally lack on mismatched nodes.
    *   **Verification:**
        ```sh
        kubectl get ds,po -A -o wide
        kubectl describe ds <name>
        ```
192. Diagnose RBAC denial for a ServiceAccount used by a controller.

    *   **Answer:** Verify ServiceAccount identity, Role/ClusterRole rules and binding, namespace, verb/resource/subresource, and API server audit/events.
    *   **Verification:**
        ```sh
        kubectl auth can-i --as=system:serviceaccount:<ns>:<sa> <verb> <resource> -n <ns>
        kubectl get role,rolebinding -n <ns>
        ```
193. Diagnose a failing admission webhook and explain its cluster-wide risk.

    *   **Answer:** An unavailable/misconfigured failurePolicy fail admission webhook can reject or delay cluster-wide writes. Check webhook/endpoints/caBundle, logs, availability and set safe failurePolicy/timeouts.
    *   **Verification:**
        ```sh
        kubectl get validatingwebhookconfigurations,mutatingwebhookconfigurations
        kubectl get endpoints,po -A
        ```
194. Diagnose certificate expiry causing kubelet or API-server communication failures.

    *   **Answer:** Check kubeadm/API/kubelet/SAN certificate dates and clock; renew or rotate certificates and restart affected components.
    *   **Verification:**
        ```sh
        sudo kubeadm certs check-expiration
        sudo openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -dates
        ```
195. Explain the minimum evidence you would collect before restoring etcd.

    *   **Answer:** Before restore, collect the current etcd health/member/endpoint data, snapshot integrity/status, exact version, control-plane topology, backup provenance, certificate paths, maintenance window, and rollback health evidence.
    *   **Verification:**
        ```sh
        ETCDCTL_API=3 etcdctl snapshot status <snapshot> -w table
        ETCDCTL_API=3 etcdctl --endpoints=... endpoint health
        kubectl get nodes,pods -A
        ```
196. Build a command sequence for a suspected control-plane outage.

    *   **Answer:** Check API, node/control-plane endpoints, static Pods, kubelet, container runtime, etcd health/member status, load balancer/DNS, and component logs; isolate by layer before restart or restore.
    *   **Verification:**
        ```sh
        kubectl get --raw=/readyz
        kubectl get nodes,pods -A -o wide
        sudo crictl ps -a
        ```
197. Build a command sequence for an application outage limited to one namespace.

    *   **Answer:** Scope namespace objects and events, recent rollouts/configs, Pods/containers/logs, DNS/Services/Endpoints, NetworkPolicies, quota/limits, and HPA/Ingress; compare a known-good replica or namespace.
    *   **Verification:**
        ```sh
        kubectl get events -n <ns> --sort-by=.lastTimestamp
        kubectl get deploy,sts,ds,rs,po,svc,endpointslice -n <ns>
        ```
198. Build a command sequence for a cross-node network outage.

    *   **Answer:** Start at a healthy Pod/node, test DNS/Pod/Service/node connectivity, routes, CNI, kube-proxy, NetworkPolicies, MTU/firewall, and runtime sockets; widen only after evidence.
    *   **Verification:**
        ```sh
        kubectl run net-test --rm -it --image=nicolaka/netshoot --restart=Never -- bash
        ```
199. Explain how you would communicate risk before draining a node hosting stateful workloads.

    *   **Answer:** Before drain, inventory StatefulSets/PV/PDB/replicas and storage availability, verify failover and backup, coordinate application owners, establish RPO/RTO, and communicate expected disruption/rollback.
    *   **Verification:**
        ```sh
        kubectl get sts,pvc,pv,pdb -A -o wide
        kubectl drain <node> --dry-run=client
        ```
200. Given an unfamiliar failure, use Kubernetes events, object status, logs, metrics, and component ownership to produce a root-cause hypothesis and a safe rollback plan.

    *   **Answer:** Collect events, object spec/status, logs, metrics, component ownership and recent changes; form a testable root-cause hypothesis, validate with the smallest safe test, mitigate impact, and document rollback.
    *   **Verification:**
        ```sh
        kubectl get events -A --sort-by=.lastTimestamp
        kubectl describe <resource> <name>
        kubectl logs <pod>
        ```

## How to score yourself

For each scenario, award one point only if you can complete the task and explain why the result is correct. Flag any answer that relies on memorized commands without verification; the CKA and real operations reward observable evidence.
