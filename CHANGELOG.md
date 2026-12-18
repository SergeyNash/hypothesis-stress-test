# Changelog

В этом файле фиксируются все значимые изменения фреймворка **Hypothesis Stress Test**.

Формат основан на [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/),
используется формат MAJOR.MINOR.PATCH с проектным правилом: каждое обновление повышает MINOR, включая исправления и документацию.

Текущая версия: см. [VERSION](./VERSION).

## Политика версий

- Каждый отдельный пакет изменений (PR) повышает MINOR: `2.6.0 → 2.7.0 → 2.8.0`. Это относится к коду, правилам, skills, документации, тестам, CI и прототипам.
- PATCH остаётся `0`. Несколько исправлений в одном ещё не слитом PR используют одну новую версию; каждый коммит внутри PR не требует отдельного номера.
- Перед слиянием берётся текущая версия целевой ветки. Если другой PR уже повысил её, обновите свою ветку и назначьте следующий MINOR.
- Одновременно обновляются `VERSION`, версия в README, `.clinerules/00-hypothesis-framework.md` и датированная запись CHANGELOG. Все компоненты репозитория входят в этот пакет.
- Влитые изменения не оставляются в Unreleased. Изменение MAJOR согласуется отдельно; обычное обновление всегда увеличивает MINOR.
- CI проверяет согласованность версии, а для PR — повышение MINOR ровно на один относительно целевой ветки.

Версия фреймворка не совпадает с ID прогонов (`HYP-YYYY-MM-DD-NNN`). Для точного воспроизведения дополнительно фиксируйте коммит.

## [2.19.0] — 2026-12-18

- Установка и обновление рабочей папки Cline подключают пять навыков Research. Инструкции и материалы остаются в research/. Проверка гипотез запускается отдельно.

## [2.18.0] — 2026-11-25

- HTML начинается с рекомендации и карточек вопросов. Подробности доступны по ссылкам. В Markdown отдельно выделены наблюдения, открытый вопрос и основания.

## [2.17.0] — 2026-11-25

- README раскрывает восемь этапов и 14 skills. Шесть инженерных чертежей показывают слои анализа, запуск, источники, бизнес-ценность и решение владельца.

## [2.16.0] — 2026-11-24

- Human Report связывает вопросы владельца с конкретными основаниями, показывает фактическую статистику и сохраняет полный перечень материалов в Markdown и HTML.

## [2.15.0] — 2026-11-19

- В окне «HST · Прогресс» и снимке `--once` видны общий прогресс по сохранённым этапам и текущий этап.

## [2.14.0] — 2026-11-18

- Сопоставление решающего тезиса с конкретным фрагментом источника в синтезе, review и отчёте. Персона задаёт вопрос, исходное интервью учитывается один раз. Исправлены выводы учебного примера Wiki.
- Для внутреннего сервисного изменения добавлено действие `implement_in_scope` с общей рекомендацией `proceed` в проверенных границах. Профиль связывает каждое внутреннее действие с рекомендацией и отображением в отчёте.
- План и Decision Review проверяют числовые развилки подстановкой. Согласованный владельцем приоритет возвращается в сам план.
- Владелец может вернуть полевой результат в конкретный завершённый прогон. История ожиданий и решений остаётся в run.md, текущий результат виден в Markdown и HTML.
- [Учебные входы и порядок независимой проверки](examples/acceptance/README.md) воспроизводятся без исторических прогонов и внешних источников.

## [2.13.0] — 2026-11-16

- Восстановить обязательный итоговый human_report.html вместе с human_report.md. Удаление HTML-прогресса не означает удаление HTML-отчёта; отдельное разрешение на HTML в полном прогоне больше не требуется.
- Вернуть лёгкий самодостаточный HTML-шаблон: встроенный CSS, адаптивная вёрстка/печать, решение владельца отдельно от рекомендации, основания, ограничения, ближайшие проверки и ссылки на артефакты. Без JS/CDN/сервера, конвертеров, JSON и машинного аудита.
- Согласовать правила, навыки, workflows, профиль и документацию. Обе версии синхронизируются при решении владельца; итог отмечается сохранённым после записи обоих файлов. Для завершённого прогона HTML можно добавить без повторного исследования.
- Убрать восстановленный HTML-шаблон из списка удаляемых файлов обновления, сохранив удаление HTML-прогресса и прежнего runtime.

