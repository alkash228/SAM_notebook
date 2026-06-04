# SAM notebook — бенчмарк DOCKER-SAMV API

Jupyter-ноутбуки для прогона видео через HTTP API контейнера [DOCKER-SAMV](https://github.com/) (`http://localhost:8800`).

## Файлы

| Файл | Назначение |
|------|------------|
| `samv_api_benchmark.ipynb` | Полный бенчмарк (batch upload, memory_model, графики VRAM↔objects) |
| `OLD_samv_api_benchmark.ipynb` | Упрощённый вариант под Hub `BV1`: видео **по очереди** через `POST /infer/video` |
| `cases.csv.example` | Пример списка кейсов (скопируй в `cases.csv`) |

## Установка

```powershell
cd notebook
python -m venv .venv
.\.venv\Scripts\pip.exe install -r requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --user --name samv-benchmark-venv --display-name "Python (SAMV benchmark venv)"
```

Контейнер API:

```powershell
cd ..\sam3\DOCKER-SAMV
docker compose pull
docker compose up -d
curl http://localhost:8800/health
```

## Несколько видео

В ячейке **CASES** или в `cases.csv` (см. `cases.csv.example`) — по одному ролику на строку. Прогон идёт последовательно (очередь jobs на GPU).

## Запуск

```powershell
.\.venv\Scripts\python.exe -m jupyter notebook OLD_samv_api_benchmark.ipynb
```

Kernel: **Python (SAMV benchmark venv)**.
