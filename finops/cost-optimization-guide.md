<div align="right">
  🌍 <b>English</b> &nbsp;|&nbsp; <a href="cost-optimization-guide.ru.md"><b>Русский</b></a>
</div>

# AWS EKS FinOps &amp; Cost Optimization Guide

Practical levers built into the **Track A · AWS Cloud** blueprints to reduce AWS spend without sacrificing reliability.

| Lever | Implementation | Typical Savings |
| :--- | :--- | :--- |
| **Karpenter Spot + Consolidation** | general-purpose pool mixes spot and on-demand with 30s consolidation | **45%–70%** on stateless compute |
| **Environment-Tiered NAT** | Single NAT gateway on dev; one NAT per AZ on prod | **~66%** on non-prod NAT hourly cost |
| **VPC Gateway Endpoints** | Free S3 &amp; DynamoDB Gateway Endpoints bypass NAT processing fees | Eliminates \$0.045/GB on ECR/S3 pulls |
| **EBS gp3 Defaults** | Baseline 3,000 IOPS / 125 MB/s instead of legacy gp2 burst volumes | **~20%** lower storage cost |
| **Graviton RDS (db.t4g / db.r6g)** | ARM64 instances for PostgreSQL 16 across dev and prod | **15%–25%** better price/performance |
| **ALB Sharing** | Consolidate compatible HTTP routes under a shared ALB IngressGroup | Avoids \$16–\$25/mo per redundant ALB |

## Operating Checklist

* Enforce CPU/memory requests and limits on every pod (via **[helm-platform-charts](https://github.com/devops-uz-support/helm-platform-charts)**) so Karpenter packs nodes accurately.
* Review NodePool disruption budgets quarterly to prevent Spot reclaim churn during peak traffic.
* Tag all Terraform resources via default_tags (Project, Environment, Layer) for clean AWS Cost Explorer chargebacks.
