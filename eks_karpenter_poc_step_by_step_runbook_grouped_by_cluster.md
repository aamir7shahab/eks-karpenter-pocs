# EKS + Karpenter POC Step‑by‑Step Runbook (Grouped by Cluster)

This runbook shows **exact steps** to execute each POC scenario, grouped by whether they can be run on the **same cluster** or should be run in a **separate cluster** to avoid interference and keep measurements clean.

> **Naming:** We’ll use multiple clusters with clear profiles. You can collapse some into fewer clusters if you’re comfortable toggling settings between runs.

---

## Cluster Grouping Overview

### ✅ **Cluster A – Base Karpenter (general, reusable)**

Run these together safely on one cluster:

1. Fast scale‑out for sudden workloads
2. HPA‑driven burst scaling
3. VPA rightsizing (observe → auto)
4. Spot + consolidation (cost reduction)
5. Right‑sized nodes to pods (bin‑packing)
6. Cost‑aware vertical change (node replacement)
7. Mixed arch/OS (x86\_64 + arm64, Bottlerocket)
8. Workload‑aware placement across AZs
9. Per‑team guardrails with multiple Provisioners
10. Time‑boxed batch jobs (ETL, nightly)
11. Spot capacity unavailable (ICE) – fallback

> You can also *optionally* include #12 (Custom AMIs & LaunchTemplates) here, but isolating it in Cluster E keeps your base cluster vanilla.

---

### 🟡 **Cluster B – Strict Spot (failure‑fast)**

Run when you want pending‑on‑no‑Spot behavior without fallback: 15) Failure‑fast strict Spot mode

---

### 🟣 **Cluster C – GPU Burst (ML/Inference)**

Run GPU scenarios without skewing other tests: 10) GPU burst for ML/Inference

---

### 🔵 **Cluster D – Comparative (apples‑to‑apples)**

Run dedicated clusters to compare modes cleanly: 16) Compare with EKS Managed Node Groups & Fargate

---

### ⚫ **Cluster E – Custom AMIs & LaunchTemplates (Security‑focused)**

Run hardening and bootstrapping validation separately: 12) Custom AMIs & LaunchTemplates

---

# Global Prerequisites (once)

- **Tools:** `aws` CLI, `eksctl`, `kubectl`, `helm`, `jq` installed and authenticated.
- **Quotas:** Ensure EC2 On‑Demand + Spot quotas for target families (C/M/R/G).
- **Subnets:** At least 2 public or private subnets across 2+ AZs.
- **Observability:**
  - Prometheus + Grafana (or CW Container Insights) for metrics.
  - Optional: KEDA / Prometheus Adapter for custom‑metric HPAs.
- **Namespaces:** `platform`, `team-a`, `team-b`, `loadgen`, `batch`, `ml`.
- **Load tools:** `hey` (HTTP), `Locust` or `k6`, and Kubernetes Jobs/CronJobs manifests.

---

# Cluster A – Base Karpenter (General Reusable)

## A.1 Create Cluster

```bash
REGION=ap-south-1
CLUSTER=karpenter-base
EKS_VERSION=1.30

eksctl create cluster \
  --name $CLUSTER \
  --version $EKS_VERSION \
  --region $REGION \
  --with-oidc \
  --managed \
  --nodes-min=1 --nodes-max=3

# Tag subnets & a security group for Karpenter discovery
# (Adjust tag keys to match your EC2NodeClass below)
aws ec2 create-tags --resources $(aws ec2 describe-subnets --filters Name=tag:aws:eks:cluster-name,Values=$CLUSTER --query 'Subnets[].SubnetId' --output text) \
  --tags Key=karpenter,Value=true

# Create a SG for nodes and tag it similarly (or reuse cluster SG)
```

## A.2 Install Karpenter

```bash
helm repo add karpenter https://charts.karpenter.sh
kubectl create ns karpenter
CLUSTER_ENDPOINT=$(aws eks describe-cluster --name $CLUSTER --query 'cluster.endpoint' --output text)
helm install karpenter karpenter/karpenter -n karpenter \
  --set controller.clusterName=$CLUSTER \
  --set controller.clusterEndpoint=$CLUSTER_ENDPOINT \
  --set settings.aws.defaultInstanceProfile=KarpenterNodeInstanceProfile-$CLUSTER
```

