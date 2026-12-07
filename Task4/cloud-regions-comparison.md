# Облачные варианты и смета размещения

Сравнение по одному корзинному профилю. Две Linux VM 2 vCPU / 8 GB × 730 ч, 100 GB SSD, 200 GB исходящего трафика, базовый балансировщик и снимки. Цены USD/месяц, без налогов и скидок. Цифры — плановые диапазоны для закупки, коммерческие котировки и трассы от местных операторов ещё не получены. Полные затраты двух стран и SaaS считаются отдельно в [TCO](../Task2/tco-model.xlsx).

| Регион и поставщик | Нужные сервисы | Оценка цены | RTT p50 из Лагоса / Найроби / Йоханнесбурга, мс | Условие SLA | Решение |
|---|---|---:|---|---|---|
| AWS Cape Town `af-south-1` | EC2, EBS, S3, ELB, EKS/RDS по подтверждению конфигурации | $190–310 | 80–140 / 65–120 / 20–45 | EC2 99,99% при размещении по нескольким AZ, отдельно от других продуктов | Общий слой без персональных данных. Кандидат на ZA |
| GCP Johannesburg `africa-south1` | Compute Engine, Cloud Storage и регионально доступные GKE, LB и Cloud SQL | $180–300 | 75–135 / 55–105 / 5–25 | Compute Engine Premium 99,99% для нескольких зон в регионе | Альтернатива ZA и переносимого control plane |
| Azure South Africa North | VM, Azure Disk, Blob Storage, AKS и PostgreSQL после проверки SKU и зоны | $210–340 | 75–135 / 55–105 / 5–25 | VM 99,99% при подходящей схеме ≥2 зон | Альтернатива при лучшем местном договоре и пробе |
| Equinix/MainOne, Лагос, NG | Локальная инфраструктура, IP-транзит, IaaS через подтверждённый контракт или colocated VM; PostgreSQL и Ingress своими силами | $270–600 | 5–35 / 65–155 / 75–145 | Требование договора ≥99,9% по доступу к платформе, local carrier diversity. Публичная гарантия для проектной корзины не найдена | Кандидат основной площадки NG, независимый резерв внутри NG по отдельному договору |

Nairobi A/B оценивается отдельной закупкой локальных площадок. Africa Data Centres и другой местный оператор могут предоставить инфраструктуру, но цена, независимость питания и маршрутов, наличие VM и условия резерва требуют письменного подтверждения. AWS/GCP/Azure из таблицы обслуживают только задачи, допустимые в ZA. Для NG и KE они не считаются заменой местной БД.

Источники возможностей и SLA. [AWS регионы](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-regions.html), [EC2 SLA](https://aws.amazon.com/compute/sla/), [Google регионы/зоны](https://cloud.google.com/compute/docs/regions-zones), [Compute SLA](https://cloud.google.com/compute/sla), [Azure регионы](https://learn.microsoft.com/azure/reliability/availability-zones-region-support), [Azure VM SLA](https://azure.microsoft.com/en-us/support/legal/sla/virtual-machines/), [площадки в Нигерии](https://www.ixpn.ng/locations/). Цены сверяются по [AWS Pricing Calculator](https://calculator.aws/), [Google Cloud Pricing Calculator](https://cloud.google.com/products/calculator) и [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/). RTT не являются замерами или гарантией. Мобильная сеть добавляет собственную задержку. В W2 провести 48 ч проб по трём провайдерам доступа с HTTP/TLS, p50/p95 и потерями, затребовать локальные цены, счета с отсрочкой и условия выхода из договора.

## Assumptions

Рабочие диапазоны сформированы как 1 460 VM-часов по $0,09–0,30 плюс объекты, сеть, LB и снимки. Резерв включается в смету отдельной строкой. SLA продукта не равен контракту IaaS. Выбор подчинён C01, C03, C08 и критерию закупки CFO.
