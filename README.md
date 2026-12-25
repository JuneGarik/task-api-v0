# task-api: ML-эндпоинт для классификации вина

Сервис на FastAPI + Gradio, который по 13 химическим показателям партии вина определяет сорт винограда (`class_0`, `class_1`, `class_2`). Принимает запросы как через REST (JSON), так и через браузерный Gradio-интерфейс.

- **Live demo:** https://151-248-116-200.nip.io/
- **Swagger UI:** https://151-248-116-200.nip.io/docs
- **Health-check:** https://151-248-116-200.nip.io/health

## Что внутри

- `app/main.py` — FastAPI: загрузка модели в lifespan, REST `/predict`, Gradio на корневом пути `/`
- `app/schemas/predict.py` — Pydantic-контракт запроса и ответа
- `models/wine_model.pkl` — обученный `DecisionTreeClassifier` (≈4 КБ). Лежит в git, потому что CI собирает образ из репозитория; для больших моделей нужно объектное хранилище
- `tests/` — pytest-тесты на REST-эндпоинт и Gradio-роут
- `Dockerfile` + `.github/workflows/` — CI/CD, автодеплой на VPS через GHCR + SSH

## Модель

Обучается отдельно от репозитория, в ноутбуке `wine_train_practice.ipynb`: `sklearn.datasets.load_wine`, 15% меток в train намеренно испорчены, `max_depth` и `min_samples_leaf` подобраны через `GridSearchCV`.

| Модель | Train | CV | Test | Листьев |
|---|---|---|---|---|
| Без ограничений | 1.000 | 0.640 | 0.889 | 28 |
| `max_depth=4`, `min_samples_leaf=3` | 0.873 | 0.710 | 0.917 | 11 |

Train и CV посчитаны на шумных метках, test — на чистых. В test всего 36 образцов, разница в нём — один образец, поэтому главный аргумент за регуляризацию — CV и меньшее запоминание шума.

## Архитектура

```mermaid
flowchart LR
    Browser[Browser] -->|GET /| Gradio[Gradio UI]
    Client[Programmatic client] -->|POST /predict| REST[FastAPI REST]
    Gradio -->|predict_proba| Model
    REST -->|predict_proba| Model
    Model[wine_model.pkl]
```

## Как запустить локально

```bash
conda create -n task-api python=3.11 -y
conda activate task-api
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Или в Docker: `docker compose up --build`.

Откройте `http://127.0.0.1:8000/` для Gradio, `http://127.0.0.1:8000/docs` для Swagger. Тесты: `pytest -v`.

## Скриншот

![Gradio-интерфейс](screenshots/06_gradio_blocks_with_examples.png)

## Стек

Python 3.11 · FastAPI · Pydantic v2 · scikit-learn 1.6 · Gradio 5 · pytest · Docker · GitHub Actions · GHCR · nginx · Let's Encrypt
