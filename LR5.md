# Лабораторная работа №5 — Автоматическая компиляция WebGL-игры в облаке и деплой на GitHub Pages

**Выполнил:** matiksiatik
**Репозиторий:** <https://github.com/matiksiatik/lr1-unity-build>
**Сайт с игрой:** <https://matiksiatik.github.io/lr1-unity-build/>
**Docker-образ:** `ghcr.io/matiksiatik/lr1-unity-build:latest`

## Цель

Настроить сквозной пайплайн, который после успешных тестов компилирует реальный WebGL-билд игры
в облаке, публикует его на GitHub Pages и собирает Docker-образ с живой игрой вместо файлов-заглушек.

## Выполненные шаги

1. **Подготовка Unity 6 к деплою на GitHub Pages.** GitHub Pages не раздает заголовки
   `Content-Encoding: gzip`, поэтому для сжатых Gzip-файлов обязателен встроенный JS-распаковщик:
   в Project Settings → WebGL → Publishing Settings включен параметр **Decompression Fallback**.
   Проверка в `ProjectSettings/ProjectSettings.asset`:
   `webGLCompressionFormat: 1` (Gzip) и `webGLDecompressionFallback: 1` (резервная декомпрессия).
2. **Новая задача build_game.** В `.github/workflows/main.yml` добавлена тяжелая задача
   `build_game` (`needs: run_tests`) с официальным инструментом `game-ci/unity-builder@v4`:
   контейнер `unityci/editor` Unity 6 (`unityVersion: 6000.6.0f1`), лицензия активируется по
   секретам `UNITY_EMAIL`/`UNITY_PASSWORD`, компиляцию выполняет C#-метод
   `BuildManager.BuildWebGL` из ЛР №1 (`buildMethod:`), платформа `WebGL`. Кэш папки Library
   (`Library-Build-...`) ускоряет повторные сборки. Скомпилированные файлы сохраняются в
   артефакт `WebGL-Build` (upload-artifact).
3. **Docker-образ с живой игрой.** Задача `build_docker_image` теперь (`needs: build_game`)
   скачивает реальный артефакт `WebGL-Build` (download-artifact) вместо генерации фейковых
   заглушек `touch` из ЛР №3 и публикует образ в GHCR с тегами `latest` и `github.sha`.
4. **Деплой на GitHub Pages.** Новая задача `deploy_to_pages` (`needs: build_game`,
   `permissions: contents: write`) скачивает тот же артефакт и публикует папку `Builds/WebGL`
   в служебную ветку `gh-pages` экшеном `JamesIves/github-pages-deploy-action@v4`.
5. **Включение хостинга.** Pages активирован однократно вручную: Settings → Pages →
   Source: Deploy from a branch → Branch: `gh-pages`, Folder: `/ (root)`.
6. **Зеркалирование** из ЛР №2 и **тесты** из ЛР №4 сохранены без изменений
   (run_tests → mirror_repo, run_tests → build_game параллельно).

## Скриншоты выполнения

*Добавляются после прогона (см. ниже).*

## Контрольные вопросы

1. **Почему папка Builds/WebGL закрыта правилом .gitignore и каким образом скомпилированные файлы
   попадают в задачи build_docker_image и deploy_to_pages?**
   Билд — это генерируемые бинарные файлы, хранить их в Git бессмысленно и дорого. Задача
   `build_game` загружает их в артефакт `WebGL-Build`, а `build_docker_image` и `deploy_to_pages`
   скачивают артефакт (download-artifact) в папку `Builds/WebGL` на своих раннерах.
2. **Зачем задаче build_game указывать needs: run_tests и что произойдет с остальными задачами,
   если тесты упадут?**
   `needs: run_tests` делает сборку зависимой от тестов: при их падении `build_game`,
   `build_docker_image`, `deploy_to_pages` получают статус skipped и не запускаются —
   сломанный коммит не доходит до публикации.
3. **Какую роль в облачной сборке выполняет метод BuildManager.BuildWebGL и почему результат его
   работы виден пайплайну?**
   Это C#-метод автоматизации из ЛР №1: собирает WebGL-игру из сцен Build Settings в
   `Builds/WebGL` и в batch-режиме завершает редактор через `EditorApplication.Exit(code)` —
   код 0/1 становится кодом выхода шага, поэтому пайплайн видит успех/падение компиляции.
4. **Почему GitHub Pages требует галочки Decompression Fallback, а Docker-образ с Nginx обходится
   без нее?**
   Pages не отправляет заголовок `Content-Encoding: gzip` для `.gz`-файлов — распаковку
   выполняет встроенный в билд JS-распаковщик (Decompression Fallback). Nginx в Docker-образе
   настроен отдавать правильный `Content-Encoding` (конфигурация из ЛР №3), поэтому браузер
   распаковывает `.gz` нативно и распаковщик не нужен.
5. **Чем отличается доставка игры через GitHub Pages и через Docker-образ в GHCR, и зачем нужны
   теги latest и github.sha?**
   Pages — бесплатный статический хостинг для быстрой проверки; Docker-образ — переносимый
   артефакт для любого сервера с Docker. Тег `latest` указывает на последнюю сборку,
   `github.sha` — на конкретный коммит, что позволяет откатиться на любую ревизию.
6. **Почему при успешном выполнении задачи deploy_to_pages сайт может отдавать 404 и как это
   исправить?**
   Задача лишь публикует билд в ветку `gh-pages`, но не включает сам хостинг. До однократной
   активации Pages (Settings → Pages → Deploy from a branch → gh-pages → Save) ссылка отдает 404
   даже при зеленом пайплайне.
