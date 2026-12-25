---
title: TrafficHub Dev Harness Memory
type: concept
tags: [traffichub, focusgroup, harness, memory, devops, agents]
sources:
  - "TrafficHub-repo/AGENTS.md"
  - "TrafficHub-repo/.agent/memory/"
updated: 2026-12-25
status: active
---

# TrafficHub Dev/Debug Harness & Memory

> Автосинхронизация из `TrafficHub-repo/.agent/memory/` командой `python scripts/harness.py sync-wiki`.
> Связанные заметки: [[00_Главное/Index|Индекс базы]] · [[01_Правила/ИИ/Harness Codex TrafficHub|Harness Codex TrafficHub]] · [[02_Код/Сущности/Focus Group — интерфейс и воронка|Focus Group]]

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

# Ролевая система агентов для разработки и дебага (TrafficHub + FocusGroup)

Единая схема ролей в T3 Code / Antigravity, чтобы задачи не смешивались в одном перегруженном окне, квота не сгорала впустую, а каждый деплой проходил через проверку и ревью.

## 1. Роли и распределение моделей

| Роль | Кто это и за что отвечает | Модель (основная / резерв) | Инструменты и контур |
| :--- | :--- | :--- | :--- |
| **1. Оркестратор (Главный поток)** | Принимает задачу от тебя, читает `.agent/memory/*`, разбивает на шаги, раздаёт задачи субагентам, принимает их отчёты и отвечает за финальный деплой. **Сам не читает тысячи строк логов в основном окне.** | **Orchestrator (Carbon)** или **Gemini Carbon (`Medium`)**<br>*(для сложных архитектурных задач — **Orchestrator (Neon)**)* | `update_steps`, `invoke_subagent` / `delegate_task`, `scripts/harness.py` |
| **2. Разведчик (Researcher)** | Быстро ищет по кодовой базе (`8 300+` строк `app.js`, `server.py`, `vbiv_bot.py`), снимает логи с `main` и `ru-via-main`, возвращает Оркестратору короткую выжимку (файл, строки, причина бага). | **Gemini Hydrogen (`Low` / `Medium`)** или **Gemini Helium** | Read-only субагент `research` (`Select-String`, `read_file`) |
| **3. Бэкенд-дебаггер (Backend & Worker Engineer)** | Чинит сложные баги Python/SQL/Redis/Telethon/Playwright (`server.py`, `worker.py`, `job_runner.py`, `vbiv_bot.py`, `hr_service.py`), пишет новые платформы офферов и миграции. | **Gemini Neon (`High`)**<br>*(резерв: **Claude Opus 5.5 / 5.6** при наличии квоты)* | Изолированный субагент (`workspace: "branch"` / `isolation: "worktree"`) + `harness.py check` |
| **4. UI/UX Инженер (Frontend & Landing)** | Верстает и полирует дашборд (`dashboard/app.js`, `style.css`, `index.html`), лендинг (`landing-*.css/js`) и кабинет FocusGroup. Следит за светлой/тёмной темой, адаптивом и отсутствием скачков при скролле (`60fps`). | **Gemini Carbon (`Medium` / `High`)**<br>*(резерв: **Claude Sonnet 5.5 / 5.6**)* | Субагент с навыками `impeccable` + `frontend-design` + `web-design-guidelines` |
| **5. Визуальный инспектор / Viewer (QA & UI Verifier)** | Открывает реальную страницу через Playwright / браузер на десктопном (`1440×900`) и мобильном (`390×844`) экранах в обеих темах (`light`/`dark`), проверяет клики, раскрытие модалок, консоль на ошибки и скриншоты. | **Gemini Carbon (`Low` / `Medium`)** | Навык `playwright-visual-verify` / `preview_*` (по запросу), проверка HTTP-ответов и DOM |
| **6. Код-ревьюер (Reviewer)** | Независимый агент со «свежим взглядом» (без истории правок автора). Проверяет `git diff` по списку ловушек из `.agent/memory/gotchas.md` (SQL `SUBSTRING(collected_at,1,10)`, отсутствие `DATABASE_URL` на RU-воркере, симлинк `/dashboard`, CRLF, утечки секретов). | **Gemini Neon (`Medium` / `High`)** | Отдельный `delegate_task` (`role: "review"`) или read-only субагент по `git diff` |
| **7. Релиз-инженер / Доктор (Deploy & Memory Keeper)** | Гоняет `harness.py check`, выкатывает через `deploy-ui` / `deploy-backend`, запускает `harness.py doctor` на обоих серверах (`DE` + `RU`), записывает урок в `gotchas.md` / `changelog.md` и пушит в Git + Obsidian `База знаний`. | **Gemini Carbon (`Low`)** или **Gemini Hydrogen (`Medium`)** | `python scripts/harness.py check / deploy-* / doctor / sync-wiki --push` |

---

## 2. Стандартный конвейер работы по задаче (Workflow)

### Сценарий А — Быстрый багфикс или точечная правка (1–2 файла)
1. **Оркестратор (`Carbon Low/Medium`)** читает `gotchas.md`, находит место, вносит правку.
2. Прогоняет `python scripts/harness.py check` → `deploy-ui` / `deploy-backend` → `doctor`.
3. Обновляет `changelog.md` + `sync-wiki --push`. Субагенты не нужны (экономия времени и токенов).

### Сценарий Б — Сложный баг («не работает цикл / висит воркер / отвалился источник»)
1. **Оркестратор** запускает **Разведчика (`Hydrogen`)** снять логи `traffichub_app`, `traffichub_worker`, `traffichub_offer_worker` и сверить с `gotchas.md`.
2. Передаёт точную причину **Бэкенд-дебаггеру (`Neon High`)** для исправления.
3. **Код-ревьюер (`Neon Medium`)** проверяет `git diff` на регрессии (особенно связку `DE ↔ RU`).
4. **Доктор (`Carbon Low`)** выкатывает, проверяет `DOCTOR_RESULT: HEALTHY` и заносит новый кейс в `gotchas.md`.

### Сценарий В — Большая полировка интерфейса и лендинга («отполируй до идеала»)
1. **Оркестратор** делит фронт работ на независимые блоки (например: *Лендинг*, *Воронки/Аналитика*, *Офферы/Источники*).
2. Параллельно запускает **UI/UX Инженеров (`Carbon Medium/High`)** по своим файлам/веткам.
3. После сборки запускает **Визуального инспектора / Viewer (`Carbon Low` + Playwright)** проверить десктоп + мобилку + светлую/тёмную темы + отсутствие ошибок в консоли.
4. Только после зелёного отчёта Viewer-а **Доктор** публикует релиз в прод (`deploy-ui`) и проверяет `doctor`.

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
