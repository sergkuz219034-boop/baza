---
title: TrafficHub Dev Harness Memory
type: concept
tags: [traffichub, focusgroup, harness, memory, devops, agents, knowledge-graph]
sources:
  - "TrafficHub-repo/AGENTS.md"
  - "TrafficHub-repo/.agent/memory/"
  - "TrafficHub-repo/.agent/skills/"
updated: 2026-12-25
status: active
---

# TrafficHub Dev/Debug Harness, Граф знаний и Каскадное обучение

> Автосинхронизация из `TrafficHub-repo/.agent/memory/` командой `python scripts/harness.py sync-wiki`.
> Связанные заметки: [[00_Главное/Index|Индекс базы]] · [[01_Правила/ИИ/Harness Codex TrafficHub|Harness Codex TrafficHub]] · [[02_Код/Сущности/Focus Group — интерфейс и воронка|Focus Group]]

---

# Ролевая система агентов, Скиллы, Граф знаний и Каскадное обучение

Единая мультиагентная архитектура разработки и дебага TrafficHub + FocusGroup: **8 специализированных ролей**, закреплённые за ними **скиллы**, живая **БД Графа знаний (`SQLite + JSON`)**, **Радар ресёрча инструментов** и **4-уровневое каскадное обучение**.

---

## 1. 8 Ролей, Модели и Скиллы

| Роль | За что отвечает | Модель (основная / резерв) | Закреплённые скиллы (внешние + проектные) |
| :--- | :--- | :--- | :--- |
| **1. Оркестратор** | Принимает задачу, запрашивает контекст из БД Графа знаний (`kg-context`), делит план на шаги, раздаёт субагентам их каскадные брифы из `role_briefs.md` и держит ответы без воды. | **Orchestrator (Carbon)** / **Gemini Carbon (`Medium`)**<br>*(тяжёлая архитектура — **Orchestrator (Neon)**)* | `traffichub-orchestrator`, `caveman`, `caveman-compress`, `token-saver`, `run-workflow` |
| **2. Разведчик кода и логов** | Мгновенно ищет по большим файлам (`app.js`, `server.py`, `vbiv_bot.py`), снимает логи `DE`/`RU` и считает выгрузки кандидатов/TG, возвращая ультра-сжатую сводку. | **Gemini Hydrogen (`Low` / `Medium`)** / **Gemini Helium** | `caveman`, `token-saver`, `telegram-list-counts` |
| **3. Инструментальный Ресёрчер** | Ищет и сравнивает лучшие библиотеки, внешние API, LLM-модели, конкурентов (как Lead Studio / Telos) и паттерны под задачу, записывает вердикт в **Радар инструментов** (`tool-add`). | **Gemini Carbon (`Medium`)** / **Gemini Neon (`Medium`)** | `traffichub-tool-research`, `competitor-profiling`, `caveman`, `token-saver` |
| **4. Бэкенд-дебаггер** | Чинит сложные баги Python, PostgreSQL, Redis, Telethon, Playwright, пишет платформы автозаполнения офферов и связку `DE ↔ RU`. | **Gemini Neon (`High`)**<br>*(резерв: **Claude Opus 5.5 / 5.6**)* | `lean-build`, `best-practices`, `focusgroup-legal-contracts`, `traffichub-cascade-learn`, `caveman` |
| **5. UI/UX Инженер** | Верстает и полирует дашборд (`dashboard/app.js`, `style.css`), лендинг (`landing-*.css/js`) и кабинет FocusGroup: дизайн, микро-анимации, бренд-SVG, скорость, конверсия и копирайтинг. | **Gemini Carbon (`Medium` / `High`)**<br>*(резерв: **Claude Sonnet 5.5 / 5.6**)* | `impeccable`, `ui-ux-pro-max`, `frontend-design`, `make-interfaces-feel-better`, `design-dna`, `traffichub-brand-svg`, `performance`, `core-web-vitals`, `cro`, `copywriting`, `copy-editing`, `seo`, `offers` |
| **6. Визуальный инспектор (Вьювер)** | Проверяет реальный UI через Playwright на ПК (`1440×900`) и телефоне (`390×844`) в обеих темах, гоняет аудит качества, доступности и Core Web Vitals, ловит ошибки консоли. | **Gemini Carbon (`Low` / `Medium`)** | `playwright-visual-verify`, `playwright`, `web-quality-audit`, `web-design-guidelines`, `accessibility`, `core-web-vitals`, `caveman` |
| **7. Код-ревьюер** | Независимый агент со «свежим взглядом» проводит полный аудит `git diff` и репо на баги, безопасность, потерю данных и регрессии по БД Графа знаний. | **Gemini Neon (`Medium` / `High`)** | `traffichub-project-audit`, `best-practices`, `traffichub-cascade-learn`, `lean-build`, `caveman` |
| **8. Релиз-инженер (Доктор)** | Гоняет `harness.py check` → `deploy-*` → `doctor`, безопасно чистит прод-серверы и GitHub, сжимает память, запускает `learn` и синхронизирует Obsidian `База знаний`. | **Gemini Carbon (`Low`)** / **Gemini Hydrogen (`Medium`)** | `traffichub-cascade-learn`, `traffichub-server-cleanup`, `github-repair-and-cleanup`, `focusgroup-deploy-safe`, `karpathy-obsidian-wiki`, `karpathy-llm-wiki`, `caveman-compress` |

