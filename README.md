# EKS + Karpenter POC Suite

## 📌 Overview

This repository contains a **comprehensive Proof of Concept (POC) framework** for evaluating **AWS EKS with Karpenter** as the cluster autoscaler, focusing on **scaling performance**, **cost optimization**, **workload diversity**, and **resiliency**.

The POC is **structured into 16 scenarios** covering real-world workloads and operational patterns. Scenarios are grouped by cluster setup requirements so you can run related tests together and isolate scenarios that require special configurations (GPU, strict Spot, hardened AMIs, comparative benchmarks).

---

## 🎯 Objectives

1. **Validate Scaling Efficiency** – Compare Karpenter to Managed Node Groups (MNG) and Fargate in terms of scale-out speed, scale-in consolidation, and workload fit.
2. **Optimize Costs** – Test Spot instances, consolidation policies, right-sizing, and bin-packing to reduce $/pod-hour.
3. **Improve Resiliency** – Handle Spot interruptions, capacity unavailability, and ensure workloads recover quickly.
4. **Support Diverse Workloads** – Multi-arch, GPU, custom AMIs, and workload-aware placement.
5. **Create a Repeatable Framework** – Standardized test blueprints, manifests, and prompts for reproducibility.

---

## 🏗️ Cluster Setup Methodology

We use **eksctl** for repeatable EKS cluster creation with:

- **OIDC/IAM Roles for Service Accounts (IRSA)** enabled.
- **Karpenter** installed via Helm, configured with **NodePools** & **EC2NodeClasses**.
- **Multi-AZ networking** with tagged subnets and security groups.
- **Prometheus/Grafana** or **CloudWatch Container Insights** for metrics.
- **Namespaces** for workload isolation: `platform`, `team-a`, `team-b`, `loadgen`, `batch`, `ml`.
- **Load generation tools**: `k6`, `hey`, `Locust`, Kubernetes Jobs/CronJobs.

> The cluster configuration is kept **minimal but production-like** to focus on autoscaling behavior rather than application complexity.

---

## 📂 POC Scenario Groups

### **Cluster A – Base Karpenter (General, Reusable)**
Runs safely together:
- (1) Fast scale-out for sudden workloads
- (2) HPA-driven burst scaling
- (3) VPA rightsizing (observe → auto)
- (4) Spot + consolidation
- (5) Right-sizing nodes to pods (bin-packing)
- (6) Cost-aware vertical change
- (7) Mixed architecture/OS
- (8) Workload-aware placement across AZs
- (9) Per-team guardrails
- (11) Time-boxed batch jobs
- (13) Spot interruption handling
- (14) Spot ICE fallback

### **Cluster B – Strict Spot**
- (15) Failure-fast strict Spot mode

### **Cluster C – GPU**
- (10) GPU burst for ML/Inference

### **Cluster D – Comparative Benchmarks**
- (16) Compare with EKS MNG & Fargate  
  *(Three identical clusters for clean measurement: MNG-only, Karpenter, Fargate)*

### **Cluster E – Custom AMI & Launch Templates**
- (12) Custom AMIs & LaunchTemplates

---

## 🧪 Test Workflow

### 1) Prepare Cluster

**Example (Cluster A):**
```bash 
eksctl create cluster \
  --name karpenter-base \
  --version 1.30 \
  --region ap-south-1 \
  --with-oidc \
  --managed \
  --nodes-min=1 --nodes-max=3
```
- Tag subnets & security groups for Karpenter discovery.
- Install Karpenter via Helm with required IAM roles.
- Apply base EC2NodeClass and NodePool manifests.

---

### 2) Deploy Observability

- Install kube-state-metrics + Prometheus + Grafana (or enable CW Container Insights).
- Set up dashboards to track:
  - Pod pending time
  - Node provisioning time
  - CPU/memory utilization
  - Spot vs On-Demand mix
  - Evictions & consolidation events

---

### 3) Run Scenarios

Each scenario has:

- **Prompt** (to generate detailed step-by-step instructions in ChatGPT)
- **Goal** (what we are testing)
- **Setup** (manifests, workloads, parameters)
- **Measurement criteria** (what success looks like)

**Example (Scenario 1 – Fast Scale-Out):**
1. Deploy baseline NGINX app at 0 replicas.
2. Scale to 100 replicas rapidly.
3. Measure:
    - Pod pending → running latency
    - Node launch → ready time
4. Compare to Managed Node Group baseline.

---

### 4) Collect Metrics

- Use `kubectl top`, Prometheus queries, and Grafana dashboards.
- Export:
  - Latency metrics
  - Utilization
  - Cost data (AWS CUR, Spot share, idle cost)
  - Stability indicators (evictions, failed schedulings)

---

### 5) Report & Compare

For comparative scenarios (#16):

- Run identical workloads on three environments (MNG, Karpenter, Fargate).
- Compile a table of:
  - Scale-out time
  - $/pod-hour
  - Average utilization
  - Reliability metrics

---

## 📜 POC Prompt Sheet

We provide a Markdown table of ChatGPT prompts for each scenario so you can instantly generate step-by-step instructions. See: `POC_Prompt_Sheet.md`

---

## 🧹 Cleanup

```bash
for c in karpenter-base karpenter-strict-spot karpenter-gpu eksctl-mng-only eksctl-karpenter eksctl-fargate karpenter-ami-lt; do eksctl delete cluster –name $c –region ap-south-1 || true done
```
---

## 📊 Deliverables

- **POC Runbook**: Steps & manifests per scenario.
- **Metrics Dashboard**: Grafana JSON.
- **Executive Summary**: Key findings with scale, cost, and resiliency insights.

---

## 📌 Notes

- Use **AWS Service Quotas** to ensure enough EC2 capacity, especially for Spot/GPU tests.
- Keep IAM permissions scoped for security while enabling required EC2/EKS/Karpenter actions.
- Simulate faults using **AWS Fault Injection Simulator** for interruption/fallback tests.
