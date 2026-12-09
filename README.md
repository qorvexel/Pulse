# Pulse

Pulse — учебный API для учёта учебных задач. Пользователь сможет создавать задачи, просматривать список и отмечать выполненные задания. На практике №1 подготовлены базовое приложение и проверка его работоспособности.

## Команда

- @qorvexel — координация, каркас приложения и запуск.
- @n1ftyz — предметная область, документация и ревью.

## Стек технологий

Python 3.12, FastAPI, Uvicorn. На практике №1 зависимости устанавливаются через pip из `requirements.txt`.

## Статус

Практика №1. Реализованы `GET /` и `GET /health`. Работа с учебными задачами запланирована на следующие этапы.

## Установка и запуск

Клонируйте репозиторий и перейдите в его папку.

```bash
git clone https://github.com/qorvexel/Pulse.git
cd Pulse
```

Для проверки PR перед merge переключитесь на его ветку.

```bash
git switch feat/initial-api
```

Windows PowerShell

```powershell
py -3.12 -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```

macOS / Linux

```bash
python3.12 -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```

Откройте http://localhost:8000/docs для просмотра OpenAPI.

## API

| Метод | Путь | Результат |
|---|---|---|
| GET | `/` | `200`, `{"message":"Hello World"}` |
| GET | `/health` | `200`, `{"status":"healthy"}` |

## Проверка

В другом окне терминала выполните запросы. На Windows используйте `curl.exe` вместо `curl`.

```bash
curl -i http://localhost:8000/
curl -i http://localhost:8000/health
```

Оба запроса должны вернуть `200` и JSON из таблицы API.
