# Настройка Strata и PolyStrata для локального кодинга (Windows, RTX 4070 + 64 ГБ RAM)

Готовый комплект документации, конфигурационных файлов и правил для кодинг-агентов под локальный запуск крупных MoE-моделей на движках **Strata** и **PolyStrata**.

## Целевая конфигурация
- **ОС и оболочка:** Windows (PowerShell)
- **GPU / RAM:** NVIDIA GeForce RTX 4070 (12 GB VRAM) + 64 GB RAM
- **Директории установки на NVMe-диске `X:`:**
  - Оригинальная Strata: `X:\Programs\AI\strata` (`app`, `components`, `models`, `home`)
  - PolyStrata: `X:\Programs\AI\polystrata` (веса моделей в `X:\Programs\AI\polystrata\polystrata-data`)
- **Локальный API:** `http://127.0.0.1:8080/v1` (совместим с форматами OpenAI и Anthropic)
- **Веб-поиск:** настроен через **MCP (Model Context Protocol)**

---

## Официальные ресурсы Strata и PolyStrata

- **Оригинальный репозиторий Strata:** [github.com/Niko1221/Strata](https://github.com/Niko1221/Strata)
- **Страница релизов Strata (установщик `.exe` для Windows):** [github.com/Niko1221/Strata/releases](https://github.com/Niko1221/Strata/releases)
- **Официальная документация Strata:**
  - [Установка и переменные окружения (`INSTALL.md`)](https://github.com/Niko1221/Strata/blob/main/docs/INSTALL.md)
  - [Поддерживаемые модели и размеры (`MODELS.md`)](https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md)
  - [Запуск и флаги терминала (`TERMINAL_LAUNCH.md`)](https://github.com/Niko1221/Strata/blob/main/docs/TERMINAL_LAUNCH.md)
- **Репозиторий PolyStrata (расширенный форк на 14 моделей):** [github.com/simplexai-labs/PolyStrata](https://github.com/simplexai-labs/PolyStrata)

---

## Структура репозитория

```text
.
├── README.md                          # Главная страница репозитория
├── INDEX.md                           # Сводная карта и маршрут настройки
├── Strata_Windows_RTX4070_Guide.md    # Полное руководство по оригинальной Strata
├── PolyStrata_Windows_RTX4070_Guide.md# Руководство по PolyStrata (14 моделей, веб-UI)
├── Strata_Configs_README.md           # Инструкция по установке JSON-конфигов
├── VSCode_Cline_RooCode_Strata.md     # Подключение VS Code (Cline и Roo Code) + MCP
├── Strata_Prompts_Optimization.md     # Оптимизация системных промптов и режимов
├── global.AGENTS.md                   # Глобальные правила для всех проектов (с примечаниями)
├── python.AGENTS.md                   # Правила проекта: Python 3.11+
├── typescript-react.AGENTS.md         # Правила проекта: TypeScript / React
├── rust.AGENTS.md                     # Правила проекта: Rust
├── cpp.AGENTS.md                      # Правила проекта: C++17/20
├── node.AGENTS.md                     # Правила проекта: Node.js
├── html-css.AGENTS.md                 # Правила проекта: HTML5 / CSS3 / Vanilla JS
└── configs/                           # Готовые JSON-конфиги и шаблоны .clinerules
    ├── zed_settings.json              # Конфиг Zed (модели Strata/PolyStrata + MCP DuckDuckGo)
    ├── opencode.json                  # Конфиг OpenCode (провайдер + MCP Exa и Context7)
    ├── mimocode.json                  # Конфиг MiMo Code (провайдер + MCP Exa)
    ├── strata_mcp_config.json         # Серверный конфиг MCP для движка Strata
    ├── cline_mcp_settings.json        # MCP-настройки веб-поиска для Cline (VS Code)
    ├── roo_mcp_settings.json          # MCP-настройки веб-поиска для Roo Code (VS Code)
    ├── project.clinerules             # Базовый шаблон правил (Cline / Roo Code)
    ├── python.clinerules              # Правила проекта: Python 3.11+
    ├── typescript-react.clinerules    # Правила проекта: TypeScript / React
    ├── rust.clinerules                # Правила проекта: Rust
    ├── cpp.clinerules                 # Правила проекта: C++17/20
    ├── node.clinerules                # Правила проекта: Node.js
    └── html-css.clinerules            # Правила проекта: HTML5 / CSS3 / Vanilla JS
```

---

## Содержимое репозитория

### 1. Документация и руководства
| Файл | Описание |
| :--- | :--- |
| [`INDEX.md`](./INDEX.md) | Единый навигатор по всем файлам с пошаговым маршрутом развёртывания. |
| [`Strata_Windows_RTX4070_Guide.md`](./Strata_Windows_RTX4070_Guide.md) | Установка оригинальной Strata (CLI и GUI) на диск `X:`, размеры моделей с ссылками, сохранение сессий. |
| [`PolyStrata_Windows_RTX4070_Guide.md`](./PolyStrata_Windows_RTX4070_Guide.md) | Развёртывание PolyStrata в `X:\Programs\AI\polystrata` (модели в `polystrata-data`), веб-UI и 14 моделей. |
| [`Strata_Configs_README.md`](./Strata_Configs_README.md) | Куда поместить JSON-конфиги для Zed, OpenCode, MiMo Code и сервера Strata в Windows. |
| [`VSCode_Cline_RooCode_Strata.md`](./VSCode_Cline_RooCode_Strata.md) | Подключение локального API к расширениям **Cline** и **Roo Code** и настройка MCP-поиска. |
| [`Strata_Prompts_Optimization.md`](./Strata_Prompts_Optimization.md) | Готовые системные инструкции для режимов `Plan / Act` и `Architect / Code / Debug` (быстрый prefill). |

---

### 2. Готовые конфигурации IDE и MCP (`configs/`)
Подходят как для **Strata**, так и для **PolyStrata** (оба поднимают API на `http://127.0.0.1:8080/v1`):

| Файл в репозитории | Куда скопировать и как назвать на Windows | Инструмент |
| :--- | :--- | :--- |
| [`configs/zed_settings.json`](./configs/zed_settings.json) | `%APPDATA%\Zed\settings.json` | **Zed** |
| [`configs/opencode.json`](./configs/opencode.json) | `%USERPROFILE%\.config\opencode\opencode.json` | **OpenCode** |
| [`configs/mimocode.json`](./configs/mimocode.json) | `%USERPROFILE%\.config\mimocode\mimocode.json` | **MiMo Code** |
| [`configs/strata_mcp_config.json`](./configs/strata_mcp_config.json) | `X:\Programs\AI\strata\mcp_config.json` | **Сервер Strata (`--mcp-config`)** |
| [`configs/cline_mcp_settings.json`](./configs/cline_mcp_settings.json) | Вставить через UI Cline (*MCP Servers -> Configure*) | **VS Code (Cline)** |
| [`configs/roo_mcp_settings.json`](./configs/roo_mcp_settings.json) | Вставить через UI Roo Code (*MCP Servers -> Edit Global MCP*) | **VS Code (Roo Code)** |

---

### 3. Глобальные и проектные правила для ИИ-агентов
Оптимизированы под локальный инференс (экономия токенов для быстрого prefill, запрет на сокращения `// ... rest of code`, запрет на создание документации без запроса, игнорирование тяжёлых директорий):

* **Глобальный шаблон (в корне репозитория):**
  * [`global.AGENTS.md`](./global.AGENTS.md) — универсальные правила без привязки к языку (с русскими примечаниями и заготовкой под SSH-алиас). Скопируйте как `AGENTS.md` в `%USERPROFILE%\.config\opencode\` и `%USERPROFILE%\.config\mimocode\`.
* **Для OpenCode, MiMo Code и Zed** (переименовать в `AGENTS.md` или `.rules` в корне проекта):
  * [`python.AGENTS.md`](./python.AGENTS.md) | [`typescript-react.AGENTS.md`](./typescript-react.AGENTS.md) | [`rust.AGENTS.md`](./rust.AGENTS.md) | [`cpp.AGENTS.md`](./cpp.AGENTS.md) | [`node.AGENTS.md`](./node.AGENTS.md) | [`html-css.AGENTS.md`](./html-css.AGENTS.md)
* **Для VS Code — Cline и Roo Code** (переименовать в `.clinerules` или `.roorules` в корне проекта):
  * [`configs/project.clinerules`](./configs/project.clinerules) (универсальный) | [`configs/python.clinerules`](./configs/python.clinerules) | [`configs/typescript-react.clinerules`](./configs/typescript-react.clinerules) | [`configs/rust.clinerules`](./configs/rust.clinerules) | [`configs/cpp.clinerules`](./configs/cpp.clinerules) | [`configs/node.clinerules`](./configs/node.clinerules) | [`configs/html-css.clinerules`](./configs/html-css.clinerules)

---

## Быстрый старт (PowerShell)

### Вариант А: Оригинальная Strata (`X:\Programs\AI\strata`)
```powershell
setx STRATA_COMPONENTS_DIR "X:\Programs\AI\strata\components"
setx STRATA_HOME "X:\Programs\AI\strata\home"
winget install -e --id Niko1221.Strata --location "X:\Programs\AI\strata\app"
# После перезапуска терминала:
strata launch --family qwen --model IQ3_XXS --data-dir X:\Programs\AI\strata\models --context 64k --yes --no-tui
```

### Вариант Б: PolyStrata (`X:\Programs\AI\polystrata`)
```powershell
git clone https://github.com/simplexai-labs/PolyStrata.git "X:\Programs\AI\polystrata"
cd "X:\Programs\AI\polystrata"
.\START-HERE.bat --data-dir "X:\Programs\AI\polystrata\polystrata-data"
```

---

## Памятка по безопасности перед публикацией
- Перед `git push` убедитесь, что вы не вписали в `configs/*.json` или `global.AGENTS.md` реальные API-ключи (Tavily, Brave Search) и приватные SSH-алиасы/IP-адреса.
