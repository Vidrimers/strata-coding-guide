# Подробное руководство по PolyStrata для Windows (RTX 4070 + 64 ГБ RAM)

> **Структура папок:** движок разворачивается в `X:\Programs\AI\polystrata`, а тяжёлые файлы моделей размещаются внутри `X:\Programs\AI\polystrata\polystrata-data` без нагрузки на системный диск `C:`.

## Содержание
- [1. Что такое PolyStrata и отличия от оригинальной Strata](#1-что-такое-polystrata-и-отличия-от-оригинальной-strata)
- [2. Схема директорий на диске X:](#2-схема-директорий-на-диске-x)
- [3. Установка PolyStrata в X:\Programs\AI\polystrata](#3-установка-polystrata-в-xprogramsaipolystrata)
- [4. Поддерживаемые модели и выбор под кодинг](#4-поддерживаемые-модели-и-выбор-под-кодинг)
- [5. Повседневный запуск, смена моделей и обновление](#5-повседневный-запуск-смена-моделей-и-обновление)
- [6. Подключение к IDE, агентам и MCP-поиску](#6-подключение-к-ide-агентам-и-mcp-поиску)

---

## 1. Что такое PolyStrata и отличия от оригинальной Strata

**PolyStrata** ([simplexai-labs/PolyStrata](https://github.com/simplexai-labs/PolyStrata)) — открытый форк движка Strata, объединяющий оригинальный движок с дополнительным модулем инференса для запуска широкого списка современных MoE-моделей на потребительском железе.

| Параметр | Оригинальная Strata (`Niko1221/Strata`) | PolyStrata (`simplexai-labs/PolyStrata`) |
| :--- | :--- | :--- |
| **Движки** | Единый бинарный движок Strata | Два движка: оригинальный `engine` + расширенный `engine-poly` |
| **Количество моделей** | 4 основных семейства (фокус на Qwen3.8 / Qwen3.6) | 14 моделей (включая DeepSeek V4 Flash, GLM 5.3 Flash, Tiel Coder, Gemma 4 и др.) |
| **Интерфейс** | Десктопное приложение (Tauri) или CLI (`strata launch`) | Локальный веб-интерфейс в браузере (`http://127.0.0.1:8080`) с мониторингом GPU/CPU/RAM + батники CLI |
| **Переключение моделей** | Остановка и перезапуск сервера | Переключение между скачанными моделями на лету в веб-интерфейсе |
| **Установка на Windows** | `winget` / `install.ps1` / `.exe` | `git clone` (или архив) + скрипт автоматической настройки `START-HERE.bat` |
| **Локальный API** | `http://127.0.0.1:8080/v1` (OpenAI + Anthropic) | `http://127.0.0.1:8080/v1` (OpenAI + Anthropic, полная совместимость с конфигами) |

---

## 2. Схема директорий на диске X:

По умолчанию скрипт `START-HERE.bat` создаёт папку `polystrata-data` рядом с каталогом проекта. Чтобы все файлы PolyStrata и тяжёлые веса моделей находились строго внутри единой директории `X:\Programs\AI\polystrata`, при первом запуске передаётся флаг `--data-dir`:

| Назначение | Целевой путь на диске `X:` | Описание |
| :--- | :--- | :--- |
| **Корень движка и скрипты** | `X:\Programs\AI\polystrata` | Репозиторий, батники `START-HERE.bat`, `UPDATE.bat`, папка `terminal\` |
| **Локальное окружение Python** | `X:\Programs\AI\polystrata\terminal\.venv` | Изолированный Python и зависимости (ставятся автоматически) |
| **Бинарные модули инференса** | `X:\Programs\AI\polystrata\engine` и `engine-poly` | Скомпилированные CUDA-ядра под NVIDIA RTX 4070 |
| **Тяжёлые файлы моделей** | `X:\Programs\AI\polystrata\polystrata-data` | Веса моделей (`models\`), таблицы (`packs\`), драфтеры (`mtp\`), ~50–120 ГБ |
| **Конфигурация пути** | `%APPDATA%\PolyStrata\settings.json` | Автоматически запоминает путь `X:\Programs\AI\polystrata\polystrata-data` |

> **Важно:** если у вас уже установлен системный NVIDIA CUDA Toolkit или оригинальная Strata в `X:\Programs\AI\strata`, конфликтов не возникнет — PolyStrata использует полностью изолированные папки и собственное виртуальное окружение `.venv`.

---

## 3. Установка PolyStrata в X:\Programs\AI\polystrata

Откройте **PowerShell** и выполните следующие команды:

```powershell
# 1. Клонируем репозиторий PolyStrata в целевую директорию на диске X:
git clone https://github.com/simplexai-labs/PolyStrata.git "X:\Programs\AI\polystrata"
cd "X:\Programs\AI\polystrata"

# 2. Запускаем мастер первичной установки с явным указанием папки для тяжёлых моделей внутри polystrata
.\START-HERE.bat --data-dir "X:\Programs\AI\polystrata\polystrata-data"
```

### Что сделает `START-HERE.bat` автоматически:
1. Проверит наличие Python 3.10+ (при необходимости скачает портативную сборку) и создаст локальное окружение в `terminal\.venv`.
2. Определит видеокарту **NVIDIA RTX 4070 (12 ГБ VRAM)**, объём ОЗУ (**64 ГБ RAM**) и свободное место на диске `X:`.
3. Загрузит нужные CUDA-движки (`engine` и `engine-poly`).
4. Предложит выбрать первую модель для скачивания и сохранит путь `X:\Programs\AI\polystrata\polystrata-data` в настройках.

---

## 4. Поддерживаемые модели и выбор под кодинг

Ваша связка **RTX 4070 (12 ГБ VRAM) + 64 ГБ RAM** позволяет запускать практически все модели из расширенного списка PolyStrata:

* **Для сложной архитектуры и агентного кодинга:**
  * **Qwen3.8-Flash-Next (125B)** — работает на оригинальном движке `engine` (поддерживает текст и изображения, оптимальное квантование под 64 ГБ RAM — `IQ3_XXS` или профиль `Coder`).
  * **DeepSeek V4 Flash** — флагманская MoE-модель на движке `engine-poly`, сильна в алгоритмах, отладке и многофайловом рефакторинге.
  * **GLM 5.3 Flash** — быстрая гибридная модель с хорошим соблюдением форматов tool calling.
* **Для максимально быстрого отклика и генерации кода:**
  * **Qwen3.6-35B-A3B** — сбалансированная 35B MoE-модель с коротким временем prefill.
  * **Tiel Coder** — специализированная модель под задачи программирования.
  * **Ornith 1.5 / Gemma 4 / LFM2.5 / MiniCPM-V** — дополнительные модели для экспериментов, мультимодальных задач и сверхбыстрых ответов.

---

## 5. Повседневный запуск, смена моделей и обновление

* **Повторный запуск выбранной модели:**
  После первой установки в папке `terminal` создаются готовые батники для быстрого старта без повторной проверки зависимостей:
  ```powershell
  X:\Programs\AI\polystrata\terminal\run-<имя_модели>.bat
  ```
* **Переключение моделей на лету:**
  Откройте в браузере веб-интерфейс **`http://127.0.0.1:8080`** — в верхней панели можно переключаться между уже скачанными моделями без перезапуска службы и следить за загрузкой VRAM/RAM.
* **Обновление PolyStrata:**
  Для получения поддержки новых моделей и исправлений запустите из папки `X:\Programs\AI\polystrata`:
  ```powershell
  .\UPDATE.bat
  ```
* **Совмещение с оригинальной Strata:**
  Не запускайте одновременно серверы обычной Strata и PolyStrata — оба используют порт `8080` и видеопамять RTX 4070. Перед стартом одного движка останавливайте другой.

---

## 6. Подключение к IDE, агентам и MCP-поиску

После запуска PolyStrata поднимает стандартный локальный API на **`http://127.0.0.1:8080/v1`**. Все готовые конфиги и правила из этого репозитория подходят **без каких-либо изменений**:

* **Zed:** используйте [`configs/zed_settings.json`](./configs/zed_settings.json) (подробнее в [`Strata_Configs_README.md`](./Strata_Configs_README.md)).
* **OpenCode и MiMo Code:** используйте [`configs/opencode.json`](./configs/opencode.json) и [`configs/mimocode.json`](./configs/mimocode.json).
* **VS Code (Cline и Roo Code):** используйте [`configs/cline_mcp_settings.json`](./configs/cline_mcp_settings.json) и [`configs/roo_mcp_settings.json`](./configs/roo_mcp_settings.json) (подробнее в [`VSCode_Cline_RooCode_Strata.md`](./VSCode_Cline_RooCode_Strata.md)).
* **Глобальные и проектные правила:** применяйте [`global.AGENTS.md`](./global.AGENTS.md), языковые `*.AGENTS.md` и `configs/*.clinerules` (рекомендации по оптимизации режимов — в [`Strata_Prompts_Optimization.md`](./Strata_Prompts_Optimization.md)).
