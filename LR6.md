# Лабораторная работа №6 — Telegram-уведомления о результатах CI/CD пайплайна

**Выполнил:** matiksiatik
**Репозиторий:** <https://github.com/matiksiatik/lr1-unity-build>
**Сайт с игрой:** <https://matiksiatik.github.io/lr1-unity-build/>

## Цель

Добавить в пайплайн финальную задачу `notify`, которая по завершении всех остальных задач
(при любом исходе — успех или падение) отправляет сообщение в Telegram: об успешной сборке
со ссылкой на игру и прогон либо о падении с указанием этапа, на котором произошёл сбой.

## Выполненные шаги

1. **Создание Telegram-бота.** Бот создан через @BotFather, получен токен.
   Командой `/start` инициирован диалог с ботом; `chat_id` получен через метод API
   `getUpdates` (сохранён в `_logs/tg_updates.json`).
2. **Секреты репозитория.** В Settings → Secrets and variables → Actions добавлены
   `TELEGRAM_BOT_TOKEN` и `TELEGRAM_CHAT_ID` (значения не доступны в логах).
3. **Задача `notify` в `.github/workflows/main.yml`** (аналог `after_script` из GitLab CI):
   - `needs: [ sanity_check, run_tests, build_game, mirror_repo, build_docker_image, deploy_to_pages ]`
     — задача выполняется после всех остальных;
   - `if: always()` — выполняется при любом исходе, включая падение предыдущих задач;
   - шаг **Determine pipeline status** последовательно проверяет `needs.<task>.result`
     и вычисляет первый упавший этап (`stage`) через `$GITHUB_OUTPUT`;
   - шаг **Send Telegram notification** вызывает метод API `sendMessage` (`curl -X POST
     https://api.telegram.org/bot${BOT_TOKEN}/sendMessage`): при `stage=none` — сообщение
     «Сборка 2d_platformer завершена успешно» + автор коммита + ссылка на игру
     (`https://matiksiatik.github.io/lr1-unity-build/`) и лог прогона; иначе —
     «Сборка 2d_platformer упала на задаче <stage>» + автор и ссылка на лог прогона.
4. **Аварийный сценарий (демо падения).** В `sanity_check` добавлена заведомо несуществующая
   команда `this-command-does-not-exist-lr6-demo` (коммит
   `85ad89a test: LR6 demo broken sanity_check (emergency scenario)`). Результат прогона
   [#27](https://github.com/matiksiatik/lr1-unity-build/actions/runs/46677266058):
   `sanity_check → failure`, остальные задачи → `skipped`, `notify → success` — в Telegram
   отправлено сообщение о падении на этапе sanity_check (в логе задачи notify ответ API
   `{"ok":true,"message_id":7}` — см. `_logs/notify_red.log`).
5. **Восстановление.** Демо-команда удалена, заодно разрешены конфликт-маркеры в LR5.md
   (коммит с ЛР №6). Пайплайн снова зелёный, в Telegram отправлено сообщение об успехе.

## Скриншоты выполнения

| № | Что показано | Файл |
| --- | --- | --- |
| 1 | Красный прогон: sanity_check упал, остальные пропущены, notify выполнен | `screenshots/lr6_01_run_red.png` |
| 2 | Лог задачи notify: определён этап `sanity_check`, Telegram вернул `ok:true` | `screenshots/lr6_02_notify_log.png` |
| 3 | Зелёный прогон со задачей notify | `screenshots/lr6_03_run_green.png` |
| 4 | Лог notify: сообщение об успехе отправлено | `screenshots/lr6_04_notify_green.png` |

## Результат прогона

Аварийный прогон: `sanity_check → failure → (skipped) → notify → success`, уведомление о падении
доставлено в Telegram. Исправленный прогон: все семь задач зелёные
(`sanity_check → run_tests → build_game → mirror_repo / build_docker_image / deploy_to_pages → notify`),
уведомление об успехе с ссылкой на игру доставлено. Пайплайн полностью автоматизирован:
от push до уведомления в Telegram без ручного вмешательства.
