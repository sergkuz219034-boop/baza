# Аудит и исправления TrafficHub — 14–15.12.2026

Краткий итог комплексного аудита прода, зависимостей, воркера и GitHub (`sergkuz219034-boop/TrafficHub`):

- **`f2679c04e`:** обработка пустых ответов Работа.ru в `modules/rabota_api.py` (`get_my_vacancies`) без спама `Expecting value` в уведомлениях.
- **`627512401` (высокие):**
  - Закрыты все уязвимости в `requirements.lock` и `requirements.ru.lock` (`pip-audit`: `0` уязвимостей): удалены `python-jose` и `ecdsa` (переход на `PyJWT 2.15.1` + `cryptography`), обновлены `pillow 13.0.0`, `pydantic-ai-slim 2.81.0`, `pyasn1 0.6.5`, `soupsieve 4.1.5`, `aiohttp 3.14.4`, `certifi`, `oauthlib`, `opentelemetry-*`.
  - Исправлен регулярный краш `telegram_cycle` (`KeyError: 'id'`): `checkall_jobs.list_jobs` больше не читает `checkpoint.json` как задачу.
  - Добавлены ретраи и диагностика в `reconcile_telegram_webhooks`.
  - Убрана стопка из 10 `image.override.yml`: `traffichub_app` и `traffichub_worker` работают из единого образа `traffichub-unified:20261214` через один `deploy/compose/docker-compose.production.yml`; секрет `focus_traffichub_directory` перенесён в `secrets/`.
- **`13d6d5150` (средние и низкие):**
  - Ретраи и диагностика в `services/incident_reports.py` и `traffic_hub/services/leadsu_api.py`.
  - Троттлинг повторяющихся логов `reconnect_required` и `отсутствует user auth`.
  - Удалён дубль `_filter_patch_data`, устранены все 17 замыканий `B023`, все `F401`/`F811`/`F841`/`F541`/`S607` (`ruff`: `All checks passed!`), восстановлен тест в `test_leads_service_sheets_flow.py`.
- **`13cce362f` (аккаунты и планировщик):**
  - Пользователь `alex` удалён через `delete_license_user` (резервный снимок в `/root/TrafficHub/data/backups/`).
  - Для `norio` (и всех владельцев в `source_credentials`) починена проверка авторизации в планировщике и OAuth-рефреш Работа.ru (браузерный `User-Agent` + чтение `Date` при `HEAD /` `403`); выполнен живой рефреш токена `norio`.
- **`c70cd1467`, `95d65aa63` (GitHub):**
  - `docker.yml` и `branch-hygiene.yml` переведены с выключенного `ci-isolated-2` на `ubuntu-24.04`; восстановлены импорты фикстуры `setup` и обновлены контрактные тесты; закрыт устаревший PR #291, удалены ветка `codex/offline-windows-release` и 2 Draft-релиза. Все 4 workflow на `main` зелёные.