> Ensure IAM roles/instance profile per official docs (IRSA for controller, node role with SSM/EC2 permissions).

## A.3 Base NodeClass + NodePool

```yaml
# ec2nodeclass-default.yaml
apiVersion: karpenter.k8s.aws/v1beta1
kind: EC2NodeClass
metadata:
  name: default-aws
spec:
  subnetSelectorTerms:
    - tags: { karpenter: "true" }
  securityGroupSelectorTerms:
    - tags: { karpenter: "true" }
  amiFamily: AL2023   # or AL2/Bottlerocket
  role: KarpenterNodeRole-$(CLUSTER)
  tags:
    karpenter.sh/discovery: $(CLUSTER)
---
# nodepool-default.yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: default
spec:
  template:
    metadata:
      labels:
        intent: general
    requirements:
      - key: kubernetes.io/arch
        operator: In
        values: [amd64, arm64]
      - key: karpenter.k8s.aws/instance-family
        operator: In
        values: [c6a, m6a, r6a, c7g, m7g]
  disruption:
    consolidationPolicy: WhenUnderutilized
    consolidateAfter: 2m
  limits:
    cpu: 2000
```

```bash
kubectl apply -f ec2nodeclass-default.yaml
kubectl apply -f nodepool-default.yaml
```

## A.4 Observability

- Install kube‑state‑metrics + Prometheus + Grafana (or CW Container Insights).
- Create Grafana dashboards for: pod pending time, node provisioning time, CPU/mem utilization, Spot vs OD mix, evictions.

---

## Scenarios on Cluster A (Steps)

### (1) Fast scale‑out for sudden workloads

1. Deploy a simple web app (e.g., NGINX) with `replicas: 0`.
2. Prepare a manifest that jumps to `replicas: 100`.
3. Apply and measure:
   - Pod `Pending` → `Running` latency (p50/p95)
   - Karpenter node creation time → `Ready`
4. Compare against baseline run with **Managed Node Group only** (disable NodePool or set `limits.cpu=0` briefly, or use Cluster D for clean comparison).

### (2) HPA‑driven burst scaling

1. Create Deployment with HPA (CPU target 50%).
2. Generate load via `k6`/`hey` to trigger HPA to 50–200 pods.
3. Observe Karpenter creating nodes; then stop load.
4. Verify consolidation evictions and scale‑in to minimal nodes.

### (3) VPA rightsizing (observe → auto)

1. Install VPA.
2. Set `updateMode: Off` to collect recommendations for 15–30 min under load.
3. Switch to `Auto` for selected workloads.
4. Observe pod requests change → nodes replaced for better bin‑packing.

### (4) Spot + consolidation

1. Edit NodePool to allow `karpenter.k8s.aws/capacity-type: [spot, on-demand]` and set consolidation.
2. Run steady load for 1–2 hours.
3. Track % Spot hours, evictions, and cost/throughput.

### (5) Right‑sized nodes to pods (bin‑packing)

1. Deploy mixed workloads (small, medium, large requests).
2. Allow wide instance families (`c6a/m6a/r6a/c7g/m7g`).
3. Verify high CPU/mem utilization and fewer under‑utilized nodes.

### (6) Cost‑aware vertical change (node replacement)

1. Shift workloads from CPU‑heavy to Mem‑heavy (or vice‑versa).
2. Observe Karpenter replace nodes with more suitable families/sizes.

### (7) Mixed arch/OS

1. Add Bottlerocket NodeClass or switch `amiFamily: Bottlerocket` in a new NodeClass.
2. Label and taint appropriately, add arch‑specific pod `nodeSelector`.
3. Deploy ARM‑only and x86‑only workloads; verify correct placement.

### (8) Workload‑aware placement across AZs

1. Add `topologySpreadConstraints` to a Deployment with replicas ≥ 6.
2. Temporarily cordon nodes in one AZ to simulate disruption.
3. Verify even spread and recovery.

### (9) Per‑team guardrails with multiple Provisioners

