# Observability and recovery

The cluster uses `kube-prometheus-stack` to monitor Kubernetes workloads and
infrastructure. The Helm release provides Prometheus, Grafana, Alertmanager,
node-exporter, kube-state-metrics, and the standard Kubernetes alert rules and
dashboards.

The current installation uses chart `kube-prometheus-stack-94.5.0` with the
configuration in [`values.yaml`](values.yaml). Prometheus and Grafana each use
a 5 GiB DigitalOcean block-storage volume so metrics and dashboards survive
Pod replacement. etcd and scheduler scraping are disabled because those
managed DOKS control-plane endpoints are not exposed to tenant workloads.

## Install or upgrade

```sh
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts
helm repo update

helm upgrade --install kube-prometheus-stack \
  prometheus-community/kube-prometheus-stack \
  --namespace kube-prometheus-stack \
  --create-namespace \
  --version 94.5.0 \
  --values fmp-k8s/observability/values.yaml
```

Do not store the Grafana administrator password in this repository. Retrieve
the generated/current password from the Kubernetes Secret when access is
needed:

```sh
kubectl -n kube-prometheus-stack get secret \
  kube-prometheus-stack-grafana \
  -o jsonpath='{.data.admin-password}' | base64 --decode
```

Access Grafana locally without exposing it to the internet:

```sh
kubectl -n kube-prometheus-stack port-forward \
  service/kube-prometheus-stack-grafana 3000:80
```

Open <http://localhost:3000> and sign in as `admin`.

## What is monitored

The built-in Kubernetes dashboards provide:

- node CPU, memory, filesystem, and network usage;
- Pod and container CPU and memory usage;
- resource requests and limits;
- Pod readiness and phase;
- container restart and OOM-kill evidence;
- Deployment, StatefulSet, and replica status; and
- cluster component and node health.

Useful PromQL queries for this application include:

```promql
# Backend working-set memory by Pod
container_memory_working_set_bytes{
  namespace="feedme", container="backend"
}

# Container restarts by Pod
sum by (pod) (
  kube_pod_container_status_restarts_total{namespace="feedme"}
)

# Containers whose previous termination was an OOM kill
kube_pod_container_status_last_terminated_reason{
  namespace="feedme", reason="OOMKilled"
}

# Ready FeedMe Pods
sum(kube_pod_status_ready{namespace="feedme", condition="true"})

# HPA current and desired backend replicas
kube_horizontalpodautoscaler_status_current_replicas{
  namespace="feedme", horizontalpodautoscaler="backend"
}
kube_horizontalpodautoscaler_status_desired_replicas{
  namespace="feedme", horizontalpodautoscaler="backend"
}
```

This setup monitors Kubernetes and container health. The prototype application
does not expose application-level Prometheus metrics such as HTTP latency,
request rate, or order failures. A production implementation would instrument
the backend and add an external HTTP probe for
`https://fmp-test.lyfoo.space`.

## Recovery mechanisms

Monitoring reports failures; Kubernetes performs recovery:

- readiness probes remove unhealthy frontend and backend Pods from Services;
- liveness probes restart containers that stop responding;
- Deployments recreate frontend and backend Pods after failure;
- the StatefulSet recreates MongoDB after failure;
- the scheduler places replacement Pods on any healthy node; and
- the backend HPA scales between one and three replicas when sustained average
  memory usage exceeds 60% of its request.

The HPA demonstrates scaling but does not correct the backend's intentional
per-order memory retention. Fast memory growth can still reach the container
limit before the next metrics sample. Kubernetes then restarts the OOM-killed
container.

## Verification and evidence

### 1. Normal operation

```sh
curl --fail https://fmp-test.lyfoo.space/
curl --fail https://fmp-test.lyfoo.space/api/orders
kubectl -n feedme get pods,gateway,httproute,certificate
```

Expected result: both HTTP requests succeed, all three application Pods are
Ready, the Gateway is programmed, and the certificate is Ready.

### 2. Pod recovery