---

## 2. База данных Графа знаний (`.agent/memory/knowledge_graph.db` + `.json`)

Вместо разрозненных текстовых заметок вся архитектура хранится в локальной **SQLite БД** (`knowledge_graph.db`) с автоматическим версионируемым слепком `knowledge_graph.json`:
- **`nodes` (Узлы):** серверы (`main-de`, `ru-worker`), сервисы (`traffichub-app`, `traffichub-worker`, `ru-offer-worker`, `focusgroup-app`), фронтенд (`dashboard-ui`, `landing-ui`), модули (`funnel-board`, `hr-agent`, `telethon-mailing`, `focusgroup-offer`) и таблицы БД (`autolead_leads`, `autolead_send_history`).
- **`edges` (Связи):** `deploys_to`, `served_by`, `dispatches_to`, `executes`, `submits_to`, `reads_from`, `calls_api`.
- **`lessons` (Уроки):** проверенные на проде правила и ловушки, привязанные к конкретному узлу и конкретной роли.
- **`tools` (Радар инструментов):** реестр исследованных технологий со статусами `ADOPT` (Принято), `TRIAL` (В тесте), `REJECT` (Запрещено).

Перед правкой любого модуля агент вызывает:
```powershell
python scripts/harness.py kg-context "landing-ui"
python scripts/harness.py tool-search "parsing"
```

---

## 3. Каскадное самообучение (4 уровня)

Когда любой агент находит причину бага, ревьюер ловит ошибку или ресёрчер находит лучший инструмент, вызывается одна команда:
```powershell
python scripts/harness.py learn --node "<узел>" --role "<роль>" --severity high --title "<правило>" --lesson "<суть>"
```
Она автоматически запускает **каскад из 4 уровней**:
1. **БД Графа знаний (`knowledge_graph.db` + `.json`):** привязывает урок к узлу архитектуры, чтобы он всплывал при любом `kg-context`.
2. **Реестр ловушек (`gotchas.md`):** дописывает правило в git-память репозитория.
3. **Шпаргалки субагентов (`role_briefs.md`):** автоматически пересобирает персональные инструкции для каждой из 8 ролей — **каждый новый субагент со старта наследует опыт всех предыдущих сессий**.
4. **Obsidian `База знаний` + GitHub (`sync-wiki --push`):** обновляет Mermaid-диаграмму графа, таблицу Радара инструментов и каскадные брифы в общем хранилище знаний.

---

## Граф знаний архитектуры и уроков (БД SQLite → Obsidian)