1. Create `NodePool` per team with label/taint and allowed instance categories.
2. Create `ResourceQuota`/`LimitRange` per namespace.
3. Deploy team workloads and verify policies (no disallowed families, taints honored).

### (11) Time‑boxed batch jobs

1. Create CronJob with `ttlSecondsAfterFinished: 600`.
2. Run nightly batch for 30 min.
3. Verify nodes return to zero idle within 5–10 min post finish.

### (14) Spot ICE fallback

1. Configure preferences to **prefer Spot** with **fallback to On‑Demand**.
2. Temporarily restrict Spot families/regions to force ICE.
3. Observe pods scheduled via On‑Demand, then later consolidate back to Spot.

> **Teardown for Cluster A**: `eksctl delete cluster --name $CLUSTER --region $REGION`

---

# Cluster B – Strict Spot (Failure‑Fast)

## B.1 Create Cluster (copy of A but stricter)

```bash
CLUSTER=karpenter-strict-spot
eksctl create cluster --name $CLUSTER --version 1.30 --region $REGION --with-oidc --managed --nodes-min=1 --nodes-max=3
# Install Karpenter as in A.2 and tag subnets/SG
```

## B.2 Strict‑Spot NodePool (no fallback)

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: spot-only
spec:
  template:
    requirements:
      - key: karpenter.k8s.aws/capacity-type
        operator: In
        values: [spot]
  disruption:
    consolidationPolicy: WhenUnderutilized
```

## B.3 Run Scenario (15)

1. Deploy workloads that require new nodes.
2. Artificially constrain Spot capacity (limit families/AZs).
3. Verify **pods remain Pending** with alerts; confirm SLOs/policy expectations.

---

# Cluster C – GPU Burst (ML/Inference)

## C.1 Create Cluster

```bash
CLUSTER=karpenter-gpu
eksctl create cluster --name $CLUSTER --version 1.30 --region $REGION --with-oidc --managed --nodes-min=1 --nodes-max=3
```

## C.2 Install NVIDIA stack & GPU NodePool

```bash
kubectl apply -f https://raw.githubusercontent.com/NVIDIA/k8s-device-plugin/v0.16.2/nvidia-device-plugin.yml
# GPU NodePool (tainted on-demand)
cat <<'YAML' | kubectl apply -f -
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: gpu
spec:
  taints:
    - key: nvidia.com/gpu
      value: present
      effect: NoSchedule
  template:
    requirements:
      - key: karpenter.k8s.aws/instance-family
        operator: In
        values: [g5, g6]
      - key: karpenter.k8s.aws/capacity-type
        operator: In
        values: [on-demand]
YAML
```

## C.3 Run Scenario (10)

1. Submit GPU Job/Deployment with tolerations for the taint.
2. Measure GPU node spin‑up, pod start, GPU utilization, idle minutes.
3. Stop workload; verify GPUs are consolidated away quickly.

---

# Cluster D – Comparative (MNG vs Karpenter vs Fargate)

## D.1 Create three clusters to avoid crosstalk

- **D1:** `eksctl-mng-only` (no Karpenter; MNG autoscaling only)
- **D2:** `eksctl-karpenter` (like Cluster A)
- **D3:** `eksctl-fargate` (Fargate profile for target namespaces)

> Keep workload and loadgen identical across runs.

## D.2 Test Steps (16)

1. Prepare a standard workload bundle (Deployments + HPA + Jobs) and a load script.
2. For each cluster:
   - Apply manifests.
   - Ramp load from 0 → target RPS; hold; ramp down.
   - Collect: pod pending time, node/Pod ready time, \$/pod‑hour, CPU/mem utilization.
3. Export metrics to a single dashboard/report.

---

# Cluster E – Custom AMIs & LaunchTemplates

## E.1 Create Cluster

```bash
CLUSTER=karpenter-ami-lt
eksctl create cluster --name $CLUSTER --version 1.30 --region $REGION --with-oidc --managed --nodes-min=1 --nodes-max=3
```

## E.2 Create EC2NodeClass with AMI/LT

- Build or select hardened AMI (AL2023/Bottlerocket) with SSM Agent and required packages.
- Create Launch Template wi
