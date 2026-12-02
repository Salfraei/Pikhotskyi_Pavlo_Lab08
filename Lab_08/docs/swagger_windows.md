# Перевірка Swagger UI на Windows

1. Відкрийте VS Code у Lab_08, встановіть залежності `python -m pip install -e ".[dev]"`.
2. Запустіть сервер `python -m uvicorn student_manager.lab08.api:app --reload`.
3. У Chrome/Edge відкрийте http://127.0.0.1:8000/docs.
4. Розгорніть POST /researchers та натисніть Try it out: `{ "name": "Olena Koval" }`.
5. Зробіть аналогічне для POST /experiments і GET /experiments/statistics.
6. Збережіть скриншот `/docs` за потреби в `docs/swagger_local.png`.

Документ `openapi_routes_overview.png` є схемою маршрутів, побудованою з фактичного `/openapi.json`, а не скриншотом браузера.