```mermaid
flowchart LR
  autolead_leads["Таблица лидов PostgreSQL"]
  autolead_send_history["История автозаполнения офферов"]
  dashboard_ui["Личный кабинет TrafficHub"]
  landing_ui["Публичный лендинг TrafficHub"]
  focusgroup_offer["Платформа оффера Фокус Групп"]
  funnel_board["Живая аналитика Воронки"]
  hr_agent["ИИ-рекрутер в Telegram"]
  telethon_mailing["Мультиаккаунт рассылки и автоспасение TG"]
  main_de["Сервер DE (main · Frankfurt)"]
  ru_worker["Сервер RU (ru-via-main · Москва)"]
  focusgroup_app["Приложение и бот FocusGroup"]
  ru_offer_worker["RU-воркер автозаполнения офферов"]
  traffichub_app["FastAPI + API Роутеры"]
  traffichub_worker["Фоновый воркер полного цикла"]
  dashboard_ui -->|"calls_api"| funnel_board
  dashboard_ui -->|"served_by"| traffichub_app
  focusgroup_app -->|"deploys_to"| ru_worker
  focusgroup_offer -->|"submits_to"| focusgroup_app
  funnel_board -->|"reads_from"| autolead_leads
  funnel_board -->|"reads_from"| autolead_send_history
  funnel_board -->|"reads_from"| telethon_mailing
  landing_ui -->|"served_by"| traffichub_app
  ru_offer_worker -->|"deploys_to"| ru_worker
  ru_offer_worker -->|"executes"| focusgroup_offer
  traffichub_app -->|"deploys_to"| main_de
  traffichub_worker -->|"deploys_to"| main_de
  traffichub_worker -->|"dispatches_to"| ru_offer_worker
  traffichub_worker -->|"triggers"| telethon_mailing
```

**Статистика БД графа:** узлов `14` · связей `14` · уроков каскадного обучения `9` · инструментов в радаре `9`.

## Радар проверенных инструментов (Tool Research Radar)

