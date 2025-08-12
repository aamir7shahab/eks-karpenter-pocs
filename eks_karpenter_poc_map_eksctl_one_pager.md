# EKS + Karpenter POC Map (eksctl)

A one‑page map from scenario ➜ objective ➜ AWS services ➜ how to test ➜ what to measure. Use this as a menu with stakeholders.

---

## Environment & Prereqs (POC)

- **Cluster:** EKS v1.29/1.30, created via **eksctl** (IRSA enabled; managed add‑ons: VPC CNI, CoreDNS, kube‑proxy).
- **Karpenter:** Latest stable controller (CRDs installed) + **Provisioner**(s) + **AWSNodeTemplate**(s).
- **Networking:** Public or private subnets across **≥2 AZs**; IMDSv2; SecurityGroups for pods (optional).
- **Observability:** CloudWatch Container Insights or Prometheus/Grafana + **Karpenter metrics**; AWS Health events for Spot.
- **Load generation:** k6/hey/Locust or Kubernetes Jobs for batch; Prometheus Adapter for HPA metrics.
- **Budgets/Controls:** Service Quotas raised; EC2 Spot enabled; Launch Templates or AMIs if needed.

---

## Scenario Matrix (16)

| #  | Scenario                                    | POC Goal                                       | AWS Services/Features                                       | How to Test                                           | Measure/Success Criteria                                                                      |
| -- | ------------------------------------------- | ---------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| 1  | Fast scale‑out for sudden workloads         | Reduce pod pending vs MNG                      | EKS, Karpenter Provisioner, EC2 OD/Spot                     | Deploy a bursty Deployment (e.g., replicas 0→100)     | **Pod pending time** p50/p95 ↓ vs MNG base; **Node readiness** time; **Time‑to‑steady‑state** |
| 2  | HPA‑driven burst scaling                    | Smooth pod→node scaling; automated scale‑in    | HPA, Karpenter consolidation                                | Apply CPU load; scale up then idle                    | HPA reaction time; **nodes created**; **consolidation evictions** count; **idle minutes**     |
| 3  | VPA rightsizing (observe→auto)              | Improve bin packing                            | VPA, Karpenter, multi‑family                                | Run VPA in recommend→auto; observe node shapes change | **CPU/mem utilization** ↑; **Pod OOM/Throttle** ↓; **cost/pod** ↓                             |
| 4  | Spot + consolidation                        | Cost reduction with graceful rotation          | EC2 Spot, Karpenter interruption handling & consolidation   | Run steady workload; enable high Spot %               | **% Spot hours**; **\$/hour** ↓; **eviction rate**; SLOs maintained                           |
| 5  | Right‑sized nodes to pods                   | Increase utilization via broad instance spread | Instance requirements (family, size), Karpenter bin‑packing | Mixed pod sizes; allow many families                  | **Node utilization** CPU/mem >60–70%; **waste** ↓                                             |
| 6  | Cost‑aware vertical change                  | Automatic up/down‑sizing of nodes              | Karpenter consolidation, deprovisioning                     | Shift workload profile (CPU‑heavy→mem‑heavy)          | **Replacements triggered**; **under/over‑provision** ↓                                        |
| 7  | Mixed arch/OS (x86\_64+arm64, Bottlerocket) | Correct scheduling by constraints              | Multiple AWSNodeTemplates (AMI/arch/os)                     | Label/taint and run arch‑specific pods                | **Scheduling accuracy** 100%; **perf/\$** comparison                                          |
| 8  | Workload placement across AZs               | Balance + resilience                           | Multi‑AZ subnets, TopologySpreadConstraints                 | Stress one AZ; observe distribution                   | **Skew between AZs** within tolerance; failover works                                         |
| 9  | Per‑team guardrails                         | Isolation & policy by team                     | Multiple Provisioners, quotas, allowed/denied families      | Team‑A/Team‑B namespaces with quotas                  | **Policy compliance** (no disallowed types); **isolation**                                    |
| 10 | GPU burst for ML/Inference                  | Just‑in‑time GPUs                              | EC2 G families, NVIDIA DaemonSet, node taints               | Launch GPU Jobs on demand                             | **GPU node spin‑up time**; **GPU util**; **idle GPU time** ↓                                  |
| 11 | Time‑boxed batch jobs                       | Scale to zero after jobs                       | K8s Jobs/CronJobs; TTLAfterFinished; consolidation          | Nightly ETL for N mins                                | **Nodes alive window** ≈ job duration; **idle** ≈ 0                                           |
| 12 | Custom AMIs & LaunchTemplates               | Security & config compliance                   | LT with AMI (Bottlerocket/AL2023 hardened)                  | Provision via AWSNodeTemplate.ref                     | **CIS checks pass**; **bootstrap success**                                                    |
| 13 | Spot interruption handling                  | Graceful drain/replace in <2 min               | EC2 Spot notices; Karpenter                                 | Inject interruption events                            | **Pod disruption** < SLO; **replacement time** < 2 min                                        |
| 14 | Spot ICE fallback                           | Controlled OD fallback, later revert           | Karpenter capacity fallback, preferences                    | Force Spot unavailability                             | **Pending pods** minimal; **cost bounce back** after Spot returns                             |
| 15 | Failure‑fast strict Spot                    | Keep pending if no Spot                        | Karpenter requirements (no OD) + alerts                     | Remove OD path; watch pending                         | **Pending with alerts**; **policy respected**                                                 |
| 16 | Compare vs MNG & Fargate                    | Benchmark time, cost, util                     | EKS MNG, Fargate Profiles                                   | Run identical workloads in 3 modes                    | **Scale‑out time**, **\$/pod‑hour**, **utilization** report                                   |

