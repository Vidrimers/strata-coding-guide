# Strata RTX 4070 Coding Setup

Готовый набор пошаговых руководств, конфигурационных файлов и правил проектов для развёртывания локального ИИ-движка **Strata** на **Windows** (связка **NVIDIA RTX 4070 12 ГБ VRAM + 64 ГБ RAM**, установка и хранение на NVMe-диске **`X:\Programs\AI\strata`**) и его интеграции с современными редакторами и кодинг-агентами.

---

## Содержание

1. [Официальные ресурсы Strata](#официальные-ресурсы-strata)
2. [Целевая конфигурация и архитектура](#целевая-конфигурация-и-архитектура)
3. [Структура репозитория](#структура-репозитория)
4. [Навигация по документации](#навигация-по-документации)
5. [Готовые JSON-конфигурации (папка `configs/`)](#готовые-json-конфигурации-папка-configs)
6. [Правила проектов для кодинг-агентов](#правила-проектов-для-кодинг-агентов)
7. [Быстрый старт (Windows PowerShell)](#быстрый-старт-windows-powershell)
8. [Поддерживаемые модели](#поддерживаемые-модели)
9. [Памятка по безопасности перед публикацией](#памятка-по-безопасности-перед-публикацией)

---

## Официальные ресурсы Strata

* **Официальный репозиторий проекта:** [github.com/Niko1221/Strata](https://github.com/Niko1221/Strata)
* **Страница релизов (установщик `.exe` для Windows):** [github.com/Niko1221/Strata/releases](https://github.com/Niko1221/Strata/releases)
* **Документация по установке и переменным среды (`INSTALL.md`):** [docs/INSTALL.md](https://github.com/Niko1221/Strata/blob/main/docs/INSTALL.md)
* **Таблица совместимости и размеров моделей (`MODELS.md`):** [docs/MODELS.md](https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md)
* **Справочник по запуску из терминала (`TERMINAL_LAUNCH.md`):** [docs/TERMINAL_LAUNCH.md](https://github.com/Niko1221/Strata/blob/main/docs/TERMINAL_LAUNCH.md)

---

## Целевая конфигурация и архитектура

* **ОС:** Windows 10 / 11 (PowerShell)
* **GPU:** NVIDIA GeForce RTX 4070 (12 ГБ VRAM — кэш горячих MoE-экспертов и слои внимания)
* **RAM:** 64 ГБ (основной пул весов MoE-моделей с расчётом на CPU)
* **Накопитель:** NVMe SSD `X:\` (все файлы Strata собраны в единой директории `X:\Programs\AI\strata` без нагрузки на системный диск `C:`)
* **Локальный API:** `http://127.0.0.1:8080/v1` (совместимый с OpenAI и Anthropic)
* **Выход в интернет:** веб-поиск через **MCP (Model Context Protocol)** — DuckDuckGo, Exa, Context7, Tavily
* **Поддерживаемые инструменты:** **Zed**, **VS Code** (**Cline** / **Roo Code**), **OpenCode**, **MiMo Code**

### Схема директорий на диске `X:`

| Каталог | Назначение |
| :--- | :--- |
| `X:\Programs\AI\strata\app` | Десктопное приложение Strata (установка через `winget --location`) |
| `X:\Programs\AI\strata\components` | Изолированный CUDA-движок и бинарные компоненты (`STRATA_COMPONENTS_DIR`) |
| `X:\Programs\AI\strata\models` | Веса нейросетей и таблицы поиска (`--data-dir`) |
| `X:\Programs\AI\strata\home` | Конфигурации и история чатов (`STRATA_HOME`) |
| `X:\Programs\AI\strata\mcp_config.json` | Конфигурация MCP-инструментов на стороне сервера Strata (`--mcp-config`) |

---

## Структура репозитория

```text
.
├── README.md                          # Главная страница репозитория (этот файл)
├── INDEX.md                           # Сводная карта-шпаргалка по всем файлам
├── Strata_Windows_RTX4070_Guide.md    # Полное руководство: установка, модели, пути на X:
├── Strata_Configs_README.md           # Инструкция по установке JSON-конфигов
├── VSCode_Cline_RooCode_Strata.md     # Настройка Cline и Roo Code в VS Code
├── Strata_Prompts_Optimization.md     # Системные промпты и режимы Plan / Act / Code
├── python.AGENTS.md                   # Шаблон правил (Zed / OpenCode / MiMo Code) — Python
├── typescript-react.AGENTS.md         # Шаблон правил — TypeScript / React
├── rust.AGENTS.md                     # Шаблон правил — Rust
├── cpp.AGENTS.md                      # Шаблон правил — C++17/20
├── node.AGENTS.md                     # Шаблон правил — Node.js
└── configs/                           # Готовые JSON-конфиги и правила .clinerules
    ├── zed_settings.json              # Конфиг моделей и MCP для Zed
    ├── opencode.json                  # Конфиг провайдера и MCP для OpenCode
    ├── mimocode.json                  # Конфиг провайдера и MCP для MiMo Code
    ├── strata_mcp_config.json         # Серверный конфиг MCP для Strata
    ├── cline_mcp_settings.json        # Конфиг MCP-поиска для Cline (VS Code)
    ├── roo_mcp_settings.json          # Конфиг MCP-поиска для Roo Code (VS Code)
    ├── project.clinerules             # Универсальный шаблон правил (Cline / Roo Code)
    ├── python.clinerules              # Правила проекта — Python
    ├── typescript-react.clinerules    # Правила проекта — TypeScript / React
    ├── rust.clinerules                # Правила проекта — Rust
    ├── cpp.clinerules                 # Правила проекта — C++17/20
    └── node.clinerules                # Правила проекта — Node.js
```

---

## Навигация по документации

| Файл | Назначение |
| :--- | :--- |
| **[Strata_Windows_RTX4070_Guide.md](./Strata_Windows_RTX4070_Guide.md)** | **Главное руководство:** установка CLI и десктопного приложения в `X:\Programs\AI\strata`, совместимость с существующим CUDA Toolkit, таблица весов и требований к памяти всех моделей со ссылками на Hugging Face, методика тестирования. |
| **[INDEX.md](./INDEX.md)** | **Сводный навигатор:** быстрая карта всех файлов набора с маршрутом развёртывания по шагам. |
| **[Strata_Configs_README.md](./Strata_Configs_README.md)** | **Инструкция по конфигам:** точные пути в Windows для установки конфигураций Zed, OpenCode, MiMo Code и серверного MCP-поиска. |
| **[VSCode_Cline_RooCode_Strata.md](./VSCode_Cline_RooCode_Strata.md)** | **Гайд для VS Code:** подключение локального API Strata к расширениям Cline и Roo Code и настройка веб-поиска через MCP. |
| **[Strata_Prompts_Optimization.md](./Strata_Prompts_Optimization.md)** | **Оптимизация промптов и режимов:** системные инструкции для экономии контекста (ускорение prefill), запрет на «ленивые» сокращения кода и настройка режимов `Plan / Act` и `Architect / Code / Debug`. |

---

## Готовые JSON-конфигурации (папка `configs/`)

Все файлы в папке `configs/` уже объединяют настройки локального провайдера Strata (`http://127.0.0.1:8080/v1`) и инструменты веб-поиска через MCP:

| Файл в репозитории | Целевой инструмент | Куда скопировать и как назвать |
| :--- | :--- | :--- |
| **[configs/zed_settings.json](./configs/zed_settings.json)** | **Zed** | `%APPDATA%\Zed\settings.json` |
| **[configs/opencode.json](./configs/opencode.json)** | **OpenCode** | `%USERPROFILE%\.config\opencode\opencode.json` (или корень проекта) |
| **[configs/mimocode.json](./configs/mimocode.json)** | **MiMo Code** | `%USERPROFILE%\.config\mimocode\mimocode.json` (или корень проекта) |
| **[configs/strata_mcp_config.json](./configs/strata_mcp_config.json)** | **Сервер Strata** | `X:\Programs\AI\strata\mcp_config.json` (запуск с `--mcp-config`) |
| **[configs/cline_mcp_settings.json](./configs/cline_mcp_settings.json)** | **Cline (VS Code)** | Вставить через интерфейс Cline: *MCP Servers -> Configure MCP Servers* |
| **[configs/roo_mcp_settings.json](./configs/roo_mcp_settings.json)** | **Roo Code (VS Code)** | Вставить через интерфейс Roo Code: *MCP Servers -> Edit Global/Project MCP* |

---

## Правила проектов для кодинг-агентов

Специализированные правила сокращают время чтения проекта (prefill), исключают попадание в контекст тяжёлых директорий (`node_modules`, `.venv`, `target`, `build`) и задают стандарты разработки под конкретный стек.

| Стек | Для VS Code (Cline / Roo Code) -> переименовать в `.clinerules` или `.roorules` | Для Zed / OpenCode / MiMo Code -> переименовать в `AGENTS.md` (или `.rules`) |
| :--- | :--- | :--- |
| **Универсальный шаблон** | [configs/project.clinerules](./configs/project.clinerules) | — |
| **Python 3.11+** | [configs/python.clinerules](./configs/python.clinerules) | [python.AGENTS.md](./python.AGENTS.md) |
| **TypeScript / React** | [configs/typescript-react.clinerules](./configs/typescript-react.clinerules) | [typescript-react.AGENTS.md](./typescript-react.AGENTS.md) |
| **Rust** | [configs/rust.clinerules](./configs/rust.clinerules) | [rust.AGENTS.md](./rust.AGENTS.md) |
| **C++17 / C++20** | [configs/cpp.clinerules](./configs/cpp.clinerules) | [cpp.AGENTS.md](./cpp.AGENTS.md) |
| **Node.js** | [configs/node.clinerules](./configs/node.clinerules) | [node.AGENTS.md](./node.AGENTS.md) |

---

## Быстрый старт (Windows PowerShell)

### 1. Развёртывание в `X:\Programs\AI\strata` без затрат места на диске `C:`

```powershell
# Направляем CUDA-компоненты и профиль Strata на NVMe-диск X:
setx STRATA_COMPONENTS_DIR "X:\Programs\AI\strata\components"
setx STRATA_HOME "X:\Programs\AI\strata\home"

# Устанавливаем десктопное приложение в X:\Programs\AI\strata\app
winget install -e --id Niko1221.Strata --location "X:\Programs\AI\strata\app"
```

*(После выполнения команд перезапустите окно PowerShell, чтобы применились переменные среды).*

### 2. Запуск CLI-версии и загрузка модели на диск `X:`

```powershell
# Установка CLI (если планируется запуск из терминала)
irm -TimeoutSec 120 https://github.com/Niko1221/Strata/releases/latest/download/install.ps1 | iex

# Запуск флагманской Qwen3.8-Flash-Next (IQ3_XXS) с сохранением весов на X:
strata launch --family qwen --model IQ3_XXS --data-dir X:\Programs\AI\strata\models --context 64k --yes --no-tui
```

---

## Поддерживаемые модели

Сводка оптимальных моделей для связки **RTX 4070 (12 ГБ VRAM) + 64 ГБ RAM** (подробные таблицы весов и ссылки на Hugging Face приведены в [Strata_Windows_RTX4070_Guide.md](./Strata_Windows_RTX4070_Guide.md)):

* **Qwen3.8-Flash-Next (125B)** — квантование `IQ3_XXS` (~76 ГБ на диске, ~47 ГБ в памяти) или пресет `Coder` (~59 ГБ на диске, ~32 ГБ в памяти) для сложной архитектуры и многофайлового рефакторинга.
* **Qwen3.6-35B-A3B** — квантования `UD-Q4_K_XL` (22.9 ГБ на диске) или `UD-Q6_K_XL` (32.6 ГБ на диске) для быстрого отклика и минимальной задержки prefill.
* **Tencent Hy4-Flash** — профиль `SQ-64` (62.0 ГБ модель + 67.6 ГБ Engram на SSD), оптимизированный ровно под 64 ГБ RAM.
* **Inkling-2-Mini** — форматы `.strata` (`SQ-10` — 10.5 ГБ, `SQ-20` — 19.4 ГБ) или GGUF (`UD-Q4_K_XL` — 17.6 ГБ) для максимальной скорости генерации.

---

## Памятка по безопасности перед публикацией

* Все базовые конфигурации в папке `configs/` используют бесплатные провайдеры поиска (**DuckDuckGo**, **Exa**, **Context7**) без персональных токенов.
* Если вы добавляете в конфиги собственные API-ключи (например, от **Tavily** или **Brave Search**), не коммитьте их в публичный репозиторий — используйте переменные окружения или исключите локальные копии конфигов через `.gitignore`.