```sh
BACKEND_POD=$(kubectl -n feedme get pod \
  -l app.kubernetes.io/name=backend \
  -o jsonpath='{.items[0].metadata.name}')
kubectl -n feedme delete pod "$BACKEND_POD"
kubectl -n feedme rollout status deployment/backend --timeout=3m
curl --fail https://fmp-test.lyfoo.space/api/orders
```

Expected result: the Deployment creates a replacement Pod, it becomes Ready,
and the API returns successfully again.

### 3. Memory pressure and scaling

Create orders slowly enough for the 15-second metrics collection interval to
observe memory growth, then watch the HPA:

```sh
kubectl -n feedme get hpa backend --watch
kubectl -n feedme top pods --containers
```

Expected result: backend memory grows and the desired replica count increases,
up to the configured maximum of three. A rapid burst may OOM-kill a container
before the HPA can react; Prometheus retains the restart and termination
reason as evidence of recovery.

## Observed test results

The following evidence was collected from the built-in Grafana Kubernetes
dashboards with the namespace filtered to `feedme`. Test traffic was generated
by creating orders through the frontend. Each order intentionally makes the
prototype backend retain approximately 200 MiB, producing a visible memory
signal for the recovery and autoscaling test.

### Normal monitoring and scale-up

![FeedMe Pod CPU dashboard during scale-up](images/backend-hpa-scale-up-pods.png)

The Pods dashboard shows live CPU data for MongoDB, the frontend, and two
backend Pods. The presence of two distinct backend Pods confirms that the HPA
increased the Deployment from its minimum of one replica to two while traffic
and memory usage were elevated. Resource usage is shown relative to both
requests and limits, which makes it possible to distinguish scheduling
capacity from the container's safety limit.

![FeedMe workload CPU and memory history](images/backend-workload-memory-under-load.png)

The workload view confirms `2` running backend Pods while the frontend and
MongoDB remain at one. The memory history records a substantial increase in
backend consumption during the simulated traffic. This demonstrates that
Prometheus retained the event even after instantaneous Metrics Server data
had changed.

### OOM and recovery evidence

![Per-Pod backend memory growth and restart](images/backend-oom-recovery.png)

The per-Pod graph separates the two backend replicas. One replica approaches
its 1 GiB limit around 06:40 UTC and its memory then drops sharply to the
normal baseline. The second replica also shows a later spike. Together with
the observed Kubernetes `OOMKilled` termination, this is evidence that the
container limit was enforced and the kubelet recovered by restarting the
affected backend container. The frontend and MongoDB remain comparatively
stable during the event.

This behavior also illustrates an HPA limitation: scaling responds to sampled,
sustained utilization, while a rapid allocation can reach the 1 GiB limit
before another scaling decision. HPA improves capacity and availability but
does not repair the application's intentional memory retention.

### Scale-down after traffic subsided

![Backend memory after HPA scale-down](images/backend-hpa-scale-down-memory.png)

After traffic stopped and memory returned to baseline, only one backend Pod is
listed. This confirms that the HPA reduced the Deployment from two replicas
back to its configured minimum of one after the five-minute scale-down
stabilization period. The historical graph still preserves both replicas and
their earlier peaks, while the table reflects the current state.

![FeedMe CPU dashboard after scale-down](images/feedme-steady-state-cpu.png)

The final namespace view shows the steady state: one frontend, one MongoDB,
and one backend Pod with low CPU usage. The earlier activity from both backend
replicas remains visible in the time series. This completes the observed
cycle of normal operation, load-driven scale-up, OOM recovery, and controlled
scale-down.

## Result against the requirement

The test demonstrates monitoring and recovery across several resource types:

- Prometheus collected historical CPU and memory data for the frontend,
  backend, and MongoDB;
- Grafana made resource pressure, replica changes, and recovery visible;
- the HPA scaled the backend from one to two replicas under load and returned
  it to one after load subsided;
- the container memory limit isolated the OOM event to the affected backend
  container; and
- the kubelet restarted the failed container, while the Deployment continued
  enforcing the desired backend replica count without manual intervention.

These screenshots and the reproducible commands above provide direct evidence
that monitoring was used during a real failure-and-recovery exercise, rather
than only installed in the cluster.
