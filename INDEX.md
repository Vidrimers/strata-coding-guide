# Навигатор по документации и конфигам Strata (Windows / RTX 4070 + 64 GB RAM)

Этот файл — единая карта-шпаргалка по всем созданным руководствам, JSON-конфигурациям и шаблонам правил проекта для локального запуска моделей в **Strata** (с размещением всех файлов в **`X:\Programs\AI\strata`**).

---

## Рекомендуемый порядок действий

1. **Прочитайте базовую инструкцию и установите Strata на диск `X:`:** откройте [Strata_Windows_RTX4070_Guide.md](./Strata_Windows_RTX4070_Guide.md), настройте переменные среды (`STRATA_COMPONENTS_DIR`, `STRATA_HOME`), установите приложение в `X:\Programs\AI\strata\app` и запустите первую модель (`Qwen3.8-Flash-Next` `IQ3_XXS`) в `X:\Programs\AI\strata\models`.
2. **Подключите редакторы и поиск в интернете:** скопируйте нужные JSON-файлы из папки **`configs/`** по инструкциям из [Strata_Configs_README.md](./Strata_Configs_README.md) (для Zed, OpenCode, MiMo Code) и [VSCode_Cline_RooCode_Strata.md](./VSCode_Cline_RooCode_Strata.md) (для VS Code).
3. **Настройте системные промпты режимов:** примените инструкции из [Strata_Prompts_Optimization.md](./Strata_Prompts_Optimization.md), чтобы ускорить чтение контекста (prefill) и запретить моделям сокращать код.
4. **Добавьте правила в свои проекты:** скопируйте шаблон под нужный язык программирования в корень репозитория, над которым работаете.

---

## 1. Документация и пошаговые руководства (`.md` в корне)

| Файл | Назначение |
| :--- | :--- |
| **[README.md](./README.md)** | Главная обзорная страница репозитория GitHub с быстрым стартом и ссылками на все разделы. |
| **[Strata_Windows_RTX4070_Guide.md](./Strata_Windows_RTX4070_Guide.md)** | **Главное руководство:** установка GUI и CLI, разметка директорий в `X:\Programs\AI\strata`, таблицы размеров моделей на диске и в памяти со ссылками на Hugging Face, методика тестирования. |
| **[Strata_Configs_README.md](./Strata_Configs_README.md)** | **Инструкция к JSON-конфигам:** пути размещения файлов настроек в Windows для Zed, OpenCode, MiMo Code и серверного MCP-поиска Strata. |
| **[VSCode_Cline_RooCode_Strata.md](./VSCode_Cline_RooCode_Strata.md)** | **Инструкция для VS Code:** подключение расширений **Cline** и **Roo Code** к локальному серверу Strata (`http://127.0.0.1:8080/v1`) и настройка MCP-поиска. |
| **[Strata_Prompts_Optimization.md](./Strata_Prompts_Optimization.md)** | **Оптимизация промптов и режимов:** готовые системные инструкции для `Plan / Act` (Cline) и `Architect / Code / Debug` (Roo Code), рекомендации по контексту и температуре. |

---

## 2. Готовые файлы конфигураций (`configs/*.json`)

Каждый JSON-файл в папке **`configs/`** уже объединяет подключение к локальному API **Strata** (`http://127.0.0.1:8080/v1`) и инструменты **веб-поиска через MCP**:

| Исходный файл в репозитории | Куда скопировать и как назвать | Для какого инструмента |
| :--- | :--- | :--- |
| **[configs/zed_settings.json](./configs/zed_settings.json)** | `%APPDATA%\Zed\settings.json` | Редактор **Zed** (модели Strata + бесплатный поиск DuckDuckGo) |
| **[configs/opencode.json](./configs/opencode.json)** | `%USERPROFILE%\.config\opencode\opencode.json` (или корень проекта) | Агент **OpenCode** (Strata + удалённый поиск Exa и документация Context7) |
| **[configs/mimocode.json](./configs/mimocode.json)** | `%USERPROFILE%\.config\mimocode\mimocode.json` (или корень проекта) | Агент **MiMo Code** (Strata + удалённый поиск Exa) |
| **[configs/strata_mcp_config.json](./configs/strata_mcp_config.json)** | `X:\Programs\AI\strata\mcp_config.json` | Сам движок **Strata** (запуск с флагом `--mcp-config X:\Programs\AI\strata\mcp_config.json`) |
| **[configs/cline_mcp_settings.json](./configs/cline_mcp_settings.json)** | Вставить в настройки MCP плагина **Cline** (см. инструкцию) | **VS Code — Cline** (поиск DuckDuckGo + документация Context7) |
| **[configs/roo_mcp_settings.json](./configs/roo_mcp_settings.json)** | Глобальный `mcp_settings.json` или `.roo/mcp.json` в проекте | **VS Code — Roo Code** (поиск DuckDuckGo + документация Context7) |

---

## 3. Шаблоны правил для ваших проектов (по языкам)

Перед началом работы над проектом скопируйте нужный шаблон в **корень папки с кодом** и переименуйте его под свой редактор:

| Язык / Стек | Для VS Code (`configs/*.clinerules`)<br>*Переименовать в `.clinerules` или `.roorules`* | Для Zed / OpenCode / MiMo Code (`*.AGENTS.md` в корне)<br>*Переименовать в `AGENTS.md` или `.rules`* |
| :--- | :--- | :--- |
| **Универсальный шаблон** | [configs/project.clinerules](./configs/project.clinerules) | — |
| **Python 3.11+** | [configs/python.clinerules](./configs/python.clinerules) | [python.AGENTS.md](./python.AGENTS.md) |
| **TypeScript / React** | [configs/typescript-react.clinerules](./configs/typescript-react.clinerules) | [typescript-react.AGENTS.md](./typescript-react.AGENTS.md) |
| **Rust** | [configs/rust.clinerules](./configs/rust.clinerules) | [rust.AGENTS.md](./rust.AGENTS.md) |
| **C++17 / C++20 (CMake)** | [configs/cpp.clinerules](./configs/cpp.clinerules) | [cpp.AGENTS.md](./cpp.AGENTS.md) |
| **Node.js** | [configs/node.clinerules](./configs/node.clinerules) | [node.AGENTS.md](./node.AGENTS.md) |
