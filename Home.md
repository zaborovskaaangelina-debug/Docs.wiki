# 🤡 The Meme Vault: Хранилище Хаоса

> **Учебная работа по дисциплине «Программная инженерия»**
> РТУ МИРЭА · Кафедра КБ-2 · 2024/25

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Pytest](https://img.shields.io/badge/Tests-Pytest-0A9EDC?logo=pytest&logoColor=white)](https://pytest.org/)
[![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![License](https://img.shields.io/badge/License-WTFPL-red.svg)](LICENSE)
[![Vibe](https://img.shields.io/badge/Vibe-Checked%20✅-pink.svg)](#)

---

## 📖 О проекте

**The Meme Vault** — это не просто консольный CRUD, это **цифровая капсула для сохранения культурного наследия интернета**. Мы собираем мемы, чтобы они не были потеряны в пучине вечности.

Проект создан для отработки навыков:
- 🔍 **Анализа** (какой мем достоин сохранения?);
- 📐 **Проектирования** (как не запутаться в куче словарей);
- 🧪 **Тестирования** (чтобы `delete` никогда не удалял не то);
- 🚀 **Автоматизации** (CI/CD для проверки, что мемы на месте).

---

## ✨ Функциональный арсенал

| № | Что делаем? | Метод | Особенность реализации |
|---|---|---|---|
| 1 | Сохранить шедевр | `add_meme(title, url)` | Валидация на дубликаты (мем не должен повторяться) |
| 2 | Устроить смотрины | `get_all_memes()` | Возвращает красивый отсортированный список |
| 3 | Отправить в архив | `delete_meme(title)` | Ищет по точному совпадению (без сентиментов) |
| 4 | Найти иголку в стоге | `search_meme(keyword)` | Поиск по подстроке (регистронезависимый) |
| 5 | Очистить историю | `clear_vault()` | Полный сброс (использовать с осторожностью!) |

---

## 🛠️ Технологический стек

| Слой | Технология | Назначение |
| :--- | :--- | :--- |
| **Core** | `Python 3.12` | Чистый и понятный код (без магии) |
| **Testing** | `Pytest` + `Coverage` | Тесты — наше всё |
| **CI/CD** | `GitHub Actions` | Каждый коммит проверяется автоматически |
| **Linter** | `Ruff` / `Flake8` | Код должен быть красивым |
| **Формат данных** | `JSON` (в будущем) | Для персистентности (пока in-memory) |

---

## 🏗️ Архитектура (C4 — Level 1: Context)

```mermaid
flowchart LR
    User([👤 Мемолог])
    App[🤡 The Meme Vault
Python CLI]
    Memory[(🗃️ In-Memory Storage
List of Dicts)]
    CI[🤖 GitHub Actions]

    User -->|Загружает мемы| App
    App -->|Читает/Пишет| Memory
    CI -->|Запускает тесты| App
    CI -.->|Отчет о покрытии| User