# Карта источников B2B

## Обязательный обход каждого дня или запрошенного периода

Начни с западных вендоров. Выполни отдельный поиск по каждому из 14 поставщиков. Для недельного запуска достаточно подтверждённого охвата всего окна в дневных записях, восполни пробелы. Используй домены как стартовые точки, переходи к продуктовым порталам. Ищи также по прежним именам продуктов.

| Вендор | Отправные точки и темы |
|---|---|
| Microsoft | learn.microsoft.com, techcommunity.microsoft.com, Azure Updates, Windows Server, AD, Exchange, SQL Server, Hyper-V, Microsoft 365 |
| Broadcom | support.broadcom.com, VMware Cloud Foundation, vSphere, vSAN, NSX, лицензирование |
| Oracle | oracle.com, blogs.oracle.com, Database, RAC, Data Guard, Linux, Java, OCI |
| Zabbix | zabbix.com, release notes, proxy, масштабирование, интеграции |
| Omnissa | omnissa.com, Horizon, Workspace ONE, совместимость VDI |
| Citrix | citrix.com, docs.citrix.com, NetScaler, DaaS, Virtual Apps and Desktops |
| Veeam | veeam.com, KB, changelog, Backup & Replication, восстановление |
| Orion soft | orionsoft.ru, zVirt, Termit, StarVault, StarScale AI |
| Киберпротект | cyberprotect.ru, Кибер Бэкап, Кибер Хранилище, Кибер Инфраструктура |
| Postgres Professional | postgrespro.ru, релизы Postgres Pro, совместимость с 1С, поддержка |
| Группа Астра | astra.ru, Astra Linux, ALD Pro, RuPost, «Брест», Tantor |
| Р7-Офис | r7-office.ru, support.r7-office.ru, серверные редакции, совместимость и миграция |
| Яндекс | yandex.cloud, Yandex Cloud, AI Studio, Яндекс 360 для бизнеса, истории внедрений |
| VK | VK Cloud, VK WorkSpace, Tarantool, корпоративные коммуникации и данные |

Для каждого проверь официальную ленту релизов, KB или жизненного цикла и отдельно ищи внедрения, изменения поддержки и лицензий, инциденты и инженерные статьи. Указывай конкретную редакцию. Различай анонс, предварительную версию, промышленный выпуск и фактическое внедрение. Потребительские новости пропускай.

## ИИ и инфраструктура — три обязательных поиска

По каждой строке ищи на русском и английском, включая публикации самих предприятий, технические доклады, научные работы и официальную документацию. Проверяй и источники за пределами списка поставщиков.

- **Инфраструктура для ИИ.** GPU-кластеры, сеть, СХД, Kubernetes, локальный инференс, очереди, энергопотребление, стоимость запроса. NVIDIA, AMD, Red Hat, CoreWeave, vLLM. Запросы «эксплуатация GPU-кластера», «inference serving reliability».
- **ИИ для эксплуатации.** AIOps, корреляция событий, диагностика, действия агентов и их откат, трудозатраты дежурных. ServiceNow, Dynatrace, Datadog, Grafana Labs, SREcon, arXiv. Запросы «ИИ для разбора инцидентов», «incident response agent evaluation».
- **Эксплуатация самого ИИ-сервиса.** Агенты в бизнес-процессах, модели, RAG, векторные БД, аудит, права, деградация качества, резервирование и восстановление. OpenAI, Anthropic, Google Cloud, Azure, AWS, Яндекс, VK. Запросы «отказоустойчивость ИИ-платформы», «enterprise AI agent production incident». Отделяй стендовые оценки от промышленной эксплуатации.

## Дополнительный круг

За неделю изучи минимум одного поставщика из каждой группы, меняй выбор по истории охвата. Если история пуста, начни с первого. Отдельно ищи события в смежных отраслях.

- ОС и виртуализация — Red Hat, SUSE, Canonical, Nutanix, Proxmox, РЕД СОФТ, Базальт СПО, Базис.
- Данные и резервирование — Commvault, Rubrik, Cohesity, NetApp, Dell Technologies, Arenadata, YADRO.
- Мониторинг и сервис — Grafana Labs, Elastic, ServiceNow, Dynatrace, Datadog, Naumen.
- Рабочее место и прикладные платформы — 1С, МойОфис, CommuniGate Pro, Группа Рунити.
- Облака и оборудование — Google Cloud, AWS, HPE, Cisco, Selectel, Cloud.ru.

## Сквозные темы

Для каждой строки проверь минимум один профильный источник и выполни тематический поиск. Даты фильтра сверяй с оригиналом.

| Тема | Где искать | Примеры поисковых фраз |
|---|---|---|
| Жизненный цикл и договоры | Microsoft Lifecycle, Broadcom, Red Hat, Oracle, Группа Астра, Postgres Professional, 1С | end of support, subscription changes, прекращение сопровождения |
| Эксплуатация и отказоустойчивость | Отчёты об инцидентах Cloudflare, AWS, Azure, Google Cloud, Яндекс Cloud, Selectel, технические блоги самих заказчиков | postmortem, restore dependencies, разбор аварии, время восстановления |
| Системное ПО и инфраструктура | PostgreSQL, Linux, Kubernetes, Proxmox, Ceph, Zabbix, Prometheus, Veeam, поставщики СХД, почты, VDI и каталогов | breaking changes, upgrade path, совместимость, миграция, резервное копирование |
| ИБ и требования | Бюллетени поставщиков, CERT, CISA, ФСТЭК, официальные публикации регуляторов соответствующей страны | remediation deadline, требования к восстановлению, сроки обновления |
| AI, автоматизация и инженерные исследования | arXiv, USENIX, ACM, OpenReview, SREcon, репозитории и публикации авторов | incident diagnosis, on-call toil, AIOps evaluation, автоматизация эксплуатации |
| Изменение спроса и рынка | Сообщения покупателей и продавцов о сделках, раскрытие эмитентов, ЕИС закупок, публичные технические задания | интеграция ИТ после слияния, сопровождение 24х7, managed services tender |
| Смежные отрасли | Операторы связи, промышленность, финтех, логистика, новые платформы разработки и обработки данных | edge operations, fleet management, platform engineering, эксплуатация распределённых площадок |

В СМИ и агрегаторах ищи повод выйти на оригинал. Для сделки различай намерение и закрытие, для закупки — объявление и заключённый договор, для исследования — эксперимент и промышленное применение. Если неизвестны парк клиента, стоимость часа или условия SLA, запиши это как вопрос.
