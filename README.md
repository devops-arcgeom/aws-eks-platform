<div align="right">
  🌍 <b>English</b> &nbsp;|&nbsp; <a href="README.ru.md"><b>Русский</b></a>
</div>

<div align="left">
  ⬅️ Back to <a href="https://github.com/devops-arcgeom/devops-portfolio#track-a"><b>DevOps Portfolio</b></a> &nbsp;·&nbsp; <b>Topic:</b> cloud &nbsp;·&nbsp; <a href="https://github.com/devops-arcgeom/terraform-aws-iac"><b>terraform-aws-iac</b></a> &nbsp;·&nbsp; <a href="https://github.com/devops-arcgeom/cloudflare-zero-trust-edge"><b>cloudflare-zero-trust-edge</b></a>
</div>

<div align="center">

# AWS EKS Production Platform &amp; FinOps

### Just-in-Time Compute. Zero Static Keys. Built-In FinOps.

**Production AWS EKS manifests with Karpenter v1 (Bottlerocket + Spot), Pod Identity, Secrets Manager ESO, and WAFv2 ALB.**

<br />

[![Compute](https://img.shields.io/badge/COMPUTE%20SAVINGS-45%25--70%25-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)](#overview)
[![NAT](https://img.shields.io/badge/NON--PROD%20NAT-~66%25%20LESS-10B981?style=for-the-badge)](#overview)
[![RDS DR](https://img.shields.io/badge/RDS%20RTO-~1--2%20MIN-2563EB?style=for-the-badge)](#security)
[![Keys](https://img.shields.io/badge/STATIC%20AWS%20KEYS-0-0EA5E9?style=for-the-badge)](#security)

<p>
  <a href="#overview">💎 <b>Overview</b></a> &nbsp;·&nbsp;
  <a href="#features">✨ <b>Features</b></a> &nbsp;·&nbsp;
  <a href="#how-it-works">⚡ <b>How It Works</b></a> &nbsp;·&nbsp;
  <a href="#security">🛡️ <b>Security</b></a> &nbsp;·&nbsp;
  <a href="#deploy">🚀 <b>Quick Start</b></a> &nbsp;·&nbsp;
  <a href="#files">📚 <b>Files</b></a> &nbsp;·&nbsp;
  <a href="#faq">❓ <b>FAQ</b></a>
</p>

<p>
  <a href="#deploy"><img src="https://img.shields.io/badge/%F0%9F%9A%80%20QUICK%20START-0066FF?style=for-the-badge" alt="Quick Start" /></a>
  <a href="finops/cost-optimization-guide.md"><img src="https://img.shields.io/badge/FINOPS%20GUIDE-181717?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="FinOps Guide" /></a>
  <a href="https://github.com/devops-arcgeom/devops-portfolio#projects"><img src="https://img.shields.io/badge/%E2%AC%85%20ALL%20REPOS-10B981?style=for-the-badge" alt="All Repos" /></a>
</p>

</div>

---

<a id="overview"></a>
## 💎 Overview &amp; Measured Impact

The **Kubernetes-side AWS platform layer** running on top of **[terraform-aws-iac](https://github.com/devops-arcgeom/terraform-aws-iac)**. Balances high availability, zero static credentials, and aggressive FinOps savings.

| Cost / Reliability Lever | Before | **After (Measured Impact)** |
| :--- | :--- | :--- |
| **Stateless EC2 Compute** | Static peak-sized node groups | **45%–70% savings** via Karpenter Spot + 30s consolidation |
| **Non-Prod NAT Cost** | 3 NAT gateways per dev cluster | **~66% savings** via single dev NAT + free S3/DDB endpoints |
| **Storage &amp; Database** | Legacy gp2 + x86 instances | **~20% EBS savings** (gp3) &amp; **15%–25%** Graviton efficiency |
| **Disaster Recovery** | Manual single-AZ DB failover | **RTO ~1–2 min / RPO ≤ 5 min** (Multi-AZ RDS + 14d PITR) |

> ☁️ Topic: **cloud** — zero on-premises dependencies.

---

<a id="features"></a>
## ✨ Key Features

<table>
<tr>
<td valign="top" width="50%">

### ⚡ Karpenter v1 Compute
* **Bottlerocket EC2NodeClass** with encrypted gp3 (3000 IOPS) &amp; IMDSv2 enforced
* **Dual NodePools:** general-purpose (Spot + OD) vs. critical-ondemand (tainted)
* **Disruption budgets** (20% / 1 node) prevent eviction storms during consolidation

</td>
<td valign="top" width="50%">

### 🔐 Ingress, Identity &amp; Secrets
* **ALB + WAFv2 Ingress** with HTTPS redirect, ACM TLS &amp; direct pod-ENI routing
* **EKS Pod Identity** syncs auto-rotated RDS credentials from Secrets Manager
* **Scoped IAM JSON policies** for GitHub OIDC &amp; read-only drift checks

</td>
</tr>
</table>

---

<a id="how-it-works"></a>
## ⚡ How It Works

1. **Terraform provisions VPC, EKS, system MNG &amp; RDS** with Karpenter IAM/SQS prerequisites.
2. **Karpenter launches right-sized Bottlerocket nodes** within seconds of pending pods.
3. **ESO syncs rotating DB passwords** via Pod Identity — zero IAM keys in Kubernetes.
4. **ALB terminates TLS &amp; WAFv2** and routes straight to pod ENIs (target-type ip).

```mermaid
flowchart LR
    ALB["AWS ALB + WAFv2\n(target-type: ip)"] --> GEN["general-purpose\nSpot + OD (45–70% off)"]
    ALB --> CRIT["critical-ondemand\nTainted On-Demand"]
    SYS["System MNG"] -.->|Karpenter v1| GEN & CRIT
    ESO["ESO (Pod Identity)"] --> SM["Secrets Manager"]
    GEN & CRIT --> RDS["Multi-AZ RDS\nRTO ~1–2 min"]
```

---

<a id="security"></a>
## 🛡️ Security &amp; Reliability

<table>
<tr>
<td valign="top" width="50%">

### 🔑 IMDSv2 + Bottlerocket
Immutable minimal OS with hop-limit 1 blocks SSRF credential theft.

</td>
<td valign="top" width="50%">

### 🚫 Zero Static AWS Keys
Pod Identity and GitHub OIDC issue exclusively short-lived IAM tokens.

</td>
</tr>
<tr>
<td valign="top" width="50%">

### 🛡️ WAFv2 + ACM TLS
HTTPS enforced globally with regional WAF filtering malicious payloads.

</td>
<td valign="top" width="50%">

### 📉 Graceful Spot Drains
SQS interruption handling replaces reclaimed nodes cleanly before termination.

</td>
</tr>
</table>

---

<a id="deploy"></a>
## 🚀 Quick Start

| Step | Manifest | Check |
| :-: | :--- | :--- |
| **1** | manifests/karpenter/ | EC2NodeClass &amp; NodePools Ready |
| **2** | manifests/eso/aws-secrets-store.yaml | ClusterSecretStore Valid |
| **3** | manifests/ingress/alb-ingress.yaml | ALB provisioned with WAFv2 &amp; TLS |

<details>
<summary>📋 <b>View Apply Commands</b></summary>

```console
kubectl apply -f manifests/karpenter/
kubectl apply -f manifests/eso/aws-secrets-store.yaml
kubectl apply -f manifests/ingress/alb-ingress.yaml
kubectl get ec2nodeclasses,nodepools,nodeclaims
kubectl get clustersecretstore aws-secrets-manager
```

</details>

---

<a id="files"></a>
## 🏗️ Tech Stack &amp; Key Files

<div align="center">
  <img src="https://skillicons.dev/icons?i=aws,kubernetes,terraform" alt="AWS, Kubernetes, Terraform" />
</div>

<br />

| File | Purpose |
| :--- | :--- |
| **[manifests/karpenter/ec2nodeclass.yaml](manifests/karpenter/ec2nodeclass.yaml)** | Bottlerocket v1, encrypted gp3 &amp; IMDSv2 |
| **[manifests/karpenter/nodepool-general.yaml](manifests/karpenter/nodepool-general.yaml)** | Spot + OD pool with 30s consolidation |
| **[manifests/karpenter/nodepool-critical.yaml](manifests/karpenter/nodepool-critical.yaml)** | On-Demand tainted critical pool |
| **[manifests/eso/aws-secrets-store.yaml](manifests/eso/aws-secrets-store.yaml)** | Pod Identity Secrets Manager ESO v1 |
| **[manifests/ingress/alb-ingress.yaml](manifests/ingress/alb-ingress.yaml)** | ALB Ingress with ACM TLS &amp; WAFv2 |
| **[finops/cost-optimization-guide.md](finops/cost-optimization-guide.md)** | AWS EKS &amp; VPC FinOps playbook |

<details>
<summary>📂 <b>View Directory Tree</b></summary>

```text
aws-eks-platform/
├── manifests/  # karpenter/, eso/, ingress/
├── iam/        # github-oidc-trust-policy.json, terraform-readonly-policy.json
├── finops/     # cost-optimization-guide.md, cost-optimization-guide.ru.md
├── .gitignore
├── LICENSE
├── README.md
└── README.ru.md
```

</details>

---

<a id="faq"></a>
## ❓ Quick FAQ

<details>
<summary><b>Why manage Karpenter NodePools outside Terraform?</b></summary>

Avoids CRD ordering errors during cluster bootstrap and lets teams tune instance families and budgets rapidly via GitOps PRs.

</details>

<details>
<summary><b>Can EKS sit behind Cloudflare Zero Trust instead of public ALB?</b></summary>

Yes — deploy **[cloudflare-zero-trust-edge](https://github.com/devops-arcgeom/cloudflare-zero-trust-edge)** and switch ingress to internal-only.

</details>

---

<div align="center">

<p>
  <a href="https://github.com/devops-arcgeom/devops-portfolio#track-a">🏠 <b>Back to Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/devops-arcgeom/terraform-aws-iac"><b>terraform-aws-iac</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/devops-arcgeom/cloudflare-zero-trust-edge"><b>cloudflare-zero-trust-edge</b></a> &nbsp;·&nbsp;
  <a href="#deploy">quick start</a> &nbsp;·&nbsp;
  <a href="#security">security</a> &nbsp;·&nbsp;
  <a href="#faq">faq</a>
</p>

<p><b>Part of the <a href="https://github.com/devops-arcgeom/devops-portfolio">DevOps Portfolio</a> — Topic: cloud.</b></p>

<p><sub>#AWS &nbsp;·&nbsp; #EKS &nbsp;·&nbsp; #Karpenter &nbsp;·&nbsp; #FinOps &nbsp;·&nbsp; #PodIdentity &nbsp;·&nbsp; #WAFv2</sub></p>

</div>
