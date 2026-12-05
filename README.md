# Strata & PolyStrata — Локальный ИИ для кодинга на Windows (RTX 4070 12GB + 64GB RAM)

Набор подробных руководств, готовых JSON-конфигураций (для **Zed**, **VS Code Cline / Roo Code**, **OpenCode**, **MiMo Code**), настроек веб-поиска через **MCP** и шаблонов проектных правил для запуска крупных локальных MoE-моделей на движках **[Strata](https://github.com/Niko1221/Strata)** и **[PolyStrata](https://github.com/simplexai-labs/PolyStrata)**.

## Содержание
- [Официальные ресурсы Strata и PolyStrata](#официальные-ресурсы-strata-и-polystrata)
- [Целевое железо и структура директорий](#целевое-железо-и-структура-директорий)
- [Структура репозитория](#структура-репозитория)
- [1. Документация и руководства](#1-документация-и-руководства)
- [2. Готовые JSON-конфигурации (IDE, агенты и MCP-поиск)](#2-готовые-json-конфигурации-ide-агенты-и-mcp-поиск)
- [3. Глобальные и проектные правила для ИИ-агентов](#3-глобальные-и-проектные-правила-для-ии-агентов)
- [Быстрый старт](#быстрый-старт)
- [Безопасность перед публикацией](#безопасность-перед-публикацией)

---

## Официальные ресурсы Strata и PolyStrata

### Оригинальный движок Strata
- **Репозиторий на GitHub:** [github.com/Niko1221/Strata](https://github.com/Niko1221/Strata)
- **Релизы и установщик Windows (`.exe`):** [github.com/Niko1221/Strata/releases](https://github.com/Niko1221/Strata/releases)
- **Документация по установке и путям:** [docs/INSTALL.md](https://github.com/Niko1221/Strata/blob/main/docs/INSTALL.md)
- **Таблица совместимости и размеров моделей:** [docs/MODELS.md](https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md)
- **Справочник по запуску из терминала:** [docs/TERMINAL_LAUNCH.md](https://github.com/Niko1221/Strata/blob/main/docs/TERMINAL_LAUNCH.md)

### Расширенный форк PolyStrata (14 моделей, веб-UI, переключение на лету)
- **Репозиторий на GitHub:** [github.com/simplexai-labs/PolyStrata](https://github.com/simplexai-labs/PolyStrata)

---

## Целевое железо и структура директорий
* **ОС:** Windows 10 / 11 (PowerShell)
* **GPU:** NVIDIA GeForce RTX 4070 (12 GB VRAM)
* **RAM:** 64 GB DDR4/DDR5
* **Накопитель под движки и веса моделей:** отдельный NVMe SSD (`X:`), чтобы не расходовать место на системном диске `C:`:
  * **Оригинальная Strata:** `X:\Programs\AI\strata` (`app`, `components`, `models`, `home`, `mcp_config.json`)
  * **Расширенный форк PolyStrata:** `X:\Programs\AI\polystrata` (движок и окружение) + `X:\Programs\AI\polystrata-data` (веса моделей)
* **Локальный API (общий для обоих движков):** `http://127.0.0.1:8080/v1` (совместим с OpenAI и Anthropic API)

---

## Структура репозитория

```text
├── README.md                          # Главная страница репозитория
├── INDEX.md                           # Сводная карта и маршрут настройки
├── Strata_Windows_RTX4070_Guide.md    # Гайд по оригинальной Strata (установка, модели, сессии)
├── PolyStrata_Windows_RTX4070_Guide.md# Гайд по форку PolyStrata (14 моделей, веб-UI, X:\Programs\AI\polystrata)
├── Strata_Configs_README.md           # Инструкция по JSON-конфигам для Zed, OpenCode, MiMo Code
├── VSCode_Cline_RooCode_Strata.md     # Инструкция для VS Code (Cline и Roo Code)
├── Strata_Prompts_Optimization.md     # Системные промпты и оптимизация режимов Plan / Act / Code
├── global.AGENTS.md                   # Глобальные правила для всех проектов (с примечаниями на русском)
├── python.AGENTS.md                   # Правила проекта для Python (Zed, OpenCode, MiMo Code)
├── typescript-react.AGENTS.md         # Правила проекта для TypeScript / React
├── rust.AGENTS.md                     # Правила проекта для Rust
├── cpp.AGENTS.md                      # Правила проекта для C++17/20
├── node.AGENTS.md                     # Правила проекта для Node.js
├── html-css.AGENTS.md                 # Правила проекта для HTML5 / CSS3 / Vanilla JS
└── configs/                           # Готовые JSON-конфиги и шаблоны .clinerules
    ├── zed_settings.json              # Конфиг моделей и MCP-поиска для Zed
    ├── opencode.json                  # Конфиг провайдера и MCP-поиска для OpenCode
    ├── mimocode.json                  # Конфиг провайдера и MCP-поиска для MiMo Code
    ├── strata_mcp_config.json         # Серверный конфиг MCP для Strata
    ├── cline_mcp_settings.json        # Настройки MCP-поиска для VS Code Cline
    ├── roo_mcp_settings.json          # Настройки MCP-поиска для VS Code Roo Code
    ├── project.clinerules             # Универсальный шаблон правил для Cline / Roo Code
    ├── python.clinerules              # Правила Python для Cline / Roo Code
    ├── typescript-react.clinerules    # Правила TypeScript / React для Cline / Roo Code
    ├── rust.clinerules                # Правила Rust для Cline / Roo Code
    ├── cpp.clinerules                 # Правила C++ для Cline / Roo Code
    ├── node.clinerules                # Правила Node.js для Cline / Roo Code
    └── html-css.clinerules            # Правила HTML5 / CSS3 / Vanilla JS для Cline / Roo Code
```

---

## 1. Документация и руководства

| Файл | Назначение |
| :--- | :--- |
| **[INDEX.md](./INDEX.md)** | Сводная карта всех материалов репозитория и пошаговый маршрут развёртывания. |
| **[Strata_Windows_RTX4070_Guide.md](./Strata_Windows_RTX4070_Guide.md)** | Подробное руководство по оригинальной **Strata**: установка GUI и CLI в `X:\Programs\AI\strata`, таблицы размеров моделей (Qwen3.8-Flash-Next 125B, Qwen3.6-35B-A3B, Hy4-Flash, Inkling-2-Mini) со ссылками на Hugging Face и управление сессиями. |
| **[PolyStrata_Windows_RTX4070_Guide.md](./PolyStrata_Windows_RTX4070_Guide.md)** | Руководство по расширенному форку **PolyStrata**: развёртывание в `X:\Programs\AI\polystrata`, работа с 14 моделями (DeepSeek V4 Flash, GLM 5.3 Flash, Tiel Coder, Gemma 4 и др.), веб-интерфейс и переключение моделей на лету. |
| **[Strata_Configs_README.md](./Strata_Configs_README.md)** | Описание JSON-конфигураций для **Zed**, **OpenCode**, **MiMo Code** и самой Strata, точные пути размещения в Windows и настройка MCP-поиска. |
| **[VSCode_Cline_RooCode_Strata.md](./VSCode_Cline_RooCode_Strata.md)** | Пошаговая настройка расширений **Cline** и **Roo Code** в VS Code для работы с локальным сервером и веб-поиском. |
| **[Strata_Prompts_Optimization.md](./Strata_Prompts_Optimization.md)** | Готовые системные промпты для экономии контекста (быстрый prefill), запрет на сокращения кода и оптимизация режимов `Plan / Act` и `Architect / Code / Debug`. |

---

## 2. Готовые JSON-конфигурации (IDE, агенты и MCP-поиск)

Все файлы ниже лежат в директории **[configs/](./configs/)** и одинаково подходят как для **Strata**, так и для **PolyStrata** (оба движка поднимают API на `http://127.0.0.1:8080/v1`):

| Файл в репозитории | Куда скопировать в Windows | Что настроено внутри |
| :--- | :--- | :--- |
| **[configs/zed_settings.json](./configs/zed_settings.json)** | `%APPDATA%\Zed\settings.json` | Модели Strata/PolyStrata (`supports_thinking`, `supports_tools`) + локальный MCP-поиск DuckDuckGo. |
| **[configs/opencode.json](./configs/opencode.json)** | `%USERPROFILE%\.config\opencode\opencode.json` | Провайдер `strata`, разрешение `webfetch` и удалённые MCP-серверы **Exa** и **Context7**. |
| **[configs/mimocode.json](./configs/mimocode.json)** | `%USERPROFILE%\.config\mimocode\mimocode.json` | Провайдер `strata` и удалённый веб-поиск **Exa** для терминального агента MiMo Code. |
| **[configs/strata_mcp_config.json](./configs/strata_mcp_config.json)** | `X:\Programs\AI\strata\mcp_config.json` | Серверный конфиг MCP для запуска поиска напрямую на стороне движка Strata. |
| **[configs/cline_mcp_settings.json](./configs/cline_mcp_settings.json)** | Через UI Cline (*MCP Servers -> Configure*) | Веб-поиск DuckDuckGo и документация библиотек Context7 для VS Code Cline. |
| **[configs/roo_mcp_settings.json](./configs/roo_mcp_settings.json)** | Через UI Roo Code (*MCP -> Edit Global MCP*) | Аналогичный набор MCP-серверов в синтаксисе Roo Code (`alwaysAllow`). |

---

## 3. Глобальные и проектные правила для ИИ-агентов

### Глобальный уровень (действует во всех проектах)
* **[global.AGENTS.md](./global.AGENTS.md)** — универсальные правила (экономия контекста, запрет на «ленивые» заглушки, запрет на создание документации без запроса, шаблон SSH-доступа, общение на русском и коммиты на английском).
  * Для **OpenCode**: скопировать в `%USERPROFILE%\.config\opencode\AGENTS.md`.
  * Для **MiMo Code**: скопировать в `%USERPROFILE%\.config\mimocode\AGENTS.md`.
  * Для **Zed / VS Code**: вставить в глобальные настройки (*Rules Library* / *Custom Instructions*).

### Проектный уровень (копируется в корень конкретного репозитория)

| Стек / Язык | Для VS Code (переименовать в `.clinerules` или `.roorules`) | Для Zed, OpenCode, MiMo Code (переименовать в `AGENTS.md` или `.rules`) |
| :--- | :--- | :--- |
| **Универсальный шаблон** | [configs/project.clinerules](./configs/project.clinerules) | [global.AGENTS.md](./global.AGENTS.md) |
| **Python 3.11+** | [configs/python.clinerules](./configs/python.clinerules) | [python.AGENTS.md](./python.AGENTS.md) |
| **TypeScript / React** | [configs/typescript-react.clinerules](./configs/typescript-react.clinerules) | [typescript-react.AGENTS.md](./typescript-react.AGENTS.md) |
| **Rust** | [configs/rust.clinerules](./configs/rust.clinerules) | [rust.AGENTS.md](./rust.AGENTS.md) |
| **C++17 / C++20** | [configs/cpp.clinerules](./configs/cpp.clinerules) | [cpp.AGENTS.md](./cpp.AGENTS.md) |
| **Node.js** | [configs/node.clinerules](./configs/node.clinerules) | [node.AGENTS.md](./node.AGENTS.md) |
| **HTML5 / CSS3 / Vanilla JS** | [configs/html-css.clinerules](./configs/html-css.clinerules) | [html-css.AGENTS.md](./html-css.AGENTS.md) |

---

## Быстрый старт

### Вариант А — Оригинальная Strata (`X:\Programs\AI\strata`)
```powershell
# 1. Направляем компоненты и историю на диск X:
setx STRATA_COMPONENTS_DIR "X:\Programs\AI\strata\components"
setx STRATA_HOME "X:\Programs\AI\strata\home"

# 2. Устанавливаем десктопное приложение и CLI на диск X:
winget install -e --id Niko1221.Strata --location "X:\Programs\AI\strata\app"

# 3. После перезапуска PowerShell запускаем флагманскую модель Qwen3.8-Flash-Next (125B):
strata launch --family qwen --model IQ3_XXS --data-dir "X:\Programs\AI\strata\models" --context 64k --yes --no-tui
```

### Вариант Б — Расширенный форк PolyStrata (`X:\Programs\AI\polystrata`)
```powershell
# 1. Клонируем репозиторий PolyStrata на диск X:
git clone https://github.com/simplexai-labs/PolyStrata.git "X:\Programs\AI\polystrata"
cd "X:\Programs\AI\polystrata"

# 2. Запускаем мастер установки (веса моделей автоматически лягут в X:\Programs\AI\polystrata-data):
.\START-HERE.bat --data-dir "X:\Programs\AI\polystrata-data"
```

---

## Безопасность перед публикацией
* Все JSON-конфигурации в этом репозитории используют бесплатные публичные эндпоинты (**DuckDuckGo**, **Exa**, **Context7**) без персональных ключей.
* Если вы впишете собственные API-ключи (например, от **Tavily** или **Brave Search**) или замените `<your-ssh-alias>` на реальный хост в локальных копиях правил, не загружайте изменённые файлы в публичный GitHub-репозиторий.