## [2.12.0] — 2026-11-16

- Ограничить исследование решающими вопросами: повторно использовать сохранённые основания, возвращаться к оригиналу при конкретном сомнении; ответ либо явный пробел — точка остановки. Внешний бюджет общий для прогона, не квота на каждый этап.
- Сократить бизнес-контекст внутреннего улучшения, убрать обязательное описание новой услуги и неприменимых сервисных глав. Согласовать навыки, ручные шаблоны и сервисный профиль; этапы добавляют новые выводы вместо повторения документов.
- Запретить самодельные shell/PowerShell/Python/regex-проверки, временные TXT-извлечения и отладку окружения внутри анализа. Установка/обновление/разработка остаются отдельными задачами.
- Сделать review предметным: ключевые тезисы, точные ссылки, противоположные исходы критериев; недоступный фрагмент не объявляется проверенным, предполагаемая эррата — применённой. Ближайшие проверки описываются подробно, дальние gaps — коротким backlog.
- Прогресс отмечается после успешного сохранения, время — только фактическое. Решение владельца видно в начале итогового отчёта отдельно от рекомендации модели. Документировать сопоставимый контрольный прогон без новой телеметрии и обещаний ускорения.

## [2.11.0] — 2026-11-16

- Remove the workflow/audit runtime, source discovery/extractor/snapshot/registry, JSON/JSONL contracts and markers. The model performs research and semantic review directly, writing Markdown phase outputs.
- Remove Go TUI, VS Code/Cline bridge, EXE/VSIX packaging and their workflows, tests and runtime settings. Remove HTML progress and HTTP server.
- Keep only HST Progress Task as a read-only Markdown viewer. Installation/updates and release checks remain separate maintenance tools.
- Rewrite active instructions/templates/workflows to use chat, native source tools and Markdown; final report is human_report.md, without technical RUN PASS.
- Upgrade cleanup retires known old framework/adapter/runtime files with backups, preserving user runs and custom files. First upgrade from old updater requires the new updater command documented in README.

## [2.10.0] — 2026-11-14

- Monitoring tolerates incomplete source events and temporarily malformed JSONL rows in a read-only display projection, with visible warnings; raw journal/audit reads remain strict.
- Missing phase history remains unknown/pending. Display recovery never invents completion or writes repaired events.
- Explicitly keep monitor debugging out of research runs. Python/HTML/Go viewers remain observational; real artifact audit failures are handled separately.

## [2.9.0] — 2026-11-14

- Fresh runs are dialogue-driven: native file bootstrap and just-in-time instructions; no mandatory Python/controller/viewer preflight before substantive work. Old lifecycle archives retain compatibility.
- Explicit new/resume/comparison boundaries, no old-run templates, no intentional validator failures, verbatim user model metadata.
- TUI transport bootstraps without controller/viewer or automatic analytical handoff; questions and acknowledgements remain delivery operations.
- Artifact checker supports phase diagnostics and explicit result persistence without phase transitions. Full source-bound audit remains required.
- Startup archive is an allowed output. Read-only elapsed timers in Python, HTML and Go viewers include recorded preparation and stop on completion/cancellation.

## [2.8.0] — 2026-11-14

- Первый пакет оптимизации: пассивные замеры существующих CLI без дополнительных вызовов модели, сводка времени/ожиданий/неразмеченных интервалов и числа проверок в performance_summary.json.
- Устранены повторные семантические проверки внутри одного complete и повторные полные аудиты внутри finish. Результат используется только в рамках текущего вызова; следующая команда снова проверяет изменяемые артефакты, журнал и источники.
- audit_records.py batch-claims проверяет пакет утверждений до одной записи реестра; ошибочный пакет не регистрируется частично. Источники и цитаты проверяются обычным способом.
- Зафиксирован контрольный сценарий pipeline-001: точный ввод, три отключённых канала, явный waiver review, версия и ручная метка модели. Изменение входа или каналов отвергается, чтобы сохранить сравнимость.
- Исторические прогоны автоматически не дополняются замерами. Неразмеченное время не называется временем рассуждения LLM. Сокращение содержательных артефактов и новые генераторы отложены до контрольных замеров.

