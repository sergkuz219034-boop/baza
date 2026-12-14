# TrafficHub: аудит проекта 2026-10-07

## Область и результат

Проверен репозиторий `/root/TrafficHub` на production-сервере, HEAD `8bab7af07092a1aa7b6e1419e5db37a49318676f`, конфигурация контейнеров, состояние сервера и результаты CI. Рассмотрены 1015 отслеживаемых файлов: основной API, авторизация и CRM, очереди и удалённые workers, Telegram, интеграции, Kwork, license-сервисы, dashboard и deployment. Операционные выводы основаны на исходниках и runtime, а не на wiki.

**Подтверждено: критические — 0; высокая важность — 5; средняя — 9; низкая — 2.** Отсутствие подтверждённой критической ошибки не является гарантией отсутствия уязвимостей. Код и production-данные в рамках аудита не изменялись.

Пути ниже относятся к `/root/TrafficHub` и указанному HEAD. Дефекты исходников подтверждены условиями выполнения в коде; опасные отправки и эксплуатация доступа в production не проводились.

## Высокая важность

### H1. Telegram-рассылки доступны без проверки роли и владельца

**Доказательства:** `api/server.py:408`, `:411`; `api/routers/telethon_mailing.py:140`, `:534`, `:568`, `:595`. Подключение router защищено общей аутентификацией. Запросы аккаунтов, кампаний и получателей глобальные; запуск и остановка не проверяют владельца или административную роль.

**Условие:** обычный лицензированный пользователь обращается непосредственно к API. **Последствие:** доступ к общим получателям и аккаунтам, возможность запускать или останавливать чужие кампании с общими Telegram-сессиями. Факт эксплуатации не установлен.

**Исправление:** административный доступ для общей функции либо модель владельца/tenant с обязательной фильтрацией всех чтений и действий.

### H2. Остановка основного задания не останавливает отправки RU worker

**Доказательства:** `traffic_hub/worker.py:212`, `:432`; `traffic_hub/services/remote_autolead.py:192`, `:323`; `traffic_hub/remote_worker.py:160`. Origin прекращает свой subprocess, но удалённый heartbeat не проверяет остановку родителя; локальные stop flags удалённого worker сбрасываются, Redis-состояние отключено.

**Условие:** остановка после передачи удалённого пакета. **Последствие:** внешние отправки продолжаются после остановки в интерфейсе; старое задание может мешать следующему.

**Исправление:** отмена удалённых задач по parent ID и проверка состояния родителя при heartbeat и перед отправкой.

### H3. На RU worker игнорируются накопленные дневные лимиты

**Доказательства:** `traffic_hub/remote_worker.py:107` возвращает ноль из `get_daily_sends` и `get_daily_offer_sends`; `modules/vbiv_bot.py:1444`, `:1007`, `:1633`; `traffic_hub/job_runner.py:177`. Каждый новый пакет начинает счётчик заново.

**Условие:** включены дневной лимит/цель, обработка идёт несколькими удалёнными пакетами либо ранее уже были отправки. **Последствие:** превышение пользовательского ограничения.

**Исправление:** канонические суточные счётчики и резервирование остатка на origin, передача остатка и учёт отправок внутри пакета.

### H4. Ошибка чтения истории разрешает повторные внешние отправки

**Доказательства:** `traffic_hub/job_runner.py:92` перехватывает ошибку snapshot/history и заменяет историю на `{}`, после чего `:181` продолжает dispatch; `traffic_hub/remote_worker.py:100`; `modules/vbiv_bot.py:916`, `:1467`.

**Условие:** временная ошибка БД при загрузке истории уже обработанных анкет. **Последствие:** ранее отправленная анкета снова допускается к отправке. Уникальность записи после внешней отправки не предотвращает саму отправку.

**Исправление:** при недоступной истории приостанавливать/перепланировать пакет, а не считать историю пустой.

### H5. Сервер уже испытывал OOM с остановкой Redis и приложения

**Доказательства runtime:** журнал ядра 2026-10-07 около 00:43 МСК (2026-10-06 21:43 UTC): global OOM убил `chrome-headless` и `redis-server`; memory cgroup OOM убил Python приложения с RSS около 2 ГБ. `traffichub_app` имеет `OOMKilled=true`. Снимок: RAM 3915 MiB, доступно 653 MiB; swap использован 2364 из 2559 MiB. У worker `Memory=0`, ограничение отсутствует; `docker-compose.yml:131`.

**Последствие:** сбои приложения и очередей под нагрузкой. На момент проверки health приложения отвечал успешно; постоянный текущий outage не утверждается. Точный инициатор всей нагрузки не установлен.

