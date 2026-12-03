# Strata RTX 4070 Coding Setup

Готовый комплект документации, конфигураций и правил для локального запуска крупных MoE-моделей на движке **Strata** под **Windows** (целевая сборка: **NVIDIA GeForce RTX 4070 12 ГБ VRAM + 64 ГБ RAM**, установка на NVMe-диск **`X:`**).

Набор объединяет локальный сервер инференса (`http://127.0.0.1:8080/v1`), бесплатный веб-поиск через **MCP (Model Context Protocol)** и оптимизированные инструкции для **Zed**, **VS Code (Cline / Roo Code)**, **OpenCode** и **MiMo Code**.

---

## Официальные ресурсы Strata

- **Репозиторий проекта:** [github.com/Niko1221/Strata](https://github.com/Niko1221/Strata)
- **Релизы и установщик Windows (`.exe`):** [github.com/Niko1221/Strata/releases](https://github.com/Niko1221/Strata/releases)
- **Установка и структура папок:** [docs/INSTALL.md](https://github.com/Niko1221/Strata/blob/main/docs/INSTALL.md)
- **Поддерживаемые модели и квантования:** [docs/MODELS.md](https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md)
- **Запуск через терминал (`strata launch`):** [docs/TERMINAL_LAUNCH.md](https://github.com/Niko1221/Strata/blob/main/docs/TERMINAL_LAUNCH.md)

---

## Структура репозитория

```text
strata-rtx4070-coding-setup/
├── README.md                          # Главная страница и навигация
├── INDEX.md                           # Сводный путеводитель по всем файлам
├── Strata_Windows_RTX4070_Guide.md    # Полное руководство по установке, моделям и сессиям
├── Strata_Configs_README.md           # Инструкция по JSON-конфигам (Zed, OpenCode, MiMo, Strata)
├── VSCode_Cline_RooCode_Strata.md     # Подключение Strata и MCP в VS Code (Cline и Roo Code)
├── Strata_Prompts_Optimization.md     # Оптимизация системных промптов и режимов Plan / Act / Code
├── global.AGENTS.md                   # Глобальные правила для OpenCode / MiMo Code / Zed / VS Code
├── python.AGENTS.md                   # Правила проекта: Python 3.11+ (Zed / OpenCode / MiMo)
├── typescript-react.AGENTS.md         # Правила проекта: TypeScript + React (Zed / OpenCode / MiMo)
├── rust.AGENTS.md                     # Правила проекта: Rust (Zed / OpenCode / MiMo)
├── cpp.AGENTS.md                      # Правила проекта: C++17/20 (Zed / OpenCode / MiMo)
├── node.AGENTS.md                     # Правила проекта: Node.js (Zed / OpenCode / MiMo)
├── html-css.AGENTS.md                 # Правила проекта: HTML5 + CSS3 + Vanilla JS
└── configs/
    ├── zed_settings.json              # Готовый конфиг Zed (модели Strata + MCP-поиск)
    ├── opencode.json                  # Готовый конфиг OpenCode (Strata + Exa + Context7)
    ├── mimocode.json                  # Готовый конфиг MiMo Code (Strata + Exa)
    ├── strata_mcp_config.json         # Серверный конфиг MCP для флага --mcp-config
    ├── cline_mcp_settings.json        # MCP-поиск для Cline в VS Code
    ├── roo_mcp_settings.json          # MCP-поиск для Roo Code в VS Code
    ├── project.clinerules             # Универсальный шаблон правил для Cline / Roo Code
    ├── python.clinerules              # Правила Cline / Roo Code: Python 3.11+
    ├── typescript-react.clinerules    # Правила Cline / Roo Code: TypeScript + React
    ├── rust.clinerules                # Правила Cline / Roo Code: Rust
    ├── cpp.clinerules                 # Правила Cline / Roo Code: C++17/20
    ├── node.clinerules                # Правила Cline / Roo Code: Node.js
    └── html-css.clinerules            # Правила Cline / Roo Code: HTML5 + CSS3 + Vanilla JS
```

---

## Быстрый старт на диске `X:` (Windows PowerShell)

Чтобы не занимать место на системном диске `C:`, вся экосистема Strata размещается в директории **`X:\Programs\AI\strata`**:

| Каталог | Назначение |
| :--- | :--- |
| `X:\Programs\AI\strata\app` | Десктопное приложение (GUI) |
| `X:\Programs\AI\strata\components` | Изолированный CUDA-движок под RTX 4070 |
| `X:\Programs\AI\strata\models` | Веса моделей (20–80+ ГБ на NVMe SSD) |
| `X:\Programs\AI\strata\home` | История чатов GUI и состояние хоста |

```powershell
# 1. Направляем движок и историю в X:\Programs\AI\strata
setx STRATA_COMPONENTS_DIR "X:\Programs\AI\strata\components"
setx STRATA_HOME "X:\Programs\AI\strata\home"

# 2. Устанавливаем десктопное приложение в X:\Programs\AI\strata\app
winget install -e --id Niko1221.Strata --location "X:\Programs\AI\strata\app"
```

После перезапуска PowerShell запустите флагманскую модель **Qwen3.8-Flash-Next (`IQ3_XXS`)**:

```powershell
strata launch --family qwen --model IQ3_XXS --data-dir X:\Programs\AI\strata\models --context 64k --yes --no-tui
```

---

## Навигация по документам и конфигам

### 1. Руководства
- **[`Strata_Windows_RTX4070_Guide.md`](./Strata_Windows_RTX4070_Guide.md)** — установка GUI и CLI, совместимость с CUDA, таблицы размеров и памяти всех моделей (**Qwen3.8-Flash-Next 125B**, **Qwen3.6-35B-A3B**, **Tencent Hy4-Flash**, **Inkling-2-Mini**) со ссылками на Hugging Face, сохранение сессий.
- **[`Strata_Configs_README.md`](./Strata_Configs_README.md)** — пути копирования и разбор JSON-конфигов для Zed, OpenCode, MiMo Code и сервера Strata.
- **[`VSCode_Cline_RooCode_Strata.md`](./VSCode_Cline_RooCode_Strata.md)** — настройка провайдера `OpenAI Compatible` и MCP-поиска в VS Code.
- **[`Strata_Prompts_Optimization.md`](./Strata_Prompts_Optimization.md)** — системные промпты и оптимизация режимов `Plan / Act` и `Architect / Code / Debug` для быстрого prefill.
- **[`INDEX.md`](./INDEX.md)** — краткая сводная карта по всем файлам репозитория.

### 2. Готовые JSON-конфиги (`configs/`)
- **[`configs/zed_settings.json`](./configs/zed_settings.json)** -> `%APPDATA%\Zed\settings.json`
- **[`configs/opencode.json`](./configs/opencode.json)** -> `%USERPROFILE%\.config\opencode\opencode.json`
- **[`configs/mimocode.json`](./configs/mimocode.json)** -> `%USERPROFILE%\.config\mimocode\mimocode.json`
- **[`configs/strata_mcp_config.json`](./configs/strata_mcp_config.json)** -> `X:\Programs\AI\strata\mcp_config.json`
- **[`configs/cline_mcp_settings.json`](./configs/cline_mcp_settings.json)** -> MCP-настройки расширения **Cline** в VS Code
- **[`configs/roo_mcp_settings.json`](./configs/roo_mcp_settings.json)** -> MCP-настройки расширения **Roo Code** в VS Code

### 3. Глобальные и проектные правила для ИИ-агентов
- **Глобальный шаблон (без привязки к языку):** [`global.AGENTS.md`](./global.AGENTS.md) -> скопировать как `AGENTS.md` в `%USERPROFILE%\.config\opencode\` и `%USERPROFILE%\.config\mimocode\` (либо в глобальные правила Zed / Cline / Roo Code).
- **Для Zed, OpenCode и MiMo Code** (положить в корень проекта как `AGENTS.md` или `.rules`): [`python.AGENTS.md`](./python.AGENTS.md), [`typescript-react.AGENTS.md`](./typescript-react.AGENTS.md), [`rust.AGENTS.md`](./rust.AGENTS.md), [`cpp.AGENTS.md`](./cpp.AGENTS.md), [`node.AGENTS.md`](./node.AGENTS.md), [`html-css.AGENTS.md`](./html-css.AGENTS.md).
- **Для VS Code — Cline и Roo Code** (положить в корень проекта как `.clinerules` или `.roorules`): [`configs/project.clinerules`](./configs/project.clinerules), [`configs/python.clinerules`](./configs/python.clinerules), [`configs/typescript-react.clinerules`](./configs/typescript-react.clinerules), [`configs/rust.clinerules`](./configs/rust.clinerules), [`configs/cpp.clinerules`](./configs/cpp.clinerules), [`configs/node.clinerules`](./configs/node.clinerules), [`configs/html-css.clinerules`](./configs/html-css.clinerules).

---

## Безопасность перед публикацией
Все шаблоны в `configs/` не содержат персональных API-ключей. Если вы добавляете свои ключи (например, для Tavily или Brave Search) в локальные файлы, убедитесь, что они исключены через `.gitignore` и не попадают в публичные коммиты.