## [2.7.0] — 2026-11-13

- Bubble Tea: реальная форма новой гипотезы, выбор профиля/источников/локальных папок и запуск до создания RUN_DIR. Исторические настройки остаются только для чтения.
- HST Pipeline Bridge для VS Code вызывает публичный API существующего Cline; отдельная авторизация CLI не требуется. Запросы и ответы используют ID и явное подтверждение исполнителя; источники заблокированы до приёма запроса.
- Вопросы HST и ответы обрабатываются через TUI с обычными гейтами; нативные разрешения инструментов сохраняются в Cline. Незаданные сервисные поля явно отмечаются неизвестными, а не выдумываются.
- Однократный --install размещает версионный EXE и VSIX, включает автоматическое открытие управления и отключает автозапуск дублирующего Python-монитора. Выход/повторное открытие восстанавливает запрос без повторной задачи.
- Сборки EXE содержат версию из VERSION; CI включает backend/API round-trip и упаковку модуля. Одновременно поддерживается один управляемый прогон в одной папке VS Code; переключать текущую задачу Cline во время него нельзя. Доставка EXE общим обновлятором пока не включена.

- Ранняя сессия подготовки в `.hst` до создания RUN_DIR: фактические действия, ожидания, ошибки и отмена видны в Python-терминале и отдельной строкой Bubble Tea.
- После подтверждённого bootstrap стартовая история сохраняется в `outputs/startup_events.jsonl`; активный прогон и проверка входа видны до prepare, без фиктивного PASS.
- Для полной готовой гипотезы карточка и предлагаемая папка подтверждаются одним однозначным ответом; инструкции запрещают повторный сбор переданных данных и преждевременное чтение всех слоёв.
- Начальное внутреннее рассуждение модели до первого вызова инструмента не измеряется. Исторические прогоны не меняются; новая визуализация Bubble Tea требует новой сборки EXE.

## [2.6.0] — 2026-11-13

- Прототип Bubble Tea: сборки Windows/Linux в Actions, выбор прогонов, демонстрация и просмотр реальных источников без возможности изменения.
- README и быстрый старт объясняют компоненты HST, обновление и диагностику блокировок Windows; общий обновлятор пока не устанавливает EXE.
- Обязательное повышение MINOR для каждого пакета изменений, включая исправления и документацию; автоматическая проверка в CI.

- Ранняя передача подготовки следующему этапу в full-run, идемпотентный start и запрет закрытия без зарегистрированного старта в новых прогонах.
- Промежуточный аудит ограничен своим и предшествующими слоями; уточнена проверка аффилиации без ложных срабатываний на роли и технические обозначения.
- Завершённый терминал показывает фактический результат проверки и ссылку на отчёт вместо ожидания событий.

- Обновление ZIP-установки одной командой: скачивание main, проверка архива, резервная копия и откат при ошибке применения; стабильный запуск из `.hst/update.py`.

- Verified per-stage completion, early source/claim audit gates, retryable completion and preserved FAIL/ERROR diagnostics for new runs.
- Source selection per run with optional workspace preferences, allowed KB folders and explicit disabled-channel disclosure.
- Full-width terminal journal, numbered stage table, compact source-history links, published HTML URL and polling diagnostics.
- Journal-based live snapshots, marker/journal discrepancy warnings and bounded retries for concurrent progress writes/Windows file sharing.
- Typed source/claim registration using captured anchors; consistent recognition of EVID headings at levels two and three.
- Historical runs retain their recorded protocol; no silent conversion of old reports to PASS.

