<div align="center">

# ⚡ SkyForge

**Русскоязычный язык программирования с «батарейками в комплекте»**

[![PyPI](https://shields.io)](https://pypi.org)
[![Python](https://shields.io)](https://python.org)
[![License](https://shields.io)](LICENSE)
[![Tests](https://shields.io)]()

[Документация](https://skyforge-docs.onrender.com/) · [Онлайн-плейграунд](https://skyforge-docs.onrender.com/playground) · [Каталог пакетов](https://skyforge-docs.onrender.com/пакеты) · [Учебник](https://skyforge-docs.onrender.com/учебник)

</div>

---

## Что такое SkyForge?

**SkyForge** (`.skf`) — самостоятельный язык программирования с русским синтаксисом, собственным лексером, парсером, интерпретатором и транспилятором в байткод CPython (`--fast`).

Всё нужное уже встроено в ядро: веб-фреймворк, ORM, генератор REST API, пакетный менеджер, тесты и прямой мост ко всем библиотекам Python.

---

## Быстрая установка

```bash
pip install skyforge-lang
```

Проверка:
```bash
SkyForge version
```

---

## Примеры кода

### 1. Основы, конвейеры `|>` и `??`
```skyforge
загрузить_env()
пусть порт = окружение("PORT") ?? 8000

пусть числа = [1, 2, 3, 4, 5, 6]
пусть результат = числа
    |> фильтр(функ(x) { вернуть x % 2 == 0 })
    |> карта(функ(x) { вернуть x * 10 })

лог("Результат:", результат) // [20, 40, 60]
```

### 2. Веб-сервер и AutoREST в 7 строк
Поднимает полноценный CRUD API, SQLite-базу, OpenAPI (`/docs`) и админку (`/admin`) из текстовой схемы:
```skyforge
пусть app = приложение()

app.из_схемы("""
    users (id PK, name TEXT NOT_NULL, email TEXT UNIQUE)
    tasks (id PK, user_id INT, title TEXT, done BOOL DEFAULT 0)
""")

app.запустить(8000)
```

### 3. ООП и классы
```skyforge
класс Игрок {
    функция инициализация(имя, очки = 0) {
        это.имя = имя
        это.очки = очки
    }

    функция добавить(n) {
        это.очки += n
        вернуть это
    }
}

пусть p = Игрок("SkyTech").добавить(100)
лог("{p.имя}: {p.очки} очков")
```

### 4. Python-мост (весь PyPI в одну строку)
```skyforge
пусть requests = подключить_питон("requests")
пусть r = requests.get("https://github.com")
лог("Звёзд:", r.json()["stargazers_count"])
```

---

## Возможности из коробки

| Модуль | Описание |
| :--- | :--- |
| **Язык** | Функции, классы и наследование, лямбды, включения, декораторы, генераторы (`выдать`), `async/await`, `совпадает` (pattern matching), `|>`, `??` |
| **Транспилятор** | Флаг `--fast` компилирует `.skf` в нативный байткод Python с кэшированием (ускорение до **130×**) |
| **Веб и AutoREST** | Маршрутизация, шаблоны, middleware, сессии, генерация CRUD API + админки из схемы БД |
| **ORM** | Модели, запросы, сортировка и агрегации поверх SQLite без ручного SQL |
| **Пакетный менеджер** | `SkyForge install`, `search`, `verify` (проверка хешей), `--dry-run`, `--show-code`, импорт через `подтянуть` |
| **Инструменты** | Интерактивный `REPL`, графический лаунчер (`SkyForge gui`), встроенный фреймворк `@тест`, LSP-сервер (`skyforge-lsp`) |

---

## Основные команды CLI

```bash
SkyForge run app.skf            # Запуск скрипта
SkyForge run app.skf --fast     # Запуск через транспилятор (до 130x быстрее)
SkyForge web app.skf            # Запуск веб-приложения
SkyForge test tests.skf         # Прогон тестов
SkyForge repl                   # Интерактивная консоль
SkyForge gui                    # Графический лаунчер
SkyForge install <пакет>        # Установка пакета из реестра
```

---

## Лицензия

Проект распространяется под лицензией **MIT**. Подробнее в файле [LICENSE](LICENSE).
