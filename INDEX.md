# INDEX.md — Сводная карта документации и конфигураций Strata / PolyStrata

Этот файл служит единым навигатором по всем руководствам, JSON-конфигурациям и шаблонам правил для локального запуска нейросетей на **Windows (RTX 4070 12 ГБ VRAM + 64 ГБ RAM)** с хранением на NVMe-диске **`X:`**.

---

## Рекомендуемый порядок действий

1. **Установите движок на диск `X:`:**
   - Для **оригинальной Strata** (`X:\Programs\AI\strata`) — следуйте [`Strata_Windows_RTX4070_Guide.md`](./Strata_Windows_RTX4070_Guide.md).
   - Для **PolyStrata** (`X:\Programs\AI\polystrata`, тяжёлые модели в `X:\Programs\AI\polystrata\polystrata-data`) — следуйте [`PolyStrata_Windows_RTX4070_Guide.md`](./PolyStrata_Windows_RTX4070_Guide.md).
2. **Подключите редакторы и веб-поиск (MCP):** возьмите готовые `.json`-файлы из папки `configs/`, опираясь на [`Strata_Configs_README.md`](./Strata_Configs_README.md) и [`VSCode_Cline_RooCode_Strata.md`](./VSCode_Cline_RooCode_Strata.md) (подходят для обоих движков без изменений).
3. **Настройте глобальные правила и режимы агентов:** скопируйте [`global.AGENTS.md`](./global.AGENTS.md) в глобальные папки OpenCode / MiMo Code и примените рекомендации из [`Strata_Prompts_Optimization.md`](./Strata_Prompts_Optimization.md) для Cline / Roo Code.
4. **Добавьте правила в рабочие проекты:** скопируйте нужный языковой шаблон (`*.AGENTS.md` из корня или `configs/*.clinerules`) в корень проекта.

---

## 1. Руководства и справочники (`.md`)

| Файл | Назначение |
| :--- | :--- |
| [`README.md`](./README.md) | Главная страница репозитория с деревом файлов и командами быстрого старта. |
| [`Strata_Windows_RTX4070_Guide.md`](./Strata_Windows_RTX4070_Guide.md) | **Руководство по оригинальной Strata:** CLI и десктопное приложение в `X:\Programs\AI\strata`, размеры моделей и сохранение сессий. |
| [`PolyStrata_Windows_RTX4070_Guide.md`](./PolyStrata_Windows_RTX4070_Guide.md) | **Руководство по PolyStrata:** установка в `X:\Programs\AI\polystrata` (веса в `polystrata-data`), веб-UI и 14 моделей. |
| [`Strata_Configs_README.md`](./Strata_Configs_README.md) | **Инструкция по JSON-конфигам:** пути размещения файлов для Zed, OpenCode, MiMo Code и сервера Strata. |
| [`VSCode_Cline_RooCode_Strata.md`](./VSCode_Cline_RooCode_Strata.md) | **Инструкция для VS Code:** подключение API Strata/PolyStrata к Cline и Roo Code и настройка MCP-поиска. |
| [`Strata_Prompts_Optimization.md`](./Strata_Prompts_Optimization.md) | **Оптимизация промптов и режимов:** системные инструкции для `Plan / Act` (Cline) и `Architect / Code / Debug` (Roo Code). |

---

## 2. Готовые файлы конфигураций (`configs/*.json`)

| Файл в репозитории | Куда скопировать и как переименовать в Windows | Инструмент |
| :--- | :--- | :--- |
| [`configs/zed_settings.json`](./configs/zed_settings.json) | `%APPDATA%\Zed\settings.json` | **Zed** (модели + поиск DuckDuckGo) |
| [`configs/opencode.json`](./configs/opencode.json) | `%USERPROFILE%\.config\opencode\opencode.json` *(или корень проекта)* | **OpenCode** (провайдер + MCP Exa и Context7) |
| [`configs/mimocode.json`](./configs/mimocode.json) | `%USERPROFILE%\.config\mimocode\mimocode.json` *(или корень проекта)* | **MiMo Code** (провайдер + MCP Exa) |
| [`configs/strata_mcp_config.json`](./configs/strata_mcp_config.json) | `X:\Programs\AI\strata\mcp_config.json` | **Движок Strata** (запуск с флагом `--mcp-config`) |
| [`configs/cline_mcp_settings.json`](./configs/cline_mcp_settings.json) | Вставить через интерфейс Cline (*MCP Servers -> Configure*) | **VS Code — Cline** (поиск DuckDuckGo + Context7) |
| [`configs/roo_mcp_settings.json`](./configs/roo_mcp_settings.json) | Вставить через интерфейс Roo Code (*MCP Servers -> Edit Global MCP*) | **VS Code — Roo Code** (поиск DuckDuckGo + Context7) |

---

## 3. Глобальные правила и шаблоны проектов

### А. Глобальный файл правил (в корне репозитория)
| Файл | Куда скопировать | Назначение |
| :--- | :--- | :--- |
| [`global.AGENTS.md`](./global.AGENTS.md) | `%USERPROFILE%\.config\opencode\AGENTS.md` и `%USERPROFILE%\.config\mimocode\AGENTS.md` | Универсальные правила (экономия контекста, язык общения, запрет документации без запроса, шаблон SSH) без привязки к языку. |

### Б. Для VS Code — Cline и Roo Code (`configs/*.clinerules`)
Скопируйте нужный файл в корень проекта и переименуйте в **`.clinerules`** (для Cline) или **`.roorules`** (для Roo Code):

| Шаблон в репозитории | Язык / стек |
| :--- | :--- |
| [`configs/project.clinerules`](./configs/project.clinerules) | Универсальный базовый шаблон для любого проекта |
| [`configs/python.clinerules`](./configs/python.clinerules) | **Python 3.11+** (`ruff`, `mypy`, `pytest`, `pathlib`) |
| [`configs/typescript-react.clinerules`](./configs/typescript-react.clinerules) | **TypeScript / React** (строгая типизация, функциональные компоненты) |
| [`configs/rust.clinerules`](./configs/rust.clinerules) | **Rust** (`cargo check`, `cargo clippy`, безопасная обработка ошибок) |
| [`configs/cpp.clinerules`](./configs/cpp.clinerules) | **C++17/20** (CMake, RAII, умные указатели) |
| [`configs/node.clinerules`](./configs/node.clinerules) | **Node.js** (разделение слоёв, async I/O, валидация) |
| [`configs/html-css.clinerules`](./configs/html-css.clinerules) | **HTML5 / CSS3 / Vanilla JS** (семантика, БЭМ, CSS-переменные, адаптив) |

### В. Для Zed, OpenCode и MiMo Code (`*.AGENTS.md` в корне репозитория)
Скопируйте нужный файл в корень проекта и переименуйте в **`AGENTS.md`** (или **`.rules`** для Zed):

| Шаблон в репозитории | Язык / стек |
| :--- | :--- |
| [`python.AGENTS.md`](./python.AGENTS.md) | **Python 3.11+** |
| [`typescript-react.AGENTS.md`](./typescript-react.AGENTS.md) | **TypeScript / React** |
| [`rust.AGENTS.md`](./rust.AGENTS.md) | **Rust** |
| [`cpp.AGENTS.md`](./cpp.AGENTS.md) | **C++17/20** |
| [`node.AGENTS.md`](./node.AGENTS.md) | **Node.js** |
| [`html-css.AGENTS.md`](./html-css.AGENTS.md) | **HTML5 / CSS3 / Vanilla JS** |