**Исправление:** общий бюджет памяти для контейнеров, ограничения worker/browser concurrency, профилирование потребления и оценка необходимой ёмкости сервера.

## Средняя важность

### M1. Telegram-кампания не возобновляется после перезапуска API

`api/routers/telethon_mailing.py:25` хранит задачи только в памяти; `:573` возвращает уже существующее состояние `running` без создания новой задачи. После перезапуска процесс задачи исчезает, состояние остаётся. Нужны восстановление состояния при старте и durable executor либо явный перевод прерванных кампаний в состояние для возобновления.

### M2. Пауза Telegram оставляет получателя в `sending`

`api/routers/telethon_mailing.py:648` сохраняет `sending` перед внешней отправкой `:653`; пауза отменяет задачу `:606`; `CancelledError` заканчивает её без восстановления `:667`. Возобновление выбирает только `pending` (`:631`). Получатель зависает, а результат отправки может быть неизвестен. Требуются состояние неопределённого результата и сверка; слепой повтор опасен дубликатом.

### M3. Access и refresh JWT взаимозаменяемы

`traffic_hub/api/routers/auth.py:33`, `:216`, `:245`, `:249`; `traffic_hub/api/deps.py:106`. Токены имеют одинаковый формат `{sub, exp}` без типа, а проверки не различают назначение. Access принимается для обновления, refresh — как access. Logout (`auth.py:345`) только удаляет cookies. При утечке действующего токена короткая сессия может продлеваться; серверного отзыва нет. Нужны тип токена, отдельные проверки, ротация refresh и отзыв сессии. Утечка не установлена.

### M4. Пользователь с двумя tenant memberships получает ошибку CRM

`traffic_hub/api/deps.py:30` выбирает все memberships и вызывает `scalar_one_or_none()` без ограничения. `traffic_hub/models/database.py:124` допускает членство в разных tenants. При двух строках возникает `MultipleResultsFound` и HTTP 500. Нужен явный выбор активного tenant либо согласованная политика выбора одной записи. Наличие такого пользователя в production не проверялось.

### M5. Параллельные изменения настроек затирают друг друга

`utils/control_store.py:707` читает профиль вне транзакции записи и заменяет весь `config_json`. Независимые writers: `services/source_control.py:30`, `services/autolead_bridge.py:150`, `services/integrations.py:198`. Одновременные изменения разных разделов допускают lost update. Нужны блокировка/ревизия или атомарное обновление отдельных JSONB-разделов.

### M6. Ошибка сохранения оффера выдаётся за успешное сохранение

`services/leads_service.py:1203` подавляет ошибку `save_user_config`, пишет локальный fallback/cache и возвращает штатно; создание/удаление офферов использует этот путь (`services/autolead_bridge.py:152`, `:164`). При отказе БД интерфейс получает успех, но канонический профиль не изменён. В owner context ошибка должна возвращаться вызывающему коду. Межпользовательская утечка через fallback в текущем runtime не подтверждена.

### M7. Ошибки сохранения интеграций также скрываются

`services/integrations.py:196` ловит ошибки чтения/сохранения профиля и только логирует их; callers `:1081`, `:1150` не получают явного результата отказа. При ошибке БД настройки/credentials не сохраняются, несмотря на нормальный ответ. Нужно распространение ошибки или обязательная проверка результата.

### M8. CI падает на контракте главной страницы

Run `37528525371`, PR #256: `tests/test_landing_routes.py:14` ожидает `<title>ТраффикХаб`, а `dashboard/landing.html:2` содержит `<title>TrafficHub — больше откликов, меньше ручной работы</title>`. Итог scoped CI: **1 failed, 98 passed, 1 skipped**. Доказательство: соседний файл `ci-256-failed.log`. Это блокирует зелёную проверку, но не доказывает неисправность самой главной страницы. Нужно согласовать тест с утверждённым контрактом.

### M9. Production, origin/main и штатный deployment расходятся

Серверный main опережает `origin/main` на 25 commits. Origin SHA: `bf55a40259027a54d1036109bbdf041c07f99183`. Live images: `traffichub-runtime-lease:app-result-20261006` и `traffichub-runtime-lease:worker-20261006`; используется дополнительный override `/home/codex/remote-lease-release-20261006/runtime-override.yml`. Обычный `docker compose config` выбирает image с origin SHA. SHA256 `remote_autolead.py` в worker отличается от текущего исходника; в app совпадает. Само различие не доказывает конкретный отсутствующий фикс.

