# Инструкция по JSON-конфигам для Strata (API + MCP-поиск в интернете)

В этом справочнике описано, куда поместить готовые `.json`-файлы для подключения локального сервера **Strata** (`http://127.0.0.1:8080/v1`) и инструментов веб-поиска (**MCP**) в **Zed**, **OpenCode**, **MiMo Code** и самом движке **Strata**.

---

## Содержание

1. [Единая структура папок на диске X:](#1-единая-структура-папок-на-диске-x)
2. [Zed (`zed_settings.json`)](#2-zed-zed_settingsjson)
3. [OpenCode (`opencode.json`)](#3-opencode-opencodejson)
4. [MiMo Code (`mimocode.json`)](#4-mimo-code-mimocodejson)
5. [Сервер Strata (`strata_mcp_config.json`)](#5-сервер-strata-strata_mcp_configjson)
6. [Как переключать модели в конфигах](#6-как-переключать-модели-в-конфигах)

---

## 1. Единая структура папок на диске `X:`

Все пути в инструкции приведены под вашу директорию установки **`X:\Programs\AI\strata`**:

* `X:\Programs\AI\strata\app` — оболочка десктопного приложения (`winget install --location`).
* `X:\Programs\AI\strata\components` — изолированный CUDA-движок (`STRATA_COMPONENTS_DIR`).
* `X:\Programs\AI\strata\models` — веса моделей (`--data-dir`).
* `X:\Programs\AI\strata\home` — настройки хоста и история (`STRATA_HOME`).
* `X:\Programs\AI\strata\mcp_config.json` — конфиг MCP-поиска на стороне сервера.

---

## 2. Zed (`zed_settings.json`)

Файл объединяет подключение локального провайдера Strata (модели `Qwen3.8-Flash-Next`, `Qwen3.6-35B-A3B` и `Inkling-2-Mini` с включёнными `supports_thinking` и `supports_tools`) и бесплатный локальный MCP-сервер поиска DuckDuckGo.

* **Куда скопировать:** `%APPDATA%\Zed\settings.json` (переименуйте `zed_settings.json` в `settings.json`).
* **Требование для MCP:** установленный **Node.js** (используется вызов `cmd /c npx -y duckduckgo-mcp-server`).
* **Если `settings.json` уже существует:** не перезаписывайте его целиком — перенесите внутрь существующего файла блоки `"language_models"` и `"context_servers"`.

---

## 3. OpenCode (`opencode.json`)

Файл настраивает кастомный провайдер `strata` (`@ai-sdk/openai-compatible`), включает встроенное чтение веб-страниц (`webfetch`) и подключает удалённые HTTP MCP-серверы **Exa** (веб-поиск без обязательного API-ключа) и **Context7** (документация библиотек).

* **Куда скопировать (глобально для всех проектов):** `%USERPROFILE%\.config\opencode\opencode.json`
* **Или локально для одного проекта:** положите `opencode.json` в корень папки с кодом.
* **Проверка в терминале:** запустите `opencode` и убедитесь, что в списке моделей доступны модели провайдера `Strata (Local)`.

---

## 4. MiMo Code (`mimocode.json`)

Файл подключает локальный сервер `http://127.0.0.1:8080/v1` и удалённый веб-поиск через **Exa**.

* **Куда скопировать (глобально):** `%USERPROFILE%\.config\mimocode\mimocode.json`
* **Или локально для одного проекта:** в корень рабочей директории как `mimocode.json`.
* **Проверка статуса MCP:** выполните в терминале команду `mimo mcp`.

---

## 5. Сервер Strata (`strata_mcp_config.json`)

Используется, если вы хотите, чтобы инструменты веб-поиска регистрировались непосредственно на уровне самого сервера **Strata**, а не в каждом отдельном редакторе.

* **Куда скопировать:** `X:\Programs\AI\strata\mcp_config.json`
* **Команда запуска с подключением MCP:**
  ```powershell
  strata launch --family qwen --model IQ3_XXS --data-dir X:\Programs\AI\strata\models --mcp-config X:\Programs\AI\strata\mcp_config.json --context 64k --yes --no-tui
  ```

---

## 6. Как переключать модели в конфигах

Сервер Strata одновременно обслуживает **одну** загруженную модель на порту `8080`. Чтобы не переписывать конфиги при смене модели:

1. Остановите текущий сервер в PowerShell (`strata launch --stop`) или закройте десктопное окно Strata.
2. Запустите нужную модель (например, `Qwen3.6-35B-A3B` в варианте `UD-Q4_K_XL` или `Inkling-2-Mini` в варианте `SQ-20`).
3. Выберите соответствующее имя модели в выпадающем списке чата **Zed**, **OpenCode** или **MiMo Code** — адрес `http://127.0.0.1:8080/v1` остаётся прежним.
