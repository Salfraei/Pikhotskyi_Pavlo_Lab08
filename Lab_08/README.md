# Облік результатів наукових експериментів — лабораторна №8

## Description

**Дисципліна:** Професійний Python. Індивідуальний variant: **15**.
Тема: «Мережеве та асинхронне програмування. REST API». Робота продовжує Python-проєкт лабораторних №1–7: дані зберігаються в SQLite, над ними працює SQLAlchemy Repository/Service, HTTP-ресурси реалізовано через FastAPI і Pydantic. Усі файли розташовані в **`Lab_08/`**. Звіт: **`report/Pikhotskyi_Pavlo_Lab08_V15.pdf`**.

REST API містить: `/health`, `/researchers`, `/researchers/{researcher_id}`, `/researchers/{researcher_id}/experiments`, `/researchers/{researcher_id}/statistics`, `/experiments`, `/experiments/statistics`, `/experiments/{experiment_id}`, `/experiments/batch-statistics`. Підтримуються POST, GET, PATCH і DELETE, коди 200/201/204/400/404/409/422, фільтри за дослідником і числовим діапазоном, сортування за датою та pagination. Асинхронний клієнт HTTPX використовує `asyncio.create_task`, `gather`, `Semaphore`, retry/backoff/timeout; тести працюють з ASGITransport без доступу до Інтернету.

## Requirements

Windows 10/11, VS Code з PowerShell, Git, Python **3.12** (сумісність 3.11+).

## Installation

```powershell
cd "D:\Labs\prof PY\Pikhotskyi_Pavlo_Lab08\Lab_08"
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
```

## Run

Повна точка входу: `python -m student_manager.lab08.main` (через встановлений Python).


```powershell
.\.venv\Scripts\python.exe -m student_manager.lab08.main --db data/lab08_demo.sqlite3 --reset
.\.venv\Scripts\python.exe -m uvicorn student_manager.lab08.api:app --host 127.0.0.1 --port 8000
.\.venv\Scripts\python.exe -m pytest -v
```

Після запуску Uvicorn відкрийте **http://127.0.0.1:8000/docs** (Swagger UI), **http://127.0.0.1:8000/openapi.json** (OpenAPI) та **http://127.0.0.1:8000/health**. Для демонстраційного API із власною БД використовуйте змінну середовища `LAB08_DB_PATH`. У Windows PowerShell: `$env:LAB08_DB_PATH = "data/lab08_demo.sqlite3"` перед запуском сервера.

Тести API використовують тимчасову SQLite-базу (`tmp_path`), `httpx.AsyncClient(transport=httpx.ASGITransport(...))` і не змінюють локальні дані. Для повторного запуску демо з однаковим вмістом використовуйте `--reset`.

## Project structure

```text
Lab_08/
├── README.md, pyproject.toml, alembic.ini
├── migrations/, sql/, config.yaml, config_lab06.yaml
├── src/student_manager/
│   ├── main.py, models.py, services.py ...
│   ├── lab02/, lab03/, lab04/, lab05/, lab06/, lab07/
│   └── lab08/ (api.py, schemas.py, external_api.py, database.py,
│              models.py, repositories.py, services.py, main.py ...)
├── tests/                  # unit + integration, FastAPI endpoints
├── data/                   # вхідні CSV; *.sqlite3 створюється при запуску
├── docs/                   # схема API, приклади звернень
├── results/                # реальні результати виконання тестів
└── report/
    └── Pikhotskyi_Pavlo_Lab08_V15.pdf
```

## Author

**Піхоцький Павло**, **ФеП-31**. Викладач **Свелеба Сергій Андрійович**. Варіант **№15**.