---

## Metrics & Dashboards

- **Latency to schedule:** time from pod creation → scheduled → running.
- **Node provisioning time:** EC2 launch → Ready.
- **Utilization:** avg CPU/mem per node and cluster; bin‑packing efficiency.
- **Cost:** \$/node‑hour, \$/pod‑hour, Spot share, idle cost.
- **Stability:** eviction counts, interruption MTTR, failed schedulings.

> Build Grafana panels from Karpenter controller metrics, Cluster Autoscaler (if used for comparison), EC2/ASG, and Prometheus.

---

## eksctl Cheat‑Sheet (starter snippets)

```bash
# 1) Create a minimal EKS cluster (adjust region, version)
eksctl create cluster \
  --name karpenter-poc \
  --version 1.30 \
  --region ap-south-1 \
  --with-oidc \
  --managed \
  --nodes-min=1 --nodes-max=3

# 2) Install Karpenter (controller + CRDs)
helm repo add karpenter https://charts.karpenter.sh
kubectl create ns karpenter
helm install karpenter karpenter/karpenter -n karpenter \
  --set controller.clusterName=karpenter-poc \
  --set controller.clusterEndpoint=$(aws eks describe-cluster --name karpenter-poc --query "cluster.endpoint" --output text) \
  --set settings.aws.defaultInstanceProfile=KarpenterNodeInstanceProfile-karpenter-poc

# (Ensure: IAM roles for service accounts, instance profile, and SQS/EC2 perms are set per Karpenter docs)
```

**Baseline Provisioner (balanced On‑Demand + Spot, arm64+x86):**

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool  # or Provisioner for older versions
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
    nodeClassRef:
      name: default-aws
  disruption:
    consolidationPolicy: WhenUnderutilized
    consolidateAfter: 2m
  limits:
    cpu: 2000
```

**AWSNodeTemplate / EC2NodeClass (pick one per Karpenter version):**

```yaml
apiVersion: karpenter.k8s.aws/v1beta1
kind: EC2NodeClass
metadata:
  name: default-aws
spec:
  subnetSelectorTerms:
    - tags: { karpenter: "true" }
  securityGroupSelectorTerms:
    - tags: { karpenter: "true" }
  amiFamily: AL2  # or Bottlerocket/AL2023
  role: KarpenterNodeRole-karpenter-poc
  tags:
    karpenter.sh/discovery: karpenter-poc
```

**Team‑specific NodePool:**

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: team-a
spec:
  taints:
    - key: team
      value: a
      effect: NoSchedule
  template:
    metadata:
      labels:
        team: a
    requirements:
      - key: karpenter.k8s.aws/instance-category
        operator: In
        values: [c, m]
      - key: karpenter.k8s.aws/capacity-type
        operator: In
        values: [spot]
    nodeClassRef:
      name: default-aws
  limits:
    cpu: 500
```

**GPU NodePool (on‑demand only, tainted):**

```yaml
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
    metadata:
      labels:
        accelerator: nvidia
    requirements:
      - key: karpenter.k8s.aws/instance-family
        operator: In
        values: [g5, g6]
      - key: karpenter.k8s.aws/capacity-type
        operator: In
        values: [on-demand]
    nodeClassRef:
      name: default-aws
  limits:
    cpu: 200
```

---

## Test Blueprints (quick recipes)

- **Burst Test (1,2):** Deploy NGINX/Locust with HPA (CPU 50%), ramp traffic from 0→X RPS in 2 minutes. Record pending time, nodes created, time to recover.
- **Rightsizing (3,5,6):** Enable VPA (recommend → auto) on mixed pod sizes; observe node replacements and utilization.
- **Spot Resilience (4,13–15):** Force interruption via AWS fault injection or simulate; watch graceful drain & fallback.
- **AZ Spread (8):** Apply TopologySpreadConstraints (maxSkew=1); disrupt one AZ by cordon to validate redistribution.
- **Batch to Zero (11):** Nightly CronJob 30 mins; verify nodes return to zero within 5–10 mins post‑finish.
- **Comparative (16):** Repeat burst/batch under MNG and Fargate; collect timeseries and cost.

---

## Deliverables

- **POC Runbook:** exact steps + manifests per scenario.
- **Metrics Dashboard:** Grafana JSON.
- **Executive Summary:** Scale time, reliability, and cost deltas vs MNG/Fargate.

> Swap placeholders (region, families, quotas) for your account, then run scenarios in small waves (⚡ scale, 💸 cost, 🛡️ resiliency).