**Последствие:** повторный deployment без внешнего override может вернуть старую версию; Git HEAD не полностью описывает runtime. Нужен единый версионированный manifest и immutable images для согласованного, прошедшего CI релиза.

## Низкая важность

### L1. Пересборка одного commit не воспроизводит зависимости

В `requirements.txt` многие зависимости заданы через `>=`; Dockerfile устанавливает их напрямую и использует тег `python:3.11-slim` без digest. Разные сборки могут получить разные версии. Это риск воспроизводимости, а не подтверждённая CVE. Нужны lock/constraints, hashes и согласованные версии browser/runtime.

### L2. Недостаточный запас диска

Runtime: root volume 119 ГБ, использовано 99 ГБ, доступно около 14 ГБ, заполнение 89%; inodes 18%. Сборки и логи могут исчерпать остаток. Факт ENOSPC не обнаружен. Нужны политика хранения и контроль роста; очистка в рамках аудита не выполнялась.

## Выполненные проверки и ограничения

- AST parsing 416 Python-файлов: ошибок синтаксиса нет.
- `node --check` для 14 JS и `bash -n` для 13 shell-файлов: успешно.
- Docker Compose: успешно разрешена конфигурация 9 сервисов.
- `pip check` внутри app и worker: конфликтов зависимостей нет.
- Тесты agent-os bridge: 17 успешно.
- `git diff --check`: успешно.
- Static audit helper: 1015 файлов, автоматических findings нет. Он не обнаруживает все ошибки авторизации и конкурентного выполнения, выявленные вручную.
- Scoped CI: 98 passed, 1 failed, 1 skipped. Полный набор тестов не запускался.
- Не выполнялись penetration testing, внешние отправки, проверка каждой роли через браузер, CVE-анализ установленных пакетов и исчерпывающий прогон всех пользовательских сценариев.
- Production-данные и секреты в отчёт не выгружались. Для дефектов, проявляющихся при отказах/конкурентности, воспроизведение на production не проводилось.

## Порядок исправления

1. H1: ограничить доступ к общим Telegram-ресурсам.
2. H2–H4: остановка, лимиты и обязательная история перед удалённой отправкой.
3. H5: устранить повторное исчерпание памяти.
4. M9 и M8: согласовать релиз и вернуть зелёный CI.
5. M3–M7: JWT, tenant selection и достоверность сохранений.
6. M1–M2: восстановление Telegram-кампаний и неопределённых отправок.
7. L1–L2: воспроизводимость сборок и запас диска.


Локальные доказательства: `C:/Users/admin/Desktop/Project/outputs/project-audit-20261007/AUDIT.md`, `C:/Users/admin/Desktop/Project/outputs/project-audit-20261007/ci-256-failed.log`.


## Исправления HIGH — проверка 2026-10-07, до production

H1–H5 исправлены в коде `b4d6ea1697410680485a2afa6f4931a61d104a5f`;
**не считать закрытыми на live до deploy и smoke**. H1: admin и owner-bound login;
H2: parent/stop и ограниченная lease; H3: реальные daily counts; H4: fail closed
при недоступной истории. H5 уточнён: 6632 завершённых HH transport ответа занимают
2039328192 байт Redis, read-only cutoff 1791362853. Подготовлены TTL 300 сек,
backup-first selective CAS cleanup и capacity limits; данные пока не удалены.
Android app pairing добавлен отдельно от Telegram server login. 107 целевых тестов
успешны; независимая проверка выявила и помогла закрыть cross-device duplicate race,
phone alias priority, pause/start race и недолговечный delay после restart.
Draft PR содержит также 25 уже существующих live main commits для предотвращения
отката интерфейса/Тетрики/lease. Остальные MEDIUM/LOW не закрываются этим изменением.

Доказательства: `C:/Users/admin/Desktop/Project/outputs/high-fixes-telegram-20261007/EVIDENCE.md`. PR: https://github.com/sergkuz219034-boop/TrafficHub/pull/257.


### Продолжение проверки — 2026-10-07

PR257 head `42f57f95b63bb68aa7cd600c86e4748ee07216de`: исправлены устаревшие
Sheets cycle/upload test doubles без изменения production guards. CI-compatible
affected scope: 428 PASS/10 SKIP до последней fixture-ошибки; после её исправления
181 оставшийся тест PASS. Счётчики пересекаются, не складывать как уникальный итог.
Cleanup helper завершает и fsync всей gzip-копии до первого удаления. Final GitHub
checks ещё выполняются. Production без deploy/cleanup, health ok.
Доказательство: `C:/Users/admin/Desktop/Project/outputs/high-fixes-telegram-20261007/EVIDENCE.md`.