- Опциональный Rich/Click просмотр в отдельном терминале VS Code: setup_workspace --terminal, безопасное объединение Tasks JSONC, ожидание новой гипотезы и переключение через явный active-run pointer. Среда зависимостей изолирована в базе.
- prepare публикует активный RUN_DIR до HTTP startup; activate выбирает существующий прогон без повторного анализа. Просмотр не переносит старые данные в новый прогон и не выбирает папки по времени.

- Audit version 2: снимок исходников, проверка хешей/фрагментов, чисел и EVID-привязок; Word читает таблицы/ссылки в порядке документа, Excel сохраняет доступные результаты формул без пересчёта.
- Проверки противоречий, исходной гипотезы, фактического поиска, границ клиентской выборки, повторов процедур, оплаты и сроков экспериментов.
- Явные условия допуска к пилоту; режим reported_only сохраняет ограничения быстрого анализа без обязательного тяжёлого пересчёта.
- Проверка viewer до фасилитатора и append-only история всех попыток валидации; --strict диагностирует старый протокол-2 прогон без миграции.

- Проверка явно выбранного RUN_DIR (`--run-dir`) отделена от регрессии примеров (`--examples`); запуск без цели отклоняется. PASS содержит scope/target и пределы проверки.
- Завершение Human Report проверяет весь текущий прогон, сохраняет run_validation.json и блокирует completed при FAIL.
- Протокол 2 для новых прогонов: реестр утверждений, происхождение/независимость источников, периоды чисел и явный критический разбор выводов. Исторические примеры сохраняют прежний структурный контракт.
- Проверенный локальный viewer при подготовке прогона, выбор глубины анализа таблиц, продолжение полного конвейера без повторных вопросов между слоями.
- Исправлена обработка Markdown-статусов/токенов и вертикальных планов; каждая строка/карточка действия проверяется отдельно.
- Исключены виртуальные окружения из поиска; уточнены реальные поисковые запросы, ошибки доступа, ограничения покрытия и русский язык выдачи.

### Уточнение HTML прогресса

- Для текстовых артефактов выставляется charset=utf-8; Markdown отдаётся как text/plain, чтобы прямые переходы из viewer корректно показывали кириллицу, стрелки и знак рубля. Байты файлов не перекодируются.

- Журнал слева в компактном моноширинном формате; этапы справа отсортированы по последнему обновлению, ожидающие этапы ниже. Новые записи во всех списках сверху; раскрытие источников сохраняется при обновлении.
- Корневой адрес viewer перенаправляется на /outputs/progress.html, чтобы относительный запрос progress.json загружался корректно; HTTP regression проверяет путь относительно фактического адреса страницы.

### Старт, полнота источников и наблюдаемость

- Skills `hst-start` и `hst-run` как основные точки входа; старые workflows делегируют им.
- Каталог структуры KB до отбора документов, приоритет тематических вложенных путей и поддерживаемых DOCX/XLSX; независимые лимиты обзора/чтения.
- Проверка полноты с пользователем после inventory и до retrieval marker; pending review не считается завершённым прогоном.
- Внешнее бизнес-исследование в Business Context: отдельный журнал/реестр EXT, B2B-протокол компаний и рынок/альтернативы. Публичный поиск включён в полный запрос, если явно не исключён; разрешения инструментов сохраняются.
- Журнал реальных фазовых/источниковых событий, derived JSON и живой HTML через локальный HTTP; отдельные состояния 401, пустой выдачи, ожидания, чтения и использования.
- Проверяемая установка адаптера в существующую KB без перезаписи конфликтов по умолчанию; указатель фактического имени вложенного фреймворка.
- Переписанный quick-start и итоговые сообщения с результатом и ограничениями вместо технических маркеров.
- Regression-тесты каталогизации/office, проверки полноты, безопасной установки и локального viewer. Полный пользовательский повтор в Cline остаётся приёмочным шагом.


### Добавлено

