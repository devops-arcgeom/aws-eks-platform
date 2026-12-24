<div align="right">
  🌍 <a href="cost-optimization-guide.md"><b>English</b></a> &nbsp;|&nbsp; <b>Русский</b>
</div>

# Руководство по AWS EKS FinOps и оптимизации затрат

Практические рычаги из решений **Track A · AWS Cloud** для снижения счетов AWS без потери надёжности.

| Рычаг | Реализация | Типичная экономия |
| :--- | :--- | :--- |
| **Karpenter Spot + консолидация** | Пул general-purpose сочетает Spot и On-Demand с консолидацией 30с | **45%–70%** на stateless compute |
| **Tiered NAT по окружениям** | Один NAT Gateway в dev и по одному на AZ в prod | **~66%** на non-prod NAT |
| **VPC Gateway Endpoints** | Бесплатные шлюзы S3 и DynamoDB в обход NAT | Убирает \$0.045/ГБ за трафик ECR/S3 |
| **EBS gp3 по умолчанию** | Базовые 3000 IOPS / 125 МБ/с вместо gp2 | **~20%** дешевле хранение |
| **Graviton RDS (db.t4g / db.r6g)** | ARM64-инстансы PostgreSQL 16 в dev и prod | **15%–25%** лучше цена/производительность |
| **Объединение ALB** | Группировка HTTP-маршрутов через общий IngressGroup | Экономит \$16–\$25/мес на лишний ALB |

## Чек-лист эксплуатации

* Задавайте CPU/memory requests и limits на каждом поде (через **[helm-platform-charts](https://github.com/devops-uz-support/helm-platform-charts/blob/main/README.ru.md)**) для точной упаковки нод Karpenter.
* Раз в квартал пересматривайте бюджеты вытеснения NodePool, чтобы избежать шторма рестартов Spot в пики.
* Проставляйте default_tags (Project, Environment, Layer) в Terraform для прозрачного учёта в AWS Cost Explorer.