## 2026-10-07 — HIGH исправления и Android по коду выложены
Проверено: immutable production main `1b7306ee1dbef0ca075f53f331e860913fc71442`, PR257/258 merged, app/worker healthy, публичный health200, worker heartbeat ok, maintenance off. Android подключается кодом и необязательным названием, номер в форме отсутствует; APK120 сообщает аккаунт из собственных настроек Telegram, проверка отправителя сохранена. После подключения открыть настройки Telegram один раз. Физическая отправка с Android не проверена. Целевые API12 и APK identity11 проверок прошли; CI обеих PR green. RU image `traffichub-ru-autolead:high-fixes-20261007` running/notpaused.
Очищены6632 завершённых HH результата только после полного gzip backup; Redis329MB/512MB noeviction, container768MB, worker concurrency1. Старый AOF при загрузке требовал временного увеличения памяти; BGREWRITEAOF успешно завершён, лимит восстановлен. Disk92→84%; активные volumes, данные, сессии и rollback images сохранены.
Доказательства: `C:/Users/admin/Desktop/Project/outputs/high-fixes-telegram-20261007/EVIDENCE.md`, `outputs/android-code-pairing-20261007/RELEASE.md`, `verification.json`, `code-pairing-mobile.jpg`; сервер backup `/root/TrafficHub/data/backups/high-fixes-telegram-20261007/`, RU `/root/high-fixes-20261007/`. Medium/low аудит и общая типографика остаются отдельным объёмом.


## Повторная проверка всех серверных проектов — 2026-10-12

Проверены текущие origin TrafficHub и RU проекты, исходники и runtime. Baseline TrafficHub1f26d940c990031c77e7e75deea03f4311aca601,787tracked. Полный suite не запускался. Итог всего доступного контура: critical0, high5 (Kwork локализован остановкой), medium11, low5; детали и границы `C:/Users/admin/Desktop/Project/outputs/all-server-audit-20261012/AUDIT.md`. Legacy Reg.ru не проверен: SSH закрывается до входа, реквизитов в canonical private file нет.

Старые H1–H4 имеют auth/stop/daily/history guards и не повторяются как прежние дефекты. Новый high: uncertain отправки не записываются автоматически в quarantine; новые задачи могут повторить анкету, если внешняя отправка произошла без записанного journal. Dummy actual-function reproduction подтверждает eligibility; реальные дубли не установлены. Ранее ручной quarantine25 анкет защищает старую выборку, но не новые uncertain результаты. Source/runtime mapping проверен: auth/config6файлов совпадают с app, remote queue app имеет более старый код с теми же terminal-race/uncertain проблемами.

Runtime high: Kwork24OOM за24h/77restarts; origin backup timer disabled/inactive и полного dump в предусмотренном каталоге нет; Focus latest found DB backup2026-09-28; RU2403HTTP502 за24h. Причины всех502/роста памяти не установлены; external backup неизвестен. JWT/multi-tenant/lost updates/owner fallback/integration split-store перепроверены и остаются открытыми. Terminal completion race воспроизведена на dummy Redis.

Пользователь «Kwork-парсер выключай»: clean stopexit0,restart=no; compose profilekwork/default excluded,scheduler=false. Server commitff513fbd0d39caab4adb1ba6752fe829c3f93925,repo clean,APIhealth200,основные serviceshealthy. Данные не удалены, другие приложения не пересоздавались. Отключение локализует нагрузку, не чинит memory-growth причину.

Проверки:470PythonAST,23JS,13shell clean;pipcheck3PASS;Harness19PASS;diffcheck/ComposePASS;publicTLS/HTTP и выборочный browserSmoke. Доказательства `C:/Users/admin/Desktop/Project/outputs/all-server-audit-20261012/origin-source/FINDINGS.md`, `repro.txt`, `source-runtime-map.txt`, `app-remote-check.txt`, `stop-kwork.txt`, `disable-kwork.txt`, `origin-final-runtime.txt`, `ru/REPORT.md`, `browser-checks.md`.


## 2026-10-12 — порученные HIGH исправления опубликованы