- **`assets/ru/`** — 8 диаграмм Tier A+B (PNG): architecture-overview, pipeline-4-stages, artifact-flow, signal-model, evidence-sources, cline-execution, business-value-flow, human-report-slice.
- **Russian writing skills** — sync upstream [`russian-humanizer`](https://github.com/SergeyNash/thinking-lab/tree/main/skills/russian-humanizer) в `.cline/skills/russian-humanizer/` с bundled `references/`.
- Project voice adapter: `humanizer/adapters/PUBLIC_EXPLAINER_VOICE.md`.
- `humanizer/USAGE.md` — когда какой mode и adapter использовать.
- **Human Decision Report MVP** — decision-facing `human_report.html` после Decision Review.
- Skill: `human-report-export` — компиляция verdict, readiness, reframing, validation priorities из существующих артефактов.
- Workflow: `/run-human-report-export.md`.
- Template: `templates/human-report-template.html`.
- Секции отчёта: What changed?, Decision Readiness, сгруппированные Detailed Artifacts с relative links.
- Marker: `human_report_complete.marker`.
- Пример: `examples/example-001/outputs/human_report.html`.

### Изменено

- `README.ru.md`, `architecture/diagram.ru.md` — иллюстрации Tier A+B из `assets/ru/` (PNG); секции Cline, Business Context, human_report.
- `README.md` — русский язык и README.ru.md как основной в language bar.
- `humanizer/README.md` — entry point; core rules переехали в skill `references/`.
- `README.md`, `README.ru.md` — `humanizer/` в структуре репо; ссылка на writing skills.
- `implementations/cline-contract.ru.md` — секция editorial skills для `russian-humanizer`.
- `/run-hypothesis.md` — Human Decision Report Export как шаг 8 (после Decision Review).
- `.clinerules/10-artifact-contracts.md` — контракт `human_report.html`, mapping readiness, правила relative links.
- Playbooks, examples, architecture run-structure, cline-contract — human report как основной human-facing output.
- `roadmap/README.md` — P1 фаза 1 отмечена как реализована.

### Удалено

- `product-sense/` — материалы конференции Product Sense.
- `illustration-prompts/` — брифы иллюстраций, включая слайды доклада.
- `humanizer/adapters/PRODUCT_SENSE_VOICE.md`.
- Дубли flat-копий: `humanizer/HUMANIZER_CORE.md`, `MODES.md`, `VOICE_ADAPTERS.md`, корневой `PRODUCT_SENSE_VOICE.md`.

---

## [2.5.0] — 2026-11-09

### Добавлено

- Опциональный service_business профиль: тип решения, стороны ролей, обещание услуги, две цепочки ценности, исполнимость, мощность и экономика.
- Четыре сервисные перспективы, включая подготовленного инженера заказчика.
- План проверки сервисной гипотезы шире интервью; сервисное действие и четыре контура в HTML.
- Синтетический example-005: проактивная поддержка с ограниченным применением ИИ.
- Bounded PDF/DOCX/XLSX/HTML extraction с явными якорями и пропусками.
- Перечень реализации, проверки контрактов и регрессионные тесты.

### Совместимость

- Отсутствующий профиль означает digital_product. Имена outputs и восемь маркеров сохранены. Новые сервисные поля обязательны только для service_business.


## [2.4.0] — 2026-07-03

### Добавлено

- **Business Context & Value Check** — слой, skill `business-context-value-check`, workflow `/run-business-context-value-check.md`.
- Артефакты: `business_context_analysis.md`, `missing_business_context.md`, `business_context_complete.marker`.
- **Executive Human Report** — секции business value, contradictions, cheapest validation.
- **example-002** — HR Tech demo для универсальности подхода.
- **product-sense/** — материалы конференции Product Sense.

### Изменено

- Порядок pipeline: Roles → Evidence → **Business Context** → Market → Synthesis → …
- example-001 обновлён: business context + executive report.
- Версия фреймворка **2.4.0**.

---


## [2.3.0] - 2026-06-23

### Добавлено

- **Local Evidence Discovery** — шаг до Market Layer для сбора трассируемых evidence из неструктурированной локальной KB (не «поиск по документам»).
- Skill: `local-knowledge-retrieval` (preview, guardrails, атомарные `EVID-NNN`).
- Workflow: `/run-knowledge-retrieval.md`.
- Layer doc: `layers/local-evidence-discovery-layer.md`.
- Manual template: `templates/knowledge-retrieval-prompt.md`.
- Design reference: `architecture/local-knowledge-retrieval.md`.
- Артефакты: `discovery_preview.md`, `evidence_inventory.md`, `knowledge_retrieval_complete.marker`.
- Контракт evidence: `evidence_type`, `relevance_reason`, `extraction_note`; правила атомарности.
- Пример mixed-source KB: `examples/example-001/kb-samples/` + discovery outputs.

### Изменено

- `/run-hypothesis.md` — Local Evidence Discovery как шаг 3 (между Facilitator и Market).
- Skill `hypothesis-market-layer` — inventory-first, затем Confluence MCP; четыре канала сигналов в output.
- `/run-market-layer.md` — читать `evidence_inventory.md` до Confluence search.
- `.clinerules/10-artifact-contracts.md`, `20-evidence-rules.md` — артефакты discovery и разделение каналов.
- Структура Market output: Local KB / Confluence / External / Inferred.
- Playbooks, quick-start, cline-setup, architecture docs, SVG diagrams — inventory-first flow.
- `examples/example-001/outputs/market_analysis.md` — local signals со ссылками на `EVID-*`.
- `roadmap/README.md` — P0 #1 отмечен как реализовано; `architecture/todo.md` — чеклист P0 #1.

---


## [2.2.2] - 2026-06-23

### Добавлено

- **Двойной confirm** для conversational run: (1) draft гипотезы (2) предложенный `RUN_DIR` (`HYP-YYYY-MM-DD-NNN`).
- **Диалог RUN_DIR** (Step 4b): сканирование прогонов за день, предложение следующего suffix, список существующих — «не трогаю».
- **New run isolation**: без явного `RUN_DIR:` в сообщении — всегда новый archive, без reuse открытых табов.
- **Trigger-тег** `#new-run` / `#новая` / `#новый-прогон` для явного указания нового прогона.
- **Artifact allowlist**: запрет несуществующих в контракте файлов (например `product_specification.md`) в conversational flow.
- Пример C (вторая гипотеза в тот же день → `002` vs `001`) в `examples/chat-first-run.md` и `.ru.md`.

### Изменено

- Skill `conversational-hypothesis-intake`: разделение Step 4a/4b, правила isolation, continue-existing только с `RUN_DIR:`.
- Workflow `run-hypothesis-conversational.md`: диалог RUN_DIR между confirm draft и bootstrap; do-not rules.
- `.clinerules/10-artifact-contracts.md` — dialog-confirmed bootstrap вместо автоматического.
- `.clinerules/00-hypothesis-framework.md` — режимы входа: новая гипотеза = новый `HYP-*-NNN` через диалог.
- Quick start, playbooks, cline-setup (EN/RU) — двойной confirm и guidance по `#новая`.

---


## [2.2.1] - 2026-06-23

### Добавлено

- **Trigger-теги intake** для conversational run: `#hypothesis`, `#context`, `#roles` (и RU-алиасы `#гипотеза`, `#контекст`, `#роли`).
- **Режим dirty input** (`#контекст`): извлечение полей гипотезы из таблиц Q&A, CustDev-заметок и неструктурированного discovery.
- **Шаг валидации извлечения**: агент показывает mapping Statement/Roles/Context и спрашивает подтверждение до draft карточки.
- **Статус-сообщения** до bootstrap: `runs/ ещё НЕ создан` до явного confirm.
- Пример B (dirty `#контекст`) в `examples/chat-first-run.md` и `.ru.md`.

### Изменено

- Skill `conversational-hypothesis-intake`: режимы intake (ready / dirty / roles-only), auto-detect, триггеры confirm.
- Workflow `run-hypothesis-conversational.md`: Step 0 определение режима; пример dirty input.
- Quick start, playbooks, cline-setup, README (EN/RU) — теги и guidance для грязных входов.
- `roadmap/README.md` — таблица релизов P0 #2 (2.2.0 / 2.2.1), follow-up бэклог.
- `architecture/todo.md` — секция Conversational Run (P0 #2): выполненное и открытые пункты.

---


## [2.2.0] - 2026-06-23

### Добавлено

- **Conversational Run (chat-first)** — основной сценарий запуска новой гипотезы из чата Cline.
- Новый skill: `conversational-hypothesis-intake` (guided Q&A, preview карточки, подтвердить/исправить/отменить).
- Новый workflow: `/run-hypothesis-conversational.md` (intake → auto bootstrap `RUN_DIR` → validate → полный pipeline).
- Автоматическое создание run archive в `runs/HYP-YYYY-MM-DD-NNN/` с `input/hypothesis.md` и `run.md`.
- Автоназначение metadata: `Hypothesis ID`, `Run ID`, `Created at`, `Status`.
- Repair-loop при failed validation: возврат в conversational intake перед повторной валидацией.
- Пошаговый пример: `examples/chat-first-run.md` (EN) и `examples/chat-first-run.ru.md` (RU).

### Изменено

- Chat-first задокументирован как **рекомендуемый** путь входа; file-first (`RUN_DIR` + `/run-hypothesis.md`) сохранён как fallback.
- `.clinerules/10-artifact-contracts.md` — правила bootstrap `RUN_DIR` и назначения ID в conversational flow.
- `.clinerules/00-hypothesis-framework.md` — таблица режимов входа (chat-first vs file-first).
- `roadmap/README.md` — Conversational Run отмечен как **P0 #2 реализовано**; Business Context перенумерован в P0 #3.
- Синхронизирована EN/RU документация: README, quick-start, cline-setup, cline-contract, playbooks, validate-input, templates/readme, architecture/implementations, architecture/overview, implementations/README.

---


## [2.1.0] - 2026-06-23

### Добавлено

- Новый этап **Customer Discovery Planning** между Synthesis и Decision Review.
- Новый skill: `customer-discovery-planning`.
- Новый workflow: `/run-customer-discovery-planning.md`.
- Новый manual template: `templates/customer-discovery-planning-prompt.md`.
- Новый layer doc: `layers/customer-discovery-planning-layer.md`.
- Новые артефакты: `customer_discovery_plan.md` и `customer_discovery_planning_complete.marker`.
- Добавлены примерные артефакты для `examples/example-001`:
  - `outputs/customer_discovery_plan.md`
  - `outputs/customer_discovery_planning_complete.marker`
- Новый skill: `local-knowledge-retrieval` (**Local Evidence Discovery**).
- Новый workflow: `/run-knowledge-retrieval.md`.
- Новый manual template: `templates/knowledge-retrieval-prompt.md`.
- Новый layer doc: `layers/local-evidence-discovery-layer.md`.
- Новые retrieval-артефакты: `discovery_preview.md`, `evidence_inventory.md`, `knowledge_retrieval_complete.marker`.

### Изменено

- Порядок полного пайплайна обновлён:
  - Validate -> Facilitator -> Market -> Synthesis -> Customer Discovery Planning -> Decision Review -> Human backlog decision.
- Prerequisites для Decision Review теперь учитывают outputs Customer Discovery Planning.
- В Synthesis следующий шаг теперь ведёт сначала в Customer Discovery Planning, затем в Decision Review.
- Контракты артефактов, workflows и документация синхронизированы в EN/RU:
  - README, playbooks, quick start, architecture docs, Cline contract/setup docs.
- Обновлены диаграммы пайплайна:
  - `assets/architecture-overview.svg`
  - `assets/artifact-flow.svg`
  - `assets/cline-workflow.svg`
- Полный пайплайн теперь включает Local Evidence Discovery перед Market:
  - Validate -> Facilitator -> Local Evidence Discovery -> Market -> Synthesis -> Customer Discovery Planning -> Decision Review -> Human backlog decision.
- В Market Layer добавлено раздельное представление каналов:
  - `Local Signals from Knowledge Base`
  - `Confluence Signals`
  - `External Market Signals`
  - `Inferred Signals`
- Market Layer теперь сначала использует `evidence_inventory.md`, затем Confluence, затем external/inferred.
- Обновлены контракты артефактов и evidence-rules для атомарных evidence items (`evidence_type`, `relevance_reason`, `extraction_note`) и retrieval preview.
- Синхронизирована EN/RU документация: architecture, playbooks, quick-start, Cline contract/setup, knowledge-base docs, templates.
- Дополнительно обновлены диаграммы и reference-output под новый поток:
  - `assets/cline-mcp-confluence.svg`
  - `assets/artifact-flow-clean.svg`
  - `examples/example-001/outputs/market_analysis.md`

---


## [2.0.0] - 2026-06-22

### Изменено

- **Контракт run archive (breaking):** вход гипотезы перенесён в `RUN_DIR/input/hypothesis.md`; outputs остаются в `RUN_DIR/outputs/`.
- Шаблон имени `RUN_DIR`: `runs/HYP-YYYY-MM-DD-NNN/`.
- Обязательный блок **Metadata** во входе: Hypothesis ID, Created at, Run ID, Status.
- Все skills, workflows, templates и документация обновлены под новые пути.
- `examples/example-001` переведён на layout архива (`input/`, `outputs/`, `run.md`).

### Добавлено

- Опциональная папка `input/attachments/` для вспомогательных файлов прогона.
- Migration note в `.clinerules/10-artifact-contracts.md` для пользователей старого layout.

---


## [1.3.0] - 2026-06-19

### Добавлено

- **Модель персон:** `knowledge-base/personas/`, `knowledge-base/interviews/`, `knowledge-base/persona-builds/`.
- Пять начальных AppSec personas (initial profiles, `confidence: low` до привязки CustDev).
- Правила persona evidence в `.clinerules/20-evidence-rules.md`.
- Поддержка matching personas в Roles Layer (`hypothesis-facilitator` skill).

---


## [1.2.0] - 2026-06-09

### Добавлено

- Паттерн **Local Optimization Trap** в Synthesis Layer.
- `validation_questions.md` как output Facilitator (behavior-based вопросы для интервью).

### Изменено

- Roles Layer в документации переименован в **Facilitator**.
- Расширены signal model и synthesis skill.

---


## [1.1.0] - 2026-06-09

### Добавлено

- **Decision Review** как обязательный gate после Synthesis.
- Skill `hypothesis-decision-review` и workflow `/run-decision-review.md`.
- Артефакты `decision_review.md` и `decision_review_complete.marker`.

---


## [1.0.0] - 2026-06-09

### Добавлено

- Tool-agnostic слоистый фреймворк: Roles, Market, Synthesis.
- **Cline adapter:** `.clinerules/`, `.cline/skills/`, slash-command workflows.
- Контракты артефактов, completion markers, изоляция `RUN_DIR`.
- Market Layer с Confluence-first и evidence rules (`local` / `external` / `inferred`).
- Quick Start, playbooks, architecture docs, `examples/example-001`.
- Двуязычная документация (EN / RU).

---


## [0.1.0] - 2026-06-08

### Добавлено

- Начальная концепция: стресс-тест существующих идей, а не генерация новых.
- Manual templates в `templates/`.
- Модель слоёв в `layers/`.

[2.2.2]: https://github.com/SergeyNash/hypothesis-stress-test/compare/v2.2.1...v2.2.2
[2.2.1]: https://github.com/SergeyNash/hypothesis-stress-test/compare/v2.2.0...v2.2.1
[2.2.0]: https://github.com/SergeyNash/hypothesis-stress-test/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/SergeyNash/hypothesis-stress-test/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/SergeyNash/hypothesis-stress-test/compare/v1.3.0...v2.0.0
[1.3.0]: https://github.com/SergeyNash/hypothesis-stress-test/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/SergeyNash/hypothesis-stress-test/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/SergeyNash/hypothesis-stress-test/compare/v1.0.0...v1.0.0
[1.0.0]: https://github.com/SergeyNash/hypothesis-stress-test/compare/v0.1.0...v1.0.0
[0.1.0]: https://github.com/SergeyNash/hypothesis-stress-test/releases/tag/v0.1.0
