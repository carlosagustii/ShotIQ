# ShotIQ · Expected goals de LaLiga con informes de scouting por IA

![CI](https://github.com/carlosagustii/ShotIQ/actions/workflows/ci.yml/badge.svg)

¿Qué probabilidad tiene un tiro de acabar en gol? **ShotIQ** entrena un modelo propio de *expected goals* (xG) con los tiros de LaLiga, lo compara con el xG profesional de Understat, calcula qué jugadores marcan más o menos de lo esperado y genera un informe de scouting con IA generativa. Todo se sirve con una API FastAPI y un dashboard Streamlit, en Docker y desplegado en Render.

**Demo en vivo:** [dashboard](https://shotiq-dashboard.onrender.com) · [API (`/docs`)](https://shotiq-api.onrender.com/docs). Están en el plan gratuito de Render: si llevan un rato sin uso, tardan ~1 min en despertar.

Proyecto de la asignatura *Desarrollo de Soluciones de IA* (máster, curso 2026-27).

## Tarea y modelos

| | Tarea | Modelo |
|---|---|---|
| **Machine learning** | Clasificación binaria probabilística: ¿el tiro acaba en gol? La probabilidad predicha es el xG del tiro | `LogisticRegression(C=1.0)` de scikit-learn, dentro de un `Pipeline` (geometría del tiro + preprocesado + modelo). Elegido con `GroupKFold` por partido frente a HistGradientBoosting. Los penaltis usan su tasa de conversión (`penalty_xg = 0,832`) |
| **IA generativa** | Generación de texto: informe de scouting de un jugador a partir de sus métricas | `nvidia/nemotron-3.5-bolt-e4b` en [NVIDIA NIM](https://build.nvidia.com). Proveedor seleccionable con `GENAI_PROVIDER=nvidia\|mock` (el mock es el doble de pruebas de tests y CI) |

**Datos:** 16.128 tiros únicos de LaLiga 2019-20 y 2020-21 ([Understat vía Kaggle](https://www.kaggle.com/datasets/mat126/shots-dataset-for-footballsoccer), licencia DbCL). Entrenamiento con 2019-20 y test con 2020-21.

## Resultados

Test 2020-21 sin penaltis (7.673 tiros):

| Métrica | Sin modelo | **ShotIQ** | xG Understat |
|---|---|---|---|
| Log loss ↓ | 0,334 | **0,283** | 0,262 |
| ROC-AUC ↑ | 0,500 | **0,777** | 0,813 |
| xG total (798 goles reales) | — | **767** | 834 |

Mejora claramente al baseline, se queda cerca del xG profesional (que usa datos que este dataset no tiene) y está bien calibrado.

## Arranque rápido

Requiere Python 3.12 y [uv](https://docs.astral.sh/uv/).

```bash
uv sync
cp .env.example .env          # y añade tu NVIDIA_API_KEY
```

**Pipeline: entrenar e inferir**

```bash
uv run python -m football_shots.cli ingest    # valida los datos
uv run python -m football_shots.cli train     # entrena y evalúa (el modelo ya viene en models/)
uv run python -m football_shots.cli score     # xG de cada tiro + métricas por jugador
uv run python -m football_shots.cli report --player Benzema   # informe con IA
```

**API y dashboard** (en dos terminales):

```bash
uv run uvicorn football_shots.api.main:app --port 8000     # API → http://localhost:8000/docs
uv run streamlit run dashboard/app.py                       # dashboard → http://localhost:8501
```

**Todo con Docker:**

```bash
docker compose up --build
```

**Tests:**

```bash
uv run pytest -q --cov=football_shots    # 149 tests, 99 % de cobertura
```

## Stack

Python 3.12 · pandas · Pydantic · scikit-learn · NVIDIA NIM (API compatible con OpenAI) · FastAPI · Streamlit · pytest · Docker · GitHub Actions · Render

## Estructura

```text
src/football_shots/   # núcleo: ingesta, features, entrenamiento, predicción, IA generativa y CLI
src/football_shots/api/   # API FastAPI
dashboard/            # dashboard Streamlit (solo habla con la API)
tests/                # tests con pytest
data/raw/  models/  reports/   # datos, modelo entrenado y curva de calibración
docs/                 # documentación completa y arquitectura
```

## Más información

- [**Documentación completa**](docs/DOCUMENTACION.md): dataset, pipeline paso a paso, evaluación, endpoints, monitorización, errores y despliegue.
- [**Arquitectura**](docs/ARQUITECTURA.md): diagramas, decisiones de diseño y limitaciones.
- [**Uso de IA en el desarrollo**](AI_USAGE.md).

**Entregas:** Proyecto I (validación y métricas) · Proyecto II, tag `v0.2.0` (pipeline, modelo e IA generativa) · Proyecto III, tags `v1.0.0-rc` / `v1.0.0` (API, dashboard, Docker y Render).
