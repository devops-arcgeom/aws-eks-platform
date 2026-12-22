<div align="right">
  🌍 <a href="README.md"><b>English</b></a> &nbsp;|&nbsp; <b>Русский</b>
</div>

<div align="left">
  ⬅️ Назад к <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md#track-a"><b>DevOps-портфолио</b></a> &nbsp;·&nbsp; <b>Тег:</b> cloud &nbsp;·&nbsp; <a href="https://github.com/devops-arcgeom/terraform-aws-iac/blob/main/README.ru.md"><b>terraform-aws-iac</b></a> &nbsp;·&nbsp; <a href="https://github.com/devops-arcgeom/cloudflare-zero-trust-edge/blob/main/README.ru.md"><b>cloudflare-zero-trust-edge</b></a>
</div>

<div align="center">

# AWS EKS Production Platform и FinOps

### Динамический Compute. Ноль статичных ключей. Встроенный FinOps.

**Production-манифесты AWS EKS с Karpenter v1 (Bottlerocket + Spot), Pod Identity, Secrets Manager ESO и WAFv2 ALB.**

<br />

[![Compute](https://img.shields.io/badge/ЭКОНОМИЯ%20COMPUTE-45%25--70%25-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)](#overview)
[![NAT](https://img.shields.io/badge/NON--PROD%20NAT-~66%25%20ДЕШЕВЛЕ-10B981?style=for-the-badge)](#overview)
[![RDS DR](https://img.shields.io/badge/RDS%20RTO-~1--2%20МИН-2563EB?style=for-the-badge)](#security)
[![Keys](https://img.shields.io/badge/СТАТИЧНЫЕ%20КЛЮЧИ-0-0EA5E9?style=for-the-badge)](#security)

<p>
  <a href="#overview">💎 <b>Обзор</b></a> &nbsp;·&nbsp;
  <a href="#features">✨ <b>Возможности</b></a> &nbsp;·&nbsp;
  <a href="#how-it-works">⚡ <b>Как работает</b></a> &nbsp;·&nbsp;
  <a href="#security">🛡️ <b>Безопасность</b></a> &nbsp;·&nbsp;
  <a href="#deploy">🚀 <b>Запуск</b></a> &nbsp;·&nbsp;
  <a href="#files">📚 <b>Файлы</b></a> &nbsp;·&nbsp;
  <a href="#faq">❓ <b>FAQ</b></a>
</p>

<p>
  <a href="#deploy"><img src="https://img.shields.io/badge/%F0%9F%9A%80%20БЫСТРЫЙ%20СТАРТ-0066FF?style=for-the-badge" alt="Быстрый старт" /></a>
  <a href="finops/cost-optimization-guide.ru.md"><img src="https://img.shields.io/badge/ГАЙД%20FINOPS-181717?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="Гайд FinOps" /></a>
  <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md#projects"><img src="https://img.shields.io/badge/%E2%AC%85%20ВСЕ%20РЕПО-10B981?style=for-the-badge" alt="Все репо" /></a>
</p>

</div>

---

<a id="overview"></a>
## 💎 Обзор и измеримый эффект

**Платформенный слой Kubernetes на AWS**, работающий поверх **[terraform-aws-iac](https://github.com/devops-arcgeom/terraform-aws-iac/blob/main/README.ru.md)**. Сочетает отказоустойчивость, отсутствие статичных ключей и заметную экономию бюджета.

| Рычаг экономии / надёжности | Было | **Стало (измеримый эффект)** |
| :--- | :--- | :--- |
| **Stateless EC2 Compute** | Статичные группы под пик 24/7 | **45%–70% экономии** (Karpenter Spot + консолидация 30с) |
| **Non-Prod NAT** | 3 NAT Gateway на dev-кластер | **~66% экономии** (1 NAT в dev + бесплатные S3/DDB endpoints) |
| **Хранилище и БД** | Старый gp2 и x86-инстансы | **~20% экономии EBS** (gp3) и **15%–25%** на Graviton |
| **Отказоустойчивость БД** | Ручной фейловер single-AZ | **RTO ~1–2 мин / RPO ≤ 5 мин** (Multi-AZ RDS + PITR 14 дней) |

> ☁️ Тег: **cloud** — без зависимостей от on-premises.

---

<a id="features"></a>
## ✨ Ключевые возможности

<table>
<tr>
<td valign="top" width="50%">

### ⚡ Compute на Karpenter v1
* **Bottlerocket EC2NodeClass** с шифрованным gp3 (3000 IOPS) и обязательным IMDSv2
* **Два пула NodePool:** general-purpose (Spot + OD) и critical-ondemand (с taint)
* **Бюджеты вытеснения** (20% / 1 нода) исключают каскадные рестарты при консолидации

</td>
<td valign="top" width="50%">

### 🔐 Вход, доступ и секреты
* **ALB + WAFv2 Ingress** с редиректом на HTTPS, ACM TLS и target-type ip
* **EKS Pod Identity** синхронизирует ротируемые пароли RDS из Secrets Manager
* **Минимальные IAM JSON-политики** для GitHub OIDC и read-only проверки дрифта

</td>
</tr>
</table>

---

<a id="how-it-works"></a>
## ⚡ Как это работает

1. **Terraform готовит VPC, EKS, группу system и RDS** с ресурсами IAM/SQS для Karpenter.
2. **Karpenter запускает нужные Bottlerocket-ноды** за секунды при появлении pending-подов.
3. **ESO подтягивает ротируемые пароли БД** через Pod Identity без IAM-ключей в Kubernetes.
4. **ALB терминирует TLS и WAFv2** и направляет трафик напрямую в pod ENI.

```mermaid
flowchart LR
    ALB["AWS ALB + WAFv2\n(target-type: ip)"] --> GEN["general-purpose\nSpot + OD (45–70%)"]
    ALB --> CRIT["critical-ondemand\nTainted On-Demand"]
    SYS["System MNG"] -.->|Karpenter v1| GEN & CRIT
    ESO["ESO (Pod Identity)"] --> SM["Secrets Manager"]
    GEN & CRIT --> RDS["Multi-AZ RDS\nRTO ~1–2 мин"]
```

---

<a id="security"></a>
## 🛡️ Безопасность и надёжность

<table>
<tr>
<td valign="top" width="50%">

### 🔑 IMDSv2 + Bottlerocket
Минимальная неизменяемая ОС с hop-limit 1 блокирует кражу метаданных через SSRF.

</td>
<td valign="top" width="50%">

### 🚫 Ноль статичных ключей AWS
Pod Identity и GitHub OIDC выдают только короткоживущие IAM-токены.

</td>
</tr>
<tr>
<td valign="top" width="50%">

### 🛡️ WAFv2 + ACM TLS
HTTPS включён глобально, региональный WAF фильтрует вредоносные запросы.

</td>
<td valign="top" width="50%">

### 📉 Плавный дренаж Spot
SQS-очередь прерываний заранее выводит поды до изъятия EC2-ноды.

</td>
</tr>
</table>

---

<a id="deploy"></a>
## 🚀 Быстрый старт

| Шаг | Манифест | Проверка |
| :-: | :--- | :--- |
| **1** | manifests/karpenter/ | EC2NodeClass и NodePools в статусе Ready |
| **2** | manifests/eso/aws-secrets-store.yaml | ClusterSecretStore в статусе Valid |
| **3** | manifests/ingress/alb-ingress.yaml | ALB создан с WAFv2 и TLS |

<details>
<summary>📋 <b>Показать команды применения</b></summary>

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
## 🏗️ Стек и ключевые файлы

<div align="center">
  <img src="https://skillicons.dev/icons?i=aws,kubernetes,terraform" alt="AWS, Kubernetes, Terraform" />
</div>

<br />

| Файл | Назначение |
| :--- | :--- |
| **[manifests/karpenter/ec2nodeclass.yaml](manifests/karpenter/ec2nodeclass.yaml)** | Bottlerocket v1, шифрованный gp3 и IMDSv2 |
| **[manifests/karpenter/nodepool-general.yaml](manifests/karpenter/nodepool-general.yaml)** | Пул Spot + OD с консолидацией 30с |
| **[manifests/karpenter/nodepool-critical.yaml](manifests/karpenter/nodepool-critical.yaml)** | Выделенный On-Demand пул с taint |
| **[manifests/eso/aws-secrets-store.yaml](manifests/eso/aws-secrets-store.yaml)** | Pod Identity Secrets Manager ESO v1 |
| **[manifests/ingress/alb-ingress.yaml](manifests/ingress/alb-ingress.yaml)** | ALB Ingress с ACM TLS и WAFv2 |
| **[finops/cost-optimization-guide.ru.md](finops/cost-optimization-guide.ru.md)** | Практический гайд по FinOps в AWS |

<details>
<summary>📂 <b>Показать дерево файлов</b></summary>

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
## ❓ Частые вопросы

<details>
<summary><b>Зачем управлять NodePool вне Terraform?</b></summary>

Это исключает проблемы порядка CRD при bootstrap и позволяет быстро менять семейства инстансов и лимиты через GitOps PR.

</details>

<details>
<summary><b>Можно ли закрыть EKS за Cloudflare Zero Trust вместо публичного ALB?</b></summary>

Да — разверните **[cloudflare-zero-trust-edge](https://github.com/devops-arcgeom/cloudflare-zero-trust-edge/blob/main/README.ru.md)** и переведите ingress во внутренний режим.

</details>

---

<div align="center">

<p>
  <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md#track-a">🏠 <b>Назад к портфолио</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/devops-arcgeom/terraform-aws-iac/blob/main/README.ru.md"><b>terraform-aws-iac</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/devops-arcgeom/cloudflare-zero-trust-edge/blob/main/README.ru.md"><b>cloudflare-zero-trust-edge</b></a> &nbsp;·&nbsp;
  <a href="#deploy">запуск</a> &nbsp;·&nbsp;
  <a href="#security">безопасность</a> &nbsp;·&nbsp;
  <a href="#faq">faq</a>
</p>

<p><b>Часть <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md">DevOps-портфолио</a> — Тег: cloud.</b></p>

<p><sub>#AWS &nbsp;·&nbsp; #EKS &nbsp;·&nbsp; #Karpenter &nbsp;·&nbsp; #FinOps &nbsp;·&nbsp; #PodIdentity &nbsp;·&nbsp; #WAFv2</sub></p>

</div>