H1локализованKworkoff(причинаmemorygrowthнечинилась);H2recoverabilitydump/globals+actualPGrestore78tables+encryptedRUcopy, ONLYbefore-risk по прямомуответуuser безdaily;H3Focusdaily03:45+actualSQLite61tables+encryptedorigin;H4исправленkeepalive2mvsupstream5s→2s/10sна4routes,61/61health200/10min. Неутверждатьединуюпричинувсехисторических2403: были48backendrefusals/возможныкраткиеразрывыdeploy. H5новыеuncertainавтоматическиquarantineatomicCAS;claimafterqueueholdзащищён,terminalraceисправлена. Source4863b465d,liveappworkerhealthy/sourcehashmatch;60checksPASSpostrelease. Поuserapprovalостановленactivecycle;старые25heldсохранены. OriginHEAD365bef307clean;низкие/прочиесредниеостаютсяотдельными. Disk90%≈12ГБfree,doctorcapacityflagсохранён,cleanupнесогласован/невыполнен. Подробныйstatus/rollback/proof `C:/Users/admin/Desktop/Project/outputs/high-server-fixes-20261012/EVIDENCE.md`.


## 2026-10-12 — MEDIUM результат

10из11пунктовисправлены/проверены. M-C1 ужеHIGHfixed/queuechecksповторены;M-C2/3JWTrevocablepurpose+tenantchoice,M-C4changedpatchtransactionlocks,M-C5ownerfailclosed,M-C6profilecanonicalcredentialwriter/legacyclear-safe. M-R1RUkeyonly,M-R3Telegramreauth,M-R4privacylogging,M-R5allactivecontainerrotation. M-R2backend/TLShealthy,publicDNSзависитотuserAfinance77.91.115.22 (добавляетсам). Combinedimage130PASS6skip,actualPG/Redis,functionalscan,19Harness,sourcehash/livehealthy. HEAD6962ddf65clean/runtime2ab91d494. Старыеcopy/holds/dataсохранены; cyclesstoppedсразрешением. PendingDNSnotclosed. Details/rollback `C:/Users/admin/Desktop/Project/outputs/medium-server-fixes-20261012/EVIDENCE.md`.

## Дополнение 2026-10-24: Compose и очередь заданий

Предыдущая чистка незакоммиченных файлов ошибочно архивировала 15 Compose override файлов, на которые продолжал ссылаться production `COMPOSE_FILE`. 24.10.2026 они восстановлены из архива и внесены в `/root/TrafficHub` (`2f6ea5e24`); `docker compose config --quiet` снова успешен. `deploy/doctor.sh` ранее скрывал ошибку Compose из-за pipeline, исправлен (`3d278cbb4`). Межпроцессная гонка обновления Redis-состояния owner job исправлена lock в `traffic_hub/services/job_queue.py` и `traffic_hub/services/job_runner.py` (`b6826979f`). App/worker выпущены вместе, smoke healthy. Доказательства: `C:/Users/admin/Desktop/Project/outputs/project-audit-20261024/EVIDENCE.md`.

## Проверка защиты от перебора — 2026-10-24

SSH на production допускает только publickey, root/password/keyboard-interactive отключены, Fail2Ban `sshd` активен. За 24 часа видны многочисленные неуспешные/незавершённые SSH соединения, успешных password входов не найдено. Веб-защита неполна: limiter 5 ошибок/60с действует только на `/auth/login` и `/api/auth/login`; альтернативные проверки пароля в `/traffic-api/auth/login`, HTTP Basic и license auth gateway обходят его. Отдельный gateway принимает TLS Host/SNI через Caddy, хотя DNS-имя из текущих точек не разрешилось. Исправление требует единого Redis-лимита и согласованного выпуска app/gateway; до него считать веб-перебор возможным. Read-only evidence: `C:/Users/admin/Desktop/Project/outputs/password-bruteforce-audit-20261024/EVIDENCE.md`.

## Инвентаризация кандидатов на очистку — 2026-11-15

Read-only срез RU `vm-mini` и DE `TrafficHub.play2go.cloud`; ничего на серверах не удалялось. DE root заполнен на 85% (18ГБ свободно), build cache 5.39ГБ, из которых 4.518ГБ reclaimable; штатный docker maintenance `--dry-run` предлагает prune с резервом 2ГБ, runtime/rollback images сохраняются. RU root заполнен на 39%, build cache 25.83ГБ/24.21ГБ reclaimable, journald 868.3МБ. На RU Focus Group app/site healthy; `traffichub-android` был unhealthy сразу после старта и требует диагностики, не очистки. `/root` содержит несколько старых backup-like файлов сентября; удаление возможно только после сверки локальной копии/контрольной суммы. Stopped worker rollback containers и свежие DE `/tmp` артефакты не классифицированы как мусор. Volumes, рабочие данные и backups оставлены. Evidence: `C:/Users/admin/Desktop/Project/outputs/server-cleanup-review-20261115/EVIDENCE.md`.