| Статус | Инструмент / Модель | Категория | Для какой задачи | Вывод ресёрча |
| :--- | :--- | :--- | :--- | :--- |
| ✅ ПРИНЯТО | **SQLite WAL + JSON-слепок (knowledge_graph.db)** | `db` | Локальный граф знаний агентов, радар инструментов и очереди состояний циклов | Нулевая задержка, работает без внешних сервисов, а JSON-экспорт чисто версионируется в Git и рендерится в Obsidian. |
| ✅ ПРИНЯТО | **Gemini Carbon / Neon / Hydrogen + Orchestrator** | `devops` | Мультиагентная разработка и дебаг проекта в T3 Code / Antigravity | Не расходуют стороннюю квоту Claude: Hydrogen — разведка и логи, Carbon — UI и фичи, Neon High — глубокий дебаг и код-ревью. |
| ✅ ПРИНЯТО | **DeepSeek V3 (deepseek-chat)** | `llm` | Массовый тёплый прогрев кандидатов (recruiter_warm) на больших объёмах | Минимальная стоимость токенов, уже интегрирован напрямую в hr_agent/providers.py. |
| ✅ ПРИНЯТО | **OpenRouter (gpt-4.1-mini / gemini-2.5-flash)** | `llm` | Основной живой диалог ИИ-рекрутера в Telegram и квалификация до анкеты | Лучший баланс естественного русского языка, скорости (1–2 сек) и цены (~3–6 ₽ за диалог) с пулом ротации ключей. |
| ✅ ПРИНЯТО | **Playwright Chromium (SyncBrowserManager)** | `parsing` | Только партнёрские лендинги без открытого API (Tilda, Lovko, Leads.su) и визуальная проверка Вьювером | Запускать на RU-воркере или локально для QA скриншотов ПК (1440x900) и мобилки (390x844). |
| ✅ ПРИНЯТО | **Прямой HTTP JSON API (urllib / httpx)** | `parsing` | Отправка анкет и сбор вакансий там, где у площадки есть API (FocusGroup /api/intakes, Rabota.ru API, HH API) | В 30–50 раз быстрее Playwright (200 мс вместо 12 сек), не тратит RAM на Chromium и не ломается от редизайна CSS. |
| ✅ ПРИНЯТО | **Chart.js с брендовой палитрой источников** | `ui` | Круговые и линейные графики в разделе Аналитика кабинета TrafficHub | Уже встроен в дашборд; использовать фиксированные цвета площадок (HH — #ef4444, Rabota — #3b82f6, Автоподбор — #10b981, Avito — #a855f7). |
| ⛔ ОТКЛОНЕНО | **Сырые PowerShell heredoc в ssh bash -s** | `devops` | Удалённый деплой на серверы DE и RU из Windows | ОТКЛОНЕНО: символы CRLF ломают bash. Использовать только команды scripts/harness.py. |
| ⛔ ОТКЛОНЕНО | **CSS content-visibility: auto на длинных секциях** | `ui` | Оптимизация рендера секций лендинга | ОТКЛОНЕНО: вызывает резкие скачки скроллбара и дёрганье страницы на телефоне и ПК при пересечении вьюпорта. |

---

# Каскадные брифы ролей (автогенерация из БД Графа знаний)

> Обновлено: `2026-12-25 16:36:02` · Уроков в графе: **9** · Инструментов в радаре: **9**
> Оркестратор передаёт соответствующий блок субагенту при запуске, чтобы знания передавались каскадом.

## Оркестратор (Главный координатор) (`orchestrator`)
- **Обязательные скиллы:** `traffichub-orchestrator`, `caveman`, `caveman-compress`, `token-saver`, `run-workflow`

## Разведчик кода и Инструментальный Ресёрчер (`researcher`)
- **Обязательные скиллы:** `traffichub-tool-research`, `competitor-profiling`, `caveman`, `token-saver`, `telegram-list-counts`

## Бэкенд-дебаггер (API, БД, Воркеры DE/RU) (`backend`)
- **Обязательные скиллы:** `lean-build`, `best-practices`, `focusgroup-legal-contracts`, `traffichub-cascade-learn`, `caveman`
- **Накопленные правила (каскадная память):**
  - 🛑 **[autolead_leads] Формат дат collected_at в autolead_leads:** Поле collected_at — TEXT 'YYYY-MM-DD HH:MM:SS' (МСК), а не TIMESTAMPTZ. Никогда не сравнивай с ISO 'T'; используй SUBSTRING(collected_at, 1, 10) >= %s.
  - 🛑 **[ru-offer-worker] На RU-воркере нет DATABASE_URL:** В коде vbiv_bot.py, rabota_api.py и платформах офферов нельзя вызывать load_config() из БД без аргументов — всегда передавай явный словарь config.
  - ⚠️ **[telethon-mailing] Автоспасение Telegram-аккаунтов и воркера:** При FloodWait/PeerFlood переключай отправку на резервный аккаунт и проверяй статус через @SpamBot; зависший Telethon лечится рестартом traffichub_worker через harness.py doctor.
  - ℹ️ **[focusgroup-offer] Метод платформы автозаполнения — fill():** Класс платформы обязан наследовать BasePlatform и реализовывать метод fill(self) -> FillResult (не fill_form). Код 409 от FocusGroup возвращать как FillResult.duplicate().

## UI/UX Инженер (Дашборд и Лендинг) (`ui`)
- **Обязательные скиллы:** `impeccable`, `ui-ux-pro-max`, `frontend-design`, `make-interfaces-feel-better`, `design-dna`, `traffichub-brand-svg`, `performance`, `core-web-vitals`, `cro`, `copywriting`, `copy-editing`, `seo`, `offers`
- **Накопленные правила (каскадная память):**
  - ⚠️ **[landing-ui] Запрет content-visibility и ретроактивного scroll-reveal на лендинге:** content-visibility: auto (640px) и IntersectionObserver с откатом opacity/translate вызывают рывки скролла на ПК и телефоне. Фиксируй height у живых виджетов и избегай backdrop-filter на шапке.
  - ℹ️ **[dashboard-ui] Гонка поллинга и клика по фильтру дат:** При ручном переключении дат/периодов передавай force=true (как в loadVacancies), чтобы 750мс поллинг не блокировал запрос.
  - 🛑 **[dashboard-ui] dashboard/index.html грузит impeccable-polish.css, а не style.css:** Кабинет подключает dashboard-optimized.css и impeccable-polish.css?v=... (style.css не подключён в index.html). Все CSS-правки кабинета вносить в impeccable-polish.css и обновлять ?v= на impeccable-polish.css и app.js в dashboard/index.html.

## Визуальный инспектор / Вьювер (QA ПК + Телефон) (`viewer`)
- **Обязательные скиллы:** `playwright-visual-verify`, `playwright`, `web-quality-audit`, `web-design-guidelines`, `accessibility`, `core-web-vitals`, `caveman`

## Код-ревьюер (Проверка git diff перед продом) (`reviewer`)
- **Обязательные скиллы:** `traffichub-project-audit`, `best-practices`, `traffichub-cascade-learn`, `lean-build`, `caveman`
- **Накопленные правила (каскадная память):**
  - 🛑 **[autolead_leads] Формат дат collected_at в autolead_leads:** Поле collected_at — TEXT 'YYYY-MM-DD HH:MM:SS' (МСК), а не TIMESTAMPTZ. Никогда не сравнивай с ISO 'T'; используй SUBSTRING(collected_at, 1, 10) >= %s.
  - 🛑 **[ru-offer-worker] На RU-воркере нет DATABASE_URL:** В коде vbiv_bot.py, rabota_api.py и платформах офферов нельзя вызывать load_config() из БД без аргументов — всегда передавай явный словарь config.
  - ⚠️ **[traffichub-app] Симлинк /dashboard внутри traffichub_app:** DASHBOARD_DIR указывает на /dashboard. При выкатке UI всегда поддерживай симлинк /dashboard -> /app/dashboard и используй harness.py deploy-ui.
  - ⚠️ **[landing-ui] Запрет content-visibility и ретроактивного scroll-reveal на лендинге:** content-visibility: auto (640px) и IntersectionObserver с откатом opacity/translate вызывают рывки скролла на ПК и телефоне. Фиксируй height у живых виджетов и избегай backdrop-filter на шапке.
  - ℹ️ **[dashboard-ui] Гонка поллинга и клика по фильтру дат:** При ручном переключении дат/периодов передавай force=true (как в loadVacancies), чтобы 750мс поллинг не блокировал запрос.
  - ⚠️ **[telethon-mailing] Автоспасение Telegram-аккаунтов и воркера:** При FloodWait/PeerFlood переключай отправку на резервный аккаунт и проверяй статус через @SpamBot; зависший Telethon лечится рестартом traffichub_worker через harness.py doctor.
  - ℹ️ **[focusgroup-offer] Метод платформы автозаполнения — fill():** Класс платформы обязан наследовать BasePlatform и реализовывать метод fill(self) -> FillResult (не fill_form). Код 409 от FocusGroup возвращать как FillResult.duplicate().
  - 🛑 **[main-de] Запрет сырых CRLF-скриптов через PowerShell в SSH:** Никогда не передавай многострочный Windows CRLF в ssh bash -s. Используй только scripts/harness.py (принудительный LF и tar-поток для RU) и docker exec -i.
  - 🛑 **[dashboard-ui] dashboard/index.html грузит impeccable-polish.css, а не style.css:** Кабинет подключает dashboard-optimized.css и impeccable-polish.css?v=... (style.css не подключён в index.html). Все CSS-правки кабинета вносить в impeccable-polish.css и обновлять ?v= на impeccable-polish.css и app.js в dashboard/index.html.

## Релиз-инженер / Доктор (Деплой и Память) (`doctor`)
- **Обязательные скиллы:** `traffichub-cascade-learn`, `traffichub-server-cleanup`, `github-repair-and-cleanup`, `focusgroup-deploy-safe`, `karpathy-obsidian-wiki`, `karpathy-llm-wiki`, `caveman-compress`
- **Накопленные правила (каскадная память):**
  - ⚠️ **[traffichub-app] Симлинк /dashboard внутри traffichub_app:** DASHBOARD_DIR указывает на /dashboard. При выкатке UI всегда поддерживай симлинк /dashboard -> /app/dashboard и используй harness.py deploy-ui.
  - 🛑 **[main-de] Запрет сырых CRLF-скриптов через PowerShell в SSH:** Никогда не передавай многострочный Windows CRLF в ssh bash -s. Используй только scripts/harness.py (принудительный LF и tar-поток для RU) и docker exec -i.

## Сводка Радара инструментов (для всех ролей)
- ✅ **ПРИНЯТО — SQLite WAL + JSON-слепок (knowledge_graph.db)** (`db`): Локальный граф знаний агентов, радар инструментов и очереди состояний циклов. *Нулевая задержка, работает без внешних сервисов, а JSON-экспорт чисто версионируется в Git и рендерится в Obsidian.*
- ✅ **ПРИНЯТО — Gemini Carbon / Neon / Hydrogen + Orchestrator** (`devops`): Мультиагентная разработка и дебаг проекта в T3 Code / Antigravity. *Не расходуют стороннюю квоту Claude: Hydrogen — разведка и логи, Carbon — UI и фичи, Neon High — глубокий дебаг и код-ревью.*
- ✅ **ПРИНЯТО — DeepSeek V3 (deepseek-chat)** (`llm`): Массовый тёплый прогрев кандидатов (recruiter_warm) на больших объёмах. *Минимальная стоимость токенов, уже интегрирован напрямую в hr_agent/providers.py.*
- ✅ **ПРИНЯТО — OpenRouter (gpt-4.1-mini / gemini-2.5-flash)** (`llm`): Основной живой диалог ИИ-рекрутера в Telegram и квалификация до анкеты. *Лучший баланс естественного русского языка, скорости (1–2 сек) и цены (~3–6 ₽ за диалог) с пулом ротации ключей.*
- ✅ **ПРИНЯТО — Playwright Chromium (SyncBrowserManager)** (`parsing`): Только партнёрские лендинги без открытого API (Tilda, Lovko, Leads.su) и визуальная проверка Вьювером. *Запускать на RU-воркере или локально для QA скриншотов ПК (1440x900) и мобилки (390x844).*
- ✅ **ПРИНЯТО — Прямой HTTP JSON API (urllib / httpx)** (`parsing`): Отправка анкет и сбор вакансий там, где у площадки есть API (FocusGroup /api/intakes, Rabota.ru API, HH API). *В 30–50 раз быстрее Playwright (200 мс вместо 12 сек), не тратит RAM на Chromium и не ломается от редизайна CSS.*
- ✅ **ПРИНЯТО — Chart.js с брендовой палитрой источников** (`ui`): Круговые и линейные графики в разделе Аналитика кабинета TrafficHub. *Уже встроен в дашборд; использовать фиксированные цвета площадок (HH — #ef4444, Rabota — #3b82f6, Автоподбор — #10b981, Avito — #a855f7).*
- ⛔ **ЗАПРЕЩЕНО — Сырые PowerShell heredoc в ssh bash -s** (`devops`): ОТКЛОНЕНО: символы CRLF ломают bash. Использовать только команды scripts/harness.py.
- ⛔ **ЗАПРЕЩЕНО — CSS content-visibility: auto на длинных секциях** (`ui`): ОТКЛОНЕНО: вызывает резкие скачки скроллбара и дёрганье страницы на телефоне и ПК при пересечении вьюпорта.

---

# Architecture Map — TrafficHub & FocusGroup

Last updated: 2026-12-25

## Servers & Containers

### `main` (Germany, Frankfurt — `150.241.70.31`, PLAY2GO)
- `traffichub_app` — FastAPI backend (`/app`) + dashboard HTML/CSS/JS (`/app/dashboard`, symlink `/dashboard -> /app/dashboard`).
- `traffichub_worker` — background cycle runner (`traffic_hub/services/job_runner.py`), Telethon mailing & HR agent.
- `traffichub_postgres` — PostgreSQL 16 (`/traffichub`): `autolead_leads`, `autolead_run_log`, `autolead_app_log`, `users`, `control_license_users`, `control_user_app_configs`, `telegram_accounts`, `hr_agent_*`.
- `traffichub_redis` — Redis 7: job queue, remote autolead leases, source circuit breaker.
- `traffichub_ui_gateway` + `traffichub_caddy` — serves `/srv/traffichub/ui-releases/current` published via `sudo python3 /srv/traffichub/ui-releases/publish.py <release>`.

### `ru-via-main` (Russia, Moscow — `77.91.115.22`, HOSTKEY)
- `traffichub_offer_worker` — stateless RU executor (`REMOTE_WORKER_MODE=per-task`, Playwright/Chromium, **no `DATABASE_URL`**). Handles `rabota_collect` and `offer_autofill`.
- `traffichub_hh_worker` — HH.ru RU worker.
- `focus-group-app-1` — FocusGroup web app & candidate cabinet (`/opt/focus-group`, SQLite `/app/data/hrcadry.db`).
  - Telegram bot: `@FFocusGroup_BOT` (`focus_training_bot.py` — working instructions for all 3 roles + `/start operator_guide`, `/start instructions`).
  - Partner IP redirect: `/go/ip-new` (configured in SQLite `owner_settings.redirect_ip_new` & `owner_service.py`).
- `focus-group-caddy-1` — reverse proxy for `focusgroup.hrcadry.pro` and static sites.

## Key Code Entrypoints (`TrafficHub-repo`)
- Backend API: `backend/api/server.py`, `backend/api/routers/{offers,stats,telethon_mailing,hr_agent,hh_browser}.py`
- Cycle & RU orchestration: `backend/traffic_hub/services/{job_runner,remote_autolead}.py`, `backend/traffic_hub/remote_worker.py`
- Scrapers & Autofill: `backend/modules/{rabota_api,vbiv_bot,sheets_sync}.py`
- HR AI Agent: `backend/traffic_hub/hr_agent/{service,intelligence,human_rhythm,voice_stt,escalation,budget,ltv_chain}.py`
- Dashboard UI: `dashboard/index.html`, `dashboard/app.js`, `dashboard/{impeccable-polish,reference-leads-sources,leads-scroll,hh-browser}.css`
- Landing UI: `dashboard/landing-compact.html`, `dashboard/landing.html`, `dashboard/{landing-polish,landing-ai-demo,landing-demo-cabinet,landing-cycle-widget}.{css,js}`

---

# Production Gotchas & Regression Traps

Every entry here was hit in production and fixed. Check this list before debugging!

1. **`autolead_leads.collected_at` is `TEXT`, NOT `TIMESTAMPTZ`:**
   - Stored as `'YYYY-MM-DD HH:MM:SS'` (space separator, Moscow time).
   - Never compare against `NOW()` or `'YYYY-MM-DDT00:00:00+03:00'` (`' '` < `'T'` in ASCII breaks `>=`!).
   - Always use `SUBSTRING(collected_at, 1, 10) >= %s AND SUBSTRING(collected_at, 1, 10) <= %s`.
2. **`traffichub_app` `DASHBOARD_DIR` resolves to `/dashboard`:**
   - `server.py` serves `/knowledge`, `/legal`, `/api-connect` from `DASHBOARD_DIR` (`/dashboard`).
   - Keep symlink `/dashboard -> /app/dashboard` inside `traffichub_app` and copy UI files into `/app/dashboard/` during UI deploy.
3. **RU worker (`traffichub_offer_worker`) has NO `DATABASE_URL`:**
   - Never call `load_config()` inside code running on `ru-via-main` (`vbiv_bot.py`, `rabota_api.py`). Always pass the active `config` dict explicitly (e.g., `_create_rabota_client(config=config)`).
4. **Windows PowerShell CRLF breaks remote bash scripts over SSH:**
   - Never pipe raw Windows CRLF strings to `ssh ... "bash -s"`. Always use `scripts/harness.py` (which enforces `\n`) or `.Replace("\r\n", "\n")`.
5. **`docker exec` with stdin requires `-i`:**
   - `docker exec container python3 -` without `-i` silently receives empty stdin! Always use `docker exec -i`.
6. **`job_runner.py` `status_map` must include auto-invite statuses:**
   - `"invited": "sent"`, `"already_invited": "duplicate"`, `"disabled": "skipped"`. Otherwise auto-invites get counted as `errors` and mark runs as `Частично`.
7. **`traffichub_worker` can become `unhealthy` from stuck Telethon sessions:**
   - Symptom: full cycle stuck in `ожидает запуска` for 20+ minutes; worker logs flood `Security error while unpacking a received message`.
   - Fix: `docker restart traffichub_worker` (detected automatically by `python scripts/harness.py doctor`).
8. **Vacancies tab polling vs date filter clicks (`app.js`):**
   - `loadVacancies(poll, force)` must pass `force=true` on user period/date clicks to bypass `_vacanciesInFlight` from the 750ms poll loop.
9. **Landing page scroll jank (desktop & mobile):**
   - Never use `content-visibility: auto; contain-intrinsic-size: auto 640px;` on tall landing sections — crossing the viewport snaps section height from 640px to 1000–2200px, causing scrollbar jumps and scroll-anchoring jolts.
   - Never run retroactive `IntersectionObserver` + `el.animate([{opacity: 0.15, transform: 'translate3d(0,16px,0)'}, ...], {fill: 'both'})` on already-visible elements — it flashes and jumps elements downward mid-scroll.
   - Avoid `backdrop-filter: blur(...)` on sticky header (`.site-header-shell`) and large cards (forces GPU readback every scroll frame); avoid synchronous `element.offsetWidth` reflows inside animation loops.
   - Animated widgets (`.th-aid-messages`, `.th-aid-trace-list`, `.th-table-rows`, `.th-rp-logs-body`) MUST have fixed `height`, `contain: layout paint`, `overflow-anchor: none`, and `white-space: nowrap` on cycling KPI/status texts so 1↔2 line wraps never shift page height.
10. **Excel exports of Russian phone numbers:**
    - Always write phone cells as explicit strings with `cell.number_format = "@"` so Excel/Google Sheets never convert them to `7,93E+10` and round digits.
11. **TrafficHub user passwords:**
    - Validated via bcrypt hash stored in BOTH `users.hashed_password` and `control_license_users.secret_salt`.
12. **FocusGroup `/go/ip-new` redirect:**
    - Controlled by `owner_settings.redirect_ip_new` in `/app/data/hrcadry.db` (overrides `DEFAULT_REDIRECTS` in `owner_service.py`). Use `GET` (not `HEAD`) to test redirects because `BaseHTTPRequestHandler` returns `501` on `HEAD`.

- **[dashboard-ui · ui] dashboard/index.html грузит impeccable-polish.css, а не style.css:** Кабинет подключает dashboard-optimized.css и impeccable-polish.css?v=... (style.css не подключён в index.html). Все CSS-правки кабинета вносить в impeccable-polish.css и обновлять ?v= на impeccable-polish.css и app.js в dashboard/index.html.

---

# Changelog & Active State

- **2026-12-25 (`funnel-sync-focusgroup-v1`)** — Synced `Аналитика → Воронки` (`GET /api/stats/funnel-board`) with real offer autofill (`autolead_send_history`), Telegram broadcasts (`telethon_mailing` + `post_offer_tg`), and postback approvals (`conversions`) with period switcher & trends; added FocusGroup (`Фокус Групп`) offer platform (`backend/modules/platforms/focusgroup.py`), offer modal preset + `focusgroup_role` + `telegram_script`, and integrated it into `full_cycle`.
- **2026-12-25 (`landing-smooth-scroll-v2`)** — Eliminated landing scroll jank on both mobile and desktop: removed `content-visibility: auto` (640px placeholder height snapping), removed retroactive `IntersectionObserver` scroll-reveal jumps, removed sticky-header/card `backdrop-filter: blur(...)`, fixed cycling KPI/status line wraps, and replaced synchronous `offsetWidth` reflow with double-`rAF`.
- **2026-12-25** — Bootstrapped Dev/Debug Agent Harness (`AGENTS.md`, `CLAUDE.md`, `.agent/memory/*`, `scripts/harness.py`) and linked to Obsidian `База знаний` (`https://github.com/sergkuz219034-boop/baza.git`).
- **2026-12-24 (`52a7dde`)** — Removed standalone `/owner-admin`; created dedicated `superadmin` admin account (`users` + `control_license_users`).
- **2026-12-24 (`bcbac4e`)** — Fixed landing page scroll jank (`landing-no-jank-v1`: locked animated heights, `contain: layout paint`, removed heavy `backdrop-filter`).
- **2026-12-24 (FocusGroup `v54`–`v55`)** — Linked Day 1 `LEAD_OPERATOR` to `@FFocusGroup_BOT?start=operator_guide`; replaced bot lessons with practical work instructions for all 3 roles (`Оператор заявок`, `Рекрутер`, `Менеджер по продажам`) + safety/internship guide; updated `/go/ip-new` redirect to `https://alfa.link/EZ-xKC`.
- **2026-12-24 (`8e75888`)** — Sped up full cycle: Rabota.ru page delay `2.0s → 0.35s`, autofit page size `50 → 100`, up to 8 parallel accounts, skip idle `offer_autofill` when no offers enabled.
- **2026-12-24 (`e33ebf5`, `bfbc8fc`)** — Fixed Vacancies date filter (`SUBSTRING(collected_at, 1, 10)`), instant DB fallback vacancies, and `force=true` reload on date click.
- **2026-12-23 (`e364ab2`, `a4d73f6`, `65e4c47`, `bb1465d`, `7db05b8`, `35f5ef2`, `bc2d3c2`, `b39bff7`)** — Fixed false `Частично` run errors (`status_map`), redesigned AI agent cards, fixed leads table header color & ID column width, fixed AI guide modal clipping, added Telegram account auto-rescue (`FloodWait`/`PeerFlood` failover + `@SpamBot` check), polished HH browser card & connected count, made landing dashboard preview non-interactive with live cycling numbers.
