# Сводная карта файлов репозитория (INDEX)

Этот файл помогает быстро сориентироваться во всех документах, готовых JSON-конфигурациях и шаблонах правил для локального запуска MoE-моделей на движках **Strata** и **PolyStrata** (Windows, NVIDIA RTX 4070 12 ГБ VRAM + 64 ГБ RAM).

---

## Рекомендуемый порядок действий

1. **Установите выбранный движок на диск `X:`** — следуйте [Strata_Windows_RTX4070_Guide.md](./Strata_Windows_RTX4070_Guide.md) (для оригинальной Strata в `X:\Programs\AI\strata`) или [PolyStrata_Windows_RTX4070_Guide.md](./PolyStrata_Windows_RTX4070_Guide.md) (для расширенного форка PolyStrata в `X:\Programs\AI\polystrata`).
2. **Подключите редактор и веб-поиск (MCP)** — скопируйте нужные JSON-файлы из папки `configs/` по инструкциям из [Strata_Configs_README.md](./Strata_Configs_README.md) и [VSCode_Cline_RooCode_Strata.md](./VSCode_Cline_RooCode_Strata.md) (конфиги одинаково подходят для обоих движков).
3. **Настройте глобальные правила агентов** — скопируйте [global.AGENTS.md](./global.AGENTS.md) в домашние директории OpenCode / MiMo Code и пропишите системные промпты из [Strata_Prompts_Optimization.md](./Strata_Prompts_Optimization.md) в Cline и Roo Code.
4. **Добавьте правила в корень рабочих проектов** — выберите шаблон под язык программирования (Python, TypeScript/React, Rust, C++, Node.js или HTML/CSS).

---

## 1. Руководства и справочники (`.md`)

| Файл | Что внутри |
| :--- | :--- |
| **[README.md](./README.md)** | Главная страница репозитория с обзором стека, ссылками на официальные проекты и визуальным деревом файлов. |
| **[Strata_Windows_RTX4070_Guide.md](./Strata_Windows_RTX4070_Guide.md)** | Полное руководство по оригинальной **Strata**: установка GUI и CLI в `X:\Programs\AI\strata`, таблицы размеров моделей и памяти со ссылками на Hugging Face, тестирование от 125B к компактным и работа с сессиями. |
| **[PolyStrata_Windows_RTX4070_Guide.md](./PolyStrata_Windows_RTX4070_Guide.md)** | Руководство по форку **PolyStrata**: развёртывание в `X:\Programs\AI\polystrata`, обзор 14 поддерживаемых моделей (DeepSeek V4 Flash, GLM 5.3 Flash, Tiel Coder, Gemma 4 и др.), веб-UI и переключение моделей на лету. |
| **[Strata_Configs_README.md](./Strata_Configs_README.md)** | Подробная инструкция по JSON-конфигам для **Zed**, **OpenCode**, **MiMo Code** и самой Strata: куда положить каждый файл в Windows и как работает веб-поиск через MCP. |
| **[VSCode_Cline_RooCode_Strata.md](./VSCode_Cline_RooCode_Strata.md)** | Пошаговая инструкция по подключению локального API (`http://127.0.0.1:8080/v1`) и MCP-поиска в расширениях **Cline** и **Roo Code** для VS Code. |
| **[Strata_Prompts_Optimization.md](./Strata_Prompts_Optimization.md)** | Готовые системные промпты для экономии контекста (быстрый prefill), запрет на сокращения кода (`// ...`) и настройка режимов `Plan / Act` и `Architect / Code / Debug`. |

---

## 2. Готовые файлы настроек (`configs/*.json`)

Все `.json`-файлы ниже подходят и для **Strata**, и для **PolyStrata** без изменений.

| Файл в репозитории | Куда скопировать и как переименовать в Windows | Для чего нужен |
| :--- | :--- | :--- |
| **[configs/zed_settings.json](./configs/zed_settings.json)** | `%APPDATA%\Zed\settings.json` | Подключает модели Strata/PolyStrata с поддержкой рассуждений и инструментов + бесплатный веб-поиск DuckDuckGo в **Zed**. |
| **[configs/opencode.json](./configs/opencode.json)** | `%USERPROFILE%\.config\opencode\opencode.json` *(или корень проекта)* | Настраивает провайдер `strata`, разрешение `webfetch` и удалённый поиск через **Exa** и **Context7** в **OpenCode**. |
| **[configs/mimocode.json](./configs/mimocode.json)** | `%USERPROFILE%\.config\mimocode\mimocode.json` *(или корень проекта)* | Настраивает провайдер `strata` и удалённый веб-поиск **Exa** в **MiMo Code**. |
| **[configs/strata_mcp_config.json](./configs/strata_mcp_config.json)** | `X:\Programs\AI\strata\mcp_config.json` | Конфиг MCP-поиска для запуска напрямую на стороне движка Strata с флагом `--mcp-config`. |
| **[configs/cline_mcp_settings.json](./configs/cline_mcp_settings.json)** | Вставить через UI Cline (*MCP Servers -> Configure*) | Подключает бесплатный поиск DuckDuckGo и документацию Context7 в расширении **Cline** (VS Code). |
| **[configs/roo_mcp_settings.json](./configs/roo_mcp_settings.json)** | Вставить через UI Roo Code (*MCP -> Edit Global MCP*) | Подключает те же серверы поиска в синтаксисе расширения **Roo Code** (`alwaysAllow`). |

---

## 3. Глобальные правила для всех проектов

| Файл | Куда скопировать в Windows | Что внутри |
| :--- | :--- | :--- |
| **[global.AGENTS.md](./global.AGENTS.md)** | `%USERPROFILE%\.config\opencode\AGENTS.md`<br>`%USERPROFILE%\.config\mimocode\AGENTS.md`<br>*(или в Global Rules / Custom Instructions для Zed и VS Code)* | Универсальные правила с примечаниями на русском: экономия контекста, запрет на заглушки и создание документации без запроса, шаблон SSH-доступа, общение на русском и коммиты на английском. |

---

## 4. Шаблоны правил под конкретные языки программирования

Выберите файл под стек вашего проекта, скопируйте в корень папки с кодом и переименуйте:

| Язык / Стек | Для VS Code (переименовать в `.clinerules` или `.roorules`) | Для Zed, OpenCode, MiMo Code (переименовать в `AGENTS.md` или `.rules`) |
| :--- | :--- | :--- |
| **Универсальный шаблон** | [configs/project.clinerules](./configs/project.clinerules) | [global.AGENTS.md](./global.AGENTS.md) |
| **Python 3.11+** | [configs/python.clinerules](./configs/python.clinerules) | [python.AGENTS.md](./python.AGENTS.md) |
| **TypeScript / React** | [configs/typescript-react.clinerules](./configs/typescript-react.clinerules) | [typescript-react.AGENTS.md](./typescript-react.AGENTS.md) |
| **Rust** | [configs/rust.clinerules](./configs/rust.clinerules) | [rust.AGENTS.md](./rust.AGENTS.md) |
| **C++17 / C++20** | [configs/cpp.clinerules](./configs/cpp.clinerules) | [cpp.AGENTS.md](./cpp.AGENTS.md) |
| **Node.js** | [configs/node.clinerules](./configs/node.clinerules) | [node.AGENTS.md](./node.AGENTS.md) |
| **HTML5 / CSS3 / Vanilla JS** | [configs/html-css.clinerules](./configs/html-css.clinerules) | [html-css.AGENTS.md](./html-css.AGENTS.md) |
