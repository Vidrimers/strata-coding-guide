# INDEX — Сводная карта документации и конфигов Strata

Этот файл служит оглавлением и путеводителем по всем руководствам, конфигурациям и шаблонам правил, подготовленным для локального запуска **Strata** на **Windows (RTX 4070 12 ГБ + 64 ГБ RAM)** с размещением в **`X:\Programs\AI\strata`**.

---

## Рекомендуемый порядок действий

1. **Установите Strata на диск `X:` и протестируйте модели** — начните с [`Strata_Windows_RTX4070_Guide.md`](./Strata_Windows_RTX4070_Guide.md).
2. **Подключите ваши редакторы и настройте веб-поиск (MCP):**
   - для **Zed**, **OpenCode** и **MiMo Code** — используйте [`Strata_Configs_README.md`](./Strata_Configs_README.md) и готовые файлы из папки `configs/`;
   - для **VS Code (Cline / Roo Code)** — используйте [`VSCode_Cline_RooCode_Strata.md`](./VSCode_Cline_RooCode_Strata.md) и конфиги из `configs/`.
3. **Установите глобальные правила (`global.AGENTS.md`)** в профиль пользователя, чтобы агенты экономили контекст и не создавали лишнюю документацию.
4. **Оптимизируйте режимы `Plan / Act / Code`** — по инструкции [`Strata_Prompts_Optimization.md`](./Strata_Prompts_Optimization.md).
5. **Добавьте языковые правила в конкретные проекты** — выберите нужный шаблон из корневых `*.AGENTS.md` или `configs/*.clinerules`.

---

## 1. Руководства и справочники (`.md`)

| Файл | Назначение |
| :--- | :--- |
| **[`Strata_Windows_RTX4070_Guide.md`](./Strata_Windows_RTX4070_Guide.md)** | **Главное руководство:** установка GUI и CLI в `X:\Programs\AI\strata`, совместимость с CUDA, точные таблицы размеров и памяти моделей (**Qwen3.8-Flash-Next 125B**, **Qwen3.6-35B-A3B**, **Tencent Hy4-Flash**, **Inkling-2-Mini**) со ссылками на Hugging Face, работа с сессиями. |
| **[`Strata_Configs_README.md`](./Strata_Configs_README.md)** | **Инструкция к JSON-конфигам:** пути сохранения в Windows и описание настроек для Zed, OpenCode, MiMo Code и сервера Strata. |
| **[`VSCode_Cline_RooCode_Strata.md`](./VSCode_Cline_RooCode_Strata.md)** | **Инструкция для VS Code:** подключение локального API Strata (`http://127.0.0.1:8080/v1`) и настройка MCP-поиска в расширениях Cline и Roo Code. |
| **[`Strata_Prompts_Optimization.md`](./Strata_Prompts_Optimization.md)** | **Системные промпты и режимы:** готовые инструкции для `Architect / Code / Debug` (Roo Code) и `Plan / Act` (Cline), снижающие задержку prefill и запрещающие сокращения кода. |

---

## 2. Готовые файлы настроек (`configs/*.json`)

Объединённые конфигурации (подключение к локальному серверу Strata + веб-поиск через MCP):

| Файл в репозитории | Куда скопировать и как назвать в Windows | Для какого инструмента |
| :--- | :--- | :--- |
| **[`configs/zed_settings.json`](./configs/zed_settings.json)** | `%APPDATA%\Zed\settings.json` | **Zed** (модели Strata + бесплатный поиск DuckDuckGo) |
| **[`configs/opencode.json`](./configs/opencode.json)** | `%USERPROFILE%\.config\opencode\opencode.json` *(или корень проекта)* | **OpenCode** (Strata + Exa Search + Context7) |
| **[`configs/mimocode.json`](./configs/mimocode.json)** | `%USERPROFILE%\.config\mimocode\mimocode.json` *(или корень проекта)* | **MiMo Code** (Strata + Exa Search) |
| **[`configs/strata_mcp_config.json`](./configs/strata_mcp_config.json)** | `X:\Programs\AI\strata\mcp_config.json` | **Сервер Strata** (запуск с флагом `--mcp-config`) |
| **[`configs/cline_mcp_settings.json`](./configs/cline_mcp_settings.json)** | Вставить через UI Cline (*MCP Servers -> Configure MCP Servers*) | **VS Code — Cline** (DuckDuckGo + Context7) |
| **[`configs/roo_mcp_settings.json`](./configs/roo_mcp_settings.json)** | Вставить через UI Roo Code (*MCP Servers -> Edit Global/Project MCP*) | **VS Code — Roo Code** (DuckDuckGo + Context7) |

---

## 3. Глобальные и проектные правила для ИИ-агентов

### Глобальные правила (без привязки к языку)

| Файл в репозитории | Куда скопировать | Назначение |
| :--- | :--- | :--- |
| **[`global.AGENTS.md`](./global.AGENTS.md)** | `%USERPROFILE%\.config\opencode\AGENTS.md` и `%USERPROFILE%\.config\mimocode\AGENTS.md` *(или в глобальные правила Zed / Cline / Roo Code)* | Экономия контекста для быстрого prefill, запрет на сокращения `// ...`, запрет на создание документации без явного запроса пользователя и адаптация под PowerShell. |

### Для Zed, OpenCode и MiMo Code (`*.AGENTS.md`)
Скопируйте нужный файл в **корень рабочего проекта** и переименуйте в **`AGENTS.md`** (для OpenCode и MiMo Code) или **`.rules`** (для Zed):

| Файл в репозитории | Стек проекта |
| :--- | :--- |
| **[`python.AGENTS.md`](./python.AGENTS.md)** | Python 3.11+ (`ruff`, `mypy`, `pytest`) |
| **[`typescript-react.AGENTS.md`](./typescript-react.AGENTS.md)** | TypeScript + React (`tsc --noEmit`, ESLint) |
| **[`rust.AGENTS.md`](./rust.AGENTS.md)** | Rust (`cargo check`, `cargo clippy`, `cargo test`) |
| **[`cpp.AGENTS.md`](./cpp.AGENTS.md)** | C++17 / C++20 (`cmake`, `ctest`) |
| **[`node.AGENTS.md`](./node.AGENTS.md)** | Node.js Backend / API |
| **[`html-css.AGENTS.md`](./html-css.AGENTS.md)** | HTML5 + CSS3 + Vanilla JS |

### Для VS Code — Cline и Roo Code (`configs/*.clinerules`)
Скопируйте нужный файл из папки `configs/` в **корень рабочего проекта** и переименуйте в **`.clinerules`** (для Cline) или **`.roorules`** (для Roo Code):

| Файл в репозитории | Стек проекта |
| :--- | :--- |
| **[`configs/project.clinerules`](./configs/project.clinerules)** | Универсальный базовый шаблон для любого проекта |
| **[`configs/python.clinerules`](./configs/python.clinerules)** | Python 3.11+ (`ruff`, `mypy`, `pytest`) |
| **[`configs/typescript-react.clinerules`](./configs/typescript-react.clinerules)** | TypeScript + React (`tsc --noEmit`, ESLint) |
| **[`configs/rust.clinerules`](./configs/rust.clinerules)** | Rust (`cargo check`, `cargo clippy`, `cargo test`) |
| **[`configs/cpp.clinerules`](./configs/cpp.clinerules)** | C++17 / C++20 (`cmake`, `ctest`) |
| **[`configs/node.clinerules`](./configs/node.clinerules)** | Node.js Backend / API |
| **[`configs/html-css.clinerules`](./configs/html-css.clinerules)** | HTML5 + CSS3 + Vanilla JS |
